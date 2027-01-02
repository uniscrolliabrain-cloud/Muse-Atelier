# Identidad y atribución — auditoría 2027-01-02

`agente` solo lectura, main `4e40c8e`. Inspección estática por búsqueda de código y audits Muse de diciembre; sin ejecutar código ni certificar despliegue. Distinguir verificado / documentado / hipótesis.

## Veredicto

La identidad ya no es el agujero de diciembre, pero tampoco es una sola semántica. Hay dos capas conviviendo: la nueva fail-closed (resolución de principal, tenant exigido, sobre causal en el bus) y restos de fallback inventado marcados en el propio código (`FALLBACK_TENANT_V1`, persona por defecto). El riesgo ya no es «todo se inventa», es que según el camino de entrada el sistema dice no o inventa, y la atribución de la cadena conversación → propuesta → efecto → recibo → memoria sigue sin un único hilo obligatorio.

## Lo que ya está bien (verificado en código)

- **Resolución de principal única en HTTP**: `resolveTenantPrincipal` (`apps/server/src/tenant-principal.ts`) resuelve JWT/sesión contra membresía y empresa activa; el tenant no lo elige el cliente. Enlace firmado sin tenant se rechaza salvo fallback legacy explícito (`app.ts`).
- **Tenant exigido, no inventado, en rutas nuevas**: `routes/views.ts` y `routes/analytics.ts` devuelven 403 `TENANT_REQUIRED` sin empresa resuelta; `inTenant()` en `app.ts` lanza 403 «Falta la empresa»; proyección de recibos kernel exige tenant del scope (`PROJECTION_TENANT_REQUIRED`).
- **Tenants reservados rechazados**: cognición V2 (`engine/cognition/v2/rls.ts`) y scheduler de observación tratan `system`/`default` como reservados, nunca empresas reales. En modo shared, `computer-routes.ts`/`computer-tools.ts` afirman que `default` es bug (`TENANT_ASSERT_NOT_DEFAULT_WIRED_V1`).
- **Persona no es actor**: el bus lo prohíbe por diseño (`PERSONA_IS_NOT_AN_ACTOR`, audit diciembre); `engine/events/types.ts` declara `actorKind: human|service` y que `source.personaId` es presentación, nunca sustituye al actor autenticado. Registro de personas con binding exacto por tenant/revisión/digest (`engine/agents/personas/registry.ts`): nombres y alias legacy no son evidencia.
- **Sobre causal en el bus**: `EVENTS_CAUSAL_ENVELOPE_V1` — `CausalLink` root/derived con `causationId`, `correlationId`, actor y tenant explícitos en el productor gobernado (`engine/events/bus.ts`, `types.ts`). Consumidores de auditoría persisten actor/actorKind/correlationId, con null honesto cuando falta.
- **Recibo atribuido al turno**: `Turno { tenantId, owner, threadId, messageId, personaId? }` (`recibos.ts`); la tarjeta de recibo nace atada a conversación y mensaje, no flotante.
- **Thought con procedencia**: provenance con `correlationId` HTTP → kernel (`kernel/graph/thought.ts`, `PROVENANCE_CORRELATION_V1`); el emisor al bus propaga actor, owner, tenant y correlación del thought.

## Cortes verificados hoy

