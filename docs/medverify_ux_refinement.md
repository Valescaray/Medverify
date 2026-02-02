# MedVerify Admin Dashboard — UX Refinement

## 0. Inputs

**Chosen UX Concept:**  
Queue-First, AI-Assisted Hybrid Editorial Workflow

**Core Philosophy:**  
Minimal decisions, not minimal features. The system automates drafting, categorization, and validation checks while admins focus only on trust-critical decisions.

**Your PRD:**  
MedVerify Nigeria MVP — Telegram channel delivering curated, verified medical opportunities and MDCN updates with enforced content mix (40% opportunities, 30% MDCN updates, 20% medical news, 10% platform announcements).

---

## 1. Refinement Objectives

**Primary Goal:**  
Transform the functional queue-first concept into a refined editorial system with clear visual hierarchy, consistent spacing, and reduced cognitive load that supports rapid evening/weekend verification sessions.

**Core Design Language:**  
Tailwind-based utility system with ShadCN component patterns. Emphasis on editorial clarity over dashboard complexity.

---

## 2. Strategic Refinement Checklist

### A. Hierarchy and Clarity

**Hierarchy Refinement Strategy:**

**Queue Dashboard:**
- Urgency signals use color + icon weight, not size variations
- 🔴 Red (MDCN/urgent): Bold icon + saturated red background pill
- 🟡 Yellow (<7 days): Medium weight + amber accent
- ⚪ Gray (standard): Light weight + neutral tone
- Headlines use font-weight-600, source/category use font-weight-400 with reduced opacity
- AI confidence indicator: subtle progress ring, not competing for attention

**Action Hierarchy:**
- Primary: "Verify & Publish" — solid background, high contrast, always visible
- Secondary: "Save Draft" — outline style, medium contrast
- Tertiary: "Skip" / "Back to Queue" — text-only links
- Destructive: "Override Ratio" — red outline, requires justification modal

**De-emphasis Strategy:**
- Labels treated as supporting content (small, uppercase, letter-spaced, muted)
- Metadata (source domain, timestamp) at 0.75 opacity
- AI suggestions shown in lighter containers, not competing with human decisions

**Verification Checklist Hierarchy:**
- Unchecked items: medium weight, neutral
- Checked items: light weight, success green, reduced opacity
- Required vs optional clearly marked with visual weight difference

---

### B. Spacing and Layout Consistency

**Spacing System (Tailwind Scale):**
- Micro (1-2): 0.25rem - 0.5rem — icon-to-text, inline elements
- Small (3-4): 0.75rem - 1rem — form field padding, button internal spacing
- Medium (6-8): 1.5rem - 2rem — section internal spacing, card padding
- Large (12-16): 3rem - 4rem — between major sections, component separation
- XL (20-24): 5rem - 6rem — page-level spacing

**Layout Rules:**

**Queue Items:**
```
[Card]
  padding: p-6 (1.5rem internal breathing room)
  gap between items: gap-4 (1rem — tighter than card padding)
  
  [Urgency Indicator] [Content Block] [Actions]
  gap-4 between major sections within card
```

**Content Editor View:**
```
Max-width: max-w-4xl (prevents over-expansion on large screens)
Padding: px-8 py-6
Sidebar gap: gap-8 (creates clear separation)

Form fields:
  Label-to-input: space-y-2
  Field-to-field: space-y-6
  Section-to-section: space-y-12
```

**Grouping Principle:**
- Space *within* groups: 0.5rem - 1rem
- Space *between* groups: 1.5rem - 3rem
- More space around groups than within ensures clear visual chunking

**Alignment:**
- Queue items: Flex with items-center for vertical centering
- Forms: Single column, left-aligned labels
- Buttons: Right-aligned in footer, left-aligned inline actions

---

### C. Color and Visual Polish

**Grayscale Foundation (Build Hierarchy First):**
- Background: bg-slate-50 (warm neutral, reduces eye strain)
- Cards: bg-white with shadow-sm
- Text hierarchy:
  - Primary: text-slate-900
  - Secondary: text-slate-600
  - Tertiary: text-slate-400
  - Disabled: text-slate-300

**Color Palette (Applied After Hierarchy):**

**Urgency Colors:**
- Red (MDCN urgent): red-600 background, red-50 container
- Yellow (deadline <7d): amber-500 background, amber-50 container
- Gray (standard): slate-200 background, white container

**Semantic Colors:**
- Success (verified): green-600
- Warning (ratio exceeded): amber-600
- Error (validation failed): red-600
- Info (AI suggestion): blue-500

**Depth & Elevation:**
- Queue cards: shadow-sm (subtle lift)
- Active/hover state: shadow-md + border-slate-300
- Modals: shadow-2xl (clear hierarchy above content)
- Dropdowns: shadow-lg

