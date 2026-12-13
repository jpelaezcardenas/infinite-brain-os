---
wave: 1
sprint: "swarms/Sprints/2026-11-19-cierre-documental-auto/"
status: "completed"
completed: "2026-11-19"
---

# Wave 1: Schema — cierre_mensual

## Goal

Inspeccionar tablas Supabase existentes, confirmar FK source, crear tabla `cierre_mensual`.

## Acceptance gates (from 03-acceptance-gates.md)

- [x] `cierre_mensual` existe en Supabase con FK a `b2b_clients`
- [x] Columnas: client_id, mes, extracto_solicitado_at, extracto_recibido_at,
  recordatorio_enviado_at, cierre_iniciado_at, notas
- [x] UNIQUE constraint en (client_id, mes)
- [x] 6 clientes activos confirmados en `b2b_clients`

## Discovery

### b2b_clients (tabla FK source)

9 filas total. 6 activos para el cierre:

| name | id | phone |
|------|----|-------|
| Ferez | 223f365f-... | 3182543988 |
| Lavadero de Carros | ed2b6a15-... | 3233729587 |
| Maderas y Maderas | 6f1c535f-... | 3017373074 |
| Medic | 8eb14604-... | 3155654430 |
| Repuestos Don Alvaro | e8962fa3-... | 3156511210 |
| Variedades Carlos | 98af5d4b-... | 3042023846 |

Tenant Contexia: `e2d30d09-6b96-4ebe-a79a-c6aff7a5df34`

Campo WhatsApp en b2b_clients: `phone` (text, sin prefijo +57).

### Columnas clave de b2b_clients

id (uuid PK), tenant_id, name, nit, status, monthly_fee_cents, phone, email, contact_name,
provision_status, plan_tier, service_band.

## Migration aplicada

Nombre: `create_cierre_mensual`
Fecha: 2026-11-19

```sql
CREATE TABLE public.cierre_mensual (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  tenant_id uuid NOT NULL,
  client_id uuid NOT NULL REFERENCES public.b2b_clients(id),
  mes date NOT NULL,
  status text NOT NULL DEFAULT 'pendiente'
    CHECK (status IN ('pendiente', 'solicitado', 'recibido', 'en_cierre', 'cerrado')),
  extracto_solicitado_at timestamptz,
  extracto_recibido_at timestamptz,
  recordatorio_enviado_at timestamptz,
  cierre_iniciado_at timestamptz,
  cierre_completado_at timestamptz,
  notas text,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (client_id, mes)
);
```

Indices: client_id, mes, status, tenant_id.
RLS: habilitado. Policy permissiva (service_role bypass). Backend usa service_role key.
Trigger: `cierre_mensual_updated_at` auto-actualiza `updated_at` en UPDATE.

## Status lifecycle

```
pendiente -> solicitado -> recibido -> en_cierre -> cerrado
```

- `pendiente`: fila creada pero sin accion (pre-cargada o esperando)
- `solicitado`: Hermes envio WA dia 1, `extracto_solicitado_at` poblado
- `recibido`: cliente confirmo, `extracto_recibido_at` poblado
- `en_cierre`: Tatiana inicio carga Siigo, `cierre_iniciado_at` poblado
- `cerrado`: ciclo completo, `cierre_completado_at` poblado

## Notas para Wave 2

- Para crear filas del mes de diciembre, hacer INSERT de 6 filas con
  `mes = '2026-12-01'`, `tenant_id = 'e2d30d09-...'`, y `client_id` de cada activo.
- El flow dia 1 debe: (1) INSERT fila si no existe, (2) UPDATE status a 'solicitado',
  (3) enviar WA via Hermes al `phone` de cada cliente.
- Numeros WA en b2b_clients.phone sin +57. Hermes/Meta Cloud API requiere formato
  internacional: agregar prefijo `57` al enviar (57 + phone).
- El flow dia 3 filtra WHERE mes = fecha_mes AND status != 'recibido' AND
  recordatorio_enviado_at IS NULL.
