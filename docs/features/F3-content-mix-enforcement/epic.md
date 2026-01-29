# Feature F3: Content Mix Enforcement Engine

**Priority**: P1 (Quality safeguard, trust preservation)  
**PRD Reference**: Section 2, Feature 3  
**User Outcome**: Users receive consistent high-value content without fatigue or trust erosion

## Overview
Automated system that enforces content distribution ratios (40% opportunities, 30% MDCN, 20% news, 10% platform) over a rolling 10-post window. Prevents content clustering and maintains channel quality.

## Why This Feature Exists
- Too many opportunities → users tune out
- Too many MDCN updates → anxiety without actionable value
- Too much platform content → feels like marketing spam
- Balanced mix maintains trust and engagement

## Epics in This Feature

### E3.1: Category Classification System
- AI suggests category, admin confirms
- Four categories: opportunity | mdcn | news | platform
- Category locked after publish

### E3.2: Rolling Window Calculation
- Query last 10 published posts
- Calculate current distribution
- Real-time ratio preview

### E3.3: Publish-Time Enforcement
- Block publish if ratio exceeded
- Warning modal with explanation
- Emergency override with justification

### E3.4: Content Mix Visualization
- Donut chart showing current ratios
- Color-coded warning states
- Mobile-friendly bar chart

## Success Criteria
- Content mix stays within ±5% of target ratios over 30 days
- No emergency overrides in first 30 days (indicates ratios are well-tuned)
- Admin dashboard clearly shows current state

## Content Mix Ratios (Target)
- 40% — Verified medical opportunities
- 30% — MDCN updates with explanations
- 20% — High-impact medical news
- 10% — Platform tools, services, announcements

## Dependencies
- Published posts exist (F1, F2)
- Admin workflow (F0)
- Prisma schema includes category tracking

## Technical Constraints
- **MUST**: Enforce over rolling 10-post window (not time-based)
- **MUST**: Allow emergency override with logged justification
- **MUST**: Advisory mode for first 5 posts (no blocking)
- **NO**: Retroactive category changes after publish

## UX Notes (from UX Refinement)
- Ratio warning appears as amber alert banner
- Override modal requires textarea (min 20 chars justification)
- Content mix chart always visible in sidebar (sticky)
- Warning shows "Publishing this would make X category Y%"

## Related Files
- PRD: Section 2, Feature 3
- Tech Stack: Section 2.1 (Database queries)
- UX Refinement: Section 3 (Content Mix Chart component)

## UI References
See `/epic-images/Queue-Page.png`
See `/epic-images/Editorial-Queue-Page.png`
