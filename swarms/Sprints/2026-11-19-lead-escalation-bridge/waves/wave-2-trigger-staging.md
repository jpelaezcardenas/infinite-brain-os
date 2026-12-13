---
wave: 2
sprint: "swarms/Sprints/2026-11-19-lead-escalation-bridge/"
status: "completed"
completed: "2026-12-13"
---

# Wave 2: Trigger / Workflow (Staging-Safe Draft)

## Deliverable

Created deterministic n8n workflow definition and companion documentation:
- Definition JSON: `automations/n8n/lead-escalation-bridge.json`
- Companion doc: `automations/n8n/lead-escalation-bridge.md`

## Architecture and Guards

1. **Schedule / Trigger:** Runs every 2 minutes in active runtime (or triggered by
   Supabase DB webhook on `public.crm_leads` UPDATE), plus manual trigger for dry-run.
2. **Idempotency query:** Fetches ONLY rows where
   `stage=eq.LISTOS_CONTADORA&escalation_sent_at=is.null`.
3. **Dry-run guardrail (`DRY_RUN` defaulting `true`):** Until Wave 4 operator approval,
   the Code node formats the WhatsApp payload for Tatiana and short-circuits before
   calling Chatwoot or writing production timestamps unless `ESCALATION_DRY_RUN === "false"`.
4. **Accountant contact resolution:** Reads `tatiana_wa_phone` from `public.private_config`
   via `SUPABASE_URL` + `SUPABASE_SERVICE_KEY`.
5. **Audit writeback:** Patches `escalation_sent_at = now()` on `public.crm_leads` only
   after Chatwoot returns HTTP 2xx in live mode.

## Pre-Production Verification Status

- Validated JSON structure with `python3 -m json.tool` via `_system/validate.sh`.
- Pending Wave 4 operator approval: apply additive `escalation_sent_at` migration to
  Supabase and test once against a staging phone/test lead before switching `ESCALATION_DRY_RUN=false`.
