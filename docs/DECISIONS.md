# Architecture Decisions — ContractIQ

## ADR-001: Multi-tenancy via Row Level Security (RLS) no PostgreSQL

**Contexto:** A plataforma e multi-tenant B2B; cada organizacao deve ter seus dados completamente isolados.

**Decisao:** Usar RLS nativo do PostgreSQL em vez de filtros na camada de aplicacao ou banco de dados separados por tenant.

**Justificativa:** RLS garante isolamento a nivel de banco, eliminando risco de vazamento por bug de aplicacao. E compativel com Prisma via `SET app.current_org_id` por transacao. Custo operacional menor que databases separados no MVP.

**Consequencias:** Toda migration deve incluir politica RLS nas tabelas de dominio. Testes de integracao devem verificar explicitamente o isolamento.

---

## ADR-002: Processamento assincrono para OCR e analise de IA

**Contexto:** Upload e OCR de PDFs e analise GPT-4o podem demorar varios segundos, bloqueando o request HTTP.

**Decisao:** Endpoints de upload e analise retornam 202 imediatamente. O trabalho pesado e enfileirado no BullMQ com Redis. O resultado e entregue via WebSocket ao cliente.

**Justificativa:** Evita timeout de HTTP, melhora UX com feedback em tempo real, permite retry em caso de falha no worker sem impactar o cliente.

**Consequencias:** O frontend deve abrir conexao WebSocket apos disparar upload ou analise. Jobs devem ter retry com backoff exponencial.

---

## ADR-003: JWT com accessToken curto + refreshToken no Redis

**Contexto:** Precisa de autenticacao stateless mas com capacidade de revogar sessoes (logout, comprometimento de conta).

**Decisao:** `accessToken` JWT com TTL de 15 minutos. `refreshToken` opaco armazenado no Redis com TTL de 7 dias. Logout invalida o refreshToken no Redis.

**Justificativa:** Balance entre stateless (accessToken) e capacidade de revogacao (refreshToken no Redis). Evita manter lista de tokens revogados de accessToken (curta duracao mitiga o risco).

**Consequencias:** Frontend deve implementar refresh silencioso antes do accessToken expirar.

---

## ADR-004: Armazenamento de arquivos no S3 com URL assinada

**Contexto:** Contratos PDF/DOCX originais precisam ser armazenados de forma segura e acessiveis por organizacao.

**Decisao:** Arquivos armazenados no AWS S3 com path `/{organizationId}/{contractId}/{filename}`. Download via URL pre-assinada com TTL de 1 hora.

**Justificativa:** S3 e escalavel e duravel. Path com organizationId garante namespace por tenant. URL assinada evita exposicao publica dos arquivos.

**Consequencias:** Nunca expor URL permanente do S3. Gerar URL assinada sob demanda via endpoint dedicado.

---

## ADR-005: Webhook Stripe com body raw

**Contexto:** Stripe requer que o body do webhook seja recebido sem parse para validar a assinatura HMAC.

**Decisao:** A rota `/api/billing/webhook` usa middleware customizado no NestJS que exclui o body parser global para essa rota especifica.

**Justificativa:** Requisito tecnico do Stripe SDK; body parseado invalida a verificacao de assinatura.

**Consequencias:** Deve ser documentado claramente no modulo de billing para evitar regressao futura.

---

## ADR-006: Editor WYSIWYG e templates no MVP

**Contexto:** A historia requer editor de contratos com library de templates.

**Decisao:** Usar editor rich-text (ex: TipTap ou Quill) no frontend. Templates sao registros na tabela `Template` podendo ser globais (da plataforma) ou por organizacao.

**Justificativa:** TipTap e compativel com React/Next.js e exporta conteudo em formato JSON/HTML. Templates no banco evitam hardcode e permitem customizacao futura por tenant.

**Consequencias:** O campo `content` do contrato armazena HTML ou JSON do editor. OCR popula esse campo com texto extraido do PDF/DOCX.
