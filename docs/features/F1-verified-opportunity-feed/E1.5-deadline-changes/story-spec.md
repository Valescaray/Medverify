# Story: Deadline Change & Correction Post Protocol

**References**: PRD Feature F1 (Deadline Change Protocol)  
**Size**: M  
**Dependencies**: E1.4 (published posts exist), Telegram publish mechanism

## User Story
As an admin, I need to post corrections when deadlines change so that users receive accurate updates and trust is maintained through transparency.

## Acceptance Criteria

**Given** a published opportunity with a deadline  
**When** the deadline changes  
**Then** I can create a correction post that:
- References the original post
- Clearly states the new deadline
- Links to the updated source
- Uses "UPDATE:" prefix in headline

**Given** a correction post is created  
**When** it is published  
**Then** the original post is NOT deleted (maintains trust history)

**Given** a user sees a correction post  
**When** they read it  
**Then** they understand: what changed, the new deadline, and where to verify

## Technical Implementation

### Prisma Schema Addition
```prisma
model Post {
  id                String   @id @default(cuid())
  queueItemId       String   @unique
  category          String
  publishedAt       DateTime
  publishedContent  Json
  telegramMessageId Int
  status            String   @default("active") // active | corrected
  
  // Correction tracking
  correctionOf      String?  // ID of original post if this is a correction
  correctedBy       String?  // ID of correction post if this was corrected
  
  originalPost      Post?    @relation("Corrections", fields: [correctionOf], references: [id])
  correctionPost    Post?    @relation("Corrections")
}
```

### Correction Post UI
Located at `/published` route with correction action:

```tsx
// app/published/page.tsx
export default async function PublishedPage() {
  const posts = await prisma.post.findMany({
    where: { category: 'opportunity' },
    orderBy: { publishedAt: 'desc' },
    include: { correctionPost: true }
  })
  
  return (
    <div className="max-w-4xl mx-auto px-8 py-6">
      <h1 className="text-2xl font-semibold text-slate-900 mb-6">Published Posts</h1>
      
      {posts.map(post => (
        <PublishedPostCard 
          key={post.id} 
          post={post}
          onCorrect={() => openCorrectionModal(post)}
        />
      ))}
    </div>
  )
}
```

### Correction Modal Component
```tsx
'use client'

import { useState } from 'react'
import { Modal } from '@/components/ui/modal'
import { DatePicker } from '@/components/ui/date-picker'

export function CorrectionModal({ originalPost, onClose }) {
  const [newDeadline, setNewDeadline] = useState<Date | null>(null)
  const [newSourceUrl, setNewSourceUrl] = useState(originalPost.sourceUrl)
  const [reason, setReason] = useState('')
  
  const handleSubmit = async () => {
    const correctionData = {
      originalPostId: originalPost.id,
      newDeadline: newDeadline?.toISOString(),
      newSourceUrl,
      reason
    }
    
    await fetch('/api/correction/create', {
      method: 'POST',
      body: JSON.stringify(correctionData)
    })
    
    onClose()
  }
  
  return (
    <Modal title="Create Correction Post" onClose={onClose}>
      <div className="space-y-6">
        {/* Original post preview */}
        <div className="p-4 bg-slate-50 rounded-lg">
          <p className="text-sm text-slate-600 mb-2">Original Post:</p>
          <p className="font-medium">{originalPost.headline}</p>
          <p className="text-sm text-slate-600">
            Deadline: {formatDate(originalPost.deadline)}
          </p>
        </div>
        
        {/* New deadline */}
        <div>
          <label className="text-xs uppercase tracking-wide text-slate-600">
            New Deadline
          </label>
          <DatePicker 
            value={newDeadline} 
            onChange={setNewDeadline}
          />
        </div>
        
        {/* New source URL */}
        <div>
          <label className="text-xs uppercase tracking-wide text-slate-600">
            Updated Source URL (if changed)
          </label>
          <input 
            type="url"
            value={newSourceUrl}
            onChange={(e) => setNewSourceUrl(e.target.value)}
            className="w-full px-4 py-3 border-slate-200 rounded-lg"
          />
        </div>
        
        {/* Reason */}
        <div>
          <label className="text-xs uppercase tracking-wide text-slate-600">
            Reason for Correction (internal, not published)
          </label>
          <textarea 
            value={reason}
            onChange={(e) => setReason(e.target.value)}
            className="w-full px-4 py-3 border-slate-200 rounded-lg min-h-[80px]"
            placeholder="E.g., Source updated deadline on their website"
          />
        </div>
        
        {/* Actions */}
        <div className="flex gap-4 justify-end">
          <button 
            onClick={onClose}
            className="px-6 py-3 border-2 border-slate-300 rounded-lg"
          >
            Cancel
          </button>
          <button 
            onClick={handleSubmit}
            className="px-6 py-3 bg-amber-600 text-white rounded-lg"
            disabled={!newDeadline}
          >
            Create Correction Post
          </button>
        </div>
      </div>
    </Modal>
  )
}
```

