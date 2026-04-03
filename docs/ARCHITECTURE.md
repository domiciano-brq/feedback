# Architecture — ContractIQ

## Visao Geral

ContractIQ e uma plataforma SaaS B2B de gestao inteligente de contratos. A arquitetura e orientada a servicos com separacao clara entre frontend, backend e workers asincronos.

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, Zustand, React Hook Form + Zod, PDF.js |
| Backend | Node.js + NestJS, TypeScript, Prisma ORM |
| Banco de dados | PostgreSQL com Row Level Security (multi-tenant) + pgvector |
| Cache / Filas | Redis + BullMQ |
| IA | OpenAI GPT-4o, LangChain |
| Tempo real | WebSockets (NestJS Gateway) |
| Storage | AWS S3 (PDFs e DOCXs originais) |
| Email | AWS SES |
| Pagamentos | Stripe |
| Assinatura digital | ICP-Brasil |
| Infra | AWS ECS Fargate, RDS, ElastiCache, Docker, GitHub Actions, Terraform |

## Estrutura de Pastas (alvo)

```
/
├── frontend/          # Next.js 14 App Router
│   ├── app/           # Rotas e layouts
│   ├── components/    # Componentes reutilizaveis (shadcn/ui base)
│   ├── lib/           # Clients HTTP, utils, schemas Zod
│   └── store/         # Zustand stores
├── backend/           # NestJS
│   ├── src/
│   │   ├── auth/      # Modulo de autenticacao (JWT, Google OAuth)
│   │   ├── organizations/
│   │   ├── contracts/
│   │   ├── templates/
│   │   ├── notifications/
│   │   ├── billing/
│   │   ├── ai/        # Integracao GPT-4o + LangChain
│   │   ├── workers/   # Jobs BullMQ (OCR, AI, alertas)
│   │   └── websocket/ # NestJS Gateway
│   └── prisma/        # Schema e migrations
├── docs/              # Documentacao do projeto
└── tasks/             # Historias de usuario e contratos de API
```

## Fluxo de Dados Principal

```
Browser (Next.js)
    │
    ├── REST / HTTPS ──► NestJS API ──► PostgreSQL (RLS por org)
    │                         │
    │                         ├──► Redis (cache, sessoes, rate limit)
    │                         ├──► BullMQ workers ──► OpenAI GPT-4o
    │                         │                   ──► AWS S3 (upload)
    │                         │                   ──► AWS SES (email)
    │                         └──► Stripe (billing webhook)
    │
    └── WebSocket ──────► NestJS WS Gateway ──► eventos em tempo real
```

## Multi-tenancy

- Isolamento por `organizationId` em todas as tabelas sensíveis
- Row Level Security (RLS) habilitado no PostgreSQL
- O `organizationId` e extraido do JWT no middleware e injetado no contexto Prisma via `SET app.current_org_id`
- Nunca expor dados entre organizacoes diferentes

## Processamento Assincrono

Operacoes longas sao enfileiradas via BullMQ para nao bloquear a API:

| Job | Fila | Descricao |
|---|---|---|
| OCR | `contracts-ocr` | Extrai texto de PDF/DOCX via AWS Textract ou Tesseract |
| Analise de IA | `contracts-ai` | Chama GPT-4o para analise de risco |
| Alertas | `contract-alerts` | Cron diario para contratos vencendo em 30/15/7 dias |

O frontend recebe resultados via WebSocket (eventos `contract.ocr.completed`, `contract.analyzed`).
