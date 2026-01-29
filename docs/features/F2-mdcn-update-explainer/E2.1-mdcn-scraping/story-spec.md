# Story: MDCN Website Scraping & Change Detection

**References**: PRD Feature F2 | Epic E2.1  
**Size**: L  
**Dependencies**: Prisma schema for MDCNPage model, BullMQ setup

## User Story
As the MedVerify system, I need to detect changes on MDCN website pages daily so that policy updates are surfaced for admin review within 24 hours.

## Acceptance Criteria

**Given** MDCN Notices page has new content  
**When** the daily scrape runs  
**Then** the new content is detected AND added to admin queue with "urgent" flag

**Given** MDCN page structure changes significantly  
**When** the scraper attempts to parse content  
**Then** it logs a structural change alert AND creates a queue item for manual review

**Given** MDCN website is down or unresponsive  
**When** the scraper attempts to access it  
**Then** it logs the failure, retries 2 more times, then alerts admin without creating queue items

**Given** no changes detected on MDCN pages  
**When** the daily scrape completes  
**Then** no queue items are created AND last-checked timestamp is updated

## Technical Implementation

### Target MDCN Pages
```typescript
const MDCN_PAGES = [
  {
    id: 'notices',
    url: 'https://www.mdcn.gov.ng/page/notices',
    selector: '.notice-list', // May need adjustment based on actual site
    priority: 'urgent'
  },
  {
    id: 'registration',
    url: 'https://www.mdcn.gov.ng/page/registration-requirements',
    selector: '.content-area',
    priority: 'urgent'
  }
]
```

### Prisma Schema Addition
```prisma
model MDCNPage {
  id              String   @id @default(cuid())
  pageId          String   @unique // 'notices' or 'registration'
  lastScraped     DateTime
  lastChanged     DateTime?
  currentContent  String   @db.Text
  contentHash     String   // SHA-256 hash for change detection
  structureValid  Boolean  @default(true)
  
  changes         MDCNChange[]
}

model MDCNChange {
  id            String   @id @default(cuid())
  pageId        String
  page          MDCNPage @relation(fields: [pageId], references: [pageId])
  detectedAt    DateTime @default(now())
  oldContent    String?  @db.Text
  newContent    String   @db.Text
  changeType    String   // 'content' | 'structure' | 'unknown'
  queueItemId   String?
  
  queueItem     QueueItem? @relation(fields: [queueItemId], references: [id])
}
```

### BullMQ Scraping Job
```typescript
// lib/jobs/mdcn-scraper.ts
import * as cheerio from 'cheerio'
import { createHash } from 'crypto'

export const mdcnScraperQueue = new Queue('mdcn-scraper', {
  connection: { url: process.env.REDIS_URL }
})

// Schedule daily at 7 AM WAT (after general scraper)
await mdcnScraperQueue.add('daily-mdcn-scrape', {}, {
  repeat: {
    pattern: '0 7 * * *',
    tz: 'Africa/Lagos'
  }
})

const worker = new Worker('mdcn-scraper', async (job) => {
  for (const page of MDCN_PAGES) {
    await scrapeMDCNPage(page)
  }
}, { connection: { url: process.env.REDIS_URL } })
```

