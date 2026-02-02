# MedVerify Admin Dashboard — Tech Stack Specification

**Version**: 1.0  
**Date**: January 26, 2026  
**Status**: Ready for Development

---

## Summary

A **Next.js-based admin dashboard** for curating and publishing verified medical content to Telegram. The stack prioritizes **built-in Next.js capabilities**, minimizes external services, and supports a **solo developer** managing editorial workflows during evening/weekend sessions. All preselected tools are locked; no replacements proposed.

**Key Architectural Decisions:**
- Monolithic Next.js app (no separate backend initially)
- Server-first rendering with Server Actions for mutations
- Telegram Bot API for publishing (no separate queue service for MVP)
- AI integration via OpenAI API for draft generation and categorization
- Railway Postgres + Prisma for persistent storage
- BullMQ for background scraping jobs

---

## Decision Table

| Domain | Decision | Rationale |
|--------|----------|-----------|
| **Frontend Framework** | Next.js 14+ (App Router) + TypeScript | Locked; server-first architecture reduces client complexity |
| **Rendering Strategy** | Server Components + Server Actions | Leverages Next.js built-ins; auth-only dashboard doesn't need heavy client state |
| **State Management** | Zustand (minimal UI state) + React Query (server cache) | Preselected; Zustand for transient UI (modals, filters), React Query for queue/post data |
| **Forms & Validation** | React Hook Form + Zod (shared schemas) | Preselected; Zod schemas shared between client validation and API routes |
| **UI Framework** | Tailwind CSS + Shadcn/ui | Preselected; matches UX guide design tokens exactly |
| **Authentication** | Custom JWT (httpOnly cookies) | Preselected; admin-only, no OAuth needed for MVP |
| **API Layer** | Next.js Route Handlers (App Router) | Preselected; no separate Express server; keeps codebase unified |
| **Database & ORM** | Railway Postgres + Prisma | Preselected; Prisma Migrate for schema evolution |
| **Background Jobs** | BullMQ (Redis-backed) | Preselected; daily MDCN scraping + scheduled Telegram posts |
| **LLM Integration** | OpenAI API (primary) + OpenRouter (fallback) | Preselected; AI-assisted drafting and categorization |
| **File Storage** | N/A (text-only MVP) | No media uploads required; source URLs stored as text |
| **Caching** | Redis (via Upstash or Railway) | Rate limiting + BullMQ queue backend |
| **CI/CD** | GitHub Actions | Preselected; automated tests + Railway deployment |
| **Monitoring** | Sentry (errors) + Railway metrics (infra) | Preselected; crash reporting and performance baselines |
| **Deployment** | Railway | Preselected; Postgres + Redis + web service in one platform |

---

## Follow-up Questions

### 1. Redis Hosting Strategy
**ID:** `redis-hosting`  
**Why it matters:** BullMQ requires Redis. Railway offers managed Redis, but Upstash has a generous free tier and lower cold-start latency.  
**Options:**  
- A) Railway Redis (same platform as Postgres, simpler ops)  
- B) Upstash Redis (free tier, serverless, better cold-start)  
**Default:** Railway Redis  
**Tradeoffs:** Railway = unified billing/ops; Upstash = cost savings, slightly more config  
**My recommendation:** **Railway Redis** — keep everything on one platform for solo developer simplicity. Upstash if cost is critical.

---

### 2. Web Scraping Library
**ID:** `scraping-library`  
**Why it matters:** Daily MDCN website scraping requires parsing HTML and detecting diffs. Choice affects reliability and maintenance burden.  
**Options:**  
- A) Cheerio (lightweight HTML parsing, manual diffing)  
- B) Puppeteer (headless browser, handles JS-rendered content)  
- C) Playwright (modern alternative to Puppeteer, better TypeScript support)  
**Default:** Cheerio  
**Tradeoffs:** Cheerio = fast, simple, but breaks if MDCN site uses client-side rendering. Puppeteer/Playwright = robust but heavier (200MB+ dependencies).  
**My recommendation:** **Cheerio** — MDCN website appears to be server-rendered. If scraping breaks, upgrade to Playwright. Avoid premature complexity.

---

