# Acceptance Gates: Puente de Escalada Autonoma

## Gate 1: Wave 1 completa

- [x] Tabla/campo/valor del estado "listo" en Supabase documentado en wave-1-event-map.md (`public.crm_leads.stage = 'LISTOS_CONTADORA'`, `canonical_lifecycle = 'Ready for service'`)
- [ ] Juan David confirma que el mapeo y la migracion aditiva `escalation_sent_at` son correctos

## Gate 2: Staging funcional (Wave 2 + 3)

- [x] Workflow n8n (`automations/n8n/lead-escalation-bridge.json`) disenado y guardado con `ESCALATION_DRY_RUN=true`
- [x] Template de mensaje y payload dry-run documentados en `waves/wave-3-tatiana-message.md`
- [ ] Prueba final con numero de staging tras aplicar columna `escalation_sent_at` en Supabase

## Gate 3: Despliegue (Wave 4, requiere aprobacion humana)

- [ ] Juan David aprueba explicitamente el despliegue en produccion
- [ ] Primer lead real pasa por el flujo sin intervencion de Juan David
- [ ] Tatiana confirma que recibio el mensaje y que el contenido era util

## Criterio de cierre del sprint

Todos los gates completados. Juan David no recibe mensajes de coordinacion de leads
durante 30 dias post-despliegue.
