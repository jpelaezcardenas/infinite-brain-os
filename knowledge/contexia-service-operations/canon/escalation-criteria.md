---
id: "escalation-criteria"
aliases: ["escalation-criteria", "canon-contexia-escalation-criteria"]
type: "Knowledge"
namespace: "contexia-service-operations"
lifecycle_state: "candidate"
summary: "The 3 mandatory qualification signals for Renta Natural leads and the exact Supabase crm_leads condition that triggers escalation from Taty to Tatiana Barbosa."
confidence: 0.95
retrieval_class: "identity"
export_class: "internal"
verified_at: "2026-12-13"
verified_by: "operator-pending"
derived_from:
  - "[[2026-11-17-business-map]]"
edges:
  - target: "[[2026-11-17-business-map]]"
    relation: "derived_from"
    confidence: 0.95
  - target: "[[lead-escalation-sop]]"
    relation: "governs"
    confidence: 0.95
created: "2026-12-13"
---

# Criterios de Escalada de Leads (Renta Natural)

A Renta Natural prospect handled by Taty on WhatsApp (+57 310 622 9289) qualifies for
escalation to Tatiana Barbosa (Entidad A) ONLY when all 3 qualification signals are
confirmed in conversation.

## Las 3 senales obligatorias de calificacion

1. **Es persona natural que necesita declarar renta:** Confirmado que la consulta es para
   impuesto sobre la renta de persona natural en Colombia (linea B2C, desde $350,000 COP).
2. **Tiene nocion de sus ingresos del ano:** El prospecto conoce o estima sus ingresos,
   consignaciones o patrimonio del periodo gravable para poder cotizar y preparar la cita.
3. **Quiere avanzar con el servicio:** Expresa intencion clara de contratar o agendar la
   consulta inicial con la contadora.

## Condicion tecnica en Supabase (`public.crm_leads`)

- Tabla autoritativa: `public.crm_leads` (verificada en vivo).
- Campo legacy / tablero: `stage = 'LISTOS_CONTADORA'` (valores observados en vivo:
  `NUEVOS`, `PROSPECTOS`, `LISTOS_CONTADORA`; etapa adicional del dominio: `POR_APROBAR`).
- Campo canonico (`office_crm_lifecycle.py`): `canonical_lifecycle = 'Ready for service'`.
- Guardia de idempotencia del puente autonomo: `escalation_sent_at IS NULL` (columna
  aditiva disenada en Wave 1 de `2026-11-19-lead-escalation-bridge` para evitar dobles envios).

## Limite estricto de modificacion

Los flujos de notificacion no alteran la logica conversacional de calificacion de Taty.
Solo reaccionan cuando el registro ya fue marcado en estado listo.

## Changelog

- 2026-12-13: Initial candidate criteria authored from 2026-11-17-business-map.md and live crm_leads inspection (pending operator and Tatiana confirmation).