### 3. Diff Detection Strategy for MDCN Updates
**ID:** `diff-detection`  
**Why it matters:** Need to detect when MDCN pages change (new notices, updated requirements). Affects reliability and admin workload.  
**Options:**  
- A) Store HTML hash, compare on each scrape (simple, crude)  
- B) Parse structured data (headings, tables), store as JSON, diff semantically  
- C) Use external service (e.g., Visualping API)  
**Default:** Option B (structured parsing + semantic diff)  
**Tradeoffs:** A = fast but noisy (layout changes trigger false positives). B = precise but fragile to markup changes. C = reliable but adds dependency.  
**My recommendation:** **Option B** — Parse headings/tables into JSON, store in DB, diff on content changes. Log structural changes for admin review. Aligns with "human verification required" principle.

---

### 4. Telegram Publishing Method
**ID:** `telegram-publishing`  
**Why it matters:** Posts can be sent immediately or scheduled. Affects workflow and complexity.  
**Options:**  
- A) Immediate publish (admin clicks "Publish", post goes live instantly)  
- B) Scheduled publish (admin sets datetime, BullMQ job sends at scheduled time)  
- C) Hybrid (default immediate, optional scheduling)  
**Default:** Option A (immediate)  
**Tradeoffs:** A = simpler code, requires admin online at publish time. B = flexible but adds scheduling UI/logic. C = best UX but more complex.  
**My recommendation:** **Option C (Hybrid)** — Default to immediate publish for MVP speed, but allow optional scheduling (e.g., "Publish tomorrow at 8 AM"). BullMQ already in stack, minimal extra work.

---

### 5. AI Categorization Confidence Threshold
**ID:** `ai-confidence-threshold`  
**Why it matters:** When should AI auto-suggest a category vs. require admin to choose manually? Affects speed vs. accuracy.  
**Options:**  
- A) Always show AI suggestion, admin always confirms (safest)  
- B) Auto-apply category if confidence >80%, otherwise require manual selection  
- C) Auto-draft but leave category blank if confidence <50%  
**Default:** Option A  
**Tradeoffs:** A = slowest but safest. B = faster but risk of misclassification. C = middle ground.  
**My recommendation:** **Option A** — Trust is the only unrecoverable failure mode. Admin always confirms category. Show confidence percentage as contextual info only.

---

### 6. Content Mix Enforcement Storage
**ID:** `content-mix-storage`  
**Why it matters:** "Rolling 10-post window" calculation requires fetching last 10 published posts. Affects query performance.  
**Options:**  
- A) Query last 10 posts on each publish attempt (simple, no extra tables)  
- B) Maintain cached ratio in Redis (faster, adds cache invalidation logic)  
- C) Materialized view or trigger in Postgres (complex, over-engineered for MVP)  
**Default:** Option A  
**Tradeoffs:** A = slightly slower but simple. B = faster but adds cache bugs risk. C = overkill.  
**My recommendation:** **Option A** — Query last 10 published posts directly. Publishing is infrequent (few times per day), so performance isn't critical. Optimize later if needed.

---

### 7. Source Whitelist Management
**ID:** `source-whitelist`  
**Why it matters:** Whitelisted sources auto-approve content. Affects trust and admin workload.  
**Options:**  
- A) Hardcoded array in code (simple, requires deploy to update)  
- B) DB table with CRUD UI (flexible, adds admin surface area)  
- C) Environment variable (config-driven, still requires redeploy)  
**Default:** Option B  
**Tradeoffs:** A = fastest to build but inflexible. B = best UX but more code. C = middle ground.  
**My recommendation:** **Option B (DB table + admin UI)** — Sources will evolve (new universities, government portals). Admin should be able to add/remove without developer intervention. Simple CRUD with "Domain" + "Trust Level" fields.

---

## Detailed Spec

### 1. Frontend Architecture

#### Core Stack
- **Next.js 14+** (App Router, React Server Components)
- **TypeScript** (strict mode)
- **Tailwind CSS 3+** (utility-first, matches UX guide)
- **Shadcn/ui** (component primitives: buttons, modals, forms)

#### Rendering Strategy
- **Server Components by default** — queue list, post editor metadata, charts
- **Client Components only when needed** — form inputs, modals, interactive charts
- **Server Actions for mutations** — publish post, save draft, override ratio

#### State Management
**Zustand (UI state):**
- Modal open/closed state
- Filter chip selections ("All" | "Urgent" | "This Week")
- Sidebar visibility (content mix chart)

