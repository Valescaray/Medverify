# F3 Story Specs: Content Mix Enforcement

## E3.1: Category Classification System

**Size**: S  
**User Story**: As an admin, I need AI to suggest content categories so I can quickly classify posts accurately.

### Acceptance Criteria
- AI suggests one of four categories: opportunity | mdcn | news | platform
- Admin can override AI suggestion
- Category locked after publish (no retroactive changes)

### Implementation
```typescript
// AI categorization in E1.2/E2.2 already implemented
// Admin confirmation in content editor dropdown

const CATEGORIES = [
  { value: 'opportunity', label: 'Medical Opportunity', targetRatio: 0.40 },
  { value: 'mdcn', label: 'MDCN Update', targetRatio: 0.30 },
  { value: 'news', label: 'Medical News', targetRatio: 0.20 },
  { value: 'platform', label: 'Platform Announcement', targetRatio: 0.10 }
]
```

---

## E3.2: Rolling Window Calculation

**Size**: M  
**User Story**: As the system, I need to calculate content ratios over the last 10 posts so enforcement decisions are accurate.

### Acceptance Criteria
- Query last 10 published posts
- Calculate percentage for each category
- Advisory mode if <5 posts exist
- Performance: <100ms query time

### Implementation
```typescript
// lib/content-mix/calculate.ts
export async function calculateContentMix() {
  const recentPosts = await prisma.post.findMany({
    where: { status: 'active' },
    orderBy: { publishedAt: 'desc' },
    take: 10,
    select: { category: true }
  })
  
  if (recentPosts.length < 5) {
    return { mode: 'advisory', ratios: null }
  }
  
  const categoryCounts = recentPosts.reduce((acc, post) => {
    acc[post.category] = (acc[post.category] || 0) + 1
    return acc
  }, {} as Record<string, number>)
  
  const ratios = Object.entries(categoryCounts).reduce((acc, [cat, count]) => {
    acc[cat] = count / recentPosts.length
    return acc
  }, {} as Record<string, number>)
  
  return { mode: 'enforced', ratios, total: recentPosts.length }
}
```

---

## E3.3: Publish-Time Enforcement

**Size**: L  
**User Story**: As an admin, I need to be warned when publishing would exceed content ratios so I maintain balanced content distribution.

### Acceptance Criteria
- Calculate projected ratio before publish
- Block publish if projected ratio exceeds target by >10%
- Show warning modal with justification textarea
- Allow override with logged reason

### Implementation
```typescript
// app/api/content-mix/check/route.ts
export async function POST(req: Request) {
  const { category } = await req.json()
  const mix = await calculateContentMix()
  
  if (mix.mode === 'advisory') {
    return Response.json({ allowed: true, mode: 'advisory' })
  }
  
  // Calculate projected ratio if this category is published
  const projected = {
    ...mix.ratios,
    [category]: (mix.ratios[category] || 0) + (1 / (mix.total + 1))
  }
  
  const targetRatio = CATEGORIES.find(c => c.value === category)!.targetRatio
  const exceedsThreshold = projected[category] > targetRatio + 0.10
  
  return Response.json({
    allowed: !exceedsThreshold,
    mode: 'enforced',
    current: mix.ratios,
    projected,
    exceedsThreshold
  })
}
```

