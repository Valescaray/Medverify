# MedVerify Nigeria – MVP Product Requirements Document
**Version**: 2.0  
**Date**: January 19, 2026  
**Status**: Ready for Development

---

## 1. Executive Summary

### Elevator Pitch
A verified signal channel that tells Nigerian medical professionals what's real, important, and actionable—right now.

### Problem Statement
Nigerian medical students and early-career doctors miss critical deadlines, act on outdated information, and experience anxiety from information asymmetry. They rely on buried WhatsApp forwards and conflicting messages, leading to:
- Missed housemanship and residency deadlines
- Wasted money on closed or fake opportunities
- Inaction due to uncertainty about what's correct
- Fear of missing "the one thing everyone else knows"

### Target Users (Two overlapping personas)

**Persona 1: Final-Year Medical Student**
- Needs: Housemanship placements, scholarships, MDCN registration clarity
- Behavior: Skims fast, forwards to friends, acts only if deadline is clear
- Discovery: WhatsApp groups (primary), Telegram channels, rarely checks MDCN directly

**Persona 2: Early-Career Doctor**
- Needs: Residency programs, fellowships, MDCN process updates
- Behavior: Saves links "for later" (often forgotten), overwhelmed by noise
- Discovery: Same as Persona 1

**Shared Pain Point**  
"Tell me what's real, important, and actionable now."

### Proposed Solution
A Telegram channel delivering curated, verified opportunities and MDCN updates with enforced content mix and zero speculation. Trust over volume.

### MVP Success Metric
≥40% average post view rate over first 30 days (baseline: 200–500 subscribers).

**Secondary Signals of Success:**
- Link clicks tracked via UTM parameters
- Inbound DMs requesting clarification or thanking for posts
- User-reported actions ("I applied because of this")

---

## 2. Core Features (Max 3)

### Feature 1: Verified Opportunity Feed (40%)

**User Story**  
As a final-year medical student, I want verified opportunities with visible deadlines and clear next steps so I don't miss out or waste time on fake programs.

**What Makes an Opportunity "Verified"**
- Source is on pre-approved whitelist (universities, government portals, known institutions), OR
- Manual admin verification confirms:
  - Official page exists
  - Contact details are legitimate
  - Program is consistent with known offerings
- No phone call verification in MVP unless high-risk red flags appear

**Acceptance Criteria**  
- **Given** a new opportunity from a verified source  
- **When** admin approves it for publishing  
- **Then** it is posted with:
  - Clear eligibility criteria
  - Visible deadline
  - Action steps (where to apply, what to submit)
  - Source link

**Deadline Change Protocol**  
- If deadline changes after posting:
  - New post labeled: **"UPDATE: [Opportunity Name] Deadline Changed"**
  - References original post
  - Original post is NOT deleted (maintains trust history)

**Priority**: P0 – Core value driver.

**Dependencies / Risks**  
- Risk: Deadlines change after scraping → Mitigated by correction post protocol
- Dependency: Reliable source scraping and manual verification

---

### Feature 2: MDCN Update Explainer (30%)

**User Story**  
As a doctor navigating MDCN registration, I want official updates explained clearly so I know what changed, who it affects, and what I need to do.

**What Counts as an MDCN Update**
- New PDF or notice posted on MDCN website
- MDCN Portal opening/closing announcement
- Text changes affecting eligibility, fees, or timelines
- Official clarification correcting prior confusion
- **Exclusions**: Opinions, speculation, rumors

**Update Detection Method**
- Daily automated scrape/diff of:
  - MDCN Notices page
  - Registration Requirements page
- Manual weekly sanity check by admin

**Acceptance Criteria**  
- **Given** a detected change on MDCN website  
- **When** admin reviews and summarizes it  
- **Then** a post is published with:
  - What changed
  - Who is affected
  - What action is required
  - Source link to official MDCN page

**If MDCN Website is Down or Restructured**
- Post is NOT published
- Admin logs issue internally
- No speculation posted to channel
- If downtime affects users, post: "MDCN website currently unavailable. Monitoring for updates."

**Priority**: P0 – Trust anchor and differentiation.

**Dependencies / Risks**  
- High trust risk if incorrect → Requires human verification before posting
- MDCN website structure changes may break scraper → Manual fallback required

---

### Feature 3: Content Mix Enforcement Engine (P1)

**User Story**  
As the platform owner, I want the system to enforce content ratios so users receive consistent high-value updates without content fatigue or trust erosion.

**Defined Content Mix**  
- 40% – Verified medical opportunities  
- 30% – MDCN updates with explanations  
- 20% – High-impact medical news (policy, exams, residency, training)  
- 10% – Platform tools, services, or announcements

**Content Categorization Process**
- AI suggests category based on content analysis
- **Admin manually confirms or corrects** (admin = source of truth)
- Category locked once post is published

**Acceptance Criteria**  
- **Given** a rolling window of the last 10 published posts  
- **When** admin attempts to publish a new post  
- **Then** the system:
  - Calculates current category distribution
  - Warns if publishing would exceed category threshold
  - Blocks publishing with clear admin-facing message IF exceeded
  - Allows admin override with **mandatory logged justification**