**Border Reduction Strategy:**
- Replace most borders with: 
  - Spacing (gap-4 instead of border-t)
  - Tonal contrast (bg-slate-50 vs bg-white)
  - Subtle shadows (shadow-sm)
- Borders only for:
  - Input fields (functional clarity)
  - Dividers in dense lists
  - Active state indicators (left border accent)

---

## 3. Component-Level Refinement

### 🧾 Inputs & Forms

| Component | Refinement Actions | Notes |
|-----------|-------------------|-------|
| **Text Inputs** | • Soft background: bg-white<br>• Inset shadow: shadow-inner (subtle depth)<br>• Padding: px-4 py-3<br>• Border: border-slate-200, focus:border-blue-500<br>• Rounded: rounded-lg | Feels solid but not heavy |
| **Labels** | • Small uppercase: text-xs uppercase tracking-wide<br>• Color: text-slate-600<br>• Spacing: mb-2 | De-emphasized but clear |
| **Textarea (Post Content)** | • Min height: min-h-[200px]<br>• Font: font-mono text-sm (editorial clarity)<br>• Line height: leading-relaxed<br>• Character counter: absolute bottom-2 right-2 text-slate-400 | Monospace aids verification |
| **Dropdown (Category)** | • Match input styling<br>• Chevron icon: text-slate-400<br>• Options: py-2 px-4, hover:bg-slate-50 | Consistent with text inputs |
| **Verification Checklist** | • Checkbox: accent-green-600<br>• Checked item: opacity-60 + line-through text<br>• Unchecked: font-medium<br>• Required marker: text-red-500 asterisk | Progressive de-emphasis as completed |
| **Error Validation** | • Icon + text: text-red-600 text-sm<br>• Position: mt-1 below field<br>• Icon: alert-circle from lucide-react | Inline, contextual |

---

### ⚡ Action & Status Elements

| Component | Refinement Actions | Notes |
|-----------|-------------------|-------|
| **Primary Button** | • bg-blue-600 hover:bg-blue-700<br>• text-white font-semibold<br>• px-6 py-3 rounded-lg<br>• shadow-sm hover:shadow-md<br>• Disabled: opacity-50 cursor-not-allowed | Clear hierarchy |
| **Secondary Button** | • border-2 border-slate-300<br>• bg-white hover:bg-slate-50<br>• text-slate-700 font-medium<br>• Same padding/radius as primary | Visible but less dominant |
| **Tertiary Action** | • No background, no border<br>• text-blue-600 hover:text-blue-700<br>• underline-offset-4 hover:underline<br>• font-medium | Link style |
| **Urgency Badges** | • Pill shape: rounded-full px-3 py-1<br>• Red: bg-red-100 text-red-700 border border-red-200<br>• Yellow: bg-amber-100 text-amber-700 border border-amber-200<br>• Icon + text: flex items-center gap-2 | Subtle border adds definition |
| **AI Confidence** | • Circular progress ring<br>• High (>80%): stroke-green-500<br>• Medium (50-80%): stroke-amber-500<br>• Low (<50%): stroke-red-500<br>• Size: 24px, stroke-width: 3 | Not competing for attention |
| **Alerts (Ratio Warning)** | • Container: bg-amber-50 border-l-4 border-amber-600<br>• Icon: amber-600<br>• Title: font-semibold text-amber-900<br>• Body: text-amber-800<br>• Padding: p-4 | Left accent border, not full border |

---

### 🧭 Navigation & Wayfinding

| Component | Refinement Actions | Notes |
|-----------|-------------------|-------|
| **Top Navigation** | • bg-white border-b border-slate-200<br>• Height: h-16<br>• Logo + title: font-semibold text-lg<br>• User menu: right-aligned, text-slate-600 | Clean, minimal |
| **Queue Status** | • Horizontal tabs: border-b-2 when active<br>• Active: border-blue-600 text-blue-600 font-semibold<br>• Inactive: text-slate-600 hover:text-slate-900<br>• Count badges: ml-2 text-xs bg-slate-100 rounded-full px-2 | Bottom border indicates active state |
| **Breadcrumbs** | • text-sm text-slate-600<br>• Separator: text-slate-400 mx-2 ("/")<br>• Current page: text-slate-900 font-medium<br>• Links: hover:text-blue-600 | Subtle, not competing |
| **Sidebar (Content Mix)** | • Fixed width: w-80<br>• bg-slate-50 border-l border-slate-200<br>• Chart: simplified donut with labels<br>• Warning state: amber accent on exceeded category | Always visible, never blocking |

---

### 🧩 Content & Layout Components

