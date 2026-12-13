---
id: "canon-contexia-service-operations-core-doctrine"
aliases: ["canon-contexia-service-operations-core-doctrine", "core-doctrine"]
type: "Knowledge"
namespace: "contexia-service-operations"
lifecycle_state: "candidate"
summary: "Compressed operational doctrine for Contexia Service Operations across Renta Natural lead escalation and monthly B2B Cierre Contable Continuo under Entidad A vs Entidad B."
confidence: 0.92
retrieval_class: "identity"
export_class: "internal"
verified_at: "2026-12-13"
verified_by: "operator-pending"
derived_from:
  - "[[escalation-criteria]]"
  - "[[lead-escalation-sop]]"
  - "[[cierre-contable-sop]]"
  - "[[2026-11-17-business-map]]"
edges:
  - target: "[[escalation-criteria]]"
    relation: "derived_from"
    confidence: 0.95
  - target: "[[lead-escalation-sop]]"
    relation: "derived_from"
    confidence: 0.95
  - target: "[[cierre-contable-sop]]"
    relation: "derived_from"
    confidence: 0.95
  - target: "[[2026-11-17-business-map]]"
    relation: "derived_from"
    confidence: 0.9
created: "2026-12-13"
---

# Core Doctrine: Contexia Service Operations

Contexia Service Operations governs the operational bridge between automated Entidad B
software/agents (Taty, Chatwoot, Supabase, n8n/Hermes) and regulated Entidad A accounting
execution (Tatiana Barbosa, registered JCC accountant). Every automation exists to remove
manual coordination bottlenecks without ever crossing regulatory authority boundaries.

## Foundational operational invariants

1. **Entidad A vs Entidad B boundary:** Automation prepares context, collects inputs,
   tracks timestamps, and notifies Tatiana. Automation never signs tax filings, never
   gives binding tax advice independently, and never acts in Tatiana's name without
   explicit approval.
2. **Human bottleneck elimination, not judgment replacement:**
   - In Renta Natural, Taty qualifies all 3 signals; automation bridges the final handoff to
     Tatiana so Juan David stops coordinating manually.
   - In B2B Cierre Contable Continuo, scheduled reminders (day 1 request, day 3 follow-up)
     and Chatwoot label tracking ensure Tatiana starts the Siigo close once all 6 client
     bank statements arrive.
3. **Deterministic state in Supabase, single source of truth:** Runtime states and
   timestamps live in `public.crm_leads`, `public.b2b_clients`, and `public.cierre_mensual`
   (`tools/supabase.md`). Knowledge nodes hold SOPs and criteria, never PII or financial ledgers.
4. **Idempotent outbound communication:** Every automated notification guards against
   duplicate sends (`escalation_sent_at IS NULL` for leads; `extracto_solicitado_at`,
   `recordatorio_enviado_at`, and `extracto_recibido_at` for monthly closes) and uses
   approved Meta HSM templates when outside the 24-hour WhatsApp window (`tools/chatwoot.md`).

## What belongs here vs runtime

- Here (`contexia-service-operations`): escalation signals, SOP steps, tool pointers, and
  non-sensitive active client roster (`support/client-list.md`).
- Runtime (`contexia` backend, n8n, Supabase): credentials, phone numbers, fees, live queue
  rows, and webhook secrets.

## Changelog

- 2026-12-13: Initial candidate doctrine authored during Phase A execution (pending operator verification).
