# CAP-04 — Activación de borradores de SOP aprendidos

Fecha: 2027-01-01. `agente` main `4e40c8e`, solo lectura, inspección estática. Sin pruebas ejecutadas ni despliegue certificado.

## Veredicto

CAP-04 verificado, con matiz importante: el circuito ya no está vacío. Hay aprendizaje, propuesta, revisión del propietario y borrador inactivo cableados tras interruptor. Lo que no existe es el último metro productivo: publicar (stage) y activar ese borrador. Las funciones existen y están probadas en unidad; nadie las llama en producción.

Estados hoy: aprendido → propuesto → revisado → borrador inactivo → **pendiente de publicación** (así lo dice la propia UI) → nunca staged → nunca activo por esta vía.

## Lo que sí está conectado

1. **Aprendizaje.** `LearningObserver.observe` (`apps/server/src/engine/learning/observer.ts`) solo cuenta éxito confirmado: `achieved` + `verified` + evidencia fact/observation, con dedupe durable por observación y por éxito confirmado (replay no suma). Al quinto éxito de la misma firma crea `procedural-learning` con `status:"proposed"`, `authority:"none"`, `status:"design-only"`, `ordered:false`. La firma aprendida nunca se convierte sola en procedimiento: eso es diseño, no bug.
2. **Revisión.** `learningReviewRoutes` (`apps/server/src/skills/learning-review-routes.ts`) lista candidatos, sirve el borrador y acepta decisión approve/reject. Solo propietario del tenant, tenant no suspendido, scope comprobado y reautorizado antes de responder/escribir. Approve exige especificación explícita y evidencia vigente (patrón `proposedAsSop`, `successCount>=5`); crea el borrador con `prepareFromCandidate` y marca el candidato `approved` con `draftId`/`sopId` e `inputDigest`. Replay de la misma decisión devuelve la misma review; decisión distinta, 409.
3. **Borrador.** `PatternDraftStore.prepareFromCandidate` (`pattern-drafts.ts`) vincula candidato y borrador por digests (`pattern-candidate-links`, authority none), compila con `PatternCompiler` —que ya exige `sopGovernedPath` por paso, CAP-07— y guarda SOP `active:false`. Test `tests/campaign-block6.test.ts` cubre approve/reject y borrador inactivo.
4. **Interruptor.** Servidor: `AGNTIA_LEARNING_REVIEW=true` monta `/api/sops/learning` (`app.ts:1676-1679`); web: `VITE_AGNTIA_LEARNING_REVIEW=true` muestra «Recetas propuestas» (`SettingsMenu.tsx:197,243`, `LearningReview.tsx`). Por defecto en `.env.example`: false. Sin ambos interruptores, la propuesta existe en datos pero nadie la enseña — coincide con `docs/pendientes/MAPA-CAPACIDADES.md` y `PIEZAS-SUELTAS.md`, que además están desactualizados: ya hay ruta y UI tras flag.

## Dónde se corta

1. **Sin llamador productivo de stage/activate.** `stageApprovedPattern` y `activateApprovedPattern` (`pattern-publication.ts`) solo aparecen en su definición y en `tests/viva-pattern-integrity.test.ts`. Búsqueda en `apps/` devuelve únicamente la definición. No hay ruta, servicio, worker ni botón que los invoque. La UI lo reconoce: tras aprobar dice «Borrador guardado. Pendiente de publicación» y solo ofrece «Ver borrador inactivo» (`LearningReview.tsx`).
2. **Sin implementación del puerto de aprobación.** Stage y activate exigen `ports.assertApproved(scope, digest, approvalId)` —aprobación formal ligada a digest exacto, dos aprobaciones distintas: la de activación no puede ser la de staging— y activate además un `EventBus`. En `apps/` no hay composición que implemente ese puerto para patrones; en el test es `assertApproved: async()=>{}`. Es decir: falta decidir qué es una aprobación en producto (tarjeta en chat tipo permiso/recibo, firma del propietario, caducidad, revocación) y quién la emite. Sin eso, montar un endpoint sería inventar autoridad.
3. **La especificación no queda guardada.** Approve recibe `specification` y solo persiste su `inputDigest` en la review; el borrador guarda SOP compilado y digests de patrones, no la especificación original (que incluye `timestamp` y definiciones). Stage/activate necesitan recompilar desde ese `input` exacto para comprobar que el digest no ha derivado. La UI además limpia el textarea tras aprobar. Resultado: aunque mañana exista el endpoint, los borradores ya aprobados no podrán publicarse sin que el propietario reconstruya la especificación idéntica. Hay que persistir la especificación con el borrador (o cambiar stage/activate para verificar contra el borrador guardado, decisión de diseño con auditoría cruzada).
4. **Especificación a mano en JSON.** La UI muestra firma, éxitos y fallos, y pide pegar la especificación revisada en un textarea. No genera una propuesta de especificación desde la firma/evidencia, ni diff, ni explicación de pasos/riesgos. Correcto que la firma no se auto-convierta; pero hoy «revisar receta» exige que el propietario escriba el JSON del compilador. Operabilidad: el agente debería proponer la especificación y el humano corregir/aprobar, nunca al revés.
5. **Decisión terminal sin reapertura.** Candidato `approved`/`rejected` no admite nueva decisión (409). Si el borrador queda stale por cambio de contrato/bundle —el compilador invalida el digest, probado en `viva-pattern-integrity`— no hay camino de re-revisión con especificación nueva ni estado «caducado» visible. El borrador muere en silencio.
6. **Recortes silenciosos en la lista.** `db.list(limit:100)`, filtro en memoria y `slice(0,20)` sin declarar recorte (mismo patrón CAP-06). Con más candidatos, algunos no se enseñan y nadie sabe que faltan.
7. **Store crudo frente a tenant-scoped.** Stage/activate/reconcile reciben `Store`, mientras las rutas de revisión usan `TenantScopedStore`. La composición productiva debe resolver esa frontera sin crear segunda verdad de scope (antecedente en docs legacy AG08: no montar sin ese cableado).

## Lo que la activación no haría sola

Aunque se monte, activar no concede autoridad de ejecución: lo dicen los propios comentarios de `pattern-publication.ts`. Después mandan admisión gobernada (CAP-07), `allowedTools` por rol, fence de publicación en `sop-fence.ts`, disponibilidad (CAP-05/06/08) y recibo. Y el CRUD de SOPs (`sop-routes.ts`) ya protege un SOP publicado: no se edita ni borra por CRUD; revisarlo es nueva publicación. Ojo al atajo contrario: `POST /api/sops` acepta SOP activo por CRUD sin pasar por Pattern Factory; eso es otra vía de entrada que la campaña debe tener censada, no usarla para «activar» borradores aprendidos saltándose las dos aprobaciones.

## Gate de ejecución propuesto (puede fallar)

Orden: no montar endpoint hasta cerrar aprobación y especificación.

1. Persistir la especificación aprobada junto al borrador (con digest), o rediseñar stage/activate para verificar contra borrador guardado; migración/declaración honesta para borradores ya aprobados sin especificación: no publicables, re-revisión.
2. Definir aprobación de producto reutilizando tarjeta permiso/recibo del chat: quién aprueba, digest exacto que ve, caducidad, revocación, dos aprobaciones independientes (stage y activate), evidencia en bus/memoria. Implementar `assertApproved` real en composición confiable, nunca booleano del cliente.
3. Ruta/servicio productivo stage → activate con scope tenant/owner resuelto como en revisión, `Store`/`TenantScopedStore` reconciliados, idempotencia y `reconcilePatternActivation` conectado para resultado incierto.
4. UI: estado completo del candidato (propuesto, borrador, staged, activo, caducado/stale con motivo), especificación propuesta por el sistema y editable, diff contra SOP vigente si existe, botones publicar/activar solo cuando el estado lo permite, recortes declarados.
5. Re-revisión: borrador stale o rechazado puede volver a propuesta con motivo registrado, sin borrar historia.
6. Censo visible: candidatos, borradores sin publicar, staged sin activar, activos por esta vía; y censo de la vía CRUD activa para no confundir orígenes.

Criterio de paso: un patrón aprendido con cinco éxitos confirmados recorre en la app real propuesta → especificación propuesta y corregida → borrador → aprobación stage → staged inactivo → segunda aprobación → activo con evento `sop.pattern.activated` → admisión gobernada lo acepta o lo rechaza con motivo → recibo en chat. Y las pruebas negativas: misma aprobación para stage y activate rechazada; contrato cambiado entre stage y activate bloquea con motivo visible; replay de decisión/stage idempotente; resultado incierto reconciliado sin afirmar activo sin evento confirmado.

Siguiente gate del orden inicial: circuito completo y pruebas de caída (`06-pruebas-caida`), porque CAP-01 a CAP-08 ya están auditados; o, si Alfonso prefiere ejecutar antes de seguir auditando, el primer corte ejecutable es CAP-02+01 (esquemas) por ser el que desbloquea comprensión del planner.