| Component | Refinement Actions | Notes |
|-----------|-------------------|-------|
| **Queue Item Card** | • bg-white rounded-lg shadow-sm<br>• Hover: shadow-md border-slate-200<br>• Active (claimed): border-l-4 border-blue-600 bg-blue-50<br>• Padding: p-6<br>• Layout: flex items-start gap-4 | Left border shows claimed state |
| **Content Editor** | • Max-width: max-w-4xl mx-auto<br>• Two-column on desktop: 2/3 editor + 1/3 meta<br>• Single column on mobile<br>• Sticky action footer: bottom-0 bg-white border-t shadow-lg | Focused editing experience |
| **Verification Checklist Panel** | • Expand from top with slide animation<br>• bg-slate-50 border border-slate-200 rounded-lg<br>• Padding: p-6<br>• Checklist items: space-y-3<br>• Progress bar at top: bg-green-600 | Progressive disclosure |
| **Content Mix Chart** | • Donut chart with center text (total posts)<br>• Category colors match urgency system<br>• Hover: tooltip with exact count<br>• Warning: pulsing amber border if exceeded | Mini version always visible |
| **Override Modal** | • Overlay: bg-black/50 backdrop-blur-sm<br>• Modal: bg-white rounded-xl shadow-2xl max-w-lg<br>• Header: border-b with warning icon<br>• Textarea for justification: min-h-[120px]<br>• Actions: right-aligned, destructive primary button | Clear hierarchy and consequence |
| **Empty Queue State** | • Centered content with illustration<br>• Heading: text-2xl font-semibold text-slate-900<br>• Subtext: text-slate-600<br>• CTA: Primary button "Review Drafts"<br>• Icon: celebration/checkmark (positive reinforcement) | Encouraging completion state |
| **Success Toast** | • Bottom-right position<br>• bg-green-600 text-white rounded-lg shadow-xl<br>• Icon + message + dismiss button<br>• Auto-dismiss: 3 seconds<br>• Slide-in animation | Non-blocking confirmation |

---

## 4. Additional Refinement Passes

### Accessibility

**Color Contrast:**
- All text meets WCAG AA (4.5:1 for normal, 3:1 for large)
- Urgency indicators use icon + color (not color alone)
- Focus states: 2px ring with blue-500, offset-2

**Keyboard Navigation:**
- Tab order: queue items → action buttons → navigation
- Enter to open queue item
- Escape to close modals
- Arrow keys to navigate checklist items
- Shortcuts: "p" to publish, "s" to save draft, "k" to skip

**Screen Readers:**
- aria-label on all icon buttons
- aria-live="polite" for success toasts
- aria-describedby for validation errors
- Semantic HTML: `<article>` for queue items, `<nav>` for navigation

---

### Microcopy & Tone

**Verification Checklist:**
- ✅ "Official source confirmed" (not "Verify source")
- ✅ "Link tested and active" (not "Check link")
- ✅ "Deadline verified in source" (not "Confirm deadline")

**Empty States:**
- Queue empty: "All caught up! 🎉" + "No items in queue right now."
- No drafts: "No drafts yet" + "Approved posts appear in the queue automatically."

**Error Messages:**
- Missing required field: "Please add a deadline before publishing"
- Ratio exceeded: "Publishing this would exceed Opportunities limit (currently 45%). Override with justification or save as draft."

**CTA Phrasing:**
- "Verify & Publish" (not "Publish")
- "Save Draft" (not "Save")
- "Override with Justification" (not "Override" or "Publish Anyway")

**Tone Principles:**
- Direct and clear (not verbose)
- Actionable (tell user what to do)
- Trust-reinforcing (use "verified", "confirmed")
- No unnecessary pleasantries ("Please" only when blocking action)

---

### Responsiveness

**Breakpoints:**
- Mobile: < 640px (sm)
- Tablet: 640px - 1024px (md to lg)
- Desktop: > 1024px (xl)

**Mobile Adjustments (< 640px):**
- Queue items: stack vertically, urgency badge at top
- Content editor: single column, sidebar moves below editor
- Content mix chart: collapses to horizontal bar chart
- Action buttons: full-width, stacked
- Navigation: hamburger menu
- Font sizes: reduce by 1 step (text-lg → text-base)

**Tablet Adjustments (640px - 1024px):**
- Queue items: 2 columns when space allows
- Content editor: single column with sidebar below
- Navigation: horizontal, condensed spacing

**Desktop Optimization (> 1024px):**
- Queue items: maintain single column (avoids scanning complexity)
- Content editor: side-by-side layout
- Sidebar: fixed position
- Max-width constraints prevent over-expansion

---

### Performance & Feedback

**Loading States:**
- Queue items: skeleton cards (bg-slate-200 animate-pulse)
- Content editor: skeleton for textarea + metadata
- Charts: shimmer effect on segments

