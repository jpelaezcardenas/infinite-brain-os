---
wave: 5
sprint: "swarms/Sprints/2026-11-19-cierre-documental-auto/"
status: "in_progress"
started: "2026-11-23"
deadline: "2026-11-30"
external: true
requires_operator_approval: true
---

# Wave 5: Deploy a produccion

## Deadline

30 de noviembre de 2026. El ciclo automatico del 1 de diciembre debe estar activo.
Hoy es 2026-11-23. Quedan 7 dias.

## Prerequisitos (verificar antes de ejecutar cualquier paso)

| # | Prerequisito | Estado | Deadline |
|---|-------------|--------|----------|
| P1 | Templates Meta Business Manager sometidos | PENDIENTE | 28 nov |
| P2 | Templates Meta aprobados | depende de P1 | ~30 nov |
| P3 | Label `extracto-recibido` creado en Chatwoot | PENDIENTE | 29 nov |
| P4 | Webhook Chatwoot -> n8n configurado | PENDIENTE | 29 nov |
| P5 | `tatiana_wa_phone` insertado en `private_config` | PENDIENTE | 29 nov |
| P6 | Workflows n8n Wave 2, 3, 4 creados en n8n | PENDIENTE | 29 nov |
| P7 | Filas dic 2026 pre-insertadas en cierre_mensual | PENDIENTE | 30 nov |

## Plan de deploy por dia

### HOY 2026-11-23 (Claude ejecuta con confirmacion del operador)

**P7: Pre-insertar filas diciembre en cierre_mensual**

```sql
INSERT INTO public.cierre_mensual (tenant_id, client_id, mes, status)
SELECT
  '{{ tenant_id }}',
  id,
  '2026-12-01',
  'pendiente'
FROM public.b2b_clients
WHERE status = 'activo'
ON CONFLICT (client_id, mes) DO NOTHING;
```

Resultado esperado: 6 filas insertadas. Idempotente (ON CONFLICT DO NOTHING).

### 2026-11-23 a 11-24 (Operador hace en Meta Business Manager)

**P1 y P2: Someter templates WA**

Ir a Meta Business Manager > WhatsApp > Message Templates > Create Template

**Template 1: `contexia_solicitud_extracto`**
- Category: UTILITY
- Language: Spanish (es)
- Header: (ninguno)
- Body:
  ```
  Hola {{1}}, te escribimos desde Contexia para el cierre contable de {{2}}. Por favor comparte el extracto bancario de tu cuenta principal. Puedes enviarlo aqui directamente o a contabilidad@contexia.co. Gracias.
  ```
- Variables: {{1}} = nombre contacto, {{2}} = mes anterior ("noviembre 2026")
- Footer: (ninguno)
- Buttons: (ninguno para el MVP)

**Template 2: `contexia_recordatorio_extracto`**
- Category: UTILITY
- Language: Spanish (es)
- Body:
  ```
  Hola {{1}}, te recordamos que aun esperamos el extracto bancario de {{2}} para el cierre contable. Cuando lo tengas, envialo por aqui. Gracias.
  ```

Aprobacion tarda 24-48h. Someter hoy o manana a mas tardar.

### 2026-11-29 (Operador hace en Chatwoot + n8n, Claude ayuda con SQL)

**P3: Crear label en Chatwoot**
1. Settings > Labels > New Label
2. Titulo: `extracto-recibido`
3. Color: verde
4. Guardar

**P4: Configurar webhook Chatwoot -> n8n**
1. Settings > Integrations > Webhooks > New Webhook
2. URL: (URL del webhook n8n de Wave 4)
3. Events: marcar `Conversation Label Created`
4. Guardar

**P5: Insertar tatiana_wa_phone en Supabase**

```sql
INSERT INTO public.private_config (key, value)
VALUES ('tatiana_wa_phone', '57XXXXXXXXXX')
ON CONFLICT (key) DO UPDATE SET value = EXCLUDED.value;
```

Reemplazar `57XXXXXXXXXX` con el numero WA de Tatiana (con prefijo 57, sin +).

