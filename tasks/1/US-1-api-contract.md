# API Contract — US-1

## Agentes necessarios
- backend: sim
- frontend: sim

---

## Endpoints

### POST /api/auth/register
- **Descricao:** Cria conta de usuario com email e senha. Tambem cria a primeira organizacao do usuario.
- **Body:** `{ name: string, email: string, password: string, organizationName: string }`
- **Resposta 201:** `{ user: { id: string, name: string, email: string }, organization: { id: string, name: string }, accessToken: string, refreshToken: string }`
- **Resposta 400:** `{ error: "Validation failed", details: { campo: "mensagem" } }`
- **Resposta 409:** `{ error: "Email already in use" }`

### POST /api/auth/login
- **Descricao:** Autentica usuario com email e senha. Retorna tokens JWT.
- **Body:** `{ email: string, password: string }`
- **Resposta 200:** `{ accessToken: string, refreshToken: string, user: { id: string, name: string, email: string }, organization: { id: string, name: string, role: string } }`
- **Resposta 401:** `{ error: "Invalid credentials" }`

### POST /api/auth/google
- **Descricao:** Autentica usuario via OAuth Google (SSO). Cria conta se nao existir.
- **Body:** `{ idToken: string }`
- **Resposta 200:** `{ accessToken: string, refreshToken: string, user: { id: string, name: string, email: string }, organization: { id: string, name: string, role: string } }`
- **Resposta 400:** `{ error: "Invalid Google token" }`

### POST /api/auth/refresh
- **Descricao:** Renova o accessToken usando o refreshToken.
- **Body:** `{ refreshToken: string }`
- **Resposta 200:** `{ accessToken: string, refreshToken: string }`
- **Resposta 401:** `{ error: "Invalid or expired refresh token" }`

### POST /api/auth/logout
- **Descricao:** Invalida o refreshToken do usuario.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** `{ refreshToken: string }`
- **Resposta 204:** (sem corpo)
- **Resposta 401:** `{ error: "Unauthorized" }`

---

### GET /api/organizations/me
- **Descricao:** Retorna os dados da organizacao do usuario autenticado no contexto atual (multi-tenant via header ou claim JWT).
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ id: string, name: string, plan: string, membersCount: number, createdAt: string }`
- **Resposta 401:** `{ error: "Unauthorized" }`

### PATCH /api/organizations/me
- **Descricao:** Atualiza nome ou configuracoes da organizacao.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** `{ name?: string }`
- **Resposta 200:** `{ id: string, name: string, plan: string }`
- **Resposta 403:** `{ error: "Insufficient permissions" }`

### GET /api/organizations/me/members
- **Descricao:** Lista membros da organizacao com seus roles.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ members: [{ id: string, name: string, email: string, role: string, joinedAt: string }] }`
- **Resposta 403:** `{ error: "Insufficient permissions" }`

### POST /api/organizations/me/invites
- **Descricao:** Envia convite por email para um novo membro com role definido.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** `{ email: string, role: "admin" | "member" | "viewer" }`
- **Resposta 201:** `{ inviteId: string, email: string, role: string, expiresAt: string }`
- **Resposta 400:** `{ error: "Validation failed" }`
- **Resposta 409:** `{ error: "User already a member" }`

