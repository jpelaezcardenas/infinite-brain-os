# Launch Sheet: Seguimiento Documental del Cierre

## Como lanzar este sprint

Abre una nueva sesion de Claude Code y pega este prompt:

---

**PROMPT PARA WAVE 1:**

```
Estoy lanzando Wave 1 del sprint `swarms/Sprints/2026-11-19-cierre-documental-auto/`.

Lee primero:
- swarms/Sprints/2026-11-19-cierre-documental-auto/00-sprint-charter.md
- swarms/Sprints/2026-11-19-cierre-documental-auto/01-master-plan.md
- projects/contexia-cierre-documental/PLAN.md
- intake/processed/2026-11-17-business-map.md

Tu tarea (Wave 1): crear la tabla `cierre_mensual` en Supabase con los campos del
master plan. Primero inspecciona el esquema existente para verificar si ya existe
una tabla de clientes con los 6 clientes del retainer y sus numeros de WA.
Luego crea la migracion.

Escribe el resultado en:
swarms/Sprints/2026-11-19-cierre-documental-auto/waves/wave-1-schema.md
```

---

## Prerequisito antes de Wave 5

Wave 5 (despliegue produccion para diciembre) debe completarse antes del 30 de noviembre
de 2026 para que el primer ciclo automatico sea diciembre 1.

## Estado actual

sprint_status: ready
Urgencia: alta. Diciembre 1 es en ~11 dias.
