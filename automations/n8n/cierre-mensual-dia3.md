---
id: "automation-cierre-mensual-dia3"
aliases: ["automation-cierre-mensual-dia3", "cierre-mensual-dia3"]
type: "Workflow"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Companion doc for the day 3 reminder n8n workflow targeting only B2B clients who have not delivered their monthly bank statement."
confidence: 0.94
retrieval_class: "domain"
export_class: "internal"
runtime: "deterministic"
definition_file: "automations/n8n/cierre-mensual-dia3.json"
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

# Workflow: Cierre Mensual Dia 3 (Recordatorio a No-Respondedores)

Scheduled n8n flow (`0 13 3 * *`, 08:00 AM Colombia) that queries `public.cierre_mensual`
strictly for clients where `status IN ('solicitado', 'pendiente')`, `extracto_recibido_at IS NULL`,
and `recordatorio_enviado_at IS NULL`. Dispatches `contexia_recordatorio_extracto` via
Chatwoot and timestamps `recordatorio_enviado_at` without changing `status`.

## Guardrails

- Ships with `"active": false` and `CIERRE_DRY_RUN` defaulting `"true"`.
- Requires approved Meta HSM template `contexia_recordatorio_extracto` and explicit
  Wave 5 operator approval before going live.
