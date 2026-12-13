---
id: "lead-escalation-sop"
aliases: ["lead-escalation-sop", "sop-lead-escalation"]
type: "Procedure"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "End-to-end SOP for escalating a qualified Renta Natural lead from Taty to Tatiana Barbosa without manual coordination by Juan David."
confidence: 0.92
retrieval_class: "domain"
export_class: "internal"
edges:
  - target: "[[escalation-criteria]]"
    relation: "governed_by"
    confidence: 0.95
  - target: "[[canon-contexia-service-operations-core-doctrine]]"
    relation: "implements"
    confidence: 0.9
created: "2026-12-13"
---

# SOP: Escalada Autonoma de Leads (Taty a Tatiana)

## Trigger

Inbound WhatsApp message on Contexia line (+57 310 622 9289) handled by Taty results in a
Renta Natural lead confirming all 3 criteria in [[escalation-criteria]] and updating
`public.crm_leads.stage = 'LISTOS_CONTADORA'` (with `escalation_sent_at IS NULL`).

## Inputs

- Prospect record in `public.crm_leads` (`id`, `full_name`, `whatsapp_phone`, `last_message`,
  `lead_type`, `stage`, `canonical_lifecycle`).
- Destination accountant WhatsApp number (`tatiana_wa_phone` from `public.private_config`).
- Chatwoot API access via `tools/chatwoot.md` and Supabase via `tools/supabase.md`.

## Steps

1. **Taty qualifies prospect on WhatsApp:** Confirms the 3 signals (persona natural que
   declara renta, nocion de ingresos, intencion de avanzar) without modifying Taty's core
   prompt logic.
2. **State transition in Supabase:** `public.crm_leads` sets `stage = 'LISTOS_CONTADORA'`
   (projected from `canonical_lifecycle = 'Ready for service'`).
3. **Autonomous bridge detection:** The n8n bridge workflow (`automations/n8n/lead-escalation-bridge.json`)
   picks up leads where `stage = 'LISTOS_CONTADORA'` and `escalation_sent_at IS NULL`.
4. **Target number resolution:** Fetch `tatiana_wa_phone` from `public.private_config`
   via `tools/supabase.md` (never hardcode phone numbers in prompts or git).
5. **Send actionable WhatsApp alert to Tatiana:** Dispatch message via Chatwoot containing:
   prospect full name, WhatsApp number, summary of the 3 confirmed signals, and clear call
   to action to schedule the initial consultation.
6. **Audit timestamp writeback:** Patch `public.crm_leads.escalation_sent_at = now()` so
   no duplicate alert fires for the same lead.

## Escalation condition and guardrails

- If `tatiana_wa_phone` is missing, `whatsapp_phone` is malformed, or Chatwoot returns
  non-2xx, log the failure and escalate to Juan David instead of retrying blindly.
- The message to Tatiana is strictly informational and read-only; the agent never commits
  a calendar slot or legal fee on Tatiana's behalf.
- Production activation remains gated on explicit operator approval (Sprint
  `2026-11-19-lead-escalation-bridge`, Wave 4).
