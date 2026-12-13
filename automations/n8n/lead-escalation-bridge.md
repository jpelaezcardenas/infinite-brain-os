---
id: "automation-lead-escalation-bridge"
aliases: ["automation-lead-escalation-bridge", "lead-escalation-bridge"]
type: "Workflow"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Companion note for the inactive/dry-run-first n8n lead escalation bridge from Taty (crm_leads LISTOS_CONTADORA) to Tatiana Barbosa."
confidence: 0.92
retrieval_class: "domain"
export_class: "internal"
runtime: "deterministic"
definition_file: "automations/n8n/lead-escalation-bridge.json"
edges:
  - target: "[[lead-escalation-sop]]"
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

# Workflow: Lead Escalation Bridge (Taty to Tatiana)

Deterministic n8n workflow that polls `public.crm_leads` for Renta Natural prospects
in stage `LISTOS_CONTADORA` with `escalation_sent_at IS NULL`, fetches `tatiana_wa_phone`
from `public.private_config`, notifies Tatiana Barbosa via Chatwoot WhatsApp, and
stamps `escalation_sent_at`.

## Guardrails

- Ships with `"active": false` and `ESCALATION_DRY_RUN` defaulting `"true"`.
- Requires explicit operator approval (Wave 4 of `2026-11-19-lead-escalation-bridge`)
  and the additive `escalation_sent_at` migration on `public.crm_leads` before live activation.
- Never modifies Taty's qualification logic and never commits or acts on Tatiana's behalf.
