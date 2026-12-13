---
wave: 3
sprint: "swarms/Sprints/2026-11-19-lead-escalation-bridge/"
status: "completed"
completed: "2026-12-13"
---

# Wave 3: Mensaje a Tatiana (Template & Payload Spec)

## Read-Only Guardrail

This notification only reports the qualified lead context so Tatiana Barbosa can decide
and coordinate the initial consultation. It never commits dates, prices, or legal advice.

## In-Window WhatsApp Message Template (Direct Chatwoot Outbound)

```text
Nuevo lead listo para consulta inicial (Renta Natural)

Prospecto: {{ full_name }}
WhatsApp: {{ whatsapp_phone }}
Senales confirmadas:
1. Persona natural que necesita declarar renta
2. Tiene nocion de sus ingresos del ano
3. Quiere avanzar con el servicio
Contexto reciente: {{ last_message_excerpt }}

Accion sugerida: contactar por WhatsApp para agendar consulta inicial.
```

## Optional Out-of-24h HSM Template Fallback (`contexia_lead_listo_tatiana`)

- Category: `UTILITY`, Language: `es`
- Body: `Hola Taty, nuevo lead de Renta Natural listo para consulta inicial: {{1}} (WhatsApp: {{2}}). Confirmo las 3 senales de calificacion: {{3}}. Por favor contactarlo para agendar.`
- Variables: `{{1}} = full_name`, `{{2}} = whatsapp_phone`, `{{3}} = last_message_excerpt`.

## Sample Staging Dry-Run Output

```json
{
  "lead_id": "00000000-0000-0000-0000-000000000000",
  "tatiana_phone": "STAGING_TEST_PHONE_FROM_PRIVATE_CONFIG",
  "dry_run": true,
  "message": "Nuevo lead listo para consulta inicial (Renta Natural)\n\nProspecto: Prospecto Prueba\nWhatsApp: +573000000000\nSenales confirmadas:\n1. Persona natural que necesita declarar renta\n2. Tiene nocion de sus ingresos del ano\n3. Quiere avanzar con el servicio\nContexto reciente: Confirma ingresos 2025 y desea agendar declaracion.\n\nAccion sugerida: contactar por WhatsApp para agendar consulta inicial."
}
```
