---
wave: 2
sprint: "swarms/Sprints/2026-11-19-cierre-documental-auto/"
status: "completed"
completed: "2026-11-19"
---

# Wave 2: Flow dia 1 (solicitud de extracto)

## Goal

Flujo cron que el dia 1 de cada mes:
1. Inserta 6 filas en `cierre_mensual` (una por cliente activo, mes corriente)
2. Envia un WA a cada cliente solicitando el extracto bancario del mes anterior
3. Actualiza `cierre_mensual.status = 'solicitado'` y pobla `extracto_solicitado_at`

## Implementacion recomendada: n8n workflow

**Por que n8n y no pg_cron/Edge Function:** el envio de mensajes WA requiere autenticacion
Chatwoot y logica de retry. n8n centraliza las credenciales y da visibilidad de ejecucion.
El cron en Railway es viable como alternativa si ya existe un endpoint de dispatch en Hermes.

## Cron schedule

```
0 13 1 * *
```

UTC. Equivale a 8:00 AM Colombia (UTC-5). Ejecuta el dia 1 de cada mes.

## Nodes del workflow n8n

### Node 1: Cron Trigger

```
Type: Cron
Expression: 0 13 1 * *
Timezone: America/Bogota
```

### Node 2: Set — calcular mes corriente

```javascript
// Expresion JS en n8n Set node
const ahora = new Date();
const primerDia = new Date(ahora.getFullYear(), ahora.getMonth(), 1);
const mesStr = primerDia.toISOString().split('T')[0]; // '2026-12-01'
return { mes: mesStr };
```

### Node 3: Supabase — obtener clientes activos

```
Type: HTTP Request
Method: GET
URL: {{ $env.SUPABASE_URL }}/rest/v1/b2b_clients?status=eq.activo&select=id,name,phone,tenant_id
Headers:
  apikey: {{ $env.SUPABASE_SERVICE_KEY }}
  Authorization: Bearer {{ $env.SUPABASE_SERVICE_KEY }}
```

Resultado: array de 6 clientes con id, name, phone, tenant_id.

### Node 4: Split in Batches (batchSize: 1)

Itera sobre cada cliente. Los nodes 5, 6, 7 se ejecutan una vez por cliente.

### Node 5: Supabase — upsert fila cierre_mensual

```
Type: HTTP Request
Method: POST
URL: {{ $env.SUPABASE_URL }}/rest/v1/cierre_mensual
Headers:
  apikey: {{ $env.SUPABASE_SERVICE_KEY }}
  Authorization: Bearer {{ $env.SUPABASE_SERVICE_KEY }}
  Content-Type: application/json
  Prefer: resolution=merge-duplicates,return=representation

Body (JSON):
{
  "tenant_id": "{{ $json.tenant_id }}",
  "client_id": "{{ $json.id }}",
  "mes": "{{ $('Set').item.json.mes }}",
  "status": "pendiente"
}
```

El `Prefer: resolution=merge-duplicates` evita error si la fila ya existe
(idempotente: re-ejecutar el cron el mismo dia no crea duplicados por el UNIQUE constraint).
Devuelve la fila con su `id` para los siguientes nodes.

### Node 6: HTTP Request — enviar WA via Chatwoot

Chatwoot maneja el envio a traves del canal WhatsApp Business vinculado.

**Paso 6a: buscar o crear contacto en Chatwoot**

```
Method: GET
URL: {{ $env.CHATWOOT_URL }}/api/v1/accounts/{{ $env.CHATWOOT_ACCOUNT_ID }}/contacts/search
Headers:
  api_access_token: {{ $env.CHATWOOT_API_TOKEN }}
Params:
  q: 57{{ $json.phone }}
  include_contacts: true
```

Si `payload.contacts` esta vacio, crear el contacto:

```
Method: POST
URL: {{ $env.CHATWOOT_URL }}/api/v1/accounts/{{ $env.CHATWOOT_ACCOUNT_ID }}/contacts
Body:
{
  "name": "{{ $json.name }}",
  "phone_number": "+57{{ $json.phone }}"
}
```

**Paso 6b: crear conversacion outbound**

```
Method: POST
URL: {{ $env.CHATWOOT_URL }}/api/v1/accounts/{{ $env.CHATWOOT_ACCOUNT_ID }}/conversations
Headers:
  api_access_token: {{ $env.CHATWOOT_API_TOKEN }}
  Content-Type: application/json
Body:
{
  "inbox_id": {{ $env.CHATWOOT_WHATSAPP_INBOX_ID }},
  "contact_id": <id del contacto>,
  "additional_attributes": {
    "origen": "cierre_mensual_dia1",
    "mes": "{{ $('Set').item.json.mes }}"
  }
}
```

**Paso 6c: enviar mensaje**

```
Method: POST
URL: {{ $env.CHATWOOT_URL }}/api/v1/accounts/{{ $env.CHATWOOT_ACCOUNT_ID }}/conversations/<conv_id>/messages
Headers:
  api_access_token: {{ $env.CHATWOOT_API_TOKEN }}
  Content-Type: application/json
Body:
{
  "content": "<ver texto de mensaje abajo>",
  "message_type": "outgoing",
  "private": false
}
```

### Node 7: Supabase — actualizar cierre_mensual

```
Method: PATCH
URL: {{ $env.SUPABASE_URL }}/rest/v1/cierre_mensual?client_id=eq.{{ $json.id }}&mes=eq.{{ $('Set').item.json.mes }}
Headers:
  apikey: {{ $env.SUPABASE_SERVICE_KEY }}
  Prefer: return=minimal

Body:
{
  "status": "solicitado",
  "extracto_solicitado_at": "{{ new Date().toISOString() }}"
}
```

## Texto del mensaje (dia 1)

```
Hola {{ nombre_contacto }}, buenas!

Te escribimos desde Contexia para el cierre contable de {{ mes_anterior }}.

Por favor comparte el extracto bancario de tu cuenta principal correspondiente
a {{ mes_anterior }}.

Puedes enviarlo aqui directamente o por correo a contabilidad@contexia.co

Gracias!
```

Variables:
- `{{ nombre_contacto }}`: `b2b_clients.contact_name` si existe, si no `b2b_clients.name`
- `{{ mes_anterior }}`: nombre del mes anterior en espanol, ej. "noviembre 2026"

Calculo de mes anterior en n8n:
```javascript
const meses = ['enero','febrero','marzo','abril','mayo','junio',
                'julio','agosto','septiembre','octubre','noviembre','diciembre'];
const ahora = new Date();
const mesAnterior = ahora.getMonth() === 0 ? 11 : ahora.getMonth() - 1;
const anio = ahora.getMonth() === 0 ? ahora.getFullYear() - 1 : ahora.getFullYear();
return { mes_anterior: `${meses[mesAnterior]} ${anio}` };
```

## Variables de entorno requeridas (n8n Credentials)

| Variable | Descripcion |
|----------|-------------|
| `SUPABASE_URL` | URL del proyecto Supabase |
| `SUPABASE_SERVICE_KEY` | Service role key (bypasa RLS) |
| `CHATWOOT_URL` | URL de la instancia Chatwoot |
| `CHATWOOT_ACCOUNT_ID` | ID de la cuenta en Chatwoot |
| `CHATWOOT_API_TOKEN` | Token de API de Chatwoot |
| `CHATWOOT_WHATSAPP_INBOX_ID` | ID del inbox WhatsApp Business en Chatwoot |

Todos los secretos en Railway variables o n8n Credentials. Nunca en git.
Referencia en: `secrets/chatwoot-credentials.ref.md` (crear en Wave 5).

## Requisito critico: WhatsApp Template Messages

Los mensajes del dia 1 llegan a clientes que pueden tener mas de 24h sin conversacion
activa. Meta requiere usar un **HSM template aprobado** para mensajes fuera de la
ventana de 24h.

**Opciones:**

1. **Template aprobado (recomendada):** Crear y aprobar un template en Meta Business Manager
   antes del 1 de diciembre. El template puede ser simple:
   "Hola {{1}}, te escribimos para el cierre contable de {{2}}. Favor compartir extracto."
   Aprobar con Meta tarda 24-48h.

2. **Contacto previo manual (alternativa para diciembre):** Tatiana envia un mensaje
   a cada cliente antes del 30 de noviembre para activar la ventana de 24h. El dia 1
   el sistema responde dentro de esa ventana. No escala a largo plazo.

3. **Usar template de Chatwoot (si disponible):** Si Chatwoot tiene templates registrados
   con Meta para la cuenta WA Business, usarlos via el endpoint de campaigns.

**Decision del operador (2026-11-19):** Opcion 1 confirmada. Aprobar template HSM en
Meta Business Manager antes del 28 de noviembre (aprovacion tarda 24-48h).

Sugerencia de template (categoria UTILITY, idioma es):
- Nombre: `contexia_solicitud_extracto`
- Cuerpo: "Hola {{1}}, te escribimos desde Contexia para el cierre contable de {{2}}. Por favor comparte el extracto bancario de tu cuenta principal. Puedes enviarlo aqui directamente o a contabilidad@contexia.co. Gracias."
- Variables: {{1}} = contact_name, {{2}} = mes anterior ("noviembre 2026")

En el Node 6c de n8n, cuando el template este aprobado, usar:
```json
{
  "content": "",
  "content_attributes": {
    "type": "template",
    "template": {
      "name": "contexia_solicitud_extracto",
      "language": { "code": "es" },
      "components": [
        {
          "type": "body",
          "parameters": [
            { "type": "text", "text": "{{ contact_name }}" },
            { "type": "text", "text": "{{ mes_anterior }}" }
          ]
        }
      ]
    }
  }
}
```

## Idempotencia

El flow es idempotente:
- Upsert con `resolution=merge-duplicates` no duplica filas si ya existen
- Si el mensaje ya fue enviado (`extracto_solicitado_at IS NOT NULL`), el Node 7 actualiza
  timestamps pero no re-envia el mensaje (agregar condicion IF en n8n: skip Node 6 si
  `extracto_solicitado_at` ya esta poblado)
- Re-ejecutar manualmente el dia 1 es seguro

## Notas para Wave 3

Wave 3 es el recordatorio del dia 3. Reutiliza el mismo patron pero filtra:
```sql
WHERE mes = :mes AND status IN ('solicitado', 'pendiente')
  AND recordatorio_enviado_at IS NULL
```
El mensaje del recordatorio es mas corto. Ver wave-3-dia3-flow.md.

## Acceptance gates de esta wave

- [ ] Workflow n8n creado y exportado (JSON)
- [ ] Variables de entorno documentadas
- [ ] Texto del mensaje aprobado por operador
- [ ] Opcion de template WA seleccionada por operador
- [ ] Flow probado en modo dry-run (sin enviar WA real) antes de Wave 5
