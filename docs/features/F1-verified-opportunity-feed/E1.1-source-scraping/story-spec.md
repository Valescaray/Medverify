# Story: Source Whitelist & Daily Scraping Jobs

**References**: PRD Feature F1 | Epic E1.1  
**Size**: L  
**Dependencies**: Prisma schema for Source and QueueItem models

## User Story
As the MedVerify system, I need to automatically scrape whitelisted sources daily so that new opportunities are surfaced for admin review without manual discovery.

## Acceptance Criteria

**Given** a whitelisted source with scraping rules  
**When** the daily scrape job runs  
**Then** new content from that source is added to the admin queue with:
- Raw HTML content
- Source URL
- Discovered timestamp
- Urgency flag (if deadline is mentioned in content)

**Given** previously scraped content  
**When** the scraper encounters duplicate content  
**Then** it skips creation and logs "duplicate skipped"

**Given** a source that fails to respond  
**When** the scraper attempts to fetch content  
**Then** it logs the error, retries 2 more times with exponential backoff, then marks source as "failed" and alerts admin

## Technical Implementation

### Prisma Schema Additions
```prisma
model Source {
  id          String   @id @default(cuid())
  domain      String   @unique
  name        String
  trustLevel  String   @default("verified") // verified | pending | failed
  scrapeUrl   String
  selector    String?  // CSS selector for content (optional)
  lastScraped DateTime?
  createdAt   DateTime @default(now())
  
  queueItems  QueueItem[]
}

model QueueItem {
  id            String   @id @default(cuid())
  source        Source   @relation(fields: [sourceId], references: [id])
  sourceId      String
  rawContent    String   @db.Text
  sourceUrl     String
  discoveredAt  DateTime @default(now())
  urgencyFlag   String   @default("standard") // urgent | deadline_7d | standard
  status        String   @default("pending") // pending | claimed | published | skipped
  
  // AI-generated fields (populated later)
  aiCategory    String?
  aiConfidence  Float?
  aiDraft       String?  @db.Text
}
```

### BullMQ Job Setup
```typescript
// lib/jobs/scraper.ts
import { Queue, Worker } from 'bullmq'
import * as cheerio from 'cheerio'

export const scraperQueue = new Queue('scraper', {
  connection: { url: process.env.REDIS_URL }
})

// Schedule daily scraping at 6 AM WAT
await scraperQueue.add('daily-scrape', {}, {
  repeat: {
    pattern: '0 6 * * *', // cron: 6 AM daily
    tz: 'Africa/Lagos'    // WAT timezone
  }
})

// Worker process
const worker = new Worker('scraper', async (job) => {
  const sources = await prisma.source.findMany({
    where: { trustLevel: 'verified' }
  })
  
  for (const source of sources) {
    await scrapeSource(source)
  }
}, { connection: { url: process.env.REDIS_URL } })
```

### Scraping Logic (Cheerio-based)
```typescript
async function scrapeSource(source: Source) {
  try {
    const response = await fetch(source.scrapeUrl, {
      headers: { 'User-Agent': 'MedVerifyBot/1.0' }
    })
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`)
    }
    
    const html = await response.text()
    const $ = cheerio.load(html)
    
    // Extract content using source-specific selector
    const content = source.selector 
      ? $(source.selector).html() 
      : $('body').html()
    
    // Check for duplicates (hash-based)
    const contentHash = createHash('sha256').update(content!).digest('hex')
    const existing = await prisma.queueItem.findFirst({
      where: {
        sourceId: source.id,
        rawContent: { contains: contentHash.slice(0, 16) } // partial hash check
      }
    })
    
    if (existing) {
      console.log(`Duplicate content from ${source.domain}, skipping`)
      return
    }
    
    // Create queue item
    await prisma.queueItem.create({
      data: {
        sourceId: source.id,
        rawContent: content!,
        sourceUrl: response.url,
        urgencyFlag: detectUrgency(content!)
      }
    })
    
    // Update last scraped timestamp
    await prisma.source.update({
      where: { id: source.id },
      data: { lastScraped: new Date() }
    })
    
  } catch (error) {
    console.error(`Failed to scrape ${source.domain}:`, error)
    // Retry logic handled by BullMQ
    throw error
  }
}

function detectUrgency(content: string): string {
  const deadlineRegex = /deadline[:\s]*(jan|feb|mar|apr|may|jun|jul|aug|sep|oct|nov|dec|january|february|march|april|may|june|july|august|september|october|november|december)?\s*\d{1,2}/i
  
  if (!deadlineRegex.test(content)) return 'standard'
  
  // Extract date and calculate days until deadline
  // (Simplified for MVP - full date parsing in AI drafting stage)
  const match = content.match(deadlineRegex)
  // If match found, default to "deadline_7d" (refined in AI stage)
  return 'deadline_7d'
}
```

### Source Whitelist Management (Admin UI)
Located at `/sources` route:
- Table view of all sources
- Add source form: domain, name, scrape URL, CSS selector (optional)
- Edit/delete actions
- Last scraped timestamp display

## UX Notes
- Scraping happens in background (no visible UI)
- Failed scrapes shown in admin dashboard alert banner
- Source management UI uses Shadcn/ui Table component
- Add source form validates URL format and checks domain uniqueness

## Tech Notes
- **Scraping Library**: Cheerio (lightweight, server-side HTML parsing)
- **Retry Strategy**: BullMQ automatic retry with exponential backoff (3 attempts max)
- **Duplicate Detection**: SHA-256 hash of raw content (partial match on first 16 chars for performance)
- **Rate Limiting**: 1-second delay between source scrapes to avoid overwhelming servers

## Testing Checklist
- [ ] Daily job triggers at 6 AM WAT
- [ ] New content creates queue items
- [ ] Duplicate content is skipped
- [ ] Failed sources log errors and retry
- [ ] Source whitelist CRUD works correctly
- [ ] CSS selector correctly extracts content

## Edge Cases
- **Source domain change**: Admin must manually update scrape URL
- **CSS selector breaks**: Scraper logs error, falls back to full body HTML
- **Timeout**: 30-second timeout per source, then fails and retries
