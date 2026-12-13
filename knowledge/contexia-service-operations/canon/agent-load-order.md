# Agent Load Order: contexia-service-operations

Navigational load sequence when entering `contexia-service-operations`.

## Always load first

Read `canon/core-doctrine.md` first to ground on the two Contexia service loops,
the Entidad A vs Entidad B boundary, and the rule that agents never override human
accounting judgment.

## By query class

1. **Renta Natural lead qualification or escalation ("cual es el criterio de escalada de un lead?")**:
   Load `canon/escalation-criteria.md`, then `playbooks/lead-escalation-sop.md`.
2. **Monthly B2B accounting close or day 1 / day 3 bank statement reminders ("que pasa el dia 3 si un cliente no responde?")**:
   Load `playbooks/cierre-contable-sop.md`, then `support/client-list.md`.
3. **Database schema, Chatwoot labels, or n8n workflow triggers**:
   Load `tools/supabase.md` and `tools/chatwoot.md`.

## What to skip on first load

Skip `support/client-list.md` for pure lead-escalation questions, and skip
`canon/escalation-criteria.md` when diagnosing B2B bank-statement reminder flows.
