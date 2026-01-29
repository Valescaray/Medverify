# Quick Reference for LLM Implementation

## How to Use This Directory

1. **Read this file first** (you're here)
2. **Read `/docs/README.md`** for detailed instructions
3. **Read `/docs/pm-notes/medverify_prd_v2.md`** for WHAT is being built
4. **Navigate features** in `/docs/features/` for HOW to build it

## Feature Map (Quick Navigation)

```
F0: Admin Authentication (Prerequisite)
├── E0.1: JWT system                    [M] /F0-admin-authentication/E0.1-jwt-auth-system/
├── E0.2: Login flow                    [M] /F0-admin-authentication/E0.2-login-flow/
└── E0.3: Admin seed                    [S] /F0-admin-authentication/E0.3-admin-seed/

F1: Verified Opportunity Feed (40% content)
├── E1.1: Source scraping               [L] /F1-verified-opportunity-feed/E1.1-source-scraping/
├── E1.2: AI drafting                   [M] /F1-verified-opportunity-feed/E1.2-ai-drafting/
├── E1.3: Admin verification            [L] /F1-verified-opportunity-feed/E1.3-admin-verification/
├── E1.4: Telegram publishing           [M] /F1-verified-opportunity-feed/E1.4-telegram-publishing/
└── E1.5: Deadline changes              [M] /F1-verified-opportunity-feed/E1.5-deadline-changes/

F2: MDCN Update Explainer (30% content)
├── E2.1: MDCN scraping & diff          [L] /F2-mdcn-update-explainer/E2.1-mdcn-scraping/
├── E2.2: AI summarization              [M] /F2-mdcn-update-explainer/E2.2-ai-summarization/
├── E2.3: Admin verification            [M] /F2-mdcn-update-explainer/E2.3-admin-verification/
└── E2.4: Explainer publishing          [S] /F2-mdcn-update-explainer/E2.4-explainer-publishing/

F3: Content Mix Enforcement (Quality safeguard)
└── Combined stories                    [L] /F3-content-mix-enforcement/E3.1-category-system/
    ├── E3.1: Category system           [S]
    ├── E3.2: Rolling window calc       [M]
    ├── E3.3: Publish enforcement       [L]
    └── E3.4: Visualization             [M]
```

## Sizing Legend
- **[S]** Small: 1-3 days solo dev
- **[M]** Medium: 3-5 days solo dev
- **[L]** Large: 5-8 days solo dev

## Critical Constraints (NEVER VIOLATE)

### Tech Stack (Locked)
- **Framework**: Next.js 14+ App Router
- **Database**: Railway Postgres + Prisma ORM
- **Background Jobs**: BullMQ (Redis-backed)
- **UI**: Tailwind CSS + Shadcn/ui
- **AI**: OpenAI API (gpt-4o-mini)
- **Publishing**: Telegram Bot API (Grammy library)
- **Auth**: Custom JWT (httpOnly cookies)

### Trust Principles (Non-Negotiable)
1. **Human verification required** for all publishing
2. **No speculation** ever published
3. **Source links** mandatory for all content
4. **Deadline changes** use correction posts (never delete original)
5. **Content mix** enforced to prevent fatigue

### UX Patterns (From Refinement Doc)
- Queue-first workflow (prioritized, not reverse-chrono)
- Progressive disclosure (checklists expand on demand)
- Urgency badges (red/yellow/gray color-coding)
- Mobile-friendly (evening/weekend usage primary)

## When to Ask for Clarification

**ALWAYS ask if**:
- UX behavior is ambiguous (e.g., exact button placement)
- Business logic seems contradictory
- Performance requirements unclear
- Edge case not documented in PRD

**NEVER assume**:
- Different tech stack choices (locked)
- Auto-publishing is acceptable (never)
- Ratios can be bypassed (emergency override only)

## Common Patterns Across Features

### Server Actions Pattern
```typescript
// app/[feature]/actions.ts
'use server'

export async function featureAction(data: FormData) {
  // Validation with Zod
  const validated = schema.parse(data)
  
  // Business logic
  const result = await someOperation(validated)
  
  // Return typed response
  return { success: true, data: result }
}
```

### Queue Item Pattern
```typescript
// All queue items follow same structure
interface QueueItem {
  id: string
  sourceId: string
  rawContent: string
  sourceUrl: string
  urgencyFlag: 'urgent' | 'deadline_7d' | 'standard'
  status: 'pending' | 'claimed' | 'published' | 'skipped'
  aiCategory: string | null
  aiConfidence: number | null
  aiDraft: Json | null
}
```

### Verification Checklist Pattern
```typescript
// Every content type has a checklist
const checklist = [
  { id: 'source', label: 'Source verified', required: true },
  { id: 'deadline', label: 'Deadline accurate', required: false },
  // ... more items
]
```

## Environment Variables Required

```bash
# Database
DATABASE_URL=<railway-postgres-url>

# Redis (BullMQ)
REDIS_URL=<railway-redis-url>

# Auth
JWT_SECRET=<256-bit-random-string>
ADMIN_EMAIL=admin@medverify.ng
ADMIN_PASSWORD=<strong-password>

# AI
OPENAI_API_KEY=<openai-key>

# Telegram
TELEGRAM_BOT_TOKEN=<from-botfather>
TELEGRAM_CHANNEL_ID=@medverify_ng

# Monitoring
SENTRY_DSN=<sentry-project-dsn>

# Environment
NODE_ENV=production
```

## First Steps Checklist

- [ ] Read PRD (`/docs/pm-notes/medverify_prd_v2.md`)
- [ ] Review implementation order (`/docs/IMPLEMENTATION_ORDER.md`)
- [ ] Set up Railway project (Postgres + Redis)
- [ ] Clone Next.js starter with App Router
- [ ] Install dependencies: Prisma, BullMQ, Grammy, OpenAI, Shadcn
- [ ] Create Prisma schema from story specs
- [ ] Initialize authentication (F0)
- [ ] Test login flow end-to-end
- [ ] Build content mix enforcement (F3)
- [ ] Implement opportunity pipeline (F1)
- [ ] Implement MDCN pipeline (F2)
- [ ] Deploy to Railway
- [ ] Launch Telegram channel

---

**Questions?** Flag ambiguities in story specs and ask for clarification.
