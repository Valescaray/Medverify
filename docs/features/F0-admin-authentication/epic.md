# Feature F0: Admin Authentication & Access Control

**Priority**: P0 (Prerequisite for all features)  
**PRD Reference**: Section 3 (Non-Functional Requirements), Tech Stack Section 2.3  
**User Outcome**: Solo admin can securely access the dashboard from any device

## Overview
Admin-only authentication using JWT tokens stored in httpOnly cookies. No OAuth, no user registration — single admin account seeded during deployment.

## Why This Feature Exists
- Dashboard contains trust-critical actions (publishing to Telegram channel)
- Must prevent unauthorized access to content manipulation
- Evening/weekend mobile usage requires persistent sessions

## Epics in This Feature

### E0.1: JWT Authentication System
- Custom JWT generation and verification
- httpOnly cookie storage
- Session management (7-day expiry)

### E0.2: Login Flow
- Login page UI (email + password)
- Session persistence
- Auto-redirect authenticated users to `/queue`

### E0.3: Admin Seed & Management
- Initial admin account creation via seed script
- Password hashing (bcrypt)
- Environment-based credentials

## Success Criteria
- Admin can log in from desktop and mobile
- Session persists across page refreshes
- Unauthenticated users cannot access any protected routes
- Session expires after 7 days of inactivity

## Dependencies
- Railway Postgres (for admin table)
- Prisma schema definition

## Technical Constraints
- **MUST**: Use Next.js middleware for route protection
- **MUST**: Use httpOnly cookies (not localStorage)
- **MUST**: Hash passwords with bcrypt (min 10 rounds)
- **NO**: OAuth providers, magic links, or passwordless auth in MVP

## UX Notes
- Login form follows Shadcn/ui patterns
- Error states shown inline (not toast)
- No "remember me" checkbox (always 7-day session)
- Mobile-friendly form inputs (email type, password reveal toggle)

## Related Files
- Tech Stack: Section 2.3 (Authentication)
- UX Refinement: Section 3 (Inputs & Forms)

## UI References
See `/epic-images/Login-page.png`
