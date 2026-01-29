# Feature F1: Verified Opportunity Feed (40%)

**Priority**: P0 (Core value driver)  
**PRD Reference**: Section 2, Feature 1  
**User Outcome**: Medical students/doctors receive verified opportunities with clear deadlines and next steps

## Overview
Curated feed of medical opportunities (housemanship, residency, scholarships, fellowships) from trusted sources. Each opportunity includes eligibility criteria, visible deadline, action steps, and source verification.

## Why This Feature Exists
- Target users miss critical deadlines due to buried WhatsApp forwards
- Fake opportunities waste money and create anxiety
- Information asymmetry ("everyone else knows but me") drives user pain

## Epics in This Feature

### E1.1: Source Scraping & Ingestion
- Daily scraping of whitelisted sources (universities, government portals)
- Raw content storage in admin queue
- Source verification metadata

### E1.2: AI-Assisted Content Drafting
- OpenAI-based opportunity summarization
- Automatic category suggestion
- Deadline extraction and structuring

### E1.3: Admin Verification Workflow
- Queue view with urgency prioritization
- Verification checklist (eligibility, deadline, source link validation)
- Manual content refinement before publish

### E1.4: Telegram Publishing
- Formatted post creation
- Bot API integration
- UTM parameter tracking for link clicks

### E1.5: Deadline Change Protocol
- Correction post creation UI
- Original post reference linking
- Update notification flow

## Success Criteria
- All published opportunities have verified source links
- Deadlines are clearly visible and formatted consistently
- No opportunity published without human verification
- Users can act immediately (clear next steps included)

## Content Format (Standardized)
```
🎓 [Opportunity Name]

📋 Eligibility: [Who can apply]
📅 Deadline: [Date and time]
✅ How to Apply:
   1. [Step 1]
   2. [Step 2]
   3. [Step 3]

🔗 Source: [verified-link.com]
```

## Dependencies
- F3: Content Mix Enforcement (must validate 40% ratio before publishing)
- F0: Admin authentication (protects verification workflow)
- BullMQ: Daily scraping jobs
- Telegram Bot API: Publishing mechanism

## Technical Constraints
- **MUST**: Require human verification before publishing (no auto-posting)
- **MUST**: Store source URL for every opportunity
- **MUST**: Track deadlines in structured format (not free text)
- **MUST**: Include UTM parameters on all external links for click tracking
- **NO**: Fake or unverified opportunities (trust is non-negotiable)

## UX Notes (from UX Refinement)
- Queue items show urgency badges (red for <3 days, yellow for <7 days)
- Verification checklist uses progressive disclosure (expand on click)
- Deadline fields use date picker (not free text)
- Source URL validation shows favicon + domain preview

## Related Files
- PRD: Section 2, Feature 1
- Tech Stack: Section 2.2 (Background Jobs), Section 2.4 (Telegram Integration)
- UX Refinement: Section 3 (Component patterns), Section 4 (User Flows)

## UI References
See `/epic-images/Queue-Page.png`
See `/epic-images/Editorial-Queue-Page.png`