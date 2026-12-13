---
wave: 3
sprint: "swarms/Sprints/2026-11-19-cierre-documental-auto/"
status: "completed"
completed: "2026-11-19"
---

# Wave 3: Flow dia 3 (recordatorio a no-respondedores)

## Goal

El dia 3 de cada mes, enviar un recordatorio de WhatsApp SOLO a los clientes que
aun no han confirmado la recepcion del extracto bancario. Poblar
`recordatorio_enviado_at` en `cierre_mensual`.

## Diferencias respecto a Wave 2

| Aspecto | Wave 2 (dia 1) | Wave 3 (dia 3) |
|---------|---------------|----------------|
| Cron | 0 13 1 * * | 0 13 3 * * |
| Clientes objetivo | Todos los activos | Solo los que NO han respondido |
| Filtro SQL | status = 'activo' en b2b_clients | status IN ('solicitado','pendiente') en cierre_mensual Y recordatorio_enviado_at IS NULL |
| Campo actualizado | extracto_solicitado_at + status='solicitado' | recordatorio_enviado_at (status sin cambio) |
| Template WA | contexia_solicitud_extracto | contexia_recordatorio_extracto |
| Accion si ya respondio | n/a | skip (no enviar) |

## Cron schedule

```
0 13 3 * *
```

UTC. Equivale a 8:00 AM Colombia (UTC-5). Ejecuta el dia 3 de cada mes.

## Query de seleccion (Node 2)

A diferencia de Wave 2 que consulta `b2b_clients`, este flow consulta `cierre_mensual`
joinando con `b2b_clients` para obtener el phone:

```sql
SELECT
  cm.id AS cierre_id,
  cm.client_id,
  cm.mes,
  bc.name,
  bc.phone,
  bc.contact_name
FROM public.cierre_mensual cm
JOIN public.b2b_clients bc ON bc.id = cm.client_id
WHERE
  cm.mes = date_trunc('month', current_date)::date
  AND cm.status IN ('solicitado', 'pendiente')
  AND cm.recordatorio_enviado_at IS NULL
  AND bc.status = 'activo';
```

Via Supabase REST API:

```
GET /rest/v1/cierre_mensual?
  mes=eq.{{ mes_corriente }}&
  status=in.(solicitado,pendiente)&
  recordatorio_enviado_at=is.null&
  select=id,client_id,mes,b2b_clients(name,phone,contact_name)
```

## Nodes del workflow n8n

### Node 1: Cron Trigger

```
Expression: 0 13 3 * *
Timezone: America/Bogota
```

### Node 2: Set — calcular mes corriente

Identico a Wave 2:

```javascript
const ahora = new Date();
const primerDia = new Date(ahora.getFullYear(), ahora.getMonth(), 1);
return { mes: primerDia.toISOString().split('T')[0] };
```

### Node 3: Supabase — obtener no-respondedores

```
Method: GET
URL: {{ $env.SUPABASE_URL }}/rest/v1/cierre_mensual
Params:
  mes=eq.{{ mes }}
  status=in.(solicitado,pendiente)
  recordatorio_enviado_at=is.null
  select=id,client_id,mes,b2b_clients(name,phone,contact_name)
Headers:
  apikey: {{ $env.SUPABASE_SERVICE_KEY }}
  Authorization: Bearer {{ $env.SUPABASE_SERVICE_KEY }}
```

Si el resultado esta vacio (todos respondieron), el workflow termina aqui.
Agregar un IF node: `{{ $json.length }} > 0` para continuar.

### Node 4: IF — hay no-respondedores?

```
Condition: {{ $json.length }} > 0
True: continua a Node 5
False: fin (todos respondieron, Tatiana sera notificada en Wave 4)
```

### Node 5: Split in Batches (batchSize: 1)

Itera sobre cada cliente sin respuesta.

### Node 6: HTTP — enviar WA recordatorio via Chatwoot

Mismo patron que Wave 2 Nodes 6a/6b/6c. Buscar o crear contacto, crear conversacion,
enviar mensaje con template `contexia_recordatorio_extracto`.

Payload del mensaje:
```json
{
  "content": "",
  "content_attributes": {
    "type": "template",
    "template": {
      "name": "contexia_recordatorio_extracto",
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

### Node 7: Supabase — poblar recordatorio_enviado_at

```
Method: PATCH
URL: {{ $env.SUPABASE_URL }}/rest/v1/cierre_mensual?id=eq.{{ $json.id }}
Body:
{
  "recordatorio_enviado_at": "{{ new Date().toISOString() }}"
}
```

Nota: NO cambia `status`. El status sigue siendo 'solicitado' hasta que el cliente
confirme y Wave 4 lo marque como 'recibido'.

## Template WA para recordatorio

Nombre: `contexia_recordatorio_extracto`
Categoria: UTILITY
Cuerpo sugerido:
"Hola {{1}}, te recordamos que aun esperamos el extracto bancario de {{2}} para el
cierre contable. Cuando lo tengas, envianoslo por aqui. Gracias."

Variables: {{1}} = contact_name, {{2}} = mes anterior.

**Submeter junto con `contexia_solicitud_extracto` en el mismo batch en Meta
Business Manager para aprobar los dos de una vez antes del 28 de noviembre.**

## Escenarios edge

| Escenario | Comportamiento |
|-----------|---------------|
| Todos los 6 respondieron antes del dia 3 | Node 4 IF falso, workflow termina limpio |
| Algunos respondieron, otros no | Solo los pendientes reciben recordatorio |
| Un cliente no existe en Chatwoot aun | Node 6a crea el contacto igual que en dia 1 |
| Flow se re-ejecuta en el dia 3 | `recordatorio_enviado_at IS NULL` previene doble envio |
| Wave 2 no corrio (no hay fila cierre_mensual) | Node 3 devuelve vacio, Node 4 IF falso |

## Idempotencia

El filtro `recordatorio_enviado_at IS NULL` garantiza que re-ejecutar el flow en el
dia 3 no envia un segundo recordatorio. Seguro ejecutar manualmente para debug.

## Notas para Wave 4

Wave 4 cubre el mecanismo de confirmacion:
- Como Tatiana (o el cliente) marca el extracto como recibido
- Recomendacion: label en Chatwoot "extracto-recibido" que el backend escucha via webhook
  para hacer UPDATE cierre_mensual SET status='recibido', extracto_recibido_at=now()
- Cuando el ultimo cliente pasa a 'recibido', notificar a Tatiana via WA
  que ya puede iniciar el cierre en Siigo

## Acceptance gates de esta wave

- [ ] Workflow n8n disenado y exportado (puede compartir el mismo JSON de Wave 2 con
  cambio de cron y logica de filtro)
- [ ] Template `contexia_recordatorio_extracto` sometido a aprobacion Meta junto con
  `contexia_solicitud_extracto`
- [ ] Flow probado en dry-run contra cierre_mensual de prueba
