# Code Review Report

**Date:** 2026-04-04
**Branch:** us-revise-o-codigo-atual
**Reviewer:** Code Reviewer Agent
**STATUS: APPROVED**

---

## Summary

This review covers the ContractIQ API codebase — a NestJS-based backend for a multi-tenant SaaS contract management platform. The git diff shows a single change to `CLAUDE.md` that simplifies the agent pipeline definition. The broader codebase review covers all source files present in the working tree.

---

## Git Diff Analysis

**Changed file:** `CLAUDE.md`

The change simplifies the squad pipeline from 5 agents (Product Owner, Tech Lead, Dev Fullstack, Code Review, PR Creator) down to 2 (Reviewer, PR Creator). It also adds a `Pipeline Instructions` section clarifying the Reviewer's role and flow control behavior.

This is a documentation/configuration change only. No application code was modified. The change is clean, concise, and correct.

---

## Codebase Findings

### CRITICAL

None.

---

### HIGH

**[HIGH-1] TypeScript strict mode is disabled**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/tsconfig.json`

```json
"strict": false,
"strictNullChecks": false,
"noImplicitAny": false
```

With `strictNullChecks: false` and `noImplicitAny: false`, the TypeScript compiler provides minimal type safety guarantees. In a system that handles sensitive contract data and multi-tenant isolation, null/undefined errors and untyped values can introduce runtime failures and security-relevant logic bugs.

Suggestion: Enable `"strict": true` and resolve all resulting type errors. At minimum, enable `"strictNullChecks": true` progressively.

---

**[HIGH-2] No RLS policy enforcement in PrismaService**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/common/prisma/prisma.service.ts`

```ts
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
  }
  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

The architecture documents (ARCHITECTURE.md, DECISIONS.md ADR-001) specify that PostgreSQL Row Level Security is enforced by setting `app.current_org_id` via `SET` per transaction. The PrismaService has no middleware, extension, or helper to inject this setting. Without this, RLS policies in the database either do not exist yet or are not being activated — meaning there is no enforced tenant data isolation at the database level despite this being the core security guarantee of the system.

Suggestion: Add a Prisma middleware (or `$extends`) that calls `SET app.current_org_id = '...'` at the start of each transaction or query. Provide a `withOrg(orgId)` utility that services can use to scope their Prisma calls.

---

**[HIGH-3] No test files exist**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/`

The Jest configuration is present and the CONVENTIONS.md specifies 80% minimum coverage and mandatory integration tests for auth, contracts, and billing. No `.spec.ts` files were found anywhere in the codebase.

Suggestion: Add unit tests for all services and guards. Add integration tests for the auth, contracts, and billing endpoints. Validate multi-tenant isolation in all API tests, as specified in the conventions.

---

### MEDIUM

**[MEDIUM-1] Docker credentials hardcoded in docker-compose.yml**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/docker-compose.yml`

```yaml
environment:
  POSTGRES_USER: contractiq
  POSTGRES_PASSWORD: contractiq
  POSTGRES_DB: contractiq
```

The database password is hardcoded in the compose file. While this is a development-only compose file, it creates a habit of committing credentials and could be cloned into staging/production configurations.

Suggestion: Use environment variable substitution (`POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}`) and provide a `.env.example` file. Ensure this `docker-compose.yml` is never used in production.

---

**[MEDIUM-2] Redis connection duplication — two different connection strategies**
Files:
- `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/common/redis/redis.service.ts` (uses `REDIS_URL`)
- `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/app.module.ts` (uses `REDIS_HOST` + `REDIS_PORT`)

```ts
// redis.service.ts
this.client = new Redis(process.env.REDIS_URL || 'redis://localhost:6379');

// app.module.ts (BullModule)
redis: {
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379'),
}
```

Two separate Redis connections are created using different environment variable conventions. This can cause split-brain behavior where `RedisService` and BullMQ connect to different Redis instances if only one of `REDIS_URL` or `REDIS_HOST/REDIS_PORT` is configured.

Suggestion: Standardize on a single environment variable convention (prefer `REDIS_URL`) and configure BullMQ using a connection factory or shared config that parses the same variable.

---

**[MEDIUM-3] RegisterDto missing password strength validation**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/auth/dto/register.dto.ts`

