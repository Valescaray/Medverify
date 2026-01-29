# Story: AI-Assisted MDCN Update Summarization

**References**: PRD Feature F2 | Epic E2.2  
**Size**: M  
**Dependencies**: E2.1 (MDCN change detected), OpenAI API

## User Story
As an admin, I want AI to generate plain-language explanations of MDCN updates so that I can focus on verification rather than rewriting bureaucratic text.

## Acceptance Criteria
- AI generates "What changed / Who's affected / What to do" format
- Confidence threshold >60% for MDCN content (higher than opportunities)
- Fallback to manual drafting if confidence <60%

## Technical Implementation

### OpenAI Prompt (Specialized for MDCN)
```typescript
const prompt = `
You are explaining an MDCN policy update to Nigerian medical professionals.

Extract and explain:
1. What Changed: [1-2 clear sentences]
2. Who's Affected: [Specific audience: final-year students, house officers, etc.]
3. What to Do: [2-4 concrete action steps]

Rules:
- Use plain language (no legal jargon)
- Be specific about deadlines and requirements
- Never speculate or add information not in the source
- If unclear, say "Check official source for details"

MDCN Update Content:
${rawContent}

Respond ONLY with JSON:
{
  "category": "mdcn",
  "confidence": 0-100,
  "content": {
    "headline": "Brief title (max 80 chars)",
    "whatChanged": "",
    "whoAffected": "",
    "actionSteps": ["", ""]
  }
}
`
```

## Testing Checklist
- [ ] AI correctly identifies affected audience
- [ ] Action steps are concrete and verifiable
- [ ] No speculation added
- [ ] Low confidence triggers manual review
