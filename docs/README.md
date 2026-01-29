# MedVerify MVP — Features, Epics, and Stories

## Purpose
This directory contains the complete breakdown of MedVerify's MVP scope into:
- **Features** (user-visible capabilities)
- **Epics** (major deliverables that realize a feature)
- **Stories** (small increments that complete an epic)

## How to Use This Directory

### For LLMs Planning Implementation
1. **Start with the PRD**: Read `/docs/pm-notes/medverify_prd_v2.md` first to understand WHAT is being built
2. **Read UX Refinement**: Review UX constraints and interaction intent in the attached UX document
3. **Read Tech Stack**: Understand architectural guardrails (tools, patterns, exclusions)
4. **Then read Features**: Navigate `/docs/features/` to see the breakdown

### Directory Structure
```
/docs
├── README.md                    # You are here
├── features/                    # Feature breakdown
│   ├── F1-verified-opportunity-feed/
│   │   ├── epic.md             # Epic overview
│   │   ├── E1.1-source-scraping/
│   │   │   ├── story-spec.md
│   │   │   └── story-images/   # (optional) UX references
│   │   ├── E1.2-content-verification/
│   │   └── ...
│   ├── F2-mdcn-update-explainer/
│   └── F3-content-mix-enforcement/
└── pm-notes/
    └── medverify_prd_v2.md     # Canonical PRD reference
```

## Important Constraints

### UX Constraints
- **Queue-first workflow**: Admin sees prioritized queue, not reverse-chrono list
- **AI-assisted, human-verified**: AI suggests, admin confirms
- **Progressive disclosure**: Verification checklist expands on demand
- **Mobile-friendly**: Evening/weekend usage on phones is primary mode

### Tech Stack Constraints (STRICT)
- **Framework**: Next.js 14+ App Router (no separate backend)
- **Database**: Railway Postgres + Prisma ORM
- **Background Jobs**: BullMQ (Redis-backed)
- **Publishing**: Telegram Bot API (manual approval required)
- **AI**: OpenAI API for categorization/summarization
- **UI**: Tailwind CSS + Shadcn/ui components
- **Auth**: Custom JWT (httpOnly cookies, admin-only)

**DO NOT introduce:**
- Separate Express/Fastify servers
- GraphQL or tRPC
- Different ORMs (no TypeORM, Drizzle, etc.)
- Auto-publishing without human approval
- File storage services (MVP is text-only)

## Missing Designs & Clarifications

### Where UX Confirmation is Required
1. **Ratio preview interaction** (F3): How should "ghost segment" appear when admin hovers over publish?
2. **Filter chips** (Queue view): Exact positioning and mobile behavior
3. **Team activity sidebar**: Multi-admin awareness design (noted as future, not MVP)
4. **Override modal layout**: Exact copy and button labels

### Where Behavior is Ambiguous
1. **MDCN scraper failure**: Should admin be notified immediately or only on dashboard?
2. **Deadline timezone handling**: MDCN uses WAT (GMT+1), clarify if conversion needed
3. **Correction post visibility**: Should original post link to correction or vice versa?

**When encountering ambiguity**: ASK for clarification rather than making assumptions that could violate trust principles.

## Story Specification Format

Each `story-spec.md` follows this structure:
```markdown
# Story: [Name]

**References**: PRD Feature [ID] | Epic [ID]
**User Story**: As a [persona], I want [capability] so that [outcome]
**Acceptance Criteria**: Given/When/Then format
**UX Notes**: Interaction patterns from UX refinement doc
**Tech Notes**: Implementation constraints from tech stack
**Dependencies**: Other stories that must complete first
**Estimates**: T-shirt size (S/M/L)
```

## Reading Order for Implementation

1. **Authentication & Access** (prerequisite for all features)
2. **F3: Content Mix Enforcement Engine** (core logic, no external deps)
3. **F1: Verified Opportunity Feed** (depends on F3)
4. **F2: MDCN Update Explainer** (depends on F3)

This order minimizes rework and ensures foundational systems are in place before content flows.

## Success Metrics

**Primary**: ≥40% average post view rate over 30 days (baseline: 200–500 subscribers)

**Secondary (Proxy Action Signals)**:
- Link clicks tracked via UTM parameters
- Inbound DMs requesting clarification or thanking for posts
- User-reported actions ("I applied because of this")

## Risk Reminders

**The only unrecoverable failure mode**: Breaking trust with incorrect information.

All implementation decisions should prioritize:
1. **Trust** over speed
2. **Human verification** over automation
3. **Clarity** over completeness

---

**Last Updated**: January 26, 2026  
**Status**: Ready for Development
