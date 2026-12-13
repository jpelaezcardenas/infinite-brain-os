---
id: "2026-11-17-business-map"
type: "Output"
namespace: "intake"
lifecycle_state: "research"
summary: "First-run business map for Contexia. Produced via /onboard-business interview with Juan David Pelaez, 2026-11-16/17."
confidence: 0.9
retrieval_class: "context"
export_class: "internal"
created: "2026-11-17"
---

# Business Map: Contexia

**Date:** 2026-11-17
**Source:** /onboard-business interview with Juan David Pelaez
**Mode:** First run (no prior map existed)

---

## Identity

**Name:** Contexia
**Positioning:** GPS Financiero para PyMEs colombianas
**Legal structure:** Two entities. Entidad B: empresa TIC (Juan David). Entidad A: practica contable regulada independiente (Tatiana Barbosa, contadora titulada). Entidad A firma estados financieros y declaraciones; Entidad B no.

---

## Service Lines

### Renta Natural
Personal tax declaration for natural persons.
- Price: desde $350k COP
- Channel: WhatsApp inbound
- Funnel: ~3 leads/month. Current: 5 Nuevos | 3 Prospectos | 1 Listo para Tatiana
- Total pipeline in 3 months: 9 leads

### Retainer B2B
Continuous monthly accounting service for small businesses.
- 6 active clients, MRR ~$5.5M COP
- Price range: $600k-$2M COP per month
- 3 inactive clients (exited May-Aug 2026)

| Client | Monthly fee | Months active |
|---|---|---|
| Medic | $2,000,000 | 9 |
| Repuestos Don Alvaro | $1,200,000 | 7 |
| Maderas y Maderas | $1,200,000 | 1 |
| Ferez | $890,000 | 6 |
| Variedades Carlos | $890,000 | 6 |
| Lavadero de Carros | $600,000 | 8 |

---

## Team (3 actors)

**Juan David Pelaez** (the operator): founder, CTO, Entidad B. Handles product, technology, sales, operations, and overall vision. Supervises Taty and decides escalation of leads manually today.

**Tatiana Barbosa**: registered accountant, Entidad A (not an employee of Contexia). Reviews, decides, and signs what the law requires. Executes professional service: Renta Natural consultations, monthly accounting close for all 6 retainer clients. Does not handle WhatsApp directly with leads.

**Taty**: AI agent already in production. WhatsApp number +57 310 622 9289. Receives leads, qualifies intent, offers the right service (Renta Natural or B2B retainer), marks leads "listo para Tatiana" when 3 signals are confirmed, delivers accounting close summaries to clients via voice on mobile PWA. Connected to: Railway (backend), Supabase (client financial data), Meta Cloud API + Chatwoot (WhatsApp), Hermes (automation).

---

## Key Workflows

### 1. Lead Qualification (Renta Natural)
Trigger: inbound WhatsApp message
1. Taty receives lead and starts qualification conversation
2. Taty confirms 3 signals: (a) persona natural que necesita declarar renta, (b) tiene nocion de sus ingresos del ano, (c) quiere avanzar con el servicio
3. Taty marks lead "listo"
4. Juan David manually coordinates with Tatiana for initial consultation
Gap: step 4 is manual. Juan David is the bottleneck.

### 2. Cierre Contable Continuo (monthly, 6 clients)
Trigger: day 1-3 of each month (bank statements and DIAN invoices available)
1. Tatiana sends WhatsApp to each client requesting extracto bancario del mes
2. Client sends PDF/photo via WhatsApp or email (most via WhatsApp, some email)
3. Tatiana loads in Siigo, reconciles cuenta 1110 Bancos
4. Reviews monthly obligations: IVA, retencion en la fuente
5. Generates financial statements: balance general, estado de resultados
6. Delivers monthly summary to client via WhatsApp chat + Taty voice on mobile PWA
Gap: step 1-2 is 6 manual conversations happening simultaneously. Clients are slow. Tatiana chases them. Time per client not measured.

---

## Infrastructure

| System | Role | Notes |
|---|---|---|
| Railway | Backend hosting | Active |
| Supabase | Client financial data, state | Active |
| Meta Cloud API + Chatwoot | WhatsApp delivery | Active. Chatwoot is the conversation layer. |
| Hermes | Automation | Active. Some flows already running. |
| Siigo | Accounting software | Active. API is read-only. Partner registration pending. |
| Google Drive | Client document folder | Exists. Not fully adopted by clients. |
| Tatiana's email | Receives client invoices | Active. Juan David does not have access yet. |
| Mobile PWA | Client-facing app | Taty delivers voice summaries here. |

---

## Pain Points

1. **Lead escalation is manual:** "yo (Juan David) lo coordino con Tatiana." Taty already has the 3-signal logic. The gap is the final coordination step.
2. **Extracto follow-up is manual:** "Tatiana tiene que perseguirlo. Con 6 clientes, eso es 6 conversaciones de seguimiento cada mes al mismo tiempo."
3. **Document collection is fragmented:** WhatsApp, email, Drive. No consistent channel. Siigo API blocked on partner registration.

---

## Operator Priorities (stated)

> "El trabajo que mas quiero automatizar es la calificacion y seguimiento de leads entrantes por WhatsApp con Taty y tambien el cierre continuo contable."

Both priorities are well-defined, infrastructure already exists, and the gaps are specific.

---

## What Was Not Measured

- Time per client per accounting close cycle (Tatiana has not tracked this)
- Conversion rate from lead to paid Renta Natural client
- Churn predictors for B2B retainers

---

## Interview metadata

Interview phases: 1 (team/product), 2 (operations/volume), 3 (tools/data), 4 (goals/constraints)
Questions asked: 4
Session: sessions/active/2026-11-16-onboard-contexia-business.md
