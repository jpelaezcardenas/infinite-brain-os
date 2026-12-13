---
id: "tool-supabase"
aliases: ["tool-supabase", "supabase"]
type: "Tool"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Pointer node for Contexia Supabase PostgreSQL project hosting multi-tenant operational tables (crm_leads, b2b_clients, cierre_mensual, private_config) and the isolated gbrain vector schema."
confidence: 0.94
retrieval_class: "identity"
export_class: "internal"
tool_type: "database"
tool_status: "active"
contract_status: "pointer-only"
system_fit: "os-operational-tool"
departments: []
related_namespaces: ["contexia-service-operations"]
party_slugs: ["tatiana-barbosa"]
client_slug: null
brand_slug: "contexia"
secret_refs:
  - "secret://supabase-url"
  - "secret://supabase-service-key"
  - "secret://gbrain-database-url"
edges:
  - target: "[[cierre-contable-sop]]"
    relation: "used_by"
    confidence: 0.95
  - target: "[[lead-escalation-sop]]"
    relation: "used_by"
    confidence: 0.95
  - target: "[[tool-chatwoot]]"
    relation: "paired_with"
    confidence: 0.9
created: "2026-12-13"
---

# Tool: Supabase (Operational Store & GBrain Schema)

Pointer node for Contexia's Supabase PostgreSQL instance (`kpynymwghfwshvcvevxq`).
Supabase serves two strictly separated planes: operational client/CRM tables in
`public` (protected by Row Level Security) and GBrain's knowledge graph index in the
dedicated `gbrain` schema.

System fit class: `os-operational-tool`

## Key tables referenced by Service Operations

- `public.crm_leads`: Renta Natural and commercial lead funnel. Relevant columns:
  `id`, `tenant_id`, `full_name`, `whatsapp_phone`, `email`, `stage` (`NUEVOS`,
  `PROSPECTOS`, `POR_APROBAR`, `LISTOS_CONTADORA`), `canonical_lifecycle` (`New`,
  `Qualified`, `Proposal sent`, `Payment pending`, `Payment review`, `Ready for service`,
  `Lost`), `assigned_agent`, `lead_type`, `score`, `last_message`, `created_at`, `updated_at`.
  Pending additive column for autonomous bridge idempotency: `escalation_sent_at timestamptz`.
- `public.b2b_clients`: B2B monthly accounting retainer roster (6 active clients, phone
  stored without `+57` prefix).
- `public.cierre_mensual`: Monthly document collection state per `(client_id, mes)` with
  lifecycle `pendiente -> solicitado -> recibido -> en_cierre -> cerrado` and timestamps
  `extracto_solicitado_at`, `extracto_recibido_at`, `recordatorio_enviado_at`,
  `cierre_iniciado_at`, `cierre_completado_at`.
- `public.private_config`: Key/value runtime configuration including `tatiana_wa_phone`.
- `public.approval_queue` and `public.erp_journal_entries`: Shadow GL and HITL approvals.

## Auth and boundary

- REST access from n8n flows uses `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` (service
  role key stored in runtime secret store, never committed to git).
- GBrain connects via `GBRAIN_DATABASE_URL` targeting the `gbrain` schema only.
- Financial figures and PII stay in Supabase, never committed into git knowledge nodes.
- Classified `contract_status: pointer-only` because schema migrations belong to the
  backend/runtime repository (`contexia`).