### POST /api/invites/:inviteToken/accept
- **Descricao:** Aceita convite de organizacao. Usuario deve estar autenticado.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ organization: { id: string, name: string }, role: string }`
- **Resposta 400:** `{ error: "Invite expired or invalid" }`

### DELETE /api/organizations/me/members/:memberId
- **Descricao:** Remove membro da organizacao.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 204:** (sem corpo)
- **Resposta 403:** `{ error: "Insufficient permissions" }`
- **Resposta 404:** `{ error: "Member not found" }`

---

### GET /api/contracts
- **Descricao:** Lista contratos da organizacao com filtros e paginacao. Suporta filtros por status e busca por titulo.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Query:** `status?: "draft" | "active" | "expiring" | "expired" | "signed"`, `search?: string`, `page?: number`, `limit?: number`
- **Body:** N/A
- **Resposta 200:** `{ data: [{ id: string, title: string, status: string, parties: string[], expiresAt: string | null, createdAt: string, riskScore: number | null }], total: number, page: number, limit: number }`
- **Resposta 401:** `{ error: "Unauthorized" }`

### POST /api/contracts
- **Descricao:** Cria novo contrato (via editor WYSIWYG ou template). O contrato inicia com status "draft".
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** `{ title: string, content: string, templateId?: string, parties: [{ name: string, email: string, role: "signer" | "observer" }], expiresAt?: string }`
- **Resposta 201:** `{ id: string, title: string, status: "draft", version: number, createdAt: string }`
- **Resposta 400:** `{ error: "Validation failed", details: { campo: "mensagem" } }`

### GET /api/contracts/:id
- **Descricao:** Retorna detalhes completos de um contrato especifico.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ id: string, title: string, status: string, content: string, parties: [{ name: string, email: string, role: string, signedAt: string | null }], version: number, expiresAt: string | null, riskScore: number | null, riskSummary: string | null, createdAt: string, updatedAt: string }`
- **Resposta 404:** `{ error: "Contract not found" }`

### PATCH /api/contracts/:id
- **Descricao:** Atualiza contrato em rascunho. Cria nova versao automaticamente. Apenas contratos com status "draft" podem ser editados.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** `{ title?: string, content?: string, expiresAt?: string, parties?: [{ name: string, email: string, role: string }] }`
- **Resposta 200:** `{ id: string, title: string, version: number, updatedAt: string }`
- **Resposta 400:** `{ error: "Contract is not editable in current status" }`
- **Resposta 404:** `{ error: "Contract not found" }`

### DELETE /api/contracts/:id
- **Descricao:** Remove contrato com status "draft". Contratos ativos ou assinados nao podem ser deletados.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 204:** (sem corpo)
- **Resposta 400:** `{ error: "Only draft contracts can be deleted" }`
- **Resposta 404:** `{ error: "Contract not found" }`

---

### POST /api/contracts/upload
- **Descricao:** Faz upload de contrato PDF ou DOCX (max 10MB). Extrai texto via OCR e cria contrato com status "draft". Processamento assincrono via BullMQ; o frontend deve usar WebSocket ou polling para saber quando o OCR terminou.
- **Headers:** `Authorization: Bearer <accessToken>`, `Content-Type: multipart/form-data`
- **Body:** `{ file: File (PDF|DOCX, max 10MB), title?: string }`
- **Resposta 202:** `{ contractId: string, status: "processing", message: "OCR em andamento" }`
- **Resposta 400:** `{ error: "Invalid file type or size exceeded" }`

---

### POST /api/contracts/:id/analyze
- **Descricao:** Dispara analise de risco por IA (GPT-4o). Processamento assincrono via BullMQ. O cliente deve aguardar evento WebSocket "contract.analyzed" ou fazer polling em GET /api/contracts/:id. Resultado esperado em menos de 10 segundos.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 202:** `{ contractId: string, status: "analyzing", message: "Analise de risco iniciada" }`
- **Resposta 400:** `{ error: "Contract content is empty" }`
- **Resposta 404:** `{ error: "Contract not found" }`

---

### POST /api/contracts/:id/sign
- **Descricao:** Inicia processo de assinatura digital com validade juridica ICP-Brasil para os signatarios definidos no contrato.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ contractId: string, signers: [{ email: string, signatureRequestId: string, signUrl: string }] }`
- **Resposta 400:** `{ error: "Contract must be in active status to sign" }`
- **Resposta 404:** `{ error: "Contract not found" }`

### POST /api/contracts/:id/sign/complete
- **Descricao:** Webhook ou callback do servico de assinatura digital notificando conclusao. Atualiza status do contrato para "signed".
- **Body:** `{ signatureRequestId: string, signedAt: string, certificateInfo: { issuer: string, subject: string } }`
- **Resposta 200:** `{ contractId: string, status: "signed" }`
- **Resposta 400:** `{ error: "Invalid signature payload" }`

---

### GET /api/contracts/:id/versions
- **Descricao:** Lista historico de versoes de um contrato.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ versions: [{ version: number, changedBy: { id: string, name: string }, changedAt: string, diff: string | null }] }`
- **Resposta 404:** `{ error: "Contract not found" }`

