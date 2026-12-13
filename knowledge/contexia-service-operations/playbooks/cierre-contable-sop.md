---
id: "cierre-contable-sop"
aliases: ["cierre-contable-sop", "sop-cierre-contable"]
type: "Procedure"
namespace: "contexia-service-operations"
lifecycle_state: "research"
summary: "Six-step monthly accounting close SOP for Contexia's active B2B retainer clients, automating day 1 statement requests, day 3 reminders, and Tatiana's completion alert."
confidence: 0.94
retrieval_class: "domain"
export_class: "internal"
edges:
  - target: "[[canon-contexia-service-operations-core-doctrine]]"
    relation: "implements"
    confidence: 0.95
created: "2026-12-13"
---

# SOP: Cierre Contable Continuo Mensual (Ciclo de 6 Pasos)

Replaces the 6 simultaneous manual WhatsApp follow-up threads Tatiana Barbosa previously
ran at the start of every month for active B2B retainer clients listed in `support/client-list.md`.

## Trigger

Calendar day 1 of each month at 08:00 AM Colombia (`0 13 1 * *` UTC), when prior-month
bank statements and DIAN XML invoices become available.

## Inputs

- Active client list (`public.b2b_clients` with `status = 'activo'`, mapped operationally in
  `support/client-list.md`).
- Monthly tracking table `public.cierre_mensual` (`pendiente -> solicitado -> recibido -> en_cierre -> cerrado`) and `tools/supabase.md`.
- Approved Meta HSM templates (`contexia_solicitud_extracto`, `contexia_recordatorio_extracto`)
  and Chatwoot label `extracto-recibido` (`tools/chatwoot.md`).

## Steps (6-step monthly close cycle)

1. **Day 1 automatic bank statement request (automated):**
   Cron `cierre-mensual-dia1` upserts monthly rows in `public.cierre_mensual` (idempotent
   `UNIQUE (client_id, mes)`), sends HSM template `contexia_solicitud_extracto` via
   Chatwoot requesting the statement directly in WhatsApp or at `contabilidad@contexia.co`,
   and sets `status = 'solicitado'` and `extracto_solicitado_at = now()`.
2. **Day 3 reminder to non-responders + reception confirmation (automated):**
   - **What happens on day 3 if a client has not replied:** On day 3 at 08:00 AM Colombia
     (`0 13 3 * *` UTC), `cierre-mensual-dia3` queries ONLY rows in `public.cierre_mensual`
     where `mes = current_month`, `status IN ('solicitado', 'pendiente')`, and
     `recordatorio_enviado_at IS NULL` AND `extracto_recibido_at IS NULL`. Clients who
     already sent their statement (marked `recibido`) are skipped cleanly. Non-responders
     receive `contexia_recordatorio_extracto` and `recordatorio_enviado_at` is populated
     without altering `status`.
   - When a client sends the PDF/photo on WhatsApp or email, Tatiana applies the 1-click
     Chatwoot label `extracto-recibido`. Webhook flow `cierre-mensual-confirmacion` sets
     `status = 'recibido'` and `extracto_recibido_at = now()`. Once remaining pending rows
     for the month reach `0`, the flow dispatches a WhatsApp confirmation to Tatiana
     (`tatiana_wa_phone` from `public.private_config`): all 6 statements are ready.
3. **Siigo bank reconciliation (Tatiana, Entidad A):**
   Tatiana loads statements into Siigo and reconciles Cuenta 1110 Bancos.
4. **Monthly tax obligation review (Tatiana, Entidad A):**
   Reviews IVA, retencion en la fuente, and tax compliance checks.
5. **Financial statement generation (Tatiana, Entidad A):**
   Produces final Balance General and Estado de Resultados.
6. **Client delivery and Taty voice summary (Entidad A + Entidad B):**
   Delivers monthly close report in WhatsApp plus Taty voice summary on the mobile PWA.

## Escalation condition and rollback

- If any Chatwoot API call fails or a client phone number is not found in `b2b_clients`,
  stop that item, alert Juan David, and fall back to manual WhatsApp for that client.
- Production activation of the 3 n8n workflows remains gated on explicit operator approval
  and Meta template confirmation (Sprint `2026-11-19-cierre-documental-auto`, Wave 5).
