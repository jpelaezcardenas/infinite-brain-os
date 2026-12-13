# Synthesis: contexia-service-operations

This folder holds within-namespace synthesis and open operational questions that are
not yet promoted to canon.

## Current open operational items

1. **Candidate canon sign-off:** `canon/escalation-criteria.md` and `canon/core-doctrine.md`
   await Juan David's explicit review and promotion from `lifecycle_state: candidate` to
   `lifecycle_state: canon`.
2. **Bridge transport alignment:** Confirm whether Chatwoot WhatsApp dispatch to Tatiana
   uses direct session messages or an approved HSM template (`contexia_lead_listo_tatiana`)
   when more than 24 hours have passed since Tatiana's last message in Chatwoot.
3. **Database column parity:** `public.crm_leads` needs the additive `escalation_sent_at`
   column applied when Wave 4 of `lead-escalation-bridge` is approved for production.