### GET /api/contracts/:id/audit
- **Descricao:** Retorna trilha de auditoria completa do contrato (criacao, edicoes, analises, assinaturas, acessos).
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ auditLog: [{ event: string, actor: { id: string, name: string }, occurredAt: string, metadata: object }] }`
- **Resposta 404:** `{ error: "Contract not found" }`

---

### GET /api/templates
- **Descricao:** Lista templates de contrato disponiveis para a organizacao.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ templates: [{ id: string, name: string, category: string, description: string }] }`

### GET /api/templates/:id
- **Descricao:** Retorna conteudo de um template especifico.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ id: string, name: string, category: string, content: string }`
- **Resposta 404:** `{ error: "Template not found" }`

---

### GET /api/dashboard
- **Descricao:** Retorna metricas consolidadas para o dashboard: contagem de contratos por status, alertas de vencimento proximos.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ active: number, expiring: number, expired: number, draft: number, signed: number, expiringContracts: [{ id: string, title: string, expiresAt: string, daysLeft: number }] }`
- **Resposta 401:** `{ error: "Unauthorized" }`

---

### GET /api/notifications
- **Descricao:** Lista notificacoes in-app do usuario autenticado (paginadas).
- **Headers:** `Authorization: Bearer <accessToken>`
- **Query:** `page?: number`, `limit?: number`, `unreadOnly?: boolean`
- **Body:** N/A
- **Resposta 200:** `{ notifications: [{ id: string, type: string, message: string, contractId: string | null, read: boolean, createdAt: string }], unreadCount: number }`

### PATCH /api/notifications/:id/read
- **Descricao:** Marca notificacao especifica como lida.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ id: string, read: true }`
- **Resposta 404:** `{ error: "Notification not found" }`

### PATCH /api/notifications/read-all
- **Descricao:** Marca todas as notificacoes do usuario como lidas.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ updated: number }`

---

### GET /api/billing/plans
- **Descricao:** Lista planos disponiveis com precos e limites de uso.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ plans: [{ id: string, name: string, price: number, currency: string, interval: "month" | "year", limits: { contracts: number, members: number, storageGb: number } }] }`

### POST /api/billing/subscribe
- **Descricao:** Cria ou atualiza assinatura no Stripe para o plano escolhido. Retorna URL de checkout Stripe.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** `{ planId: string }`
- **Resposta 200:** `{ checkoutUrl: string, sessionId: string }`
- **Resposta 400:** `{ error: "Invalid plan" }`

### GET /api/billing/subscription
- **Descricao:** Retorna status atual da assinatura da organizacao.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ plan: string, status: "active" | "past_due" | "canceled" | "trialing", currentPeriodEnd: string, cancelAtPeriodEnd: boolean }`

### POST /api/billing/cancel
- **Descricao:** Cancela assinatura ao final do periodo atual.
- **Headers:** `Authorization: Bearer <accessToken>`
- **Body:** N/A
- **Resposta 200:** `{ status: "canceled", cancelAtPeriodEnd: true, currentPeriodEnd: string }`
- **Resposta 400:** `{ error: "No active subscription" }`

### POST /api/billing/webhook
- **Descricao:** Webhook do Stripe para eventos de pagamento (invoice.paid, invoice.payment_failed, customer.subscription.deleted, etc.). Deve ser autenticado via Stripe-Signature header.
- **Headers:** `Stripe-Signature: <stripe-sig>`
- **Body:** (payload raw do Stripe)
- **Resposta 200:** `{ received: true }`
- **Resposta 400:** `{ error: "Invalid webhook signature" }`

---

## WebSocket Events

