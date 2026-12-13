---
id: "sprint-2026-11-19-lead-escalation-bridge-charter"
type: "Output"
namespace: "personal-operator"
lifecycle_state: "research"
summary: "Charter for the lead escalation bridge sprint."
confidence: 0.9
retrieval_class: "context"
export_class: "internal"
created: "2026-11-19"
---

# Sprint Charter: Puente de Escalada Autonoma

## Goal

Cuando Taty marca un lead de Renta Natural como "listo" (los 3 senales confirmados),
el sistema envia automaticamente un mensaje a Tatiana Barbosa con el nombre del
prospecto, numero de WA, y por que esta listo. Juan David no interviene.

## Context

Taty (agente IA en produccion) ya califica leads con 3 senales:
1. Es persona natural que necesita declarar renta
2. Tiene nocion de sus ingresos del ano
3. Quiere avanzar con el servicio

Cuando los 3 se confirman, Taty marca el lead. Hoy Juan David coordina manualmente con
Tatiana el siguiente paso. Este sprint construye el puente que hace ese paso automatico.

## Stack

- Chatwoot: canal WA de Taty (conversaciones de leads)
- Supabase: tabla de leads con estado de calificacion
- n8n o Hermes: automatizacion del trigger y el mensaje
- Meta Cloud API: entrega WA a Tatiana

## Waves

- Wave 1: Mapear el evento exacto (donde vive el estado "listo" en Supabase/Chatwoot)
- Wave 2: Construir y probar el trigger/webhook en staging
- Wave 3: Construir el mensaje a Tatiana con contexto del lead
- Wave 4: Desplegar en produccion y verificar con un lead real

## Hard constraints

- external: true (toca WhatsApp en produccion, llega a Tatiana)
- canon-touching: false
- No modificar la logica de calificacion de Taty
- El mensaje a Tatiana debe ser claro y accionable, no solo un ping

## Acceptance

- Un lead marcado como "listo" por Taty produce un mensaje en el WA de Tatiana en
  menos de 2 minutos, sin accion de Juan David.
- Evento registrado en Supabase con timestamp.
- Verificado con un lead real (no de prueba) en los 30 dias post-despliegue.

## Related files

- Project: `projects/contexia-lead-escalation/PLAN.md`
- Business map: `intake/processed/2026-11-17-business-map.md`
- Ops namespace (futuro): `knowledge/contexia-service-operations/`