**React Query (server data):**
```typescript
// Queue fetching with auto-refresh
useQuery({
  queryKey: ['queue', filters],
  queryFn: () => fetch('/api/queue').then(r => r.json()),
  refetchInterval: 30000 // 30s auto-refresh
})

// Optimistic updates on checklist toggle
useMutation({
  mutationFn: (itemId) => fetch(`/api/checklist/${itemId}`, { method: 'PATCH' }),
  onMutate: async (itemId) => {
    // Optimistically update UI
    queryClient.setQueryData(['post', postId], old => ({
      ...old,
      checklist: old.checklist.map(item => 
        item.id === itemId ? { ...item, checked: !item.checked } : item
      )
    }))
  }
})
```

#### Routing & Navigation
- `/` → Redirect to `/queue`
- `/queue` → Queue dashboard (urgency-sorted list)
- `/post/[id]` → Content editor (verify & publish view)
- `/drafts` → Draft posts (saved but not published)
- `/published` → Published posts (with correction post UI)
- `/sources` → Source whitelist management (CRUD)
- `/settings` → Admin preferences, API keys

#### Forms & Validation
**React Hook Form + Zod:**
```typescript
// Shared schema (used in client + API routes)
const PostSchema = z.object({
  headline: z.string().min(10).max(200),
  content: z.string().min(50),
  category: z.enum(['opportunity', 'mdcn', 'news', 'platform']),
  deadline: z.date().optional(),
  sourceUrl: z.string().url(),
  checklist: z.array(z.object({
    id: z.string(),
    label: z.string(),
    checked: z.boolean(),
    required: z.boolean()
  }))
})

// Client-side validation
const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(PostSchema)
})
```

**Validation Error Display:**
- Inline below field (text-red-600, icon + message)
- Auto-scroll to first error on submit
- Real-time validation on blur (not on every keystroke)

#### UI Component Patterns

**Queue Item Card:**
```tsx
<article className="bg-white rounded-lg shadow-sm p-6 hover:shadow-md transition-shadow duration-200">
  {/* Urgency badge */}
  <div className="flex items-center gap-4">
    <UrgencyBadge level={urgency} />
    <div className="flex-1">
      <h3 className="font-semibold text-slate-900">{headline}</h3>
      <p className="text-sm text-slate-600">{source}</p>
    </div>
    <Button variant="secondary">Review</Button>
  </div>
</article>
```

**Content Editor Layout:**
```tsx
<div className="max-w-4xl mx-auto px-8 py-6">
  <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
    {/* Main editor: 2/3 width on desktop */}
    <div className="lg:col-span-2 space-y-6">
      <Textarea label="Post Content" rows={12} className="font-mono text-sm" />
      <VerificationChecklist items={checklist} />
    </div>
    
    {/* Sidebar: 1/3 width on desktop */}
    <aside className="space-y-6">
      <ContentMixChart data={categoryDistribution} />
      <MetadataPanel source={source} aiConfidence={aiConfidence} />
    </aside>
  </div>
  
  {/* Sticky action footer */}
  <footer className="sticky bottom-0 bg-white border-t shadow-lg p-4 flex justify-end gap-3">
    <Button variant="outline">Save Draft</Button>
    <Button variant="primary">Verify & Publish</Button>
  </footer>
</div>
```

**Ratio Warning Modal:**
```tsx
<AlertDialog>
  <AlertDialogContent>
    <AlertDialogHeader>
      <AlertDialogTitle className="flex items-center gap-2">
        <AlertCircle className="text-amber-600" />
        Content Mix Limit Exceeded
      </AlertDialogTitle>
      <AlertDialogDescription>
        Publishing this would exceed <strong>Opportunities</strong> limit (currently 45%, limit 40%).
      </AlertDialogDescription>
    </AlertDialogHeader>
    
    <Textarea 
      placeholder="Justification required (e.g., '3 urgent MDCN deadlines today')"
      className="min-h-[120px]"
    />
    
    <AlertDialogFooter>
      <AlertDialogCancel>Cancel</AlertDialogCancel>
      <AlertDialogAction className="bg-amber-600">Override & Publish</AlertDialogAction>
    </AlertDialogFooter>
  </AlertDialogContent>
</AlertDialog>
```

---

### 2. Backend Architecture

#### API Layer (Next.js Route Handlers)

**File structure:**
```
app/
  api/
    queue/
      route.ts          # GET /api/queue (fetch queue items)
    post/
      [id]/
        route.ts        # GET /api/post/[id], PATCH /api/post/[id]
      publish/
        route.ts        # POST /api/post/publish (with ratio check)
    sources/
      route.ts          # GET /api/sources, POST /api/sources
    telegram/
      webhook/
        route.ts        # POST /api/telegram/webhook (for bot commands)
    admin/
      auth/
        route.ts        # POST /api/admin/auth (login)
```