### Scraping & Diff Logic
```typescript
async function scrapeMDCNPage(pageConfig: typeof MDCN_PAGES[0]) {
  try {
    // Fetch page with timeout
    const response = await fetch(pageConfig.url, {
      headers: { 'User-Agent': 'MedVerifyBot/1.0 (MDCN Monitor)' },
      signal: AbortSignal.timeout(30_000) // 30s timeout
    })
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`)
    }
    
    const html = await response.text()
    const $ = cheerio.load(html)
    
    // Extract content using selector
    const contentElement = $(pageConfig.selector)
    
    if (contentElement.length === 0) {
      // Structure changed - alert admin
      await handleStructureChange(pageConfig.id, html)
      return
    }
    
    // Get current content and hash
    const newContent = contentElement.html()!
    const newHash = createHash('sha256').update(newContent).digest('hex')
    
    // Fetch previous state
    const previousPage = await prisma.mDCNPage.findUnique({
      where: { pageId: pageConfig.id }
    })
    
    // First scrape - initialize
    if (!previousPage) {
      await prisma.mDCNPage.create({
        data: {
          pageId: pageConfig.id,
          lastScraped: new Date(),
          lastChanged: new Date(),
          currentContent: newContent,
          contentHash: newHash,
          structureValid: true
        }
      })
      console.log(`Initialized MDCN page: ${pageConfig.id}`)
      return
    }
    
    // No changes - update last scraped only
    if (previousPage.contentHash === newHash) {
      await prisma.mDCNPage.update({
        where: { pageId: pageConfig.id },
        data: { lastScraped: new Date() }
      })
      console.log(`No changes on ${pageConfig.id}`)
      return
    }
    
    // Changes detected - create queue item
    console.log(`Changes detected on ${pageConfig.id}`)
    
    const changeRecord = await prisma.mDCNChange.create({
      data: {
        pageId: pageConfig.id,
        detectedAt: new Date(),
        oldContent: previousPage.currentContent,
        newContent: newContent,
        changeType: 'content'
      }
    })
    
    const queueItem = await prisma.queueItem.create({
      data: {
        sourceId: 'mdcn', // Special source ID for MDCN
        rawContent: newContent,
        sourceUrl: pageConfig.url,
        urgencyFlag: 'urgent', // MDCN updates always urgent
        status: 'pending'
      }
    })
    
    // Link change to queue item
    await prisma.mDCNChange.update({
      where: { id: changeRecord.id },
      data: { queueItemId: queueItem.id }
    })
    
    // Update MDCN page state
    await prisma.mDCNPage.update({
      where: { pageId: pageConfig.id },
      data: {
        lastScraped: new Date(),
        lastChanged: new Date(),
        currentContent: newContent,
        contentHash: newHash
      }
    })
    
    console.log(`Created queue item for ${pageConfig.id} changes`)
    
  } catch (error) {
    console.error(`Failed to scrape ${pageConfig.id}:`, error)
    
    // Log failure
    await prisma.scraperLog.create({
      data: {
        source: `mdcn:${pageConfig.id}`,
        status: 'failed',
        error: error.message,
        timestamp: new Date()
      }
    })
    
    // Don't throw - let other pages complete
  }
}

async function handleStructureChange(pageId: string, rawHtml: string) {
  console.warn(`Structure changed on ${pageId} - manual review required`)
  
  await prisma.mDCNPage.update({
    where: { pageId },
    data: { structureValid: false }
  })
  
  // Create queue item for admin to investigate
  await prisma.queueItem.create({
    data: {
      sourceId: 'mdcn',
      rawContent: rawHtml,
      sourceUrl: MDCN_PAGES.find(p => p.id === pageId)!.url,
      urgencyFlag: 'urgent',
      status: 'pending',
      aiDraft: JSON.stringify({
        category: 'mdcn',
        confidence: 0,
        content: {
          headline: `⚠️ MDCN Website Structure Changed - Manual Review Required`,
          note: 'The MDCN page structure has changed. Please review the raw content and update the scraper selector if needed.'
        }
      })
    }
  })
}
```

## UX Notes
- MDCN scraper failures shown in admin dashboard alert banner (amber warning)
- Structure change queue items marked with warning icon
- Admin can manually trigger re-scrape from `/sources` page

## Tech Notes
- **Scraping Library**: Cheerio (server-side HTML parsing)
- **Timeout**: 30 seconds per page (MDCN site can be slow)
- **Retry**: BullMQ automatic retry (3 attempts with exponential backoff)
- **Diff Strategy**: SHA-256 hash comparison (content-level, not visual)
- **False Positives**: Layout-only changes will trigger alerts (acceptable for MVP)

## Testing Checklist
- [ ] Changes detected when MDCN page content updates
- [ ] No alerts when content unchanged
- [ ] Structure change detected when selector fails
- [ ] Website downtime logged without creating queue items
- [ ] First scrape initializes database correctly
- [ ] Multiple scrapes on same day don't create duplicates

## Edge Cases
- **MDCN adds new pages**: Admin manually adds to scraper config
- **Page removed**: Scraper logs 404, alerts admin
- **JavaScript-rendered content**: Falls back to raw HTML (may break, upgrade to Playwright if needed)
- **PDF notices**: Not scraped in MVP (admin manually adds if critical)
