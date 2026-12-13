---
id: "automation-cierre-mensual-dia1"
aliases: ["automation-cierre-mensual-dia1", "cierre-mensual-dia1"]
type: "Workflow"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Companion doc for the day 1 monthly B2B bank statement request n8n workflow (inactive until Wave 5 operator approval and Meta HSM approval)."
confidence: 0.94
retrieval_class: "domain"
export_class: "internal"
runtime: "deterministic"
definition_file: "automations/n8n/cierre-mensual-dia1.json"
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

# Workflow: Cierre Mensual Dia 1 (Solicitud Extracto)

Scheduled n8n flow (`0 13 1 * *`, 08:00 AM Colombia) that reads active B2B clients from
`public.b2b_clients`, upserts monthly tracking rows in `public.cierre_mensual`, dispatches
the `contexia_solicitud_extracto` HSM template via Chatwoot, and sets `status = 'solicitado'`.

## Guardrails

- Ships with `"active": false` and `CIERRE_DRY_RUN` defaulting `"true"`.
- Requires approved Meta HSM template `contexia_solicitud_extracto` and explicit Wave 5
  operator approval before going live.
