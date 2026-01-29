# Story: JWT Token Generation & Verification

**References**: PRD Feature F0 | Epic E0.1  
**Size**: M  
**Dependencies**: None (foundational)

## User Story
As a solo admin, I need secure session management so that I can access the dashboard from multiple devices without re-authenticating frequently.

## Acceptance Criteria

**Given** an admin with valid credentials  
**When** they log in successfully  
**Then** a JWT token is generated with:
- Admin ID in payload
- 7-day expiration
- Signed with `JWT_SECRET` from environment

**Given** a request to a protected route  
**When** the JWT cookie is present and valid  
**Then** the request is allowed to proceed

**Given** a request with an expired or invalid token  
**When** the middleware checks the token  
**Then** the user is redirected to `/login` with error message

## Technical Implementation

### Files to Create
```
/lib/auth/
├── jwt.ts           # Token generation/verification
├── middleware.ts    # Next.js middleware for route protection
└── session.ts       # Cookie management helpers
```

### JWT Token Structure
```typescript
interface JWTPayload {
  adminId: string
  email: string
  iat: number  // issued at
  exp: number  // expires at (7 days from iat)
}
```

### Protected Routes Pattern
```typescript
// middleware.ts
export const config = {
  matcher: [
    '/queue/:path*',
    '/post/:path*',
    '/drafts/:path*',
    '/published/:path*',
    '/sources/:path*',
    '/settings/:path*'
  ]
}
```

### Environment Variables Required
- `JWT_SECRET` (256-bit random string, generated during setup)

## UX Notes
- No visible UI for this story
- Error states handled by redirect to login page
- Session expiry notification shown on login page if redirected due to expired token

## Tech Notes
- Use `jose` library (Next.js recommended for Edge runtime compatibility)
- Cookie settings: `httpOnly`, `secure` (prod only), `sameSite: 'lax'`
- Token stored in cookie named `medverify_session`

## Testing Checklist
- [ ] Valid token allows access to protected routes
- [ ] Expired token triggers redirect to login
- [ ] Invalid signature triggers redirect
- [ ] Missing token triggers redirect
- [ ] Token persists across page refreshes
- [ ] Token works in both desktop and mobile browsers

## Edge Cases
- **Clock skew**: Token validation allows 60s grace period
- **Secret rotation**: Not supported in MVP (requires re-authentication)
- **Concurrent sessions**: Allowed (solo admin may use multiple devices)