**Example Route Handler (Publish with Ratio Check):**
```typescript
// app/api/post/publish/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { prisma } from '@/lib/db'
import { verifyAdminToken } from '@/lib/auth'
import { sendToTelegram } from '@/lib/telegram'
import { checkContentMix } from '@/lib/content-mix'

export async function POST(req: NextRequest) {
  const admin = await verifyAdminToken(req)
  if (!admin) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  
  const { postId, overrideJustification } = await req.json()
  
  // Fetch post
  const post = await prisma.post.findUnique({ where: { id: postId } })
  if (!post) return NextResponse.json({ error: 'Post not found' }, { status: 404 })
  
  // Check content mix (last 10 published posts)
  const last10 = await prisma.post.findMany({
    where: { status: 'published' },
    orderBy: { publishedAt: 'desc' },
    take: 10
  })
  
  const ratioCheck = checkContentMix(last10, post.category)
  
  if (ratioCheck.exceeded && !overrideJustification) {
    return NextResponse.json({
      error: 'Content mix limit exceeded',
      details: ratioCheck
    }, { status: 400 })
  }
  
  // Send to Telegram
  const telegramResult = await sendToTelegram(post)
  
  // Update DB
  await prisma.post.update({
    where: { id: postId },
    data: {
      status: 'published',
      publishedAt: new Date(),
      publishedBy: admin.id,
      overrideJustification: overrideJustification || null
    }
  })
  
  return NextResponse.json({ success: true, telegramMessageId: telegramResult.message_id })
}
```

#### Database Schema (Prisma)

```prisma
// prisma/schema.prisma

model Post {
  id                    String    @id @default(cuid())
  status                String    // 'draft' | 'published' | 'corrected'
  category              String    // 'opportunity' | 'mdcn' | 'news' | 'platform'
  
  headline              String
  content               String    @db.Text
  sourceUrl             String
  sourceDomain          String
  deadline              DateTime?
  
  aiConfidence          Float?    // 0.0 - 1.0
  aiSuggestedCategory   String?
  
  publishedAt           DateTime?
  publishedBy           String?
  telegramMessageId     Int?
  
  overrideJustification String?   @db.Text
  
  checklist             Json      // Array of {id, label, checked, required}
  
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  
  @@index([status, publishedAt])
  @@index([category, publishedAt])
}

model Source {
  id            String   @id @default(cuid())
  domain        String   @unique
  trustLevel    String   // 'verified' | 'manual_review'
  addedBy       String
  createdAt     DateTime @default(now())
}

model Admin {
  id            String   @id @default(cuid())
  email         String   @unique
  passwordHash  String
  name          String
  createdAt     DateTime @default(now())
}

model ScrapeLog {
  id            String   @id @default(cuid())
  url           String
  htmlHash      String
  parsedData    Json?    // Structured data (headings, tables)
  diffDetected  Boolean
  createdAt     DateTime @default(now())
  
  @@index([url, createdAt])
}
```

**Migrations:**
- Use `prisma migrate dev` locally
- Use `prisma migrate deploy` in Railway CI/CD
- Never manually edit schema.prisma without creating migration

#### Authentication (Custom JWT)

**JWT Strategy:**
- **Login:** Admin submits email/password → API verifies → returns httpOnly cookie with JWT
- **Token payload:** `{ adminId, email, exp }`
- **Token lifetime:** 7 days
- **Storage:** httpOnly cookie (not localStorage, prevents XSS)

**Implementation:**
```typescript
// lib/auth.ts
import jwt from 'jsonwebtoken'
import bcrypt from 'bcryptjs'
import { cookies } from 'next/headers'

const JWT_SECRET = process.env.JWT_SECRET!

export async function login(email: string, password: string) {
  const admin = await prisma.admin.findUnique({ where: { email } })
  if (!admin) throw new Error('Invalid credentials')
  
  const valid = await bcrypt.compare(password, admin.passwordHash)
  if (!valid) throw new Error('Invalid credentials')
  
  const token = jwt.sign(
    { adminId: admin.id, email: admin.email },
    JWT_SECRET,
    { expiresIn: '7d' }
  )
  
  cookies().set('auth-token', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 60 * 60 * 24 * 7 // 7 days
  })
  
  return { success: true }
}

export async function verifyAdminToken(req: NextRequest) {
  const token = req.cookies.get('auth-token')?.value
  if (!token) return null
  
  try {
    const decoded = jwt.verify(token, JWT_SECRET) as { adminId: string, email: string }
    return decoded
  } catch {
    return null
  }
}
```

