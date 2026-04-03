# Conventions — ContractIQ

## Nomenclatura

- **Arquivos e diretorios:** `kebab-case` (ex: `contract-service.ts`, `use-contracts.ts`)
- **Classes e tipos TypeScript:** `PascalCase` (ex: `ContractService`, `CreateContractDto`)
- **Funcoes, metodos e variaveis:** `camelCase` (ex: `analyzeRisk`, `contractId`)
- **Constantes globais:** `UPPER_SNAKE_CASE` (ex: `MAX_FILE_SIZE_MB`)
- **Rotas REST:** `kebab-case` pluralizado (ex: `/api/contracts`, `/api/organizations`)

## Backend (NestJS)

- Um modulo NestJS por dominio: `auth`, `organizations`, `contracts`, `templates`, `notifications`, `billing`, `ai`, `workers`, `websocket`
- DTOs com validacao via `class-validator` em todos os endpoints de entrada
- Guards para autenticacao (`JwtAuthGuard`) e autorizacao por role (`RolesGuard`)
- Sempre retornar erros no formato `{ error: string, details?: object }`
- Nunca expor stack traces em respostas de producao
- Todas as rotas da API prefixadas com `/api`
- Paginacao padrao: `page` (1-indexed) e `limit` (max 100)

## Frontend (Next.js)

- `app/` para rotas e layouts (App Router)
- `components/` para componentes reutilizaveis baseados em shadcn/ui
- `lib/` para clients HTTP (TanStack Query hooks), utils e schemas Zod
- `store/` para estado global via Zustand (apenas estado de UI e sessao)
- Validacao de formularios com React Hook Form + Zod antes de qualquer chamada de API
- Erros de API devem ser tratados e exibidos ao usuario via toast/alert

## Banco de Dados (Prisma + PostgreSQL)

- Nomes de tabelas em `snake_case` (convencao do Prisma para PostgreSQL)
- Toda tabela deve ter coluna `id` do tipo UUID (gerado pelo banco) e `created_at`
- Tabelas com dado por organizacao devem ter `organization_id` com RLS ativo
- Migrations versionadas; nunca editar migrations ja aplicadas em producao
- Indices em colunas usadas em filtros frequentes (`status`, `expires_at`, `organization_id`)

## Autenticacao e Autorizacao

- JWT com `accessToken` de curta duracao (15 min) e `refreshToken` de longa duracao (7 dias)
- `refreshToken` armazenado no Redis com hash; invalidado no logout
- Roles aceitos: `admin`, `member`, `viewer`
- Middleware injeta `organizationId` e `userId` no request context apos validar JWT

## Validacao de Inputs

- Validar na borda do sistema: DTOs no backend e schemas Zod no frontend
- Upload de arquivos: validar tipo MIME e tamanho (max 10MB) antes de processar
- Todos os UUIDs recebidos como parametro devem ser validados como UUID v4

## Testes

- Cobertura minima: 80%
- Testes unitarios para services e utils
- Testes de integracao para endpoints criticos (auth, contracts, billing)
- Verificar isolamento multi-tenant em todos os testes de API

## Commits

- Seguir Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`
- Uma feature ou fix por branch
- Branch naming: `feat/<slug>`, `fix/<slug>`, `us-<id>` para historias