**Enforcement Rules**  
- Ratios enforced over **rolling 10-post window** (not time-based)
- Ratios apply to **published posts only**, not drafts
- If fewer than 5 posts exist: **advisory mode** (warnings shown, no blocking)
- Consecutive posts of same type are allowed (e.g., 4 opportunities in a row is acceptable if ratio permits)
- **Emergency Override**: Admin can override with logged reason (e.g., "3 urgent MDCN updates in one day")

**Override Review Process**
- Override logs reviewed weekly by lead admin
- Pattern of overrides triggers content strategy review

**Priority**: P1 – Quality safeguard, trust preservation.

**Dependencies / Risks**  
- Risk: AI misclassification → Mitigated by admin confirmation step
- Risk: Over-restriction during early growth → Mitigated by advisory mode for first 5 posts

---

## 3. Requirements Overview

### Functional (Core Flows Only)

**Inputs**  
- Scraped web pages from whitelisted sources (MDCN, universities, government portals)
- Manual content submissions (links or raw text)

**Actions**  
1. Store raw content in admin dashboard
2. AI-assisted classification & summarization
3. **Admin confirms category and approves content**
4. Content mix enforcement check (calculates ratio over last 10 posts)
5. If ratio exceeded: warn admin, require override justification OR block
6. Manual post to Telegram via Bot API

**Outputs**  
- Structured Telegram posts (opportunity or explainer format)
- Correction posts (for deadline changes or clarifications)
- Source-linked explanations with clear next steps

**Integration Points**  
- Telegram Bot API (for posting)
- AI API (for summarization/classification suggestions)
- MDCN website scraper (daily diff detection)

**Source Verification Process (MVP)**  
- Manually curated whitelist of trusted institutions
- Human review required for all non-whitelisted sources
- No speculation posted—ever

---

### Non-Functional (MVP-Critical)

- **Performance**: Admin review actions respond <2s
- **Security**: Admin-only access with JWT or session-based auth
- **Reliability**: No auto-posting without human approval
- **Trust**: Breaking trust with bad info is the only unrecoverable failure mode

---

### UX Requirements

**Intended Experience**  
Fast-to-scan, high-trust updates that feel curated, not noisy.

**Must-Have UX Principles**  
1. Clarity over completeness
2. Consistency in format
3. Visible deadlines and action steps
4. No speculation, no opinions—only verified facts

**Post Format Standards**
- **Opportunity Post**: Eligibility | Deadline | Action Steps | Source Link
- **MDCN Update Post**: What Changed | Who's Affected | What to Do | Source Link
- **Correction Post**: "UPDATE: [Topic]" | Reference to Original | New Info | Source Link

---

## 4. Validation Plan

**Core Hypothesis**  
Medical students and doctors will consistently engage with a trusted, verified signal channel over generic medical news groups.

**Key Assumption**  
Trust and clarity matter more than volume for this audience.

**What Proves This Is Worth Scaling**
- Sustained engagement: ≥40% view rate over 30 days
- Proxy action signals:
  - Link clicks (tracked via UTM parameters)
  - Inbound DMs asking follow-ups or thanking for posts
  - User reports: "I applied because of this"
- Organic growth through forwards and word-of-mouth

**Monetization Readiness Signal** (Not MVP Goal)
- Users begin asking: "How do I make sure I never miss a post?"
- Dependency established before payment is introduced

**Next Step**  
Launch Telegram MVP for 30 days with manual posting workflow. Track engagement metrics weekly. Adjust content format based on low-performing posts (investigate timing, headline clarity, relevance).

---

## 5. Critical Questions Checklist

**Who is the primary user?**  
Two overlapping personas: final-year medical students (housemanship, scholarships) and early-career doctors (residency, MDCN processes). Shared need: verified, actionable information.

**What painful problem is solved?**  
Information asymmetry leading to missed deadlines, wasted money, and decision-making anxiety.

**Why now?**  
Rising competition for opportunities and increasing MDCN process complexity create urgent need for trusted signal.

**What is the smallest testable product?**  
A Telegram channel with strict content curation, enforced content mix, MDCN update explanations, and zero speculation.

**What proves this is worth scaling?**  
Users rely on posts for decisions (measured via engagement, link clicks, DMs, and reported actions).

**What is the only unrecoverable failure mode?**  
Breaking trust with incorrect information.

---

## 6. Risk Mitigation Summary

| Risk | Mitigation |
|------|------------|
| Posting incorrect MDCN info | Human verification required before every post |
| Deadline changes after posting | Correction post protocol (update, don't delete) |
| MDCN website goes down | No speculation posted; log internally; inform users if downtime is significant |
| AI misclassifies content | Admin confirms/corrects category before publishing |
| Low engagement on a post | Investigate (timing, clarity, relevance); learn and adjust format |
| Content ratio over-restriction | Advisory mode for first 5 posts; emergency override with logged justification |

---

## Next Steps for Development

1. Set up Telegram Bot API and admin dashboard
2. Build MDCN scraper (daily diff detection on Notices + Registration pages)
3. Create source whitelist (universities, government portals, known institutions)
4. Implement AI-assisted content classification with admin confirmation flow
5. Build content mix enforcement logic (rolling 10-post window with override)
6. Create standard post templates (opportunity, MDCN update, correction)
7. Launch with manual posting workflow
8. Track success metric (≥40% view rate) + proxy action signals (link clicks, DMs)

---

**End of Document**