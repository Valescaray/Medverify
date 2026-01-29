# Story: Telegram Publishing with UTM Tracking

**References**: PRD Feature F1 | Epic E1.4  
**Size**: M  
**Dependencies**: E1.3 (verified content ready to publish)

## User Story
As the MedVerify system, I need to publish verified opportunities to Telegram with tracking links so that users receive formatted posts and we can measure engagement.

## Acceptance Criteria

**Given** a verified opportunity post  
**When** admin clicks "Verify & Publish"  
**Then** a formatted message is sent to the Telegram channel with:
- Emoji-enhanced structure
- Clear sections (eligibility, deadline, steps)
- Source link with UTM parameters

**Given** a user clicks a link in a Telegram post  
**When** the link is tracked  
**Then** UTM parameters include: `utm_source=telegram`, `utm_medium=medverify`, `utm_campaign=opportunities`

**Given** the Telegram API returns an error  
**When** publishing fails  
**Then** the post remains in queue AND admin sees error notification

## Technical Implementation

### Telegram Bot Setup
```typescript
// lib/telegram/client.ts
import { Bot } from 'grammy'

export const bot = new Bot(process.env.TELEGRAM_BOT_TOKEN!)

// Initialize bot (called once at startup)
export async function initTelegramBot() {
  const botInfo = await bot.api.getMe()
  console.log(`Telegram bot initialized: @${botInfo.username}`)
}
```

### Post Formatting Function
```typescript
// lib/telegram/format.ts
interface OpportunityPost {
  headline: string
  eligibility: string
  deadline?: string
  steps: string[]
  sourceUrl: string
}

export function formatOpportunityPost(post: OpportunityPost): string {
  const deadlineText = post.deadline 
    ? `📅 Deadline: ${formatDate(post.deadline)}`
    : '📅 Deadline: Not specified'
  
  const stepsText = post.steps
    .map((step, i) => `   ${i + 1}. ${step}`)
    .join('\n')
  
  const trackedUrl = addUTMParams(post.sourceUrl, {
    utm_source: 'telegram',
    utm_medium: 'medverify',
    utm_campaign: 'opportunities'
  })
  
  return `
🎓 ${post.headline}

📋 Eligibility: ${post.eligibility}

${deadlineText}

✅ How to Apply:
${stepsText}

🔗 Source: ${trackedUrl}

#MedicalOpportunity #Nigeria
`.trim()
}

function formatDate(isoDate: string): string {
  const date = new Date(isoDate)
  return date.toLocaleDateString('en-NG', {
    day: 'numeric',
    month: 'long',
    year: 'numeric',
    timeZone: 'Africa/Lagos'
  })
}

function addUTMParams(url: string, params: Record<string, string>): string {
  const urlObj = new URL(url)
  Object.entries(params).forEach(([key, value]) => {
    urlObj.searchParams.set(key, value)
  })
  return urlObj.toString()
}
```

### Publishing Function
```typescript
// lib/telegram/publish.ts
import { bot } from './client'

export async function publishToTelegram(message: string) {
  const channelId = process.env.TELEGRAM_CHANNEL_ID! // e.g., @medverify_ng
  
  try {
    const result = await bot.api.sendMessage(channelId, message, {
      parse_mode: 'HTML',
      disable_web_page_preview: false,
      disable_notification: false
    })
    
    return {
      success: true,
      messageId: result.message_id,
      messageUrl: `https://t.me/${channelId.replace('@', '')}/${result.message_id}`
    }
    
  } catch (error) {
    console.error('Telegram publish failed:', error)
    
    // Check if it's a rate limit error
    if (error.error_code === 429) {
      const retryAfter = error.parameters?.retry_after || 60
      throw new Error(`Rate limited. Retry after ${retryAfter} seconds`)
    }
    
    throw error
  }
}
```

### Rate Limiting & Retry Logic
```typescript
// BullMQ job for scheduled publishing
export const telegramQueue = new Queue('telegram-publish', {
  connection: { url: process.env.REDIS_URL }
})

const worker = new Worker('telegram-publish', async (job) => {
  const { message } = job.data
  
  await publishToTelegram(message)
  
}, {
  connection: { url: process.env.REDIS_URL },
  limiter: {
    max: 20, // Max 20 messages per minute (Telegram limit: 30/min for groups)
    duration: 60_000 // 1 minute
  }
})

worker.on('failed', (job, err) => {
  console.error(`Publishing failed for job ${job?.id}:`, err)
  
  // Log for admin review
  prisma.publishLog.create({
    data: {
      queueItemId: job?.data.queueItemId,
      status: 'failed',
      error: err.message
    }
  })
})
```

## Environment Variables
```bash
TELEGRAM_BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz  # From @BotFather
TELEGRAM_CHANNEL_ID=@medverify_ng                         # Channel username
```

## UX Notes
- Publishing shows loading spinner on "Verify & Publish" button
- Success: Toast notification "Published successfully" + redirect to queue
- Failure: Inline error with "Retry" button
- No preview of Telegram post in admin UI (keep it simple for MVP)

## Tech Notes
- **Bot Library**: Grammy (modern, TypeScript-first Telegram bot framework)
- **Message Format**: Plain text with emoji (no HTML/Markdown complexity)
- **Preview**: Telegram auto-generates link previews (no custom preview in MVP)
- **Rate Limits**: Telegram allows 30 msgs/min to groups, we limit to 20 for safety
- **Character Limit**: 4096 chars per message (validate before sending)

## Testing Checklist
- [ ] Message appears in Telegram channel immediately after publish
- [ ] UTM parameters correctly appended to source URL
- [ ] Emoji renders correctly in Telegram
- [ ] Link preview displays for source URL
- [ ] Deadline formatting shows correct timezone (WAT)
- [ ] Rate limit error triggers retry with exponential backoff
- [ ] Failed publish keeps item in queue

## Edge Cases
- **Long content**: Truncate if >4096 chars, add "Read more" with full URL
- **Invalid URL**: Catch during verification stage (Zod validation)
- **Bot kicked from channel**: All publishes fail, admin alerted via dashboard banner
- **Scheduled posts**: Deferred to future (immediate publish only in MVP)
