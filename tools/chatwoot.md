---
id: "tool-chatwoot"
aliases: ["tool-chatwoot", "chatwoot"]
type: "Tool"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Pointer node for Chatwoot WhatsApp Business conversation orchestration, labels, webhooks, and HSM templates used by Taty and Contexia operations."
confidence: 0.92
retrieval_class: "identity"
export_class: "internal"
tool_type: "api"
tool_status: "active"
contract_status: "pointer-only"
system_fit: "os-operational-tool"
departments: []
related_namespaces: ["contexia-service-operations"]
party_slugs: ["tatiana-barbosa"]
client_slug: null
brand_slug: "contexia"
secret_refs:
  - "secret://chatwoot-api-token"
  - "secret://chatwoot-webhook-secret"
edges:
  - target: "[[cierre-contable-sop]]"
    relation: "used_by"
    confidence: 0.95
  - target: "[[lead-escalation-sop]]"
    relation: "used_by"
    confidence: 0.95
  - target: "[[tool-supabase]]"
    relation: "paired_with"
    confidence: 0.9
created: "2026-12-13"
---

# Tool: Chatwoot (WhatsApp Conversation Layer)

Pointer node for Contexia's Chatwoot instance, which mediates WhatsApp Business
conversations through Meta Cloud API (+57 310 622 9289, inbox `Taty Contadora Amiga 24/7`),
conversation labels, and webhook triggers.

System fit class: `os-operational-tool`

## Interface contract

- Contact lookup and creation:
  - `GET {CHATWOOT_URL}/api/v1/accounts/{CHATWOOT_ACCOUNT_ID}/contacts/search?q=57{phone}`
  - `POST {CHATWOOT_URL}/api/v1/accounts/{CHATWOOT_ACCOUNT_ID}/contacts`
- Outbound conversation and message dispatch:
  - `POST {CHATWOOT_URL}/api/v1/accounts/{CHATWOOT_ACCOUNT_ID}/conversations`
  - `POST {CHATWOOT_URL}/api/v1/accounts/{CHATWOOT_ACCOUNT_ID}/conversations/{conversation_id}/messages`
- Inbound webhook event for close confirmation:
  - Event: `conversation_label_created`
  - Target label: `extracto-recibido`
- Meta HSM templates required for outside-24h-window B2B follow-up:
  - `contexia_solicitud_extracto` (day 1 bank statement request)
  - `contexia_recordatorio_extracto` (day 3 reminder to non-responders)
  - `contexia_lead_listo_tatiana` (optional template fallback for Tatiana lead escalation)

## Ownership and boundary

- Owned by: Contexia Service Operations (`contexia-service-operations`), executed by Taty
  and n8n deterministic workflows with Tatiana Barbosa handling conversation labels.
- Auth boundary: `CHATWOOT_API_TOKEN`, `CHATWOOT_WEBHOOK_SECRET`, `CHATWOOT_URL`,
  `CHATWOOT_ACCOUNT_ID`, and `CHATWOOT_WHATSAPP_INBOX_ID` stay in n8n Credentials and
  runtime environment variables, never in git.
- Classified `contract_status: pointer-only` because exact payloads live inside the
  versioned n8n workflows under `automations/n8n/` and the operational backend repo.
- Outbound production dispatches require explicit operator approval before activation.
