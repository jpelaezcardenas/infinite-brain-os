---
wave: 4
sprint: "swarms/Sprints/2026-11-19-lead-escalation-bridge/"
status: "pending_operator_approval"
external: true
requires_operator_approval: true
---

# Wave 4: Despliegue y Verificacion (Pending Operator Approval)

## Explicit Production Gate

Per `APPROVAL-RECEIPT.md`, production WhatsApp activation is HOLD until Juan David Pelaez
explicitly approves going live at execution time. Waves 1 to 3 and the inactive n8n
workflow (`automations/n8n/lead-escalation-bridge.json`) are complete and staged.

## Steps Upon Operator Approval

1. Confirm `public.private_config` has `tatiana_wa_phone` populated.
2. Apply additive SQL migration from `waves/wave-1-event-map.md` to add
   `escalation_sent_at timestamptz` on `public.crm_leads`.
3. Import `automations/n8n/lead-escalation-bridge.json` into n8n and bind credentials
   (`Supabase Service Key`, `Chatwoot API Token`).
4. Run 1 controlled dry-run check (`ESCALATION_DRY_RUN=true`) against staging/test lead,
   then flip `ESCALATION_DRY_RUN=false` and activate workflow.
5. Verify with 1 real lead transition (`LISTOS_CONTADORA`) that Tatiana receives the message
   within 2 minutes and `escalation_sent_at` is stamped.

## Rollback

Toggle workflow inactive in n8n (1 click). Zero change to Taty's qualification prompt.
