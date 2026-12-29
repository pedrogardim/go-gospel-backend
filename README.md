# Go&Gospel API

Passwordless NestJS 11 backend for [Go&Gospel](https://github.com/pedrogardim/go-and-gospel), a volunteer-and-organization matching app.

This repository is the custom API Pedro Gardim prototyped in July–August 2026. It covers email OTP sign-in, JWT sessions, volunteer and organization profiles, and catalog endpoints on PostgreSQL + PostGIS.

## 30-second summary

**Stack:** NestJS 11, TypeScript, PostgreSQL + PostGIS via Prisma, Redis, JWT + refresh tokens, email OTP auth, role guards, i18n emails in pt/en/es, Zod env validation, Docker Compose, Jest unit + e2e.

**Highlights:**

- Passwordless auth: a 6-digit OTP is stored in Redis for 5 minutes, emailed through Resend, then exchanged for a JWT access token and a Redis-backed refresh token (7-day TTL, rotated on use).
- Global `JwtAuthGuard` and `RolesGuard`, with `@Public()`, `@Roles()`, and `@CurrentUser()` decorators. Routes are authenticated by default.
- Domain modules (`users`, `volunteers`, `organizations`, `skills`, `organization-areas`) follow controller → service → repository layering.
- Prisma schema models the full product (users, profiles, skills, areas, opportunities, applications, messages). Organizations and opportunities store latitude/longitude plus a generated PostGIS `geography(Point, 4326)` column with a GIST index.
- Request bodies are validated with `class-validator`; process env is parsed with Zod at startup. OTP emails are localized from `Accept-Language` (`en`, `pt`, `es`).
- Local Postgres (PostGIS) and Redis come from `docker-compose.yml`. Jest covers services/guards and HTTP flows against a real database.

The HTTP API implemented in this prototype is auth, volunteer profiles, organization profiles, and read-only skill / organization-area catalogs. Opportunity, application, and message tables exist in the schema and have no NestJS modules yet.

## Architecture

### Module layout

`AppModule` wires global config, i18n, JWT, Prisma, Redis, and email, then loads one NestJS module per domain:

| Module | Responsibility |
| --- | --- |
| `auth` | OTP send/verify, JWT + refresh issuance, global guards |
| `users` | User lookup/create used by auth. HTTP routes on `UsersController` are commented out |
| `volunteers` | Volunteer profile CRUD for the signed-in user, plus public profile read |
| `organizations` | Organization profile CRUD for the signed-in user, plus public profile read |
| `skills` | Read-only skill catalog (`GET /catalog/skills`) |
| `organization-areas` | Read-only area catalog (`GET /catalog/organization-areas`) |
| `infrastructure` | Prisma, Redis (`ioredis`), Resend email |

Each domain module keeps the same layering:

1. **Controller** — HTTP mapping, DTO binding, `@Public()` / `@CurrentUser()`.
2. **Service** — use-case rules (one volunteer or organization per user, not-found handling).
3. **Repository** — Prisma queries, including skill and area mapping writes.

Shared infrastructure lives under `src/infrastructure/`. Env parsing lives in `src/config/env.schema.ts`. Email copy lives in `src/i18n/{en,pt,es}/email.json`.

```mermaid
flowchart LR
  Client[HTTP client]

  subgraph Nest["NestJS 11"]
    Guards["JwtAuthGuard + RolesGuard"]
    Auth["AuthModule"]
    Volunteers["VolunteersModule"]
    Organizations["OrganizationsModule"]
    Catalogs["Skills + OrganizationAreas"]
    Users["UsersModule"]
    Email["EmailService / Resend"]
    Prisma["PrismaService"]
    Redis["RedisService"]
  end

  PG[(PostgreSQL + PostGIS)]
  RD[(Redis)]
  Mail[Resend]

  Client --> Guards
  Guards --> Auth
  Guards --> Volunteers
  Guards --> Organizations
  Guards --> Catalogs
  Auth --> Users
  Auth --> Email
  Auth --> Redis
  Volunteers --> Prisma
  Organizations --> Prisma
  Catalogs --> Prisma
  Users --> Prisma
  Prisma --> PG
  Redis --> RD
  Email --> Mail
```

### Auth flow

1. `POST /auth/send-otp` normalizes the email, generates a 6-digit code with `crypto.randomInt`, stores `otp:{email}` in Redis with a 300-second TTL, and sends a localized email.
2. `POST /auth/auth-with-otp` compares the code, deletes the Redis key, then signs the user in. Unknown emails create a `User` (`userType` defaults to `VOLUNTEER`). Known emails update `lastLoginAt`.
3. The response includes a JWT (`sub`, `email`, `userType`), an opaque refresh token (`randomBytes(32)` hex) stored as `refresh:{token}` → user id for 7 days, the user record, and `isNewUser`.
4. `POST /auth/refresh` looks up the refresh token, deletes it, and issues a new pair.

`JwtAuthGuard` and `RolesGuard` are registered as `APP_GUARD` providers. A missing/invalid Bearer token returns 401. `@Public()` skips JWT checks. `@Roles(...)` requires `request.user.userType` to match; otherwise the guard returns 403. `@CurrentUser()` injects the JWT payload. The `@Roles()` decorator is implemented and unit-tested; no controller currently applies it.

Public routes in this codebase: `GET /health-check`, the three `/auth/*` endpoints, `GET /volunteers/:id`, and `GET /organizations/:id`. Catalog routes require a JWT.

`main.ts` enables a global `ValidationPipe` with `whitelist` and `transform`. OTP language comes from `Accept-Language` via `nestjs-i18n` (`fallbackLanguage: 'en'`).

### Data model

Defined in [`prisma/schema.prisma`](prisma/schema.prisma).

- `User` is the auth identity (`email`, `userType`: `VOLUNTEER` | `ORGANIZATION` | `SUPER_ADMIN`) and owns at most one `Volunteer` or `Organization`.
- `Volunteer` stores profile fields and maps to `Skill` through `VolunteerSkillMapping`. Create/update accept `skillIds`; updates replace the mapping set.
- `Organization` stores profile fields, optional `latitude`/`longitude`, and maps to `OrganizationArea` through `OrganizationAreaMapping` (`areaIds`).
- `Skill` and `OrganizationArea` are catalogs keyed by unique `code`. Seeds upsert 36 skills and 21 organization areas (`prisma/seed.ts`).
- `Opportunity`, `Application`, and `Message` are modeled (including a unique volunteer+opportunity application) and are unused by the current HTTP modules.

PostGIS setup is in SQL migrations, because Prisma treats `location` as `Unsupported("geography")`:

1. [`20260727214859_create_postgis_extension`](prisma/migrations/20260727214859_create_postgis_extension/migration.sql) enables PostGIS.
2. [`20260728012916_create_auto_generated_location_field`](prisma/migrations/20260728012916_create_auto_generated_location_field/migration.sql) replaces `location` on `Organization` and `Opportunity` with a stored generated column:

```sql
geography(Point, 4326) GENERATED ALWAYS AS (
  CASE
    WHEN longitude IS NOT NULL AND latitude IS NOT NULL
    THEN ST_SetSRID(ST_MakePoint(longitude, latitude), 4326)::geography
    ELSE NULL
  END
) STORED
```

Each table also gets a GIST index on `location`. Application writes still go through `latitude` and `longitude`; the database keeps `location` in sync.

### HTTP surface

| Method | Path | Auth |
| --- | --- | --- |
| `GET` | `/health-check` | Public |
| `POST` | `/auth/send-otp` | Public |
| `POST` | `/auth/auth-with-otp` | Public |
| `POST` | `/auth/refresh` | Public |
| `GET` | `/volunteers/me` | JWT |
| `GET` | `/volunteers/:id` | Public |
| `POST` | `/volunteers` | JWT |
| `PATCH` | `/volunteers/me` | JWT |
| `DELETE` | `/volunteers/me` | JWT |
| `GET` | `/organizations/me` | JWT |
| `GET` | `/organizations/:id` | Public |
| `POST` | `/organizations` | JWT |
| `PATCH` | `/organizations/me` | JWT |
| `DELETE` | `/organizations/me` | JWT |
| `GET` | `/catalog/skills` | JWT |
| `GET` | `/catalog/organization-areas` | JWT |

## Testing

Unit tests live next to source files (`src/**/*.spec.ts`) and run with `pnpm test`. They mock collaborators with `@golevelup/ts-jest`.

Covered in unit tests:

- `AuthService`: email normalization, OTP Redis TTL, invalid OTP, refresh success/failure, new vs existing sign-in, token issuance
- `JwtAuthGuard` and `RolesGuard`
- `EmailService`: i18n OTP template + Resend error mapping
- `VolunteersService` / `OrganizationsService`: create, conflict, missing profile
- `UsersService.updateLastLogin`
- Smoke tests (`should be defined`) for the remaining controllers and catalog services

E2e tests live in `test/*.e2e-spec.ts` and boot `AppModule` against real Postgres and Redis (`pnpm run test:e2e`). Auth e2e stubs `EmailService` and reads the OTP from Redis. Other suites sign in with `loginAs()`, which inserts a user and signs a JWT.

Covered in e2e:

- `GET /health-check`
- Full OTP sign-in for new and existing users, plus validation and 401 cases for send/verify/refresh
- Volunteer and organization profile flows: authenticated `/me`, public `GET :id`, create (including skill/area mappings), update, delete, 400/401/404/409
- Seeded `GET /catalog/skills` and `GET /catalog/organization-areas`

### Last local run

Ran against PostgreSQL 16 + PostGIS 3.4 and Redis 7, with the env vars listed below.

| Command | Result |
| --- | --- |
| `pnpm test` | 16 suites, 48 tests: **43 passed, 5 failed**. All 5 failures are in `src/auth/guards/jwt-auth.guard.spec.ts`. The spec stubs `reflector.get`, while the guard reads `@Public()` through `reflector.getAllAndOverride`. |
| `pnpm run test:e2e` | 6 suites, 50 tests: **37 passed, 13 failed**. Suites share one database and Redis; parallel cleanup (`deleteMany` / `loginAs`) collides across files. |
| `pnpm run test:e2e -- --runInBand` | 6 suites, 50 tests: **50 passed**. |

## How to run locally

Requirements: Node.js, pnpm, Docker.

1. Start PostGIS and Redis:

```bash
docker compose up -d
```

`docker-compose.yml` runs `postgis/postgis:15-3.5` on `5432` (`postgres` / `postgres` / database `postgres`) and `redis:latest` on `6379`. Both services set `platform: linux/amd64`.

2. Install dependencies and generate the Prisma client:

```bash
pnpm install
pnpm exec prisma generate
```

3. Create a `.env` file (gitignored). Values must satisfy [`src/config/env.schema.ts`](src/config/env.schema.ts):

```bash
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres
REDIS_HOST=localhost
REDIS_PORT=6379
# REDIS_PASSWORD=
RESEND_API_KEY=your-resend-api-key
RESEND_FROM=noreply@example.com
JWT_SECRET=replace-me
JWT_EXPIRES_IN=3600
```

`JWT_EXPIRES_IN` is parsed as a number (seconds). `RESEND_API_KEY` and `RESEND_FROM` are required at boot even if you only hit non-email routes.

4. Apply migrations and seed catalogs:

```bash
pnpm exec prisma migrate deploy
pnpm exec prisma db seed
```

5. Start the API:

```bash
pnpm run start:dev
```

The process listens on `PORT` (default `3000`). Other scripts from `package.json`:

```bash
pnpm run start        # nest start
pnpm run start:prod   # node dist/main
pnpm run build
pnpm run lint
pnpm test
pnpm run test:e2e
pnpm run test:cov
```

E2e tests need the same `.env`, migrated database, and running Redis. Prefer `--runInBand` so suites do not share tables concurrently.

## Why this was archived

This API was a custom NestJS backend for Go&Gospel. After the prototype, the product moved to [Supabase](https://github.com/pedrogardim/go-and-gospel) so a solo project would not have to keep operating auth, database, and file infrastructure.

That was a deliberate architecture decision: keep the React Native/Expo app moving, and drop a backend that needed its own deploy, secrets, email provider, Redis, and Postgres.

**Trade-offs:**

- **Custom control vs managed platform.** NestJS kept auth, guards, and the data model in this repo. Supabase supplies managed auth, row-level security, and storage, with less control over those internals.
- **Ops burden.** This stack needs PostGIS, Redis, JWT secrets, Resend, migrations, and process hosting. The managed path removes most of that from a one-person project.
- **Speed for a solo developer.** Shipping product features in the mobile app beat finishing opportunities, applications, messaging, and production operations on a custom API.

The mobile app lives at [github.com/pedrogardim/go-and-gospel](https://github.com/pedrogardim/go-and-gospel).
