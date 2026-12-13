---
id: "project-contexia-service-operations"
aliases: ["project-contexia-service-operations"]
type: "Project"
namespace: "personal-operator"
lifecycle_state: "research"
summary: "Create the contexia-service-operations knowledge namespace: SOPs for lead escalation and accounting close, escalation criteria (the 3 signals), client list, and Taty's decision logic."
confidence: 0.9
retrieval_class: "domain"
export_class: "internal"
state_stored_at: "git://projects/contexia-service-operations/PLAN.md"
analytical_view: "none"
updated: "2026-12-13"
project_status: "active"
owner_department: "none"
owner_agent: "the-operator"
parent_initiative: "none"
review_cadence: "weekly"
linked_swarm_id: "run-2026-11-19-contexia-service-ops-namespace"
party_slugs: []
client_slug: null
brand_slug: "contexia"
edges:
  - target: "[[2026-11-17-business-map]]"
    relation: "derived_from"
    confidence: 0.95
  - target: "[[project-contexia-lead-escalation]]"
    relation: "supports"
    confidence: 0.9
  - target: "[[project-contexia-cierre-documental]]"
    relation: "supports"
    confidence: 0.9
created: "2026-11-19"
---

# Project: Namespace contexia-service-operations

## Goal

Crear el namespace `knowledge/contexia-service-operations/` con la doctrina operativa
de los dos servicios de Contexia. Sin este namespace, los dos workflows automatizados
quedan como codigo sin doctrina: si Taty cambia algo, nadie sabe que rompio que; si
Tatiana incorpora a alguien, el proceso no esta escrito; si el criterio de escalada
cambia, no hay una fuente de verdad.

## Why this matters

Los dos proyectos de automatizacion (lead escalation y cierre documental) dependen de
criterios de decision bien definidos. El namespace los captura en forma que un agente
pueda leer y que el operador pueda mantener.

## Scope

In scope:

- `knowledge/contexia-service-operations/INDEX.md`
- `knowledge/contexia-service-operations/canon/escalation-criteria.md`: los 3 senales
  que califican un lead de Renta Natural para escalar a Tatiana
- `knowledge/contexia-service-operations/playbooks/lead-escalation-sop.md`
- `knowledge/contexia-service-operations/playbooks/cierre-contable-sop.md`
- `knowledge/contexia-service-operations/support/client-list.md`: los 6 clientes con
  datos operativos (sin valores sensibles)

Out of scope:

- Datos financieros de clientes (viven en Supabase, no en git)
- Secretos o credenciales (viven en secrets/, nunca en knowledge/)
- Metricas de tiempo por cliente (no medidas aun; se agregan cuando haya datos)

## Success criteria

1. `bash _system/validate.sh` pasa sin errores en el nuevo namespace.
2. Un agente leyendo `knowledge/contexia-service-operations/INDEX.md` puede navegar
   al SOP correcto en una carga.
3. `canon/escalation-criteria.md` captura los 3 senales exactamente como los describo
   y Juan David los puede confirmar en una revision.

## Ownership and rollup

- Owning department: `none`
- Owner agent or human: `the-operator`
- Parent initiative: `none`
- Review cadence: `weekly`
- Linked swarm: `run-2026-11-19-contexia-service-ops-namespace`
- Related parties: none
- Primary client: `none`
- Primary brand: `contexia`

## Dependencies and links

- Depends on: `_system/namespace-profiles.md` (para elegir el perfil correcto)
- Related namespaces: personal-operator
- Related tools: validate.sh

## Swarms

- Run activo: `swarms/Runs/2026-11-19-contexia-service-ops-namespace.md`

## Tasks

- [x] `task-build-namespace` Construir el namespace completo con todos los archivos
  del scope
  - mode: swarm
  - status: completed
  - depends_on: none
  - blocks: task-validate-namespace
  - acceptance: validate.sh pasa sin errores; INDEX.md, escalation-criteria.md,
    lead-escalation-sop.md, cierre-contable-sop.md, client-list.md existen y tienen
    frontmatter valido.
  - execution_sprint: swarms/Runs/2026-11-19-contexia-service-ops-namespace.md

- [ ] `task-validate-namespace` Operador revisa y confirma escalation-criteria.md
  - mode: manual
  - status: proposed
  - depends_on: task-build-namespace
  - blocks: none
  - acceptance: Juan David lee escalation-criteria.md y confirma que los 3 senales
    estan correctos y completos.

## Outputs

- `knowledge/contexia-service-operations/` (complete namespace package)
- `swarms/Runs/2026-11-19-contexia-service-ops-namespace.md` (run_status: complete)

## Notes

- Profile selected: `operating-library` (`canon_posture: full`), confirmed against
  `_system/namespace-profiles.md` on 2026-12-13.

## Change log

- 2026-11-19: Proyecto creado desde /onboard-business. Aceptado por el operador.
- 2026-12-13: Run ejecutado; namespace creado y validado. Canon marcado `candidate` para confirmacion final del operador.
