# Feature F2: MDCN Update Explainer (30%)

**Priority**: P0 (Trust anchor and differentiation)  
**PRD Reference**: Section 2, Feature 2  
**User Outcome**: Medical professionals understand MDCN changes clearly without reading dense official notices

## Overview
Daily monitoring of the Medical and Dental Council of Nigeria (MDCN) website for policy updates, registration changes, and portal announcements. Each update is explained in plain language with specific action steps.

## Why This Feature Exists
- MDCN updates are dense, bureaucratic, and hard to parse
- Changes often affect time-sensitive processes (registration, licensing)
- Users miss critical updates buried in PDF notices
- No one else is providing this service reliably

## Epics in This Feature

### E2.1: MDCN Website Scraping & Diff Detection
- Daily scraping of MDCN Notices and Registration pages
- Structural HTML diffing to detect changes
- Change detection with admin review queue

### E2.2: AI-Assisted Update Summarization
- OpenAI-based policy explanation generation
- "What changed / Who's affected / What to do" format
- Plain language rewriting of bureaucratic text

### E2.3: Admin Review & Verification
- Human verification of AI summaries (HIGH trust requirement)
- Source link validation to official MDCN pages
- Manual refinement before publishing

### E2.4: Explainer Post Publishing
- Formatted Telegram posts with clear structure
- No speculation rule enforcement
- Correction protocol if MDCN clarifies later

## Success Criteria
- All MDCN updates detected within 24 hours
- Zero speculation or opinion published
- Every update includes source link to official MDCN page
- Users understand action required without reading full notice

## Content Format (Standardized)
```
🏥 MDCN UPDATE: [Brief Title]

📌 What Changed:
[1-2 sentences explaining the change]

👥 Who's Affected:
[Specific audience: "Final-year students", "House officers", etc.]

✅ What to Do:
1. [Concrete action step]
2. [Concrete action step]

🔗 Official Source: [mdcn.gov.ng/...]

#MDCN #MedicalRegistration
```

## Dependencies
- F3: Content Mix Enforcement (must validate 30% ratio before publishing)
- F0: Admin authentication (protects verification workflow)
- BullMQ: Daily MDCN scraping jobs
- OpenAI API: Summarization and explanation

## Technical Constraints
- **MUST**: Human verification for every MDCN update (no auto-posting)
- **MUST**: Link to official MDCN page (no secondary sources)
- **MUST**: Never publish speculation or rumors
- **MUST**: Handle MDCN website downtime gracefully (no false alarms)
- **NO**: Opinions, analysis, or predictions about future policy

## UX Notes (from UX Refinement)
- MDCN updates show red urgency badge (highest priority)
- AI confidence must be >60% for MDCN content (higher threshold than opportunities)
- Verification checklist includes "Verified against official MDCN page" (required)
- Manual fallback documented if scraper fails

## Related Files
- PRD: Section 2, Feature 2
- Tech Stack: Section 2.2 (Background Jobs, Scraping Library)
- UX Refinement: Section 4.A (MDCN update flow)

## UI References
See `/epic-images/Queue-Page.png`
See `/epic-images/Editorial-Queue-Page.png`