# Launch Sheet: Puente de Escalada Autonoma

## Como lanzar este sprint

Abre una nueva sesion de Claude Code apuntando a este repo y pega este prompt:

---

**PROMPT PARA WAVE 1:**

```
Estoy lanzando Wave 1 del sprint `swarms/Sprints/2026-11-19-lead-escalation-bridge/`.

Lee primero:
- swarms/Sprints/2026-11-19-lead-escalation-bridge/00-sprint-charter.md
- swarms/Sprints/2026-11-19-lead-escalation-bridge/01-master-plan.md
- projects/contexia-lead-escalation/PLAN.md
- intake/processed/2026-11-17-business-map.md

Tu tarea (Wave 1): mapear el evento exacto que Taty usa para registrar un lead como
"listo para Tatiana" en Supabase y/o Chatwoot. Necesito saber: nombre de tabla,
nombre de campo, valor exacto o enum, y si hay un webhook de Chatwoot disponible para
ese evento.

Consulta el esquema de Supabase con las herramientas disponibles. No escribas a
produccion. Escribe tu resultado en:
swarms/Sprints/2026-11-19-lead-escalation-bridge/waves/wave-1-event-map.md
```

---

## Prerequisito antes de activar Wave 2 y 3

Confirmar con Juan David que el mapeo de Wave 1 es correcto antes de construir.
Wave 4 (despliegue en produccion) requiere aprobacion explicita del operador.

## Estado actual

sprint_status: needs_followup
Waves 1, 2, y 3 completadas el 2026-12-13 (`waves/wave-1-event-map.md`,
`waves/wave-2-trigger-staging.md`, `waves/wave-3-tatiana-message.md`,
`automations/n8n/lead-escalation-bridge.json`).
Wave 4 (`waves/wave-4-verification.md`) en espera de aprobacion explicita del operador
para activar despliegue en produccion.
