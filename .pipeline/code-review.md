# Code Review

**STATUS: APPROVED**

**Overall Score: 7.5 / 10**

---

## Findings

### HIGH

| ID | File | Finding | Suggestion |
|----|------|---------|-----------|
| HIGH-1 | `apps/api/tsconfig.json` | TypeScript strict mode is fully disabled (`strict: false`, `strictNullChecks: false`, `noImplicitAny: false`). In a multi-tenant system handling sensitive data, this removes type-safety guarantees and can hide null-related runtime errors. | Enable `"strict": true` and resolve resulting errors. At minimum enable `"strictNullChecks": true`. |
| HIGH-2 | `apps/api/src/common/prisma/prisma.service.ts` | PrismaService does not set `app.current_org_id` per transaction. The architecture requires RLS to be enforced this way (ADR-001), but no middleware or extension is present. Multi-tenant isolation is not enforced at the database level. | Add a Prisma middleware or `$extends` hook that executes `SET app.current_org_id = '...'` on each query/transaction. |
| HIGH-3 | `apps/api/src/` | No test files (`.spec.ts`) exist anywhere. CONVENTIONS.md mandates 80% minimum coverage and integration tests for auth, contracts, and billing. | Add unit tests for all services and guards, and integration tests for critical endpoints. |

### MEDIUM

| ID | File | Finding | Suggestion |
|----|------|---------|-----------|
| MEDIUM-1 | `docker-compose.yml` | Database credentials hardcoded (`POSTGRES_PASSWORD: contractiq`). | Use environment variable substitution and a `.env.example` file. |
| MEDIUM-2 | `app.module.ts` + `redis.service.ts` | Two Redis connections use different env var conventions (`REDIS_URL` vs `REDIS_HOST/REDIS_PORT`), risking split connections. | Standardize on `REDIS_URL` across both BullMQ config and RedisService. |
| MEDIUM-3 | `apps/api/src/auth/dto/register.dto.ts` | Password validation only enforces length (min 8). No complexity requirement for a B2B legal platform. | Add `@Matches()` or `@IsStrongPassword()` to enforce complexity rules. |
| MEDIUM-4 | `apps/api/src/main.ts` | Swagger UI is exposed unconditionally, disclosing full API schema to unauthenticated users in production. | Wrap Swagger setup in a `NODE_ENV !== 'production'` check or protect it with auth. |
| MEDIUM-5 | `apps/api/prisma/schema.prisma` | Enum-like fields (`status`, `role`, `plan`) use raw `String` instead of Prisma `enum`, allowing invalid values to be persisted. | Define Prisma enums for `ContractStatus`, `MemberRole`, `Plan`, `SubscriptionStatus`, etc. |

### LOW

| ID | File | Finding | Suggestion |
|----|------|---------|-----------|
| LOW-1 | `docs/DECISIONS.md` (ADR-004) | No S3 path enforcement code exists; future implementations risk path traversal or cross-tenant key collisions. | Enforce `{organizationId}/{contractId}/{sanitizedFilename}` path format in the upload service. |
| LOW-2 | `apps/api/prisma/` | No migrations directory exists; only `schema.prisma` is present. | Run `prisma migrate dev --name init` and commit the migration. |
| LOW-3 | `apps/api/src/main.ts` | `console.log` used for startup message instead of NestJS `Logger`. | Replace with `new Logger('Bootstrap').log(...)`. |
| LOW-4 | `apps/api/src/app.module.ts` | BullMQ queues have no retry/backoff configuration despite ADR-002 requiring exponential backoff. | Set `defaultJobOptions` with `attempts` and `backoff: { type: 'exponential' }` on each queue registration. |

---

## Notes

The git diff itself (`CLAUDE.md`) is a clean, well-scoped documentation change simplifying the pipeline definition. No issues with the diff.

The broader codebase scaffold is well-structured: proper NestJS module boundaries, global ValidationPipe with `whitelist`/`forbidNonWhitelisted`, correctly scoped CORS, idiomatic guard/decorator patterns, and proper Prisma/Redis lifecycle management.

The primary blocker for a production-ready score is the unimplemented RLS activation and the absence of any tests. These should be resolved before the system handles real tenant data.
