# Story: MDCN Update Admin Verification

**References**: PRD Feature F2 | Epic E2.3  
**Size**: M  
**Dependencies**: E2.2 (AI draft), F3 (content mix enforcement)

## User Story
As an admin, I must verify MDCN updates against the official source before publishing because trust is non-negotiable for policy content.

## Acceptance Criteria
- Verification checklist includes "Verified against official MDCN page" (required)
- Admin can refine AI-generated explanation
- No publishing without checking source link
- MDCN updates always show red urgency badge in queue

## MDCN-Specific Verification Checklist
```typescript
const mdcnChecklist = [
  { id: 'official', label: 'Verified against official MDCN page', required: true },
  { id: 'audience', label: 'Affected audience clearly identified', required: true },
  { id: 'deadline', label: 'Deadline accurate (if mentioned)', required: false },
  { id: 'action', label: 'Action steps are concrete and verifiable', required: true },
  { id: 'speculation', label: 'No speculation or opinion included', required: true }
]
```

## Testing Checklist
- [ ] Cannot publish without "official" checklist item checked
- [ ] MDCN updates appear at top of queue (red urgency)
- [ ] Source link validation enforced
