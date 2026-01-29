# Story: Admin Account Seeding

**References**: PRD Feature F0 | Epic E0.3  
**Size**: S  
**Dependencies**: Prisma schema must include Admin model

## User Story
As a developer deploying MedVerify, I need to create the initial admin account so that the solo admin can log in for the first time.

## Acceptance Criteria

**Given** a fresh database with no admin accounts  
**When** the seed script is run with environment variables set  
**Then** a single admin account is created with:
- Email from `ADMIN_EMAIL` environment variable
- Hashed password from `ADMIN_PASSWORD` environment variable
- Created timestamp

**Given** the seed script is run when an admin already exists  
**When** the script checks for existing admins  
**Then** it skips creation and logs "Admin already exists"

## Technical Implementation

### Files to Create
```
/prisma/
├── schema.prisma    # Add Admin model
└── seed.ts          # Seed script with admin creation

/lib/auth/
└── password.ts      # bcrypt hash function (reused from login)
```

### Prisma Schema Addition
```prisma
model Admin {
  id           String   @id @default(cuid())
  email        String   @unique
  passwordHash String
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}
```

### Seed Script Pattern
```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client'
import { hashPassword } from '@/lib/auth/password'

const prisma = new PrismaClient()

async function main() {
  const existingAdmin = await prisma.admin.findFirst()
  
  if (existingAdmin) {
    console.log('Admin already exists, skipping seed')
    return
  }
  
  const email = process.env.ADMIN_EMAIL
  const password = process.env.ADMIN_PASSWORD
  
  if (!email || !password) {
    throw new Error('ADMIN_EMAIL and ADMIN_PASSWORD must be set')
  }
  
  const passwordHash = await hashPassword(password)
  
  await prisma.admin.create({
    data: {
      email,
      passwordHash
    }
  })
  
  console.log(`Admin created: ${email}`)
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect())
```

### Package.json Script
```json
{
  "scripts": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

## Deployment Integration

### Railway Setup
Add to Railway project environment:
```
ADMIN_EMAIL=admin@medverify.ng
ADMIN_PASSWORD=<strong-random-password>
```

### Railway Build Command
```bash
prisma migrate deploy && npm run seed
```

## UX Notes
- No visible UI for this story
- Error during seed should block deployment (fail loudly)
- Admin credentials stored in Railway environment variables (not in code)

## Tech Notes
- **Password Requirements**: Min 8 characters, validated at seed time
- **bcrypt Rounds**: 10 (balance security and performance)
- **Idempotency**: Seed script safe to run multiple times
- **Password Rotation**: Manual (update env var, run seed script, update DB directly)

## Testing Checklist
- [ ] Seed creates admin on fresh database
- [ ] Seed skips creation if admin exists
- [ ] Seed fails loudly if env vars missing
- [ ] Password is properly hashed (not plaintext in DB)
- [ ] Admin can log in immediately after seed

## Security Notes
- **NEVER commit** `ADMIN_PASSWORD` to version control
- Use Railway's secret management for production credentials
- Development credentials can be in `.env.local` (gitignored)

## Edge Cases
- **Multiple admins**: Not supported in MVP (seed creates one admin only)
- **Password reset**: Manual DB update required
- **Email change**: Manual DB update required
