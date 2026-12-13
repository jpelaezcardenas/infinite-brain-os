---
id: "sprint-2026-11-19-cierre-documental-auto-charter"
type: "Output"
namespace: "personal-operator"
lifecycle_state: "research"
summary: "Charter for the automated accounting close document collection sprint."
confidence: 0.9
retrieval_class: "context"
export_class: "internal"
created: "2026-11-19"
---

# Sprint Charter: Seguimiento Documental del Cierre

## Goal

El dia 1 de cada mes, el sistema envia automaticamente un mensaje de WhatsApp a cada
uno de los 6 clientes B2B de Contexia pidiendo el extracto bancario del mes anterior.
El dia 3, envia recordatorio solo a quienes no han respondido. Tatiana recibe una
notificacion cuando el ultimo extracto esta confirmado.

## Context

Hoy Tatiana envia 6 mensajes manualmente el dia 1-3 del mes y persigue a los lentos.
Con 6 clientes activos y MRR ~$5.5M COP, este es el cuello de botella del ciclo de
cierre contable mensual.

Los 6 clientes: Medic, Repuestos Don Alvaro, Maderas y Maderas, Ferez, Variedades
Carlos, Lavadero de Carros. Todos reciben comunicacion por WhatsApp. Sin nomina.

## Stack

- Supabase: tabla `cierre_mensual` (nueva, a crear) con estado por cliente por mes
- n8n o Hermes: cron dia 1 y dia 3
- Chatwoot: entrega de mensajes WA a los 6 clientes
- Meta Cloud API: canal subyacente

## Waves

- Wave 1: Crear tabla `cierre_mensual` en Supabase con los 6 clientes y campos del ciclo
- Wave 2: Flujo cron dia 1 (solicitud de extracto a todos)
- Wave 3: Flujo cron dia 3 (recordatorio a no-respondedores)
- Wave 4: Mecanismo para marcar extracto como recibido + notificacion a Tatiana
- Wave 5: Despliegue y verificacion en produccion (diciembre 2026)

## Hard constraints

- external: true (toca WhatsApp de clientes en produccion)
- canon-touching: false
- El mensaje dia 1 debe ser en tono de Contexia (no robotico)
- El mecanismo de confirmacion de recepcion debe ser simple para Tatiana (un label en
  Chatwoot o similar, no un formulario)
- No integra con Siigo (fuera del alcance, bloqueado en registro de partner)

## Acceptance

- Diciembre 1 de 2026: 6 clientes reciben mensaje automatico sin que Tatiana lo envie
- Diciembre 3: solo los lentos reciben recordatorio
- Tatiana recibe notificacion de "todos listos"
- Tabla `cierre_mensual` tiene registro completo del ciclo

## Related files

- Project: `projects/contexia-cierre-documental/PLAN.md`
- Business map: `intake/processed/2026-11-17-business-map.md`
- Client data: en Supabase (tabla de clientes existente)