### Override Modal
```tsx
// components/modals/override-modal.tsx
export function OverrideModal({ category, projected, onConfirm, onCancel }) {
  const [justification, setJustification] = useState('')
  
  return (
    <Modal>
      <div className="bg-amber-50 border-l-4 border-amber-600 p-4 mb-6">
        <p className="font-semibold text-amber-900">
          Publishing this {category} post would exceed the target ratio
        </p>
        <p className="text-amber-800 mt-2">
          Target: {CATEGORIES.find(c => c.value === category).targetRatio * 100}%
          <br />
          Projected: {(projected[category] * 100).toFixed(0)}%
        </p>
      </div>
      
      <label className="text-xs uppercase tracking-wide text-slate-600">
        Justification (required)
      </label>
      <textarea 
        value={justification}
        onChange={(e) => setJustification(e.target.value)}
        className="w-full px-4 py-3 border-slate-200 rounded-lg min-h-[120px]"
        placeholder="E.g., Three urgent MDCN updates posted today due to registration deadline"
      />
      
      <div className="flex gap-4 justify-end mt-6">
        <button onClick={onCancel}>Cancel</button>
        <button 
          onClick={() => onConfirm(justification)}
          disabled={justification.length < 20}
          className="bg-red-600 text-white px-6 py-3 rounded-lg"
        >
          Override and Publish
        </button>
      </div>
    </Modal>
  )
}
```

---

## E3.4: Content Mix Visualization

**Size**: M  
**User Story**: As an admin, I need to see current content ratios at a glance so I make informed publishing decisions.

### Acceptance Criteria
- Donut chart in sidebar showing current ratios
- Color-coded: green (within target), amber (near limit), red (exceeded)
- Mobile: horizontal stacked bar chart
- Updates in real-time when post published

### Implementation
```tsx
// components/editor/content-mix-chart.tsx
'use client'

import { useQuery } from '@tanstack/react-query'
import { Doughnut } from 'react-chartjs-2'

export function ContentMixChart() {
  const { data: mix } = useQuery({
    queryKey: ['content-mix'],
    queryFn: () => fetch('/api/content-mix').then(r => r.json()),
    refetchInterval: 30000 // Update every 30s
  })
  
  if (!mix || mix.mode === 'advisory') {
    return (
      <div className="p-6 bg-slate-50 rounded-lg">
        <p className="text-sm text-slate-600">
          Content mix enforcement active after 5 posts
        </p>
      </div>
    )
  }
  
  const chartData = {
    labels: CATEGORIES.map(c => c.label),
    datasets: [{
      data: CATEGORIES.map(c => (mix.ratios[c.value] || 0) * 100),
      backgroundColor: CATEGORIES.map(c => {
        const ratio = mix.ratios[c.value] || 0
        const exceeds = ratio > c.targetRatio + 0.10
        const nearLimit = ratio > c.targetRatio + 0.05
        
        if (exceeds) return '#dc2626' // red-600
        if (nearLimit) return '#f59e0b' // amber-500
        return '#10b981' // green-500
      })
    }]
  }
  
  return (
    <div className="p-6">
      <h3 className="text-lg font-semibold text-slate-900 mb-4">
        Content Mix
      </h3>
      
      <Doughnut 
        data={chartData} 
        options={{
          plugins: {
            legend: { position: 'bottom' }
          }
        }}
      />
      
      <div className="mt-6 space-y-2">
        {CATEGORIES.map(cat => {
          const current = (mix.ratios[cat.value] || 0) * 100
          const target = cat.targetRatio * 100
          const status = current > target + 10 ? 'exceeded' 
                       : current > target + 5 ? 'warning' 
                       : 'good'
          
          return (
            <div key={cat.value} className="flex justify-between text-sm">
              <span className="text-slate-600">{cat.label}</span>
              <span className={cn(
                'font-medium',
                status === 'exceeded' && 'text-red-600',
                status === 'warning' && 'text-amber-600',
                status === 'good' && 'text-green-600'
              )}>
                {current.toFixed(0)}% <span className="text-slate-400">({target}% target)</span>
              </span>
            </div>
          )
        })}
      </div>
    </div>
  )
}
```

---

## Testing Checklist
- [ ] Ratios calculated correctly for <10 posts (advisory mode)
- [ ] Ratios calculated correctly for ≥10 posts (enforced mode)
- [ ] Warning appears when publishing would exceed +10% threshold
- [ ] Override requires ≥20 char justification
- [ ] Chart updates after successful publish
- [ ] Mobile bar chart renders correctly