1. **Fallback `default` vivo en producción** (`FALLBACK_TENANT_V1`): rate-limit en `browser.ts`, `rag-routes.ts`; identidad de contenedor en `computer.ts` (`tenantId = "default"` por defecto) y rutas computer; stream de notificaciones sin ctx. En clone-por-cliente es identidad histórica declarada; en shared es bug reconocido por el propio código. Dos semánticas según despliegue y camino.
2. **La auditoría misma inventa tenant**: `engine/audit-trail/service.ts` registra `tenantId: entry.tenantId ?? "default"` al denegar. Una denegación sin identidad queda atribuida a una empresa que no existe; invalida justo la evidencia que el gate quiere. Debe ser null + motivo.
3. **Persona por defecto Laia**: `personaId = "agntia-laia"` como parámetro por defecto en toolsets (team, mail, hojas, agenda, fichas) y `turn.personaId ?? "agntia-laia"` en chat-views y gift. Quien no es nadie resulta ser Laia: atribución falsa de experiencia profesional (I-2 de diciembre, sigue vivo). El recibo admite personaId opcional, pero las herramientas lo rellenan.
4. **Actor genérico en el bus**: el subscriber kernel actúa como `actorId: "bus-subscriber"`, rol system, heredando owner del evento y correlación si existe (`kernel/subscribers/events.ts`). Correcto como principal de servicio, pero aplana qué consumidor concreto causó el thought derivado; la cadena causal depende de que el evento trajera correlationId.
5. **Correlación opcional fuera de HTTP**: `correlationId` nace en el request (middleware/logger) y en el sobre causal es campo opcional; workers, cron, webhook y bus pueden emitir sin hilo. OBS-01 de diciembre sigue como hipótesis viva: sin correlación obligatoria en la entrada no-HTTP, el informe «cómo pensó y qué se aprobó» se reconstruye a mano.
6. **Atribución conversacional en la propuesta — a re-verificar**: en diciembre `OperationProposal` no llevaba personaId ni conversationId (C-04) y Fast se aplanaba a actor `"fast"`. Hoy hay piezas nuevas (sobre causal, recibo por turno, test viva-c10 que exige que ni otro hilo ni otra persona ni otra empresa hagan suya la causa), pero no localicé en esta pasada el campo de causa completo dentro del contrato de propuesta. Hipótesis, no bug afirmado: verificar contrato y productor antes de ejecutar.
7. **Entradas no-HTTP sin censo**: correo monotenant por configuración, WhatsApp por binding canal→tenant, voz con tenant/owner forzados al final de metadata, Code founder-only con sesión propia. Cada una resuelve identidad a su manera; no hay censo único entrada → resolución → rechazo que demuestre que ninguna inventa. Hipótesis a censar, no hallazgo cerrado.

## Gate de ejecución (puede fallar)

1. Censo de entradas: chat, correo, webhook (WhatsApp/Stripe), cron/scheduler, Code, juego, voz, enlaces firmados. Cada una: cómo resuelve `Identity { tenantId, actorId, personaId?, source }`, qué hace sin identidad, evidencia.
2. Cero fallback inventado en producción: grep CI de `FALLBACK_TENANT_V1`, `?? "default"`, `personaId = "agntia-laia"` fuera de tests/fixtures y de clone-por-cliente declarado; sin identidad, error tipado (`IDENTITY_UNRESOLVED` o el existente equivalente), cero escrituras.
3. Auditoría honesta: denegación sin identidad = tenant null + motivo, nunca `default`.
4. Persona opcional de verdad: toolsets reciben personaId del turno o ninguno; si falta, la herramienta declara hueco, no se disfraza de Laia. Recibo y memoria guardan la persona real o null.
5. Causa en todo: propuesta, decisión, ejecución, recibo, evento y memoria llevan causa { tenantId, actorId, personaId?, conversationId?, correlationId, causationId? }; correlación nace también en entradas no-HTTP (webhook/cron/worker) y viaja por bus y memoria.
6. Actor de servicio concreto por consumidor (no un genérico único), con causalidad derivada enlazada al evento origen.

Criterio de paso: petición sin identidad en cada entrada → rechazo tipado y cero escrituras, demostrado por test por entrada; grep de fallbacks en verde; una historia completa (chat → propuesta → aprobación → efecto → recibo → memoria → otro rol continúa) reconstruible solo por correlationId/causationId, con persona y conversación correctas en cada eslabón.

Siguiente frente: receipt/memoria/bus más allá del recibo de chat, o contexto/Presenter/interfaz.
