# Story: Admin Verification Workflow (Queue → Editor → Publish)

**References**: PRD Feature F1 | Epic E1.3  
**Size**: L  
**Dependencies**: E1.1 (queue items exist), E1.2 (AI drafts populated), F3 (content mix enforcement)

## User Story
As an admin, I want to review AI-generated drafts in a prioritized queue and verify accuracy before publishing so that only trusted content reaches users.

## Acceptance Criteria

**Given** queue items exist with AI drafts  
**When** I visit `/queue`  
**Then** I see items sorted by urgency (red → yellow → gray) with:
- Headline preview
- Source domain badge
- Urgency indicator
- AI confidence ring
- "Review" button

**Given** I click "Review" on a queue item  
**When** the content editor loads  
**Then** I see:
- Pre-filled form fields (headline, eligibility, deadline, steps)
- Source URL with domain favicon
- Verification checklist (collapsed by default)
- "Verify & Publish" and "Save Draft" buttons
- Content mix chart in sidebar

**Given** I complete the verification checklist  
**When** all required items are checked  
**Then** the "Verify & Publish" button is enabled

**Given** I click "Verify & Publish"  
**When** content mix ratio allows this category  
**Then** the post is published to Telegram AND removed from queue

**Given** I click "Verify & Publish"  
**When** content mix ratio is exceeded  
**Then** a warning modal appears requiring justification OR I'm blocked from publishing

## Technical Implementation

### Queue Page (`/queue/page.tsx`)
```tsx
import { QueueItem } from '@/components/queue/queue-item'
import { getQueueItems } from '@/lib/queue/actions'

export default async function QueuePage() {
  const items = await getQueueItems()
  
  return (
    <div className="max-w-4xl mx-auto px-8 py-6">
      <h1 className="text-2xl font-semibold text-slate-900 mb-6">Review Queue</h1>
      
      {/* Filter chips */}
      <div className="flex gap-2 mb-6">
        <FilterChip label="All" active />
        <FilterChip label="Urgent" />
        <FilterChip label="This Week" />
      </div>
      
      {/* Queue items */}
      <div className="space-y-4">
        {items.map(item => (
          <QueueItem key={item.id} item={item} />
        ))}
      </div>
      
      {items.length === 0 && <EmptyQueueState />}
    </div>
  )
}
```

### Content Editor (`/post/[id]/page.tsx`)
```tsx
'use client'

import { useRouter } from 'next/navigation'
import { useQuery, useMutation } from '@tanstack/react-query'
import { OpportunityForm } from '@/components/editor/opportunity-form'
import { VerificationChecklist } from '@/components/editor/verification-checklist'
import { ContentMixChart } from '@/components/editor/content-mix-chart'

export default function PostEditorPage({ params }: { params: { id: string } }) {
  const router = useRouter()
  
  const { data: post } = useQuery({
    queryKey: ['post', params.id],
    queryFn: () => fetch(`/api/post/${params.id}`).then(r => r.json())
  })
  
  const publishMutation = useMutation({
    mutationFn: async (data) => {
      // Check content mix ratio first
      const ratioCheck = await fetch('/api/content-mix/check', {
        method: 'POST',
        body: JSON.stringify({ category: data.category })
      }).then(r => r.json())
      
      if (!ratioCheck.allowed) {
        // Show override modal
        return { requiresOverride: true }
      }
      
      // Publish to Telegram
      return fetch(`/api/post/${params.id}/publish`, {
        method: 'POST',
        body: JSON.stringify(data)
      })
    },
    onSuccess: () => {
      router.push('/queue')
    }
  })
  
  return (
    <div className="flex">
      {/* Main editor */}
      <div className="flex-1 max-w-4xl mx-auto px-8 py-6">
        <OpportunityForm 
          initialData={post?.aiDraft} 
          onPublish={publishMutation.mutate}
        />
        
        <VerificationChecklist items={opportunityChecklist} />
      </div>
      
      {/* Sidebar */}
      <aside className="w-80 bg-slate-50 border-l border-slate-200 p-6">
        <ContentMixChart />
      </aside>
    </div>
  )
}
```

### Verification Checklist Items (Opportunity)
```typescript
const opportunityChecklist = [
  { id: 'source', label: 'Source URL is accessible and official', required: true },
  { id: 'eligibility', label: 'Eligibility criteria are clear and specific', required: true },
  { id: 'deadline', label: 'Deadline is accurate (if present)', required: false },
  { id: 'steps', label: 'Application steps are actionable', required: true },
  { id: 'contact', label: 'Contact information verified (if provided)', required: false }
]
```

### Server Actions
```typescript
// app/api/post/[id]/publish/route.ts
import { publishToTelegram } from '@/lib/telegram/publish'

export async function POST(req: Request, { params }) {
  const data = await req.json()
  const post = await prisma.queueItem.findUnique({ where: { id: params.id } })
  
  // Format post for Telegram
  const telegramMessage = formatOpportunityPost(data)
  
  // Publish to Telegram
  await publishToTelegram(telegramMessage)
  
  // Update database
  await prisma.queueItem.update({
    where: { id: params.id },
    data: { 
      status: 'published',
      publishedAt: new Date(),
      publishedContent: JSON.stringify(data)
    }
  })
  
  return Response.json({ success: true })
}
```

## UX Notes (from UX Refinement)

### Queue Item Card
- **Layout**: `flex items-start gap-4` (urgency badge | content | actions)
- **Urgency Badge**: Pill shape, color-coded (red/yellow/gray)
- **Hover State**: `shadow-md` + `border-slate-200`
- **Claimed State**: Left border (`border-l-4 border-blue-600 bg-blue-50`)

### Content Editor
- **Max Width**: `max-w-4xl` (prevents over-expansion)
- **Form Fields**: Single column, `space-y-6` between fields
- **Deadline Picker**: Shadcn DatePicker component
- **Source URL**: Show favicon + domain preview below input

### Verification Checklist
- **Progressive Disclosure**: Collapsed by default, expand with slide-down animation
- **Checkboxes**: `accent-green-600`, checked items reduce opacity
- **Progress Bar**: Green bar at top showing completion percentage

### Mobile Optimization
- Queue cards: Stack vertically, urgency badge at top
- Content editor: Single column, sidebar moves below
- Touch targets: Min 48px height for all interactive elements

## Tech Notes
- **Optimistic Updates**: Checklist items update immediately, revert on error
- **Auto-Save Drafts**: Save to DB every 30 seconds (debounced)
- **Keyboard Shortcuts**: Enter to publish, Cmd/Ctrl+S to save draft
- **Form Validation**: Zod schema shared between client and API

## Testing Checklist
- [ ] Queue sorts by urgency correctly
- [ ] Content editor loads AI draft into form fields
- [ ] Verification checklist enables publish button when complete
- [ ] Content mix warning appears when ratio exceeded
- [ ] Published post appears in Telegram channel
- [ ] Queue item removed after successful publish
- [ ] Mobile queue scanning is thumb-friendly

## Edge Cases
- **Multiple admins**: Claimed state prevents double-review (nice-to-have, not MVP blocker)
- **AI draft missing**: Form fields empty, admin fills manually
- **Telegram API failure**: Show error, keep item in queue for retry
- **Network interruption**: Auto-save prevents content loss
