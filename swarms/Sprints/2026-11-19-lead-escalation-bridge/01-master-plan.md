# Master Plan: Puente de Escalada Autonoma

## Wave breakdown

### Wave 1: Mapear el evento (1 agente, ~1 hora)

Objetivo: identificar exactamente como Taty registra el estado "listo" en
Supabase o Chatwoot. Responder: nombre de tabla, nombre de campo, valor exacto.

Entregable: un bloque de codigo o referencia en `waves/wave-1-event-map.md`.

Agente: claude o general-purpose. No escribe a produccion.

### Wave 2: Trigger/webhook en staging (1 agente, ~2 horas)

Objetivo: construir el trigger (Supabase function, Chatwoot webhook, o n8n listener)
que dispara cuando el evento de Wave 1 ocurre. Probar en staging.

Entregable: codigo del trigger, resultado del test en staging.
Agente: claude. External: false en staging. Requiere acceso a Supabase y n8n/Hermes.

### Wave 3: Mensaje a Tatiana (1 agente, ~1 hora)

Objetivo: construir el mensaje WA a Tatiana. Contenido: nombre del prospecto, numero
de WA, los 3 senales confirmados en texto legible, llamado a accion claro.
Probar formato con un mensaje de prueba a un numero de staging.

Entregable: template del mensaje, confirmacion de entrega en staging.

### Wave 4: Despliegue y verificacion (operador, ~30 min)

Objetivo: activar en produccion. Verificar con el primer lead real que pase.

Entregable: confirmacion en `waves/wave-4-verification.md`.
Responsable: Juan David (accion externa, requiere aprobacion humana).

## Dependencies

Wave 2 depende de Wave 1. Wave 3 puede correr en paralelo con Wave 2.
Wave 4 depende de Wave 2 y Wave 3.
