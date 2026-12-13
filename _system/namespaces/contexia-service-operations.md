---
id: namespace-contexia-service-operations
name: contexia-service-operations
purpose: "Operational SOPs, lead escalation criteria (the 3 qualification signals), monthly accounting close workflows, and active B2B client directory for Contexia Service Operations."
owner: the-operator
lifecycle_state: research
created: 2026-12-13
group: operations
retrieval_class: domain
export_class: internal
default_visibility: private
tags: [namespace, operations, contexia, sop, escalation, cierre-contable]
supersedes: null
profile: operating-library
v2_status: upgraded
canon_posture: full
freshness_posture: review-on-edit
archive_posture: none
expected_folders: [INDEX.md, canon, playbooks, support, synthesis]
brand_slug: contexia
party_slugs: ["tatiana-barbosa"]
notes: "Operational doctrine for Contexia's two primary human-in-the-loop service workflows: Renta Natural lead escalation (Taty to Tatiana Barbosa) and monthly B2B Cierre Contable Continuo. Uses operating-library profile with shared base surfaces and candidate canon pending operator verification."
---

# contexia-service-operations

## Summary

Operating Library namespace governing Contexia's live service delivery loops across
Entidad B (Contexia SAS automation: Taty, Chatwoot, Supabase, n8n/Hermes) and
Entidad A (Tatiana Barbosa, registered accountant).

## Defaults

| Field | Default |
|-------|---------|
| `lifecycle_state` on nodes | `research` |
| `retrieval_class` on nodes | `domain` |
| `export_class` on nodes | `internal` |

## Profile and folders

Profile: `operating-library` (Profile G), shared base surfaces.
Expected folders: `INDEX.md`, `canon/`, `playbooks/`, `support/`, `synthesis/`.

- `canon_posture: full`: `canon/README.md`, `canon/core-doctrine.md`,
  `canon/agent-load-order.md`, plus `canon/escalation-criteria.md`. Canon nodes are
  authored with `lifecycle_state: candidate` and `verified_by: operator-pending` until
  Juan David confirms them.
- `archive_posture: none`: active operating procedures live directly in `playbooks/`.

## Review posture

Freshness posture: `review-on-edit`. Re-verify with Tatiana Barbosa and Juan David whenever
escalation qualification rules, Meta HSM template names, or active B2B roster membership change.

## Use for

- Renta Natural lead qualification criteria (3 signals) and Taty-to-Tatiana escalation SOP
- B2B Cierre Contable Continuo 6-step monthly bank statement request, day 3 reminder, and completion alert SOP
- Non-sensitive active B2B retainer roster for close cycle execution

## Do not use for

- Storing client financial balances, bank account numbers, phone numbers, or tax filings (live in Supabase)
- Modifying Taty's qualification logic or Entidad A professional accounting rules
- Storing credentials or API tokens (referenced via `tools/chatwoot.md` and `tools/supabase.md`)