### Conexao
- **URL:** `wss://api.contractiq.com/ws`
- **Autenticacao:** Query param `?token=<accessToken>` ou header na abertura da conexao

### Eventos emitidos pelo servidor ao cliente
| Evento | Payload | Descricao |
|---|---|---|
| `contract.ocr.completed` | `{ contractId, status: "draft" }` | OCR finalizado, contrato disponivel para edicao |
| `contract.ocr.failed` | `{ contractId, error: string }` | Falha no processamento OCR |
| `contract.analyzed` | `{ contractId, riskScore: number, riskSummary: string }` | Analise de risco IA concluida |
| `contract.signed` | `{ contractId, signedAt: string }` | Assinatura digital concluida |
| `notification.new` | `{ id, type, message, contractId }` | Nova notificacao in-app |

---

## Dados em memoria (Redis)

| Chave | Tipo | Descricao |
|---|---|---|
| `session:<userId>:<refreshTokenHash>` | string | Refresh token valido para invalidacao no logout |
| `invite:<inviteToken>` | hash | Dados do convite pendente com TTL de 7 dias |
| `rate_limit:<ip>:<endpoint>` | counter | Rate limiting por IP |
| `ws:online:<userId>` | string | Controle de conexao WebSocket ativa |

## Estrutura de dados principais (PostgreSQL)

```
Organization { id, name, plan, stripeCustomerId, createdAt }
User { id, name, email, passwordHash, googleId?, createdAt }
OrganizationMember { organizationId, userId, role, joinedAt }  -- RLS por organizationId
Contract { id, organizationId, title, content, status, version, riskScore, riskSummary, expiresAt, createdAt, updatedAt }  -- RLS por organizationId
ContractVersion { id, contractId, version, content, changedBy, changedAt }
ContractParty { id, contractId, name, email, role, signedAt }
AuditLog { id, contractId, event, actorId, occurredAt, metadata }
Template { id, organizationId?, name, category, content, isGlobal }
Notification { id, userId, type, message, contractId?, read, createdAt }
Invite { id, organizationId, email, role, token, expiresAt, acceptedAt? }
Subscription { id, organizationId, stripeSubscriptionId, planId, status, currentPeriodEnd, cancelAtPeriodEnd }
```

## Observacoes

1. **Multi-tenancy via RLS:** Todas as tabelas com dado por organizacao (Contract, ContractVersion, AuditLog, etc.) devem ter Row Level Security habilitado no PostgreSQL. O contexto da organizacao e injetado automaticamente via JWT no middleware de autenticacao do NestJS.

2. **Processamento assincrono:** Upload de arquivo (OCR) e analise de IA sao operacoes potencialmente lentas e devem ser enfileiradas via BullMQ. A resposta HTTP retorna 202 imediatamente. O cliente recebe o resultado via WebSocket.

3. **Autorizacao por roles:** `admin` pode gerenciar membros, plano e configuracoes. `member` pode criar e editar contratos. `viewer` possui acesso somente leitura. Todas as rotas de escrita devem validar o role via guard NestJS.

4. **Versionamento de contratos:** Cada edicao de um contrato em status "draft" gera um registro em ContractVersion. Contratos com status "active" ou "signed" nao podem ser editados diretamente.

5. **Stripe Webhook:** A rota `/api/billing/webhook` deve receber o body raw (sem parse JSON pelo NestJS) para validar a assinatura HMAC do Stripe.

6. **Alertas de vencimento:** Um job BullMQ agendado (cron diario) verifica contratos com `expiresAt` nos proximos 30, 15 e 7 dias e dispara emails via SES e notificacoes in-app.

7. **Upload de arquivos:** Arquivos PDF/DOCX sao armazenados no S3. O campo `content` do contrato e o texto extraido pelo OCR. O arquivo original fica disponivel para download direto via URL assinada do S3.

8. **Rate limiting:** Endpoints de autenticacao e analise de IA devem ter rate limiting mais restritivo (ex: 10 req/min por IP para auth, 5 req/min por organizacao para analise de IA).