### Correction Post Formatting
```typescript
// lib/telegram/format-correction.ts
interface CorrectionPost {
  originalHeadline: string
  originalTelegramUrl: string
  newDeadline: string
  newSourceUrl: string
}

export function formatCorrectionPost(correction: CorrectionPost): string {
  return `
🔔 UPDATE: ${correction.originalHeadline}

⚠️ The deadline for this opportunity has changed.

📅 New Deadline: ${formatDate(correction.newDeadline)}

📌 Original Post: ${correction.originalTelegramUrl}

🔗 Updated Source: ${addUTMParams(correction.newSourceUrl, {
  utm_source: 'telegram',
  utm_medium: 'medverify',
  utm_campaign: 'corrections'
})}

Double-check the official source for the latest information.

#DeadlineUpdate #MedicalOpportunity
`.trim()
}
```

### Server Action
```typescript
// app/api/correction/create/route.ts
export async function POST(req: Request) {
  const { originalPostId, newDeadline, newSourceUrl, reason } = await req.json()
  
  const originalPost = await prisma.post.findUnique({
    where: { id: originalPostId }
  })
  
  // Create correction post
  const correctionData = {
    originalHeadline: originalPost.publishedContent.headline,
    originalTelegramUrl: `https://t.me/medverify_ng/${originalPost.telegramMessageId}`,
    newDeadline,
    newSourceUrl
  }
  
  const message = formatCorrectionPost(correctionData)
  
  // Publish to Telegram
  const result = await publishToTelegram(message)
  
  // Update database
  const correctionPost = await prisma.post.create({
    data: {
      queueItemId: originalPost.queueItemId, // Link to same source
      category: 'platform', // Corrections count as platform content (10% category)
      publishedAt: new Date(),
      publishedContent: correctionData,
      telegramMessageId: result.messageId,
      correctionOf: originalPostId
    }
  })
  
  // Mark original as corrected
  await prisma.post.update({
    where: { id: originalPostId },
    data: { 
      status: 'corrected',
      correctedBy: correctionPost.id
    }
  })
  
  // Log reason internally
  await prisma.correctionLog.create({
    data: {
      postId: originalPostId,
      reason,
      correctedBy: 'admin' // In multi-admin setup, track which admin
    }
  })
  
  return Response.json({ success: true })
}
```

## UX Notes
- Correction posts show amber warning badge in published list
- Original post marked with "Corrected" badge (not deleted from list)
- Correction modal uses DatePicker (not free text) for new deadline
- Reason field is internal only (not published to Telegram)

## Tech Notes
- Correction posts count toward "platform" category (10% content mix)
- Original post remains in database (status: 'corrected')
- Telegram does NOT support editing existing messages in channels (must post new)
- Correction post links to original via Telegram message URL

## Testing Checklist
- [ ] Correction modal pre-fills original post data
- [ ] New deadline saves correctly
- [ ] Correction post appears in Telegram
- [ ] Original post NOT deleted
- [ ] Correction reason logged internally
- [ ] Published list shows "Corrected" badge on original post

## Edge Cases
- **Multiple corrections**: Create new correction post each time (chain of corrections)
- **Source no longer accessible**: Allow correction even if new URL fails (admin decision)
- **Correction within 24 hours**: No special handling (post anyway)
- **Correcting non-deadline changes**: Extend modal to support eligibility/steps changes (future)
