# Acceptance Gates: Seguimiento Documental del Cierre

## Gate 1: Schema (Wave 1)

- [x] Tabla `cierre_mensual` existe en Supabase con todos los campos del plan
- [x] Los 6 clientes estan registrados con numeros de WA correctos (`b2b_clients`)
- [ ] Juan David confirma cierre definitivo post-activacion

## Gate 2: Flujos en staging (Waves 2, 3, 4)

- [x] Workflow n8n dia 1 (`automations/n8n/cierre-mensual-dia1.json`) disenado y exportado con `CIERRE_DRY_RUN=true`
- [x] Workflow n8n dia 3 (`automations/n8n/cierre-mensual-dia3.json`) disenado y exportado filtrando `extracto_recibido_at IS NULL`
- [x] Workflow n8n confirmacion (`automations/n8n/cierre-mensual-confirmacion.json`) disenado con label `extracto-recibido` y alerta a Tatiana
- [ ] Ejecucion controlada en staging tras aprobacion de templates Meta (Wave 5 prereq)

## Gate 3: Despliegue (Wave 5, requiere aprobacion humana)

- [ ] Juan David aprueba despliegue en produccion
- [ ] Diciembre 1 de 2026: mensajes enviados automaticamente a los 6 clientes
- [ ] Tatiana confirma que no envio ningun mensaje manual ese dia

## Criterio de cierre del sprint

Todos los gates completados. Ciclo de diciembre 2026 corre sin mensajes manuales de
Tatiana en la parte de solicitud de extracto.