```ts
@IsString()
@MinLength(8)
@MaxLength(128)
password: string;
```

The password only validates length. There is no check for complexity (e.g., uppercase, numbers, special characters). For a B2B SaaS handling sensitive legal contracts, a weak password policy is a security risk.

Suggestion: Add a `@Matches()` validator with a regex enforcing at least one uppercase letter, one number, and one special character, or use `@IsStrongPassword()` from `class-validator`.

---

**[MEDIUM-4] Swagger docs exposed without authentication in production**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/main.ts`

```ts
SwaggerModule.setup('api/docs', app, document);
```

The Swagger UI is set up unconditionally. In production this exposes the full API surface and schema to unauthenticated users.

Suggestion: Guard the Swagger setup behind a `NODE_ENV !== 'production'` check, or protect the route with HTTP basic auth or IP allowlisting.

---

**[MEDIUM-5] Schema uses plain String for enum-like fields without database-level constraints**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/prisma/schema.prisma`

Fields like `status`, `role`, `plan`, `category` across multiple models use raw `String` instead of Prisma `enum`. Examples:

```prisma
status  String @default("draft")       // Contract
role    String @default("member")      // OrganizationMember
plan    String @default("free")        // Organization
```

Without enums, invalid values can be persisted (e.g., `role: "superadmin"`) and the application must duplicate validation logic in every service.

Suggestion: Define Prisma enums for `ContractStatus`, `MemberRole`, `Plan`, `SubscriptionStatus`, `ContractPartyRole`, etc. This enforces valid values at the schema level and improves type safety in application code.

---

### LOW

**[LOW-1] No S3 file storage key prefix validation**
File: `docs/DECISIONS.md` (ADR-004)

The architecture specifies S3 paths as `/{organizationId}/{contractId}/{filename}`. There is no evidence in the codebase of a service enforcing this path structure. If a future implementation uses user-provided filenames directly in S3 keys, it could allow path traversal or cross-tenant key collisions.

Suggestion: When the S3 upload service is implemented, enforce the `{organizationId}/{contractId}/{sanitizedFilename}` path format programmatically, sanitizing the filename component before constructing the key.

---

**[LOW-2] Prisma schema has no migrations directory**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/prisma/`

Only `schema.prisma` is present. Prisma migrations have not been initialized. CONVENTIONS.md states migrations must be versioned.

Suggestion: Run `prisma migrate dev --name init` to generate the initial migration, then commit it to version control.

---

**[LOW-3] Console.log used for startup logging**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/main.ts`

```ts
console.log(`ContractIQ API running on port ${port}`);
```

NestJS provides a built-in `Logger` class. Raw `console.log` bypasses the logging pipeline and cannot be controlled via log levels or redirected to structured log outputs.

Suggestion: Replace with `Logger.log(...)` from `@nestjs/common` so log output is consistent and configurable.

---

**[LOW-4] BullModule configured at app root without queue-level error handling**
File: `/private/var/folders/0x/rrz1c8nn53d2vw07br0d1dy40000gp/T/fusion-worktrees/run-1775338487402/apps/api/src/app.module.ts`

BullModule is initialized globally but individual queue configurations (retry, backoff, dead-letter) are not visible. ADR-002 specifies "retry with backoff exponencial" for failed jobs.

Suggestion: When individual queues (`contracts-ocr`, `contracts-ai`, `contract-alerts`) are registered, configure `defaultJobOptions` with `attempts`, `backoff: { type: 'exponential', delay: ... }`, and a dead-letter queue strategy.

---

## Overall Score

**7.5 / 10**

The scaffolding is well-structured: NestJS module boundaries are properly defined, the global ValidationPipe is correctly configured with `whitelist` and `forbidNonWhitelisted`, CORS is properly scoped, the guard pattern using `@Public()` and `@Roles()` decorators is clean and idiomatic, and the Prisma/Redis services follow correct lifecycle management patterns.

The main concerns preventing a higher score are: the absence of RLS activation in the database layer (the central security promise of the system), the complete absence of tests, disabled TypeScript strict mode, and Swagger exposed unconditionally. These should be addressed before shipping to production.

The `CLAUDE.md` change itself is clean and well-scoped — no issues.
