# Story: AI-Assisted Opportunity Drafting

**References**: PRD Feature F1 | Epic E1.2  
**Size**: M  
**Dependencies**: E1.1 (QueueItem must exist with rawContent)

## User Story
As an admin, I want AI to generate draft opportunity posts so that I can quickly verify and refine content instead of writing from scratch.

## Acceptance Criteria

**Given** a new queue item with raw content  
**When** the AI drafting job processes it  
**Then** the queue item is updated with:
- Suggested category ("opportunity" for this feature)
- Confidence score (0-100)
- Structured draft content (headline, eligibility, deadline, action steps)

**Given** AI successfully extracts a deadline  
**When** the draft is generated  
**Then** the deadline is stored in structured format (ISO 8601 date string)

**Given** AI cannot confidently categorize content  
**When** confidence score is <50%  
**Then** `aiCategory` is set to null AND admin must manually select category

## Technical Implementation

### BullMQ Job Addition
```typescript
// lib/jobs/ai-drafter.ts
import OpenAI from 'openai'

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY })

export const drafterQueue = new Queue('drafter', {
  connection: { url: process.env.REDIS_URL }
})

// Worker triggered after scraping
const worker = new Worker('drafter', async (job) => {
  const { queueItemId } = job.data
  
  const item = await prisma.queueItem.findUnique({
    where: { id: queueItemId },
    include: { source: true }
  })
  
  const draft = await generateOpportunityDraft(item.rawContent, item.source.domain)
  
  await prisma.queueItem.update({
    where: { id: queueItemId },
    data: {
      aiCategory: draft.category,
      aiConfidence: draft.confidence,
      aiDraft: JSON.stringify(draft.content)
    }
  })
}, { connection: { url: process.env.REDIS_URL } })
```

### OpenAI Prompt Structure
```typescript
async function generateOpportunityDraft(rawContent: string, sourceDomain: string) {
  const prompt = `
You are analyzing content from ${sourceDomain} to extract medical opportunity information for Nigerian medical professionals.

Extract and structure the following:
1. Opportunity Type: (housemanship | residency | scholarship | fellowship | training)
2. Headline: Clear, action-oriented title (max 100 chars)
3. Eligibility: Who can apply (be specific about qualifications)
4. Deadline: Extract exact date if mentioned (format: YYYY-MM-DD)
5. Application Steps: Clear numbered steps (3-5 steps max)
6. Source URL: Extract if present, otherwise use base domain

Raw content:
${rawContent.substring(0, 2000)}

Respond ONLY with valid JSON:
{
  "category": "opportunity",
  "confidence": 0-100,
  "content": {
    "headline": "",
    "eligibility": "",
    "deadline": "YYYY-MM-DD or null",
    "steps": ["step 1", "step 2", ...],
    "sourceUrl": ""
  }
}

If you cannot confidently extract this information, set confidence to 0 and leave fields empty.
`

  const response = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0.3, // Lower temperature for factual extraction
    response_format: { type: 'json_object' }
  })
  
  const result = JSON.parse(response.choices[0].message.content!)
  
  return result
}
```

### Fallback Strategy
```typescript
// If OpenAI API fails
try {
  const draft = await generateOpportunityDraft(rawContent, sourceDomain)
  return draft
} catch (error) {
  console.error('AI drafting failed:', error)
  
  // Fallback: create minimal queue item for manual processing
  return {
    category: null,
    confidence: 0,
    content: {
      headline: `New opportunity from ${sourceDomain}`,
      eligibility: '[Admin: Please extract eligibility]',
      deadline: null,
      steps: ['[Admin: Please extract application steps]'],
      sourceUrl: sourceUrl
    }
  }
}
```

## UX Notes
- AI draft shown in content editor as pre-filled form fields
- Admin can edit all AI-generated content before publishing
- Confidence score displayed as circular progress ring (green >80%, amber 50-80%, red <50%)
- Low confidence items flagged in queue with warning icon

## Tech Notes
- **Model**: GPT-4o-mini (cost-effective, fast for extraction tasks)
- **Token Limit**: ~2000 chars of raw content (to stay under token limits)
- **Structured Output**: Use OpenAI's JSON mode for reliable parsing
- **Retry**: If API fails, retry once after 5-second delay, then fallback
- **Cost Estimate**: ~$0.001 per draft (budget accordingly)

## Testing Checklist
- [ ] Draft generated from sample university announcement
- [ ] Deadline correctly extracted and formatted
- [ ] Eligibility criteria accurately summarized
- [ ] Application steps are actionable and numbered
- [ ] Low confidence items leave fields blank for manual entry
- [ ] API failure triggers fallback without blocking queue

## Edge Cases
- **Multiple deadlines**: Extract earliest deadline only
- **Ambiguous eligibility**: Leave for admin clarification
- **No deadline mentioned**: Set `deadline: null`, admin can add manually
- **Non-English content**: AI attempts extraction, but confidence likely low