**Skeleton Specs:**
- Height matches real component
- Rounded corners match design
- Pulsing animation: 2s ease-in-out

**Transitions:**
- Card hover: transition-shadow duration-200
- Modal open: fade-in 200ms + scale-95 to scale-100
- Checklist expand: slide-down 300ms ease-out
- Button states: all 150ms ease-in-out

**Optimistic Updates:**
- Checklist items: check immediately, revert on error
- Draft save: show "Saving..." → "Saved" without blocking
- Publish: disable button, show spinner, then success toast

**Error Recovery:**
- Network error: retry button in toast
- Validation error: inline with field, scroll to first error
- System error: modal with support contact info

---

## 5. Refinement Review Summary

### Refinement Strengths

**Hierarchy Clarity:**
- Urgency signals are unmistakable without being overwhelming
- Action hierarchy prevents accidental publishing
- Progressive disclosure keeps interface clean until needed

**Trust Reinforcement:**
- Visual language (verification checkmarks, source badges) builds confidence
- Override friction (justification modal) makes trust-breaking difficult
- Correction post pattern is visible in UI (not hidden in documentation)

**Evening/Weekend Usage Optimized:**
- Large touch targets for mobile usage
- Minimal cognitive load (queue decides what's next)
- Quick scan → verify → publish flow is frictionless
- Success states provide positive reinforcement

**Scalability:**
- Multi-admin coordination (claimed state) doesn't add complexity
- Content mix enforcement is visible but not intrusive
- Pattern extends cleanly to future features (search, analytics)

---

### Remaining Issues

**Ratio Enforcement Visual:**
- Current design shows chart, but doesn't preview "what happens if I publish this"
- **Solution**: Add temporary preview overlay on chart showing projected ratio with ghost segment

**Mobile Chart Experience:**
- Donut chart hard to read on small screens
- **Solution**: Switch to horizontal stacked bar on mobile (already noted in responsive section)

**Batch Operations:**
- No way to "skip all standard content and show only urgent"
- **Solution**: Add filter chips above queue (Quick filters: All | Urgent | This Week | Needs Verification)

**Claimed Item Visibility:**
- If admin 2 is reviewing, admin 1 can't see what's being worked on
- **Solution**: Add team activity feed in sidebar (optional toggle) showing "John is reviewing [Headline]"

---

### Next Iteration Focus

**High Priority:**
1. **Build ratio preview interaction** — Show what publishing would do to mix before committing
2. **Design filter chips** — Enable rapid queue triage
3. **Refine mobile queue scanning** — Test thumb-friendly hit targets and swipe gestures

**Medium Priority:**
4. **Add keyboard shortcuts overlay** — Help text for power users
5. **Design team activity sidebar** — Multi-admin awareness without clutter
6. **Test monospace font in editor** — Validate readability for MDCN policy text

**User Testing Questions:**
- Do admins naturally understand urgency colors without legend?
- Is "Verify & Publish" clear about the two-step commitment?
- Can users complete verification checklist on mobile without zooming?

---

## 6. Design Tokens Reference

### Typography Scale
```
xs:   0.75rem / 12px
sm:   0.875rem / 14px
base: 1rem / 16px
lg:   1.125rem / 18px
xl:   1.25rem / 20px
2xl:  1.5rem / 24px
```

### Font Weights
```
normal:   400
medium:   500
semibold: 600
bold:     700
```

### Spacing Scale (Tailwind)
```
1: 0.25rem / 4px
2: 0.5rem / 8px
3: 0.75rem / 12px
4: 1rem / 16px
6: 1.5rem / 24px
8: 2rem / 32px
12: 3rem / 48px
16: 4rem / 64px
```

### Shadow Scale
```
sm:  0 1px 2px 0 rgb(0 0 0 / 0.05)
md:  0 4px 6px -1px rgb(0 0 0 / 0.1)
lg:  0 10px 15px -3px rgb(0 0 0 / 0.1)
xl:  0 20px 25px -5px rgb(0 0 0 / 0.1)
2xl: 0 25px 50px -12px rgb(0 0 0 / 0.25)
```

### Border Radius
```
DEFAULT: 0.25rem / 4px
md:      0.375rem / 6px
lg:      0.5rem / 8px
xl:      0.75rem / 12px
full:    9999px (pills)
```

---

## Next Steps

1. **Prototype key interactions** — Ratio warning, verification checklist expansion, override modal
2. **Test with sample MDCN content** — Validate monospace readability and textarea sizing
3. **Mobile usability testing** — Thumb-friendly queue navigation and form completion
4. **Build component library** — Translate refinements into Shadcn + Tailwind components
5. **Accessibility audit** — Screen reader testing and keyboard navigation validation

---

**End of Refinement Document**