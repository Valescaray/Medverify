# MedVerify MVP — Implementation Order

## Recommended Build Sequence

### Phase 0: Foundation (Week 1)
**Priority**: MUST complete before any features

1. **Database Setup**
   - Railway Postgres provisioning
   - Prisma schema for all models (Admin, Source, QueueItem, Post, MDCNPage, etc.)
   - Initial migration

2. **F0: Admin Authentication** (ALL EPICS)
   - E0.1: JWT system
   - E0.2: Login flow
   - E0.3: Admin seed script
   
   **Validation**: Admin can log in and access protected routes

---

### Phase 1: Core Logic (Week 2)
**Priority**: P1 (Build enforcement before content flows)

3. **F3: Content Mix Enforcement** (ALL EPICS)
   - E3.1: Category system
   - E3.2: Rolling window calculation
   - E3.3: Publish-time enforcement
   - E3.4: Content mix chart
   
   **Validation**: Enforcement logic works with mock published posts

---

### Phase 2: Content Pipeline — Opportunities (Week 3-4)
**Priority**: P0 (Core value driver)

4. **F1: Verified Opportunity Feed** (ALL EPICS)
   - E1.1: Source scraping
   - E1.2: AI drafting
   - E1.3: Admin verification workflow
   - E1.4: Telegram publishing
   - E1.5: Deadline change protocol
   
   **Validation**: End-to-end flow from scrape → queue → verify → publish → Telegram

---

### Phase 3: Content Pipeline — MDCN (Week 4-5)
**Priority**: P0 (Trust anchor)

5. **F2: MDCN Update Explainer** (ALL EPICS)
   - E2.1: MDCN scraping & diff detection
   - E2.2: AI summarization
   - E2.3: Admin verification
   - E2.4: Explainer publishing
   
   **Validation**: MDCN update detected → explained → published with source link

---

## Parallel Work Opportunities

If multiple developers available:

- **Developer A**: F0 + F3 (foundational logic)
- **Developer B**: UI components (Shadcn setup, form patterns, queue cards)
- **Developer C**: BullMQ job setup (scrapers, schedulers)

After Phase 1:
- **Developer A**: F1 (opportunity pipeline)
- **Developer B**: F2 (MDCN pipeline)
- **Developer C**: Testing, monitoring setup (Sentry, Railway metrics)

---

## Critical Path Dependencies

```
F0 (Auth) ────┐
              ├──> F3 (Enforcement) ──┐
BullMQ setup ─┘                       ├──> F1 (Opportunities) ──> MVP Launch
                                      │
MDCN scraping setup ─────────────────┴──> F2 (MDCN Explainer) ──> MVP Launch
```

**Cannot start**: F1 or F2 without F3 (enforcement must exist before publishing)  
**Cannot start**: Any feature without F0 (admin must be able to log in)

---

## MVP Launch Checklist

### Pre-Launch
- [ ] All admin authentication flows tested
- [ ] Content mix enforcement prevents over-publishing
- [ ] Telegram bot connected and tested
- [ ] MDCN scraper runs successfully for 3 consecutive days
- [ ] At least 5 opportunity sources added to whitelist
- [ ] Railway environment variables set (secrets, API keys)
- [ ] Sentry error tracking configured

### Week 1 Post-Launch
- [ ] Monitor Telegram channel for first 10 posts
- [ ] Verify content mix ratios stay within targets
- [ ] Check BullMQ failed job queue daily
- [ ] Review any override justifications
- [ ] Monitor engagement (view rates via Telegram analytics)

### Week 2-4 Post-Launch
- [ ] Adjust scraping selectors if MDCN structure changes
- [ ] Add more sources based on missed opportunities
- [ ] Refine AI prompts if categorization is inaccurate
- [ ] Decide if content mix ratios need adjustment

---

## Deferred to Post-MVP

**Not in initial launch** (but documented for future):
- Multi-admin team coordination (claimed state, activity feed)
- Scheduled publishing (immediate publish only for MVP)
- Filter chips in queue (All | Urgent | This Week)
- Keyboard shortcuts overlay
- Team activity sidebar
- Search published posts
- Analytics dashboard
- PDF notice parsing (manual entry for MVP)
- Playwright upgrade (only if Cheerio breaks)

---

## Story Point Estimates

### By Feature
- **F0 (Auth)**: ~13 points (M+M+S = 13)
- **F1 (Opportunities)**: ~34 points (L+M+L+M+M = 34)
- **F2 (MDCN)**: ~26 points (L+M+M+S = 26)
- **F3 (Enforcement)**: ~21 points (S+M+L+M = 21)

**Total MVP**: ~94 story points

### Time Estimate (Solo Developer)
- **Velocity**: ~10-15 points/week
- **Duration**: 6-9 weeks
- **Buffer**: +2 weeks for testing, bug fixes, deployment
- **Total**: 8-11 weeks to production-ready MVP

### Time Estimate (2 Developers)
- **Duration**: 4-6 weeks
- **Buffer**: +2 weeks
- **Total**: 6-8 weeks to production-ready MVP

---

**Last Updated**: January 26, 2026
