# Story: Login Page & Session Persistence

**References**: PRD Feature F0 | Epic E0.2  
**Size**: M  
**Dependencies**: E0.1 (JWT system must exist first)

## User Story
As a solo admin, I want to log in with my email and password so that I can access the dashboard securely from any device.

## Acceptance Criteria

**Given** an unauthenticated user visits `/queue`  
**When** the middleware detects no valid session  
**Then** they are redirected to `/login`

**Given** the admin enters correct credentials  
**When** they submit the login form  
**Then** a JWT token is created and stored in an httpOnly cookie AND they are redirected to `/queue`

**Given** the admin enters incorrect credentials  
**When** they submit the login form  
**Then** an inline error message appears: "Invalid email or password" AND the form is not cleared

**Given** an authenticated user visits `/login`  
**When** the page loads  
**Then** they are immediately redirected to `/queue`

## Technical Implementation

### Files to Create
```
/app/login/
├── page.tsx           # Login page (Client Component for form)
└── actions.ts         # Server Action for authentication

/lib/auth/
└── password.ts        # bcrypt hashing/comparison utilities
```

### Login Server Action
```typescript
// app/login/actions.ts
'use server'

import { comparePasswords } from '@/lib/auth/password'
import { generateToken } from '@/lib/auth/jwt'
import { cookies } from 'next/headers'

export async function loginAction(formData: FormData) {
  const email = formData.get('email') as string
  const password = formData.get('password') as string
  
  // Fetch admin from DB
  const admin = await prisma.admin.findUnique({ where: { email } })
  
  if (!admin || !(await comparePasswords(password, admin.passwordHash))) {
    return { error: 'Invalid email or password' }
  }
  
  const token = await generateToken({ adminId: admin.id, email: admin.email })
  cookies().set('medverify_session', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 60 * 60 * 24 * 7 // 7 days
  })
  
  return { success: true }
}
```

## UX Notes

### Visual Design (from UX Refinement)
- Centered card on slate-50 background
- Card: `bg-white shadow-lg rounded-xl max-w-md`
- Logo + "MedVerify Admin" at top
- Form inputs follow Shadcn/ui text input patterns:
  - Email input: `type="email"` with autocomplete
  - Password input: `type="password"` with show/hide toggle
  - Labels: `text-xs uppercase tracking-wide text-slate-600`
  - Inputs: `px-4 py-3 border-slate-200 focus:border-blue-500 rounded-lg`

### Error States
- Inline error below submit button (not toast)
- Text: `text-red-600 text-sm` with alert-circle icon
- Form does not clear on error (preserves email input)

### Mobile Optimization
- Full-width card on mobile (`max-w-full px-4`)
- Touch-friendly input fields (min-height: 48px)
- No auto-zoom on focus (font-size ≥ 16px)

## Tech Notes
- **Form Handling**: Use native form submission + Server Actions (no React Hook Form for login)
- **Password Validation**: Min 8 characters (enforced at seed time, not login)
- **Rate Limiting**: Not in MVP scope (Railway's built-in DDoS protection sufficient)
- **CSRF Protection**: Server Actions include CSRF tokens automatically

## Testing Checklist
- [ ] Valid credentials grant access to `/queue`
- [ ] Invalid credentials show error message
- [ ] Session cookie persists across browser restarts
- [ ] Authenticated user visiting `/login` is redirected to `/queue`
- [ ] Password reveal toggle works on mobile and desktop
- [ ] Form is accessible via keyboard navigation

## Edge Cases
- **Forgotten password**: Not supported in MVP (manual reset via DB)
- **Account lockout**: Not in MVP scope
- **2FA**: Not in MVP scope

## UX Notes
Based on login screen from Stitch (see story-images/Login-Page.png)