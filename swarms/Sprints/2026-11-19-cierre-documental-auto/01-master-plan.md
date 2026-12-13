# Master Plan: Seguimiento Documental del Cierre

## Wave breakdown

### Wave 1: Tabla cierre_mensual (1 agente, ~1 hora)

Objetivo: crear la tabla `cierre_mensual` en Supabase con:
- `client_id` (FK a tabla de clientes existente)
- `mes` (date, primer dia del mes)
- `extracto_solicitado_at` (timestamp)
- `extracto_recibido_at` (timestamp, null hasta confirmacion)
- `recordatorio_enviado_at` (timestamp, null hasta dia 3)
- `cierre_iniciado_at` (timestamp)
- `notas` (text, opcional)

Verificar que los 6 clientes existen en la tabla de clientes con sus numeros de WA.
Entregable: migracion de Supabase aplicada, confirmacion de datos en waves/wave-1-schema.md

### Wave 2: Flujo dia 1 (1 agente, ~2 horas)

Objetivo: flujo n8n/Hermes que corre el dia 1 de cada mes:
1. Lee todos los clientes activos de `cierre_mensual` donde `extracto_solicitado_at` es
   null para el mes actual
2. Envia mensaje WA por Chatwoot a cada uno con la solicitud de extracto
3. Actualiza `extracto_solicitado_at` en Supabase

Probar con ejecucion manual en staging.
Entregable: flujo exportado/documentado en waves/wave-2-dia1-flow.md

### Wave 3: Flujo dia 3 (1 agente, ~1 hora)

Objetivo: flujo que corre el dia 3:
1. Lee clientes donde `extracto_solicitado_at` no es null y `extracto_recibido_at` es null
2. Envia recordatorio WA a solo esos clientes
3. Actualiza `recordatorio_enviado_at`

Puede reusar el patron de Wave 2.
Entregable: flujo documentado en waves/wave-3-dia3-flow.md

### Wave 4: Confirmacion + notificacion a Tatiana (1 agente, ~1 hora)

Objetivo:
- Mecanismo para marcar extracto como recibido: evaluar si Chatwoot label trigger es
  suficiente, o si se necesita un mini-comando
- Cuando todos los `extracto_recibido_at` del mes estan confirmados, envia mensaje a
  Tatiana: "Todos los extractos de [mes] estan recibidos. Puedes iniciar el cierre."

Entregable: mecanismo documentado y probado en staging (waves/wave-4-confirmation.md)

### Wave 5: Despliegue (operador, ~30 min)

Objetivo: activar flujos en produccion para ciclo de diciembre 2026.
Responsable: Juan David (aprobacion humana requerida).
Entregable: confirmacion en waves/wave-5-deploy.md

## Parallelism

Waves 2 y 3 pueden correr en paralelo si Wave 1 esta completa.
Wave 4 puede empezar cuando Wave 1 esta completa (no depende de 2 y 3).
Wave 5 depende de todas las anteriores.
