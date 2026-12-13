---
wave: 1
sprint: "swarms/Sprints/2026-11-19-lead-escalation-bridge/"
status: "completed"
completed: "2026-12-13"
---

# Wave 1: Event Map (Supabase crm_leads + Chatwoot)

## Objective

Identify the exact table, column, and state transition that Taty and Contexia backend
use when a Renta Natural lead confirms all 3 qualification signals ("listo para Tatiana"),
and determine the cleanest non-prod webhook/polling integration path.

## Live Schema Discovery (Supabase `public.crm_leads`, verified 2026-12-13)

Key verified columns on `public.crm_leads`:

- `id` (uuid PK)
- `tenant_id` (uuid NOT NULL)
- `full_name` (text)
- `whatsapp_phone` (text)
- `email` (text)
- `stage` (text NOT NULL, default `'NUEVOS'`)
- `canonical_lifecycle` (text)
- `prior_stage` (text)
- `lifecycle_revision` (integer NOT NULL, default `1`)
- `lifecycle_review_required` (boolean NOT NULL, default `false`)
- `lifecycle_review_reason` (text)
- `source` (text, default `'whatsapp'`)
- `last_message` (text)
- `score` (integer, default `0`)
- `assigned_agent` (text, default `'taty'`)
- `lead_type` (text, e.g. `'RENTA_NATURAL'`)
- `created_at` (timestamptz)
- `updated_at` (timestamptz)

Observed live row counts in `public.crm_leads` on 2026-12-13:
- `NUEVOS`: 6
- `PROSPECTOS`: 3
- `LISTOS_CONTADORA`: 1

Canonical lifecycle mapping verified in `contexia/apps/backend/core/office_crm_lifecycle.py`:
- `CanonicalLifecycle.READY_FOR_SERVICE` (`"Ready for service"`) projects to
  `LegacyStage.LISTOS_CONTADORA` (`"LISTOS_CONTADORA"`).

## Gap Found and Additive Migration Draft

The target audit timestamp column `escalation_sent_at` does NOT exist yet on
`public.crm_leads`. Do NOT run DDL directly on production without operator approval.
When Wave 4 is approved, apply this idempotent migration first:

```sql
ALTER TABLE public.crm_leads
  ADD COLUMN IF NOT EXISTS escalation_sent_at timestamptz;

CREATE INDEX IF NOT EXISTS idx_crm_leads_escalation_pending
  ON public.crm_leads (stage, escalation_sent_at)
  WHERE stage = 'LISTOS_CONTADORA' AND escalation_sent_at IS NULL;
```

## Integration Channel Decision

Prefer Supabase detection (`stage = 'LISTOS_CONTADORA' AND escalation_sent_at IS NULL`)
via Supabase Database Webhook or n8n scheduled poll over local Chatwoot bridge polling,
because Supabase is authoritative in the cloud even when local desktop/WSL bridges sleep.
Outbound notification uses `public.private_config` (`key = 'tatiana_wa_phone'`) and
dispatches through Chatwoot WhatsApp API (`tools/chatwoot.md`).