#### Background Jobs (BullMQ)

**Job Types:**
1. **Daily MDCN Scrape** — Runs at 6 AM WAT, diffs MDCN pages, creates draft posts if changes detected
2. **Scheduled Telegram Publish** — Sends post at admin-specified datetime

**BullMQ Setup:**
```typescript
// lib/queue.ts
import { Queue, Worker } from 'bullmq'

const connection = {
  host: process.env.REDIS_HOST,
  port: parseInt(process.env.REDIS_PORT || '6379'),
  password: process.env.REDIS_PASSWORD
}

export const scrapeQueue = new Queue('mdcn-scrape', { connection })
export const publishQueue = new Queue('telegram-publish', { connection })

// Worker (runs in separate process or serverless function)
const scrapeWorker = new Worker('mdcn-scrape', async (job) => {
  const { url } = job.data
  
  // Scrape URL
  const html = await fetch(url).then(r => r.text())
  const htmlHash = hashString(html)
  
  // Check if changed
  const lastScrape = await prisma.scrapeLog.findFirst({
    where: { url },
    orderBy: { createdAt: 'desc' }
  })
  
  if (lastScrape && lastScrape.htmlHash === htmlHash) {
    return { changed: false }
  }
  
  // Parse structured data
  const parsedData = parseHTMLStructure(html) // Cheerio-based parser
  
  // Save log
  await prisma.scrapeLog.create({
    data: {
      url,
      htmlHash,
      parsedData,
      diffDetected: true
    }
  })
  
  // Create draft post for admin review
  await prisma.post.create({
    data: {
      status: 'draft',
      category: 'mdcn',
      headline: `MDCN Update Detected: ${parsedData.title}`,
      content: parsedData.summary,
      sourceUrl: url,
      sourceDomain: new URL(url).hostname
    }
  })
  
  return { changed: true }
}, { connection })
```

**Scheduled Jobs:**
```typescript
// Add daily scrape job on app startup
scrapeQueue.add('scrape-mdcn-notices', 
  { url: 'https://www.mdcn.gov.ng/notices' },
  { repeat: { cron: '0 6 * * *' } } // 6 AM WAT daily
)
```

#### LLM Integration (OpenAI API)

**Use Cases:**
1. **AI-Assisted Categorization** — Suggest category based on content
2. **Draft Summarization** — Generate concise summary for MDCN updates

**Implementation:**
```typescript
// lib/ai.ts
import OpenAI from 'openai'

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY })

export async function categorizeDraft(headline: string, content: string) {
  const prompt = `
You are categorizing medical content for MedVerify Nigeria.

Categories:
- opportunity: Jobs, scholarships, residency programs, fellowships
- mdcn: Official MDCN notices, registration updates, policy changes
- news: Medical industry news, exam updates, training announcements
- platform: MedVerify product updates, announcements

Headline: ${headline}
Content: ${content.substring(0, 500)}

Respond with JSON only:
{
  "category": "opportunity" | "mdcn" | "news" | "platform",
  "confidence": 0.0 - 1.0,
  "reasoning": "brief explanation"
}
`

  const response = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    response_format: { type: 'json_object' },
    temperature: 0.3
  })
  
  return JSON.parse(response.choices[0].message.content!)
}

export async function summarizeMDCNUpdate(rawHTML: string) {
  const prompt = `
Summarize this MDCN update for medical professionals.

Format:
- What changed: [1-2 sentences]
- Who is affected: [specific audience]
- What to do: [clear action steps]

Raw HTML:
${rawHTML.substring(0, 2000)}
`

  const response = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0.5,
    max_tokens: 300
  })
  
  return response.choices[0].message.content!
}
```

**Fallback Strategy:**
- If OpenAI API fails → log error, set `aiConfidence = 0`, require admin to categorize manually
- No blocking — admin can always override AI suggestion

---

### 3. Cross-Cutting Concerns

#### CI/CD (GitHub Actions)

**Pipeline:**
```yaml
# .github/workflows/deploy.yml
name: Deploy to Railway

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npx prisma generate
      - run: npm run build
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: railway/deploy@v1
        with:
          railway-token: ${{ secrets.RAILWAY_TOKEN }}
          service: medverify-admin
```

