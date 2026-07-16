# Your Product Name

Multi-tenant SaaS backend built with **Node.js (TypeScript) + Express**, **PostgreSQL**, and **Redis**.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Express App                              │
├─────────────┬─────────────┬─────────────┬─────────────────────┤
│   Routes    │ Controllers │  Services   │      Models (Prisma) │
├─────────────┴─────────────┴─────────────┴─────────────────────┤
│  Middleware: Auth → Tenant → RBAC → Handler                   │
├─────────────────────────────────────────────────────────────────┤
│  PostgreSQL (tenant-scoped)    │    Redis (sessions/cache)     │
└─────────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
├── src/
│   ├── config/           # Environment, DB, Redis config
│   ├── controllers/      # Request/response handlers
│   ├── middleware/       # Auth, tenant, RBAC, error handling
│   ├── models/           # (Prisma schema in prisma/)
│   ├── routes/           # Route definitions
│   ├── services/         # Business logic (auth, Telnyx, phone numbers)
│   ├── types/            # TypeScript type definitions
│   └── utils/            # Helpers (JWT, password, validators, response)
├── prisma/
│   └── schema.prisma     # Database schema
├── scripts/
│   └── seed.ts           # Database seeding
├── docker-compose.yml    # Local dev stack
└── Dockerfile
```

## 🚀 Quick Start

### 1. Prerequisites

- Node.js ≥ 20
- Docker & Docker Compose (for local dev)
- Telnyx API Key (optional, for phone number features)

### 2. Environment Setup

```bash
cp .env.example .env
# Edit .env with your values
```

### 3. Start with Docker Compose (Recommended)

```bash
# Start Postgres + Redis + App
docker-compose up

# Or run detached
docker-compose up -d

# View logs
docker-compose logs -f app
```

### 4. Manual Setup (without Docker)

```bash
# Install dependencies
npm install

# Generate Prisma client
npm run db:generate

# Run migrations
npm run db:migrate

# Seed database (optional)
npm run db:seed

# Start dev server
npm run dev
```

## 🗄️ Database Schema

### Organizations (Tenants)
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `name` | String | Org display name |
| `slug` | String | Unique URL-friendly identifier |
| `isActive` | Boolean | Soft-delete flag |

### Users
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `organizationId` | UUID | FK → Organization |
| `email` | String | Unique within org |
| `passwordHash` | String | bcrypt hashed |
| `role` | Enum | `admin` / `manager` / `agent` |
| `isActive` | Boolean | Account status |

### Phone Numbers
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `organizationId` | UUID | FK → Organization |
| `phoneNumber` | String | E.164 format |
| `telnyxNumberId` | String | Telnyx internal ID |
| `status` | Enum | `active` / `inactive` / `pending` |

### Sessions
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `userId` | UUID | FK → User |
| `organizationId` | UUID | FK → Organization |
| `token` | String | JWT access token |
| `refreshToken` | String | JWT refresh token |
| `expiresAt` | DateTime | Token expiry |

## 🔐 Authentication

### Signup (creates org + admin user)
```bash
curl -X POST http://localhost:3000/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "SecurePass123!",
    "firstName": "John",
    "lastName": "Doe",
    "organizationName": "Acme Corp",
    "organizationSlug": "acme-corp"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "SecurePass123!"
  }'
```

### Get Current User
```bash
curl http://localhost:3000/api/v1/auth/me \
  -H "Authorization: Bearer <access_token>"
```

## 🏢 Multi-Tenancy

Every authenticated request carries the user's `organizationId` via JWT. The **tenant middleware** injects a scoped Prisma client that automatically filters all queries by `organization_id`.

```typescript
// In any controller after tenant middleware:
const numbers = await req.tenantPrisma.phoneNumber.findMany();
// → Only returns phone numbers for the user's org
```

## 🛡️ Role-Based Access Control

| Role | Permissions |
|------|-------------|
| `admin` | Full access to org + user management |
| `manager` | Can purchase numbers, manage agents |
| `agent` | Can view assigned numbers, make calls |

```typescript
// Route-level protection
router.post('/', authenticate, tenantMiddleware, requireManager, handler);
router.delete('/:id', authenticate, tenantMiddleware, requireAdmin, handler);
```

## 📞 Telnyx Integration

### Validate API Key
```bash
curl http://localhost:3000/api/v1/telnyx/validate \
  -H "Authorization: Bearer <access_token>"
```

### Search Available Numbers
```bash
curl "http://localhost:3000/api/v1/phone-numbers/search?countryCode=US&locality=Chicago" \
  -H "Authorization: Bearer <access_token>"
```

### Purchase a Number
```bash
curl -X POST http://localhost:3000/api/v1/phone-numbers \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "phoneNumber": "+13125551234",
    "friendlyName": "Sales Line"
  }'
```

## 🔌 API Endpoints

| Method | Endpoint | Auth | Role | Description |
|--------|----------|------|------|-------------|
| POST | `/auth/signup` | ❌ | - | Create org + user |
| POST | `/auth/login` | ❌ | - | Authenticate |
| POST | `/auth/logout` | ✅ | - | Revoke session |
| POST | `/auth/refresh` | ❌ | - | Refresh tokens |
| POST | `/auth/reset` | ❌ | - | Request password reset |
| POST | `/auth/reset/confirm` | ❌ | - | Confirm password reset |
| GET | `/auth/me` | ✅ | - | Current user |
| GET | `/organizations/me` | ✅ | - | Current org |
| GET | `/organizations` | ✅ | admin | List all orgs |
| GET | `/organizations/:id` | ✅ | admin | Get org by ID |
| PATCH | `/organizations/me` | ✅ | - | Update org |
| GET | `/phone-numbers` | ✅ | - | List numbers |
| GET | `/phone-numbers/search` | ✅ | manager | Search Telnyx |
| POST | `/phone-numbers` | ✅ | manager | Purchase number |
| GET | `/phone-numbers/:id` | ✅ | - | Get number |
| DELETE | `/phone-numbers/:id` | ✅ | manager | Release number |
| GET | `/telnyx/validate` | ✅ | admin | Validate Telnyx key |
| GET | `/health` | ❌ | - | Health check |

## 🧪 Health Check

```bash
curl http://localhost:3000/api/v1/health
```

Returns:
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "timestamp": "2024-01-15T10:30:00.000Z",
    "uptime": 3600,
    "version": "1.0.0",
    "checks": {
      "database": { "status": "healthy", "responseTimeMs": 12 },
      "redis": { "status": "healthy", "responseTimeMs": 3 }
    }
  }
}
```

## 🧩 Extending the Platform

Future features plug in without touching existing code:

```
├── src/
│   ├── services/
│   │   ├── billingService.ts      ← Stripe integration
│   │   ├── callService.ts         ← Voice call management
│   │   └── messageService.ts      ← SMS/MMS messaging
│   ├── controllers/
│   │   ├── billingController.ts
│   │   ├── callController.ts
│   │   └── messageController.ts
│   └── routes/
│       ├── billing.ts
│       ├── calls.ts
│       └── messages.ts
```

## 📜 License

MIT
