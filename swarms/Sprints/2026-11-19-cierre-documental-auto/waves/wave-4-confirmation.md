---
wave: 4
sprint: "swarms/Sprints/2026-11-19-cierre-documental-auto/"
status: "completed"
completed: "2026-11-19"
---

# Wave 4: Confirmacion de recepcion y notificacion a Tatiana

## Goal

Dos mecanismos:
1. **Marcar extracto como recibido**: Tatiana aplica un label en Chatwoot cuando
   el cliente envia el extracto. El webhook actualiza `cierre_mensual` automaticamente.
2. **Notificacion de completitud**: cuando el ultimo cliente pasa a `recibido`,
   el sistema envia WA a Tatiana indicando que puede iniciar el cierre en Siigo.

## Mecanismo 1: confirmacion via label Chatwoot

### Por que label y no formulario

El sprint charter especifica: "simple para Tatiana, no un formulario". Tatiana ya
vive en Chatwoot para revisar conversaciones. Aplicar un label es una accion de un
click que ella ya conoce.

### Setup en Chatwoot (una vez, antes de Wave 5)

1. Ir a Chatwoot > Settings > Labels > New Label
   - Label: `extracto-recibido`
   - Color: verde (#4CAF50)
   - Descripcion: "Extracto bancario recibido del cliente B2B"

2. Ir a Settings > Integrations > Webhooks > New Webhook
   - URL: `{{ n8n_webhook_url }}/cierre-extracto-confirmacion`
   - Events: activar `Conversation Label Created`

### Flujo cuando Tatiana recibe el extracto

```
Cliente envia extracto via WA
  -> Tatiana lo recibe en Chatwoot
  -> Tatiana aplica label "extracto-recibido" a la conversacion
  -> Chatwoot dispara webhook POST al endpoint n8n
  -> n8n procesa: identifica cliente, actualiza cierre_mensual, chequea completitud
  -> Si todos listos: n8n envia WA a Tatiana
```

### Payload del webhook Chatwoot (evento conversation_label_created)

```json
{
  "event": "conversation_label_created",
  "account": { "id": 1 },
  "conversation": {
    "id": 456,
    "meta": {
      "sender": {
        "name": "Medic",
        "phone_number": "+573155654430"
      }
    },
    "labels": ["extracto-recibido"]
  },
  "label": "extracto-recibido"
}
```

## Mecanismo 2: n8n webhook flow

### Node 1: Webhook Trigger

```
Type: Webhook
HTTP Method: POST
Path: /cierre-extracto-confirmacion
Authentication: Header (X-Chatwoot-Token: {{ $env.CHATWOOT_WEBHOOK_SECRET }})
```

### Node 2: IF — es el label correcto?

```javascript
// Filtrar solo eventos del label de interes
$json.event === 'conversation_label_created' &&
$json.label === 'extracto-recibido'
```

Si no: responder 200 OK y terminar (Chatwoot envia otros eventos, ignorarlos).

### Node 3: Set — extraer y normalizar telefono

```javascript
// Chatwoot incluye +57, b2b_clients.phone no tiene prefijo
const phoneRaw = $json.conversation.meta.sender.phone_number; // "+573155654430"
const phone = phoneRaw.replace(/^\+57/, ''); // "3155654430"
const mesStr = new Date(new Date().getFullYear(), new Date().getMonth(), 1)
               .toISOString().split('T')[0]; // "2026-12-01"
return { phone, mes: mesStr, conversation_id: $json.conversation.id };
```

### Node 4: Supabase — buscar cliente por phone

```
Method: GET
URL: {{ $env.SUPABASE_URL }}/rest/v1/b2b_clients
Params:
  phone=eq.{{ phone }}
  status=eq.activo
  select=id,name
```

Si resultado vacio: log "telefono no encontrado en b2b_clients" y terminar.

### Node 5: IF — cliente encontrado?

Condicion: `{{ $json.length }} > 0`

### Node 6: Supabase — actualizar cierre_mensual a 'recibido'

```
Method: PATCH
URL: {{ $env.SUPABASE_URL }}/rest/v1/cierre_mensual
Params:
  client_id=eq.{{ $('Node 4').item.json[0].id }}
  mes=eq.{{ mes }}
Headers:
  Prefer: return=representation
Body:
{
  "status": "recibido",
  "extracto_recibido_at": "{{ new Date().toISOString() }}"
}
```

Solo actualiza si status actual no es ya 'recibido' (Prefer devuelve la fila, si
extracto_recibido_at ya estaba poblado no hacer nada). Agregar IF node previo:

```javascript
// Solo actualizar si no estaba ya marcado como recibido
$json.extracto_recibido_at === null
```

### Node 7: Supabase — contar pendientes del mes

```sql
-- Via REST:
GET /rest/v1/cierre_mensual?
  mes=eq.{{ mes }}&
  status=in.(pendiente,solicitado)&
  select=id
```

Contar cuantas filas devuelve (`{{ $json.length }}`).

### Node 8: IF — todos recibidos?

```javascript
$json.length === 0
```

True: continua a notificacion.
False: terminar (aun hay clientes pendientes).

### Node 9: Supabase — obtener telefono Tatiana

```
Method: GET
URL: {{ $env.SUPABASE_URL }}/rest/v1/private_config?key=eq.tatiana_wa_phone&select=value
```

Prerequisito: insertar en `private_config` antes de Wave 5:
```sql
INSERT INTO private_config (key, value) VALUES ('tatiana_wa_phone', '57XXXXXXXXXX');
```
(Numero sin +, con prefijo 57, para Chatwoot/Meta)

### Node 10: Chatwoot — enviar WA a Tatiana

Buscar o crear contacto de Tatiana, crear conversacion, enviar mensaje.

Mismo patron que Wave 2 Node 6 pero con el numero de Tatiana.

**Texto de notificacion a Tatiana:**

```
Listo! Los 6 extractos de {{ mes_nombre }} ya llegaron.

Puedes iniciar el cierre en Siigo cuando quieras.

Clientes confirmados:
- Medic
- Repuestos Don Alvaro
- Maderas y Maderas
- Ferez
- Variedades Carlos
- Lavadero de Carros
```

Nota: el mensaje a Tatiana no requiere template HSM si ella tiene una conversacion
activa con el numero de Contexia (lo cual es probable ya que usa Chatwoot activamente).
Si no, agregar un template `contexia_cierre_listo` como fallback.

### Node 11: Supabase — marcar cierre como iniciado (opcional)

Cuando Tatiana recibe la notificacion, puede responder "inicio" para que Taty registre
`cierre_iniciado_at`. Este hook es opcional y se puede agregar post-Wave 5.

## Variable en private_config (prerequisito Wave 5)

Insertar UNA VEZ antes de desplegar:

```sql
INSERT INTO private_config (key, value)
VALUES ('tatiana_wa_phone', '57XXXXXXXXXX')
ON CONFLICT (key) DO UPDATE SET value = EXCLUDED.value;
```

Reemplazar `57XXXXXXXXXX` con el numero WA de Tatiana (con prefijo 57, sin +).

## Tabla cierre_mensual: flujo completo de status

```
pendiente
  -> [dia 1 cron] -> solicitado (extracto_solicitado_at poblado)
  -> [dia 3 cron] -> solicitado (recordatorio_enviado_at poblado, status sin cambio)
  -> [label Chatwoot] -> recibido (extracto_recibido_at poblado)
  -> [Tatiana en Siigo] -> en_cierre (cierre_iniciado_at: manual o webhook futuro)
  -> [Tatiana completa] -> cerrado (cierre_completado_at: manual o webhook futuro)
```

Los estados `en_cierre` y `cerrado` son opcionales para diciembre 2026 (MVP).
Pueden actualizarse manualmente via Supabase o via un segundo label en Chatwoot post-MVP.

## Setup checklist (antes de Wave 5)

- [ ] Crear label `extracto-recibido` en Chatwoot
- [ ] Configurar webhook en Chatwoot apuntando a n8n
- [ ] Insertar `tatiana_wa_phone` en `private_config`
- [ ] Workflow n8n del webhook creado y activado
- [ ] Probar en modo dry-run: aplicar label a una conversacion de prueba y verificar
  que `cierre_mensual` se actualiza en Supabase sin enviar WA real a Tatiana

## Notas para Wave 5 (deploy)

Wave 5 activa todo en produccion para el 1 de diciembre 2026:
1. Activar workflows n8n de Wave 2, Wave 3 y Wave 4
2. Crear 6 filas en `cierre_mensual` para mes='2026-12-01' (pre-carga)
3. Verificar con un envio manual de prueba a un cliente (con su OK previo)
4. Confirmar con Tatiana que el label y la notificacion funcionan

Deadline: Wave 5 debe estar activa antes del 30 de noviembre 2026.