**Deployment Steps:**
1. Push to `main` → triggers workflow
2. Run tests (Vitest unit tests)
3. Build Next.js app
4. Deploy to Railway
5. Run `prisma migrate deploy` (Railway build command)

#### Crash & Performance Monitoring (Sentry)

**Setup:**
```typescript
// lib/sentry.ts
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1, // 10% of requests for performance monitoring
  beforeSend(event, hint) {
    // Don't send errors from dev environment
    if (process.env.NODE_ENV === 'development') return null
    return event
  }
})
```

**Error Boundaries:**
```tsx
// app/error.tsx
'use client'

import { useEffect } from 'react'
import * as Sentry from '@sentry/nextjs'

export default function Error({ error, reset }: { error: Error, reset: () => void }) {
  useEffect(() => {
    Sentry.captureException(error)
  }, [error])
  
  return (
    <div className="p-8 text-center">
      <h2 className="text-2xl font-semibold text-slate-900">Something went wrong</h2>
      <button onClick={reset} className="mt-4 px-6 py-3 bg-blue-600 text-white rounded-lg">
        Try again
      </button>
    </div>
  )
}
```

#### Security & Privacy

**Environment Secrets (Railway):**
- `JWT_SECRET` — 256-bit random key
- `OPENAI_API_KEY`
- `TELEGRAM_BOT_TOKEN`
- `DATABASE_URL` (auto-provided by Railway Postgres)
- `REDIS_URL` (auto-provided by Railway Redis)

**Security Hardening:**
- **CSRF Protection:** Next.js Server Actions include CSRF tokens by default
- **Rate Limiting:** Redis-backed rate limiting on API routes (100 req/min per IP)
- **SQL Injection:** Prisma parameterizes all queries automatically
- **XSS:** React escapes all user input by default; no `dangerouslySetInnerHTML` used

**Audit Logging:**
- All publish actions logged with `publishedBy` admin ID
- Override justifications stored in `Post.overrideJustification`
- Weekly review of overrides (manual process for MVP)

---

## Operational Readiness

### Deployment Checklist

**Pre-Launch:**
- [ ] Seed DB with initial admin account (`npm run seed`)
- [ ] Add MDCN URLs to scrape queue
- [ ] Test Telegram bot token in production
- [ ] Verify Railway environment variables
- [ ] Run `prisma migrate deploy` in production
- [ ] Test login flow end-to-end
- [ ] Verify Sentry is capturing errors

**Post-Launch:**
- [ ] Monitor Sentry for first 24 hours
- [ ] Check BullMQ dashboard for failed jobs
- [ ] Verify first MDCN scrape runs successfully
- [ ] Test mobile queue scanning on real device

### Monitoring & Alerts

**Sentry Alerts:**
- Email on error rate >10/hour
- Slack notification on database connection failures

**Railway Metrics:**
- CPU usage >80% for 5 minutes
- Memory usage >90%
- Postgres connection pool exhaustion

**Manual Checks (Weekly):**
- Review override justifications
- Check BullMQ failed job queue
- Verify Telegram bot uptime

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **MDCN website structure changes** | High | High | Manual fallback; log structural changes for admin review; alert if scraper fails 2 consecutive days |
| **AI misclassification** | Medium | High | Admin always confirms category; show AI confidence percentage; log misclassifications for model improvement |
| **Ratio enforcement over-restriction** | Medium | Medium | Advisory mode for first 5 posts; emergency override with justification; weekly override review |
| **Telegram API rate limits** | Low | Medium | BullMQ job retry with exponential backoff; monitor rate limit headers |
| **Redis downtime (BullMQ failure)** | Low | High | Scrape jobs can be re-run manually; scheduled posts fall back to immediate publish |
| **Solo developer bottleneck** | High | Low | Comprehensive error logging; Railway auto-restart on crash; avoid premature optimization |

---

## Permissions Needed

**✅ No replacement requests** — All preselected tools are appropriate for the stated requirements.

**Potential Future Considerations (Not Requested Now):**
- If MDCN scraping fails repeatedly due to JS rendering, propose upgrading from Cheerio to Playwright
- If Telegram rate limits become restrictive, propose adding a queue UI for batch publishing

---

## Sections Marked N/A

| Section | Reason |
|---------|--------|
| **frontend.i18n_a11y** | Admin-only interface, single language (English