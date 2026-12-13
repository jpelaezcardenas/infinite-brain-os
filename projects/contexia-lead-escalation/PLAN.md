---
id: "project-contexia-lead-escalation"
aliases: ["project-contexia-lead-escalation"]
type: "Project"
namespace: "personal-operator"
lifecycle_state: "research"
summary: "Automate the final escalation step in Taty's lead qualification flow: when a Renta Natural lead confirms the 3 signals, Taty notifies Tatiana directly via WhatsApp without Juan David coordinating manually."
confidence: 0.9
retrieval_class: "domain"
export_class: "internal"
state_stored_at: "git://projects/contexia-lead-escalation/PLAN.md"
analytical_view: "none"
updated: "2026-12-13"
project_status: "active"
owner_department: "none"
owner_agent: "the-operator"
parent_initiative: "none"
review_cadence: "weekly"
linked_swarm_id: "sprint-2026-11-19-lead-escalation-bridge"
party_slugs: ["tatiana-barbosa"]
client_slug: null
brand_slug: "contexia"
edges:
  - target: "[[2026-11-17-business-map]]"
    relation: "derived_from"
    confidence: 0.95
created: "2026-11-19"
---

# Project: Puente de Escalada Autonoma (Taty a Tatiana)

## Goal

Eliminar a Juan David del loop de coordinacion de leads. Cuando Taty confirma los 3
senales de calificacion en un prospecto de Renta Natural, el sistema notifica
automaticamente a Tatiana con el contexto del lead y le pide coordinar la consulta
inicial. Juan David deja de ser el intermediario.

## Why this matters

> "yo (Juan David) lo coordino con Tatiana" es el cuello de botella actual.

Taty ya tiene la logica de los 3 senales implementada. El gap es un solo paso: el puente
de notificacion a Tatiana. Con ~3 leads/mes, cada coordinacion manual es tiempo de Juan
David innecesario. A mayor escala (Renta Natural tiene estacionalidad fuerte
enero-mayo), este cuello se multiplica.

## Scope

In scope:

- Webhook o trigger en Chatwoot/Supabase cuando Taty marca un lead como "listo"
- Mensaje automatico a Tatiana (WhatsApp o canal acordado) con: nombre del prospecto,
  resumen de los 3 senales confirmados, numero de WhatsApp del prospecto
- Log del evento en Supabase (campo `escalation_sent_at` en la tabla de leads)

Out of scope:

- Cambios a la logica de calificacion de Taty (ya funciona)
- CRM o funnel tracker completo (3 leads/mes no lo justifica aun)
- Automatizacion de la consulta inicial de Tatiana con el cliente

## Success criteria

1. Cuando Taty marca un lead como "listo", Tatiana recibe el mensaje automatico en menos
   de 2 minutos sin intervencion de Juan David.
2. El evento queda registrado en Supabase con timestamp.
3. Juan David no recibe ni envia ningun mensaje de coordinacion de leads durante 30 dias
   despues del despliegue.

## Ownership and rollup

- Owning department: `none`
- Owner agent or human: `the-operator`
- Parent initiative: `none`
- Review cadence: `weekly`
- Linked swarm: `sprint-2026-11-19-lead-escalation-bridge`
- Related parties: tatiana-barbosa
- Primary client: `none`
- Primary brand: `contexia`

## Dependencies and links

- Depends on: Taty en produccion (Railway + Supabase + Chatwoot), ya disponible
- Related repos: antigravity-app (donde vive Taty)
- Related namespaces: contexia-service-operations (SOP de escalada)
- Related tools: Chatwoot, Supabase, Hermes/n8n, Meta Cloud API

## Swarms

- Sprint activo: `swarms/Sprints/2026-11-19-lead-escalation-bridge/`

## Tasks

- [x] `task-map-taty-escalation-event` Mapear el evento exacto en Supabase/Chatwoot que
  Taty dispara al marcar un lead como "listo"
  - mode: manual
  - status: completed
  - depends_on: none
  - blocks: task-build-notification-bridge
  - acceptance: Nombre de tabla (`public.crm_leads`), campo (`stage`, `canonical_lifecycle`), y valor (`LISTOS_CONTADORA`, `Ready for service`) documentados en `waves/wave-1-event-map.md`.

- [x] `task-build-notification-bridge` Construir el trigger/webhook que envia el mensaje
  a Tatiana
  - mode: swarm
  - status: completed
  - depends_on: task-map-taty-escalation-event
  - blocks: task-deploy-and-verify
  - acceptance: Workflow n8n inactivo con dry-run (`automations/n8n/lead-escalation-bridge.json`) y template (`waves/wave-3-tatiana-message.md`) construidos.
  - execution_sprint: swarms/Sprints/2026-11-19-lead-escalation-bridge/

- [ ] `task-deploy-and-verify` Desplegar en produccion y verificar con un lead real
  - mode: manual
  - status: proposed
  - depends_on: task-build-notification-bridge
  - blocks: none
  - acceptance: Un lead real pasa por el flujo completo sin intervencion de Juan David.

## Outputs

- `swarms/Sprints/2026-11-19-lead-escalation-bridge/waves/wave-1-event-map.md`
- `swarms/Sprints/2026-11-19-lead-escalation-bridge/waves/wave-2-trigger-staging.md`
- `swarms/Sprints/2026-11-19-lead-escalation-bridge/waves/wave-3-tatiana-message.md`
- `automations/n8n/lead-escalation-bridge.json` + `.md`

## Notes

- El trigger puede ser un webhook de Chatwoot (conversation status change) o un trigger
  de Supabase (row insert/update en la tabla de leads con status = 'listo'). Evaluar
  cual es mas confiable en la infra actual.
- El mensaje a Tatiana debe incluir: nombre del prospecto, numero de WA, y el resumen
  de por que esta listo (los 3 senales confirmados), para que ella pueda actuar sin
  buscar contexto.

## Change log

- 2026-11-19: Proyecto creado desde /onboard-business. Aceptado por el operador.
