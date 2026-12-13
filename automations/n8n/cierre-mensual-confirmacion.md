---
id: "automation-cierre-mensual-confirmacion"
aliases: ["automation-cierre-mensual-confirmacion", "cierre-mensual-confirmacion"]
type: "Workflow"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Companion doc for the Chatwoot label webhook that marks cierre_mensual rows as recibido and notifies Tatiana when all 6 B2B statements have arrived."
confidence: 0.94
retrieval_class: "domain"
export_class: "internal"
runtime: "deterministic"
definition_file: "automations/n8n/cierre-mensual-confirmacion.json"
edges:
  - target: "[[cierre-contable-sop]]"
    relation: "implements"
    confidence: 0.95
  - target: "[[tool-supabase]]"
    relation: "uses"
    confidence: 0.95
  - target: "[[tool-chatwoot]]"
    relation: "uses"
    confidence: 0.95
created: "2026-12-13"
---

# Workflow: Cierre Mensual Confirmacion (Label Chatwoot)

Webhook workflow (`POST /cierre-extracto-confirmacion`) listening for Chatwoot
`conversation_label_created` events with label `extracto-recibido`. Updates
`public.cierre_mensual` to `status = 'recibido'` (`extracto_recibido_at = now()`)
and notifies Tatiana Barbosa via WhatsApp when pending count for the month reaches zero.

## Guardrails

- Ships with `"active": false` and `CIERRE_DRY_RUN` defaulting `"true"`.
- Requires `CHATWOOT_WEBHOOK_SECRET`, Chatwoot label `extracto-recibido`, `tatiana_wa_phone`
  in `private_config`, and explicit Wave 5 operator approval before activation.
