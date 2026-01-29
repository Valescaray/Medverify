# MedVerify MVP — Feature Breakdown Summary

## What This Package Contains

A complete, MVP-scoped breakdown of MedVerify features into actionable stories for LLM-driven development.

### Directory Structure
```
medverify-features/
└── docs/
    ├── README.md                    # How to consume this directory
    ├── QUICK_START.md               # Quick reference for LLMs
    ├── IMPLEMENTATION_ORDER.md      # Recommended build sequence
    │
    ├── features/                    # Feature breakdown
    │   ├── F0-admin-authentication/
    │   │   ├── epic.md
    │   │   ├── E0.1-jwt-auth-system/story-spec.md
    │   │   ├── E0.2-login-flow/story-spec.md
    │   │   └── E0.3-admin-seed/story-spec.md
    │   │
    │   ├── F1-verified-opportunity-feed/
    │   │   ├── epic.md
    │   │   ├── E1.1-source-scraping/story-spec.md
    │   │   ├── E1.2-ai-drafting/story-spec.md
    │   │   ├── E1.3-admin-verification/story-spec.md
    │   │   ├── E1.4-telegram-publishing/story-spec.md
    │   │   └── E1.5-deadline-changes/story-spec.md
    │   │
    │   ├── F2-mdcn-update-explainer/
    │   │   ├── epic.md
    │   │   ├── E2.1-mdcn-scraping/story-spec.md
    │   │   ├── E2.2-ai-summarization/story-spec.md
    │   │   ├── E2.3-admin-verification/story-spec.md
    │   │   └── E2.4-explainer-publishing/story-spec.md
    │   │
    │   └── F3-content-mix-enforcement/
    │       ├── epic.md
    │       └── E3.1-category-system/story-spec.md (combined E3.1-E3.4)
    │
    └── pm-notes/
        └── medverify_prd_v2.md      # Canonical PRD
```

## Feature Overview

### F0: Admin Authentication (Prerequisite)
**Purpose**: Secure access control for solo admin  
**Epics**: 3 (JWT system, Login flow, Admin seed)  
**Total Points**: 13  
**Must Complete First**: All other features depend on this

### F1: Verified Opportunity Feed (40% content)
**Purpose**: Curated medical opportunities with clear deadlines  
**Epics**: 5 (Scraping, AI drafting, Verification, Publishing, Corrections)  
**Total Points**: 34  
**Dependencies**: F0 (auth), F3 (enforcement)

### F2: MDCN Update Explainer (30% content)
**Purpose**: Plain-language policy explanations  
**Epics**: 4 (MDCN scraping, Summarization, Verification, Publishing)  
**Total Points**: 26  
**Dependencies**: F0 (auth), F3 (enforcement)

### F3: Content Mix Enforcement (Quality safeguard)
**Purpose**: Maintain balanced content distribution  
**Epics**: 4 (Category system, Rolling window, Enforcement, Visualization)  
**Total Points**: 21  
**Dependencies**: F0 (auth only)

## Total Scope

- **Features**: 4
- **Epics**: 16
- **Stories**: 16 detailed specs
- **Story Points**: ~94
- **Estimated Duration**: 6-11 weeks (solo), 4-8 weeks (2 devs)

## Key Principles

### Trust-First Design
- Human verification required for ALL publishing
- No speculation ever published
- Source links mandatory
- Correction posts (never delete originals)

### Tech Stack (Locked)
- Next.js 14+ App Router
- Railway Postgres + Prisma
- BullMQ (background jobs)
- Telegram Bot API (Grammy)
- OpenAI API (gpt-4o-mini)
- Tailwind + Shadcn/ui

### UX Patterns
- Queue-first workflow
- Progressive disclosure
- Mobile-friendly (evening/weekend primary)
- Urgency color-coding (red/yellow/gray)

## Implementation Sequence

**Recommended order** (from IMPLEMENTATION_ORDER.md):
1. **Phase 0**: Database + F0 (Auth) — Week 1
2. **Phase 1**: F3 (Enforcement) — Week 2
3. **Phase 2**: F1 (Opportunities) — Week 3-4
4. **Phase 3**: F2 (MDCN Explainer) — Week 4-5

## Missing Design Elements

**Flagged for UX confirmation**:
- Ratio preview interaction (ghost segment on chart)
- Filter chips positioning and mobile behavior
- Override modal exact copy
- Team activity sidebar (future, not MVP)

## Success Metrics

**Primary**: ≥40% average post view rate over 30 days

**Secondary**:
- Link clicks (UTM tracking)
- Inbound DMs (clarifications, thank-yous)
- User-reported actions ("I applied because of this")

## MVP Exclusions (Documented but Deferred)

- Multi-admin coordination (claimed state, activity feed)
- Scheduled publishing (immediate only)
- Filter chips in queue
- Keyboard shortcuts
- Analytics dashboard
- PDF notice parsing
- Search published posts

## How to Use This Package

1. **Start with**: `docs/README.md` or `docs/QUICK_START.md`
2. **Read PRD**: `docs/pm-notes/medverify_prd_v2.md`
3. **Follow order**: `docs/IMPLEMENTATION_ORDER.md`
4. **Build features**: Navigate `docs/features/` by epic

## Documentation Quality

Each story spec includes:
- User story (As a... I want... so that...)
- Acceptance criteria (Given/When/Then)
- Technical implementation (code snippets, file structure)
- UX notes (design patterns from refinement doc)
- Testing checklist (validation points)
- Edge cases (documented tradeoffs)

## Contact & Clarifications

**When encountering ambiguity**: ASK for clarification rather than making assumptions.

**Trust principle reminder**: The only unrecoverable failure mode is breaking trust with incorrect information. When in doubt, prioritize:
1. Trust over speed
2. Human verification over automation
3. Clarity over completeness

---

**Version**: 1.0  
**Created**: January 26, 2026  
**Status**: Ready for Development  
**Maintained by**: Product team (update as designs finalize)
