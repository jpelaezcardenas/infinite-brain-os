---
id: "project-contexia-cierre-documental"
aliases: ["project-contexia-cierre-documental"]
type: "Project"
namespace: "personal-operator"
lifecycle_state: "research"
summary: "Automate the monthly bank statement collection for the 6 B2B retainer clients: scheduled WhatsApp reminders on day 1 and day 3 so Tatiana starts the accounting close with documents waiting, not chasing."
confidence: 0.9
retrieval_class: "domain"
export_class: "internal"
state_stored_at: "git://projects/contexia-cierre-documental/PLAN.md"
analytical_view: "none"
updated: "2026-12-13"
project_status: "active"
owner_department: "none"
owner_agent: "the-operator"
parent_initiative: "none"
review_cadence: "weekly"
linked_swarm_id: "sprint-2026-11-19-cierre-documental-auto"
party_slugs: ["tatiana-barbosa"]
client_slug: null
brand_slug: "contexia"
edges:
  - target: "[[2026-11-17-business-map]]"
    relation: "derived_from"
    confidence: 0.95
created: "2026-11-19"
---

# Project: Seguimiento Documental del Cierre (Automatico)

## Goal

Eliminar las 6 conversaciones manuales de seguimiento de extracto bancario que Tatiana
maneja cada mes. Un flujo programado envia el mensaje de solicitud de extracto a cada
cliente el dia 1 del mes, registra quien responde, y envia un recordatorio el dia 3 a
quienes no han respondido. Tatiana recibe una notificacion cuando todos los extractos
estan confirmados.

## Why this matters

> "Tatiana tiene que perseguirlo. Con 6 clientes, eso es 6 conversaciones de seguimiento
> cada mes al mismo tiempo."

El cierre contable es el nucleo del servicio B2B. Su cuello de botella no es el trabajo
contable en si, sino la recoleccion de documentos. Con 6 clientes activos y MRR de
$5.5M COP, cada mes de retraso en arrancar el cierre erosiona la calidad del servicio
y el tiempo de Tatiana.

## Scope

In scope:

- Tabla en Supabase: `cierre_mensual` con campos por cliente y mes:
  `client_id`, `mes`, `extracto_solicitado_at`, `extracto_recibido_at`,
  `recordatorio_enviado_at`, `cierre_iniciado_at`
- Flujo n8n/Hermes (cron dia 1 de cada mes): envia mensaje WA a los 6 clientes
  pidiendo el extracto bancario del mes anterior
- Flujo n8n/Hermes (cron dia 3): revisa quienes no tienen `extracto_recibido_at`, envia
  recordatorio solo a ellos
- Mecanismo para marcar extracto como recibido: Tatiana o Juan David actualiza el flag
  en Supabase (via Chatwoot label, dashboard, o comando)
- Notificacion a Tatiana cuando todos los extractos estan confirmados

Out of scope:

- Recepcion automatica del extracto (el cliente sigue mandando por WA o email; solo se
  automatiza el pedido y el seguimiento)
- Integracion con Siigo (bloqueada en registro de partner; fuera del alcance por ahora)
- Google Drive como canal de entrega de documentos (baja adopcion actual)

## Success criteria

1. El dia 1 de diciembre 2026, los 6 clientes reciben el mensaje automatico de solicitud
   de extracto sin que Tatiana lo envie manualmente.
2. El dia 3, solo los clientes que no han respondido reciben el recordatorio automatico.
3. Tatiana recibe una notificacion cuando el ultimo extracto es marcado como recibido.
4. La tabla `cierre_mensual` en Supabase tiene un registro completo del ciclo de cada
   mes por cliente.

## Ownership and rollup

- Owning department: `none`
- Owner agent or human: `the-operator`
- Parent initiative: `none`
- Review cadence: `weekly`
- Linked swarm: `sprint-2026-11-19-cierre-documental-auto`
- Related parties: tatiana-barbosa
- Primary client: `none`
- Primary brand: `contexia`

## Dependencies and links

- Depends on: Chatwoot (canales de WA de los 6 clientes), Supabase (datos de clientes),
  n8n o Hermes (scheduler)
- Related repos: antigravity-app (donde vive la infra de WA)
- Related namespaces: contexia-service-operations (SOP del cierre)
- Related tools: Chatwoot, Supabase, n8n/Hermes

## Swarms

- Sprint activo: `swarms/Sprints/2026-11-19-cierre-documental-auto/`

## Tasks

- [x] `task-build-client-table` Crear o verificar tabla `cierre_mensual` en Supabase
  con los 6 clientes y sus contactos de WA
  - mode: swarm
  - status: completed
  - depends_on: none
  - blocks: task-build-day1-flow
  - acceptance: Tabla existe en Supabase con los 6 clientes, numeros de WA correctos,
    y campos del ciclo mensual (`waves/wave-1-schema.md`).

- [x] `task-build-day1-flow` Construir el flujo cron de dia 1 en n8n/Hermes
  - mode: swarm
  - status: completed
  - depends_on: task-build-client-table
  - blocks: task-build-day3-flow
  - acceptance: Workflow JSON exportado (`automations/n8n/cierre-mensual-dia1.json`) y documentado (`waves/wave-2-dia1-flow.md`).
  - execution_sprint: swarms/Sprints/2026-11-19-cierre-documental-auto/

- [x] `task-build-day3-flow` Construir el flujo de recordatorio de dia 3
  - mode: swarm
  - status: completed
  - depends_on: task-build-day1-flow
  - blocks: task-build-completion-notify
  - acceptance: Workflow JSON exportado (`automations/n8n/cierre-mensual-dia3.json`) enviando solo a `extracto_recibido_at IS NULL`.

- [x] `task-build-completion-notify` Notificacion a Tatiana cuando todos los extractos
  estan confirmados
  - mode: swarm
  - status: completed
  - depends_on: task-build-day3-flow
  - blocks: task-deploy-and-verify
  - acceptance: Workflow webhook JSON exportado (`automations/n8n/cierre-mensual-confirmacion.json`) + spec (`waves/wave-4-confirmation.md`).

- [ ] `task-deploy-and-verify` Desplegar en produccion y verificar ciclo de diciembre
  - mode: manual
  - status: proposed
  - depends_on: task-build-completion-notify
  - blocks: none
  - acceptance: Ciclo completo de diciembre corre sin intervencion manual de Tatiana
    en la parte de solicitud.

## Outputs

- `swarms/Sprints/2026-11-19-cierre-documental-auto/waves/wave-1-schema.md`
- `automations/n8n/cierre-mensual-dia1.json` + `.md`
- `automations/n8n/cierre-mensual-dia3.json` + `.md`
- `automations/n8n/cierre-mensual-confirmacion.json` + `.md`

## Notes

- Los 6 clientes y sus contactos de WA estan en el business map:
  `intake/processed/2026-11-17-business-map.md`.
- El mecanismo para marcar extracto como recibido puede ser tan simple como que Tatiana
  o Juan David aplique un label en Chatwoot a la conversacion, lo que dispara un
  webhook a Supabase. Evaluar en el sprint.
- Una vez corriendo, el tiempo entre ping y recepcion del extracto se mide en Supabase
  automaticamente. Esto da baseline para medir la siguiente mejora.

## Change log

- 2026-11-19: Proyecto creado desde /onboard-business. Aceptado por el operador.
