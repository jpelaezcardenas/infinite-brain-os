# contexia-service-operations

Operational SOPs, lead escalation doctrine, and monthly accounting close playbooks for
Contexia's two live human-in-the-loop service loops: Renta Natural qualification (Taty
to Tatiana Barbosa) and B2B Cierre Contable Continuo (6 monthly retainer clients).

## Profile

`operating-library`. This namespace documents recurring operational procedures, escalation
triggers, and system-to-human handoffs across Entidad B (Contexia SAS software and
agents) and Entidad A (Tatiana Barbosa, registered accountant JCC). Live client ledgers,
phone numbers, and financial balances never live here; they stay in Supabase via
`tools/supabase.md`.

## Load first

1. [[contexia-service-operations/canon/agent-load-order]]: load sequence by operational
   query class.
2. [[canon-contexia-service-operations-core-doctrine]]: compressed operational doctrine
   covering both service loops and the Entidad A/B boundary (currently `candidate` pending
   operator confirmation).
3. [[contexia-service-operations/canon/README]]: canon posture and operator review gate.

Top operational nodes after canon:

- [[escalation-criteria]]: exact 3 signals that qualify a Renta Natural lead for Tatiana.
- [[lead-escalation-sop]]: end-to-end WhatsApp-to-Tatiana handoff SOP (`crm_leads` trigger).
- [[cierre-contable-sop]]: 6-step monthly bank statement collection and Siigo close SOP.

## Query classes

- **Lead escalation criteria ("cual es el criterio de escalada de un lead?")**:
  load [[escalation-criteria]] and [[lead-escalation-sop]].
- **Monthly accounting close and day 3 reminder ("que pasa el dia 3 si un cliente no responde?")**:
  load [[cierre-contable-sop]] and `support/client-list.md`.
- **Chatwoot or Supabase contract details**:
  load `tools/chatwoot.md` and `tools/supabase.md`.
- **Active B2B client scope without PII**:
  load `support/client-list.md`.

## Stable vs stateful

Stable (changes only on explicit process revision, `review-on-edit`): the 3 qualification
signals, Entidad A/B signature boundary, 6-step close sequence, and idempotency rules
(`escalation_sent_at IS NULL`, `recordatorio_enviado_at IS NULL`).

Stateful (changes as clients or templates evolve): active B2B roster membership in
`support/client-list.md` (currently 6 clients) and Meta HSM template approval status in
`tools/chatwoot.md`. Live per-month timestamps reside strictly in Supabase `cierre_mensual`.

## Open disputes

Track any unresolved workflow threshold or fallback channel choice in `synthesis/README.md`
(for example: in-window WhatsApp vs Meta HSM fallback when messaging Tatiana Barbosa, and
canonical vs legacy stage sync in `public.crm_leads`).

## What this namespace drives

- Eliminates Juan David as manual coordination bottleneck on qualified Renta Natural leads.
- Eliminates Tatiana manually chasing 6 B2B clients at the start of every month for bank statements.
- Keeps `projects/contexia-lead-escalation/PLAN.md` and `projects/contexia-cierre-documental/PLAN.md`
  grounded in a single audited operational source of truth.

## Archive and provenance

Operational origin traces to `intake/processed/2026-11-17-business-map.md`, Sprint charters
under `swarms/Sprints/2026-11-19-lead-escalation-bridge/` and
`swarms/Sprints/2026-11-19-cierre-documental-auto/`, and live Supabase inspection on 2026-12-13.

## Common misreadings

- Treating `support/client-list.md` as authoritative over `public.b2b_clients`. Supabase is
  always runtime truth; `support/client-list.md` holds non-sensitive operational reference only.
- Assuming Entidad B agents (Taty or n8n workflows) can sign declarations or act on
  Tatiana's behalf. Agents prepare context and escalate; Tatiana (Entidad A) decides and signs.
- Modifying Taty's qualification logic during escalation bridge work. The bridge only triggers
  notification once a lead reaches `LISTOS_CONTADORA`.

## Map

```text
knowledge/contexia-service-operations/
  INDEX.md                         # Retrieval router (this file)
  canon/
    README.md                      # Canon governance note (navigational)
    agent-load-order.md            # Query-class load sequence (navigational)
    core-doctrine.md               # Compressed operational doctrine (candidate)
    escalation-criteria.md         # 3 Renta Natural qualification signals (candidate)
  playbooks/
    lead-escalation-sop.md         # Taty to Tatiana lead escalation SOP
    cierre-contable-sop.md         # 6-step monthly accounting close SOP
  support/
    client-list.md                 # 6 active B2B clients (non-sensitive operational list)
  synthesis/
    README.md                      # Open questions and workflow notes (navigational)
```
