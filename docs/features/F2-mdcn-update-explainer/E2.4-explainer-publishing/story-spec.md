# Story: MDCN Explainer Post Publishing

**References**: PRD Feature F2 | Epic E2.4  
**Size**: S  
**Dependencies**: E2.3 (verified content), Telegram publish mechanism

## User Story
As the system, I need to publish MDCN explainers in a consistent format so users immediately understand policy changes.

## Telegram Post Format
```typescript
function formatMDCNExplainer(post) {
  return `
🏥 MDCN UPDATE: ${post.headline}

📌 What Changed:
${post.whatChanged}

👥 Who's Affected:
${post.whoAffected}

✅ What to Do:
${post.actionSteps.map((step, i) => `   ${i + 1}. ${step}`).join('\n')}

🔗 Official Source: ${addUTMParams(post.sourceUrl, {
  utm_source: 'telegram',
  utm_medium: 'medverify',
  utm_campaign: 'mdcn'
})}

#MDCN #MedicalRegistration
`.trim()
}
```

## Testing Checklist
- [ ] Format consistent with samples
- [ ] Official MDCN link included
- [ ] UTM tracking works
- [ ] Counts toward 30% content mix
