# 01 Identidad y atribución

Objetivo: una sola resolución identidad chat/correo/webhook/cron/Code/juego/voz; sin identidad, error tipado fail-closed, nunca tenant/persona/owner inventados.

Atribución: propuesta con persona, conversación, causa, correlación fuera de HTTP. Receipt sin atribución prueba que algo pasó, no quién lo causó.

## Estado auditado 2027-01-02

Informe: `../informes/2027-01-02-identidad-atribucion.md` (`agente` solo lectura, main `4e40c8e`).

Bien: `resolveTenantPrincipal` único en HTTP, tenant exigido 403 en rutas nuevas, tenants reservados `system`/`default` rechazados en cognición, persona ≠ actor en el bus, sobre causal `EVENTS_CAUSAL_ENVELOPE_V1`, recibo atado a turno/conversación/mensaje, thought con provenance y correlación.

Cortes verificados: fallback `default` vivo (`FALLBACK_TENANT_V1` en rate-limit, computer, notificaciones), auditoría que inventa tenant al denegar (`audit-trail/service.ts`), persona por defecto `agntia-laia` en toolsets, actor genérico `bus-subscriber`, correlación opcional fuera de HTTP. Hipótesis a re-verificar: causa completa dentro del contrato de propuesta y censo de entradas no-HTTP.

Gate: censo de entradas, cero fallback inventado con grep CI, auditoría null+motivo, persona opcional de verdad, causa en todo con correlación también no-HTTP, actor de servicio concreto por consumidor. Paso: sin identidad en cada entrada → rechazo tipado y cero escrituras; historia completa reconstruible solo por correlationId/causationId.

## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