**P6: Crear workflows n8n**

Usando los specs de waves/wave-2-dia1-flow.md, wave-3-dia3-flow.md y wave-4-confirmation.md:
1. Crear Workflow Wave 2: "Cierre Mensual - Dia 1 Solicitud Extracto"
2. Crear Workflow Wave 3: "Cierre Mensual - Dia 3 Recordatorio"
3. Crear Workflow Wave 4: "Cierre Mensual - Confirmacion Label Chatwoot"

Variables de entorno n8n (Credentials):
- SUPABASE_URL, SUPABASE_SERVICE_KEY
- CHATWOOT_URL, CHATWOOT_ACCOUNT_ID, CHATWOOT_API_TOKEN
- CHATWOOT_WHATSAPP_INBOX_ID, CHATWOOT_WEBHOOK_SECRET

### 2026-11-30 (Test + go-live, con aprobacion explicita del operador)

**STEP 1: Test dry-run (sin enviar WA real)**

Verificar las 6 filas en cierre_mensual:
```sql
SELECT cm.id, bc.name, bc.phone, cm.mes, cm.status
FROM public.cierre_mensual cm
JOIN public.b2b_clients bc ON bc.id = cm.client_id
WHERE cm.mes = '2026-12-01'
ORDER BY bc.name;
```

Esperado: 6 filas, todas con status = 'pendiente'.

**STEP 2: Test de un cliente (REQUIERE APROBACION EXPLICITA)**

Antes de activar todos los workflows, hacer un envio manual a UN cliente:
- Elegir el cliente mas tolerante (sugerido: Medic o el que el operador prefiera)
- Ejecutar el Workflow Wave 2 manualmente con batchSize=1 para solo ese cliente
- Verificar que: (a) llega el WA, (b) cierre_mensual.status = 'solicitado', (c) timestamps poblados

**El operador debe confirmar explicitamente antes de este paso.**

**STEP 3: Activar todos los workflows**

Una vez confirmado el test:
1. Activar Workflow Wave 2 (cron se activa para el 1 dic)
2. Activar Workflow Wave 3 (cron se activa para el 3 dic)
3. Activar Workflow Wave 4 (webhook siempre activo)

**STEP 4: Verificacion final**

- [ ] Los 3 workflows aparecen como "Active" en n8n
- [ ] El webhook de Wave 4 responde con 200 OK a un ping de prueba
- [ ] Las 6 filas diciembre existen en cierre_mensual con status 'pendiente'
- [ ] Tatiana fue informada del nuevo proceso (ver mensaje sugerido abajo)

## Mensaje de briefing para Tatiana

Enviar a Tatiana (WhatsApp o donde prefiera) antes del 1 de diciembre:

```
Hola Tati! A partir del 1 de diciembre el sistema manda automaticamente
el mensaje de extracto a los 6 clientes a las 8am.

Tu parte es igual que antes: cuando recibas el extracto de cada uno,
solo aplica el label "extracto-recibido" en la conversacion de Chatwoot.
El sistema actualiza el estado solo.

Cuando el ultimo cliente confirme, te llega un mensaje de WhatsApp
diciendote que ya puedes iniciar el cierre en Siigo.

Cualquier pregunta me avisas!
```

## Rollback

Si algo falla en produccion despues de activar:
1. Desactivar los 3 workflows en n8n (1 click cada uno)
2. Tatiana envia los mensajes manualmente como antes
3. Revisar logs de n8n para identificar el error
4. No se pierde informacion: cierre_mensual tiene el estado actual de cada cliente

## Acceptance gates finales del sprint

- [ ] 1 dic 2026: 6 mensajes WA enviados automaticamente a las 8am
- [ ] Los 6 clientes reciben el mensaje correcto con sus nombres
- [ ] 3 dic: solo los lentos reciben recordatorio
- [ ] Tatiana puede marcar con label y recibe notificacion de completitud
- [ ] Tabla cierre_mensual tiene registro completo del ciclo
