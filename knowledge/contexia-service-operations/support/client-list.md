---
id: "client-list"
aliases: ["client-list", "contexia-b2b-client-list"]
type: "Support"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Non-sensitive operational directory of the 6 active B2B monthly accounting close retainer clients served by Contexia and Tatiana Barbosa."
confidence: 0.92
retrieval_class: "domain"
export_class: "internal"
edges:
  - target: "[[cierre-contable-sop]]"
    relation: "supports"
    confidence: 0.95
  - target: "[[2026-11-17-business-map]]"
    relation: "derived_from"
    confidence: 0.9
created: "2026-12-13"
---

# Active B2B Retainer Clients (Operational Roster)

Operational list of the 6 active B2B retainer clients included in the monthly
[[cierre-contable-sop]] cycle. Per security policy, phone numbers, fees, bank details,
and tax ledgers remain strictly in `public.b2b_clients` inside Supabase ([[tool-supabase]]),
never committed to git.

| Client | Retention Posture (2026-11) | Primary Statement Channel | Assigned Flow |
|---|---|---|---|
| Medic | Active (9 months) | WhatsApp / Email | Cierre Mensual B2B |
| Repuestos Don Alvaro | Active (7 months) | WhatsApp / Email | Cierre Mensual B2B |
| Lavadero de Carros | Active (8 months) | WhatsApp / Email | Cierre Mensual B2B |
| Ferez | Active (6 months) | WhatsApp / Email | Cierre Mensual B2B |
| Variedades Carlos | Active (6 months) | WhatsApp / Email | Cierre Mensual B2B |
| Maderas y Maderas | Active (1 month) | WhatsApp / Email | Cierre Mensual B2B |

Total active close cohort: 6 B2B clients. Authoritative runtime filter:
`public.b2b_clients WHERE status = 'activo'`.
