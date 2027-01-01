# CAP-07 — admisión SOP con ruta gobernada por paso

Fecha: 2027-01-01. Alcance: `agente` main `4eb8c7257e546e411734deb4ce998b5657a03a5b`, solo lectura. Inspección estática; sin ejecutar pruebas ni certificar despliegue. No se escribe en `agente`.

## Veredicto

CAP-07 queda **verificado en código**, con matiz importante: la admisión no es débil en general —en modo no-legacy es bastante dura—, pero comprueba una cosa distinta de la que el executor exige después. Admisión pregunta «¿la capacidad existe en el catálogo, es sintácticamente compatible con un paso SOP y está permitida al rol?»; el executor pregunta además «¿tiene ruta gobernada real: adaptador runner o directo de solo lectura?». Un SOP puede pasar admisión, encolarse con fence firmado, y fallar en el primer paso no gobernado con `SOP_GOVERNED_ADAPTER_REQUIRED`. Es exactamente el «parece admisible y no es ejecutable» de la hipótesis.

El compilador de patrones ya cerró este hueco para su camino; la admisión normal de SOP, no. La decisión de ruta ya existe como función única —`governedSopPath` en `sop-fence.ts`, comentario `SOP_GOVERNED_PATH_V1`: «la misma decisión que aplica el executor, expuesta al catálogo y al compilador»—. Falta exponerla también a la admisión. Es recableado, no invención.

## Las tres comprobaciones, comparadas

### 1. Compilador de patrones — la completa

`apps/server/src/engine/execution/pattern-compiler.ts:50`: por cada paso expandido exige capacidad en snapshot, `sopCompatible`, versión exacta y `capability.sopGovernedPath` no nulo; si no, `PATTERN_CAPABILITY_NOT_EXECUTABLE`. Comentario propio: «no se compila un paso que el executor gobernado denegara siempre (C14); antes se publicaba y fallaba en ejecución». El catálogo (`pattern-catalog.ts:59`) calcula `sopGovernedPath` por contrato con `governedSopPath`.

### 2. Admisión `createTask` — dura, pero sin ruta

`apps/server/src/engine/service.ts:1437` (`createTask`), bloque no-legacy en `:1555-1568`:

- Principal: `canRequestGovernedSop`, solo `kind:"sop"` (`TASK_GOVERNED_ADAPTER_REQUIRED` para el resto), rol resuelto activo con el SOP en `role.sops`, delegación cerrada.
- Definición: SOP activo, id exacto, cada `step.tool` dentro de `role.allowedTools`.
- Fence: `sopCapabilityFence(sop, snapshot)` firma bundleRevision, publicationDigest y contractDigest por herramienta; publicación de patrón única o ambigüedad rechazada. El fence queda en `state` de la tarea antes de encolar.

Pero `sopCapabilityFence` (`apps/server/src/engine/execution/sop-fence.ts:8-17`) solo exige por herramienta: entrada en snapshot, `c.sopCompatible` y `sop.allowedTools.includes(id)`. No mira `c.sopGovernedPath`, aunque la entrada del snapshot ya lo trae calculado. Ahí está el corte exacto: una herramienta compatible y permitida pero sin ruta gobernada —p. ej. escritura sin adaptador runner, o con `requiresApproval`, o no idempotente fuera de la lista directa— pasa admisión.

En modo `legacy` no hay ni fence de admisión: el bloque entero se salta y la tarea se encola sin comprobar definición ni herramientas. Es el modo histórico; se anota como estado, no como bug nuevo.

### 3. Executor — deniega tarde, por paso

`apps/server/src/engine/sop-executor.ts`: `strict` si modo no-legacy o hay publicación de patrón (`:320`). Sin fence de admisión en no-legacy, `SOP_ADMISSION_FENCE_REQUIRED` (`:322`). Antes de cada paso, `assertCurrent(step)` (`:338-366`, llamada en `:403` y `:467`) revalida definición, principal, rol, fence contra snapshot vivo y, por paso con `tool !== "capability"`: entrada presente, adaptador gobernado con runner montado o `assertDirectSopStepSupported(entry)`, más PDP `canExecuteTool`. La ruta gobernada real hoy es estrecha a propósito (`sop-fence.ts`): directo solo 8 herramientas de lectura/interacción idempotentes sin aprobación (`ask_user`, `read_workspace`, `read_mail_thread`, `inspect_pdf`, `recall_memory`, `query_business`, `code_await`, `calculate`); runner solo `save_artifact`→artifacts y `code_run`→code-workspace, sin aprobación y con único destino de escritura declarado. Todo lo demás: `SOP_GOVERNED_ADAPTER_REQUIRED` 409 en ejecución, con la tarea ya encolada, checkpoint abierto y turno cognitivo abierto (`openSopTurn` va después de la validación inicial pero el fallo por paso llega dentro del bucle).

Dos excepciones honestas:

- Paso `tool:"capability"` (`runCapabilityStep`, `:528` y `:1163`): no pasa por `assertCurrent` de ruta porque su ruta es el `CapabilityRunner` con claim/recibo, aprobación vinculada y PDP del runner; denegaciones previas al despacho son `retry_safe`. Pero la admisión tampoco comprueba que el `capabilityId` fijo de `params` exista, esté instalado o sea invocable: eso se descubre en ejecución (`CAPABILITY_NOT_INSTALLED`, `CAPABILITY_RUNNER_REQUIRED`, `CAPABILITY_ROLE_REQUIRED`). Mismo patrón CAP-07 en versión capacidad: admisible en cola, imposible al llegar.
- Paso con `when` falso se salta sin ejecutar: un paso sin ruta pero condicionado puede no fallar nunca. La admisión no debe rechazar por un paso que quizá no corra sin declarar esa política; ver gate.

## Qué significa para la promesa central

Rompe «si no salió recibo, no está hecho» por el otro lado: sale tarea aceptada y encolada —parece hecho en curso— y el recibo final es un fallo que se pudo saber antes de encolar. Para el agente en paralelo que comunica lo que pasa, admisión debería poder decir al pedir: «este SOP no puede correr: el paso X usa Y sin ruta gobernada», con motivo, no descubrirlo el worker. Es el mismo principio que CAP-01/02 (comprensible antes de invocar) aplicado a procedimientos: ejecutable antes de encolar.

## Gate de ejecución propuesto (puede fallar)

Sin acortar código; terminar y recablear la decisión que ya existe:

1. **Fence con ruta.** `sopCapabilityFence` —o una comprobación hermana en admisión, sin romper el digest del fence ya firmado en tareas vivas— exige `entry.sopGovernedPath` no nulo por herramienta de paso, reutilizando `governedSopPath` del catálogo. Rechazo en `createTask` antes de insertar, con error tipado y motivo por paso/herramienta (p. ej. `SOP_STEP_NOT_GOVERNED` con stepId y tool), no 409 genérico en ejecución. Cuidado: cambiar el contenido del fence invalida comparaciones `assertSopFence` de tareas en curso; si se añade campo, migración o fence v2 declarado.
2. **Paso `capability` en admisión.** Validar en `createTask` que `params.capabilityId` es fijo sin `{{...}}`, existe en snapshot/registro y su contrato es invocable por el rol; o declarar explícitamente que esa comprobación queda en ejecución por diseño y que el paso opcional puede saltarse. Lo que no vale es silencio.
3. **Política `when`.** Decidir y escribir: paso condicionado sin ruta ¿bloquea admisión o se admite con aviso registrado? Mi propuesta: bloquea igual —la condición se evalúa con datos que pueden cambiar al reanudar— salvo que el paso sea `required:false` con salto declarado; en ese caso aviso en el recibo de admisión.
4. **Legacy declarado.** Si `legacy` sigue vivo, que la admisión legacy al menos registre en la tarea «sin fence de ruta» para que el informe no lo presente como gobernado. No cerrar legacy por la puerta de atrás en este gate.
5. **Pruebas que pueden fallar.** Integración: SOP activo con paso de escritura sin adaptador → `createTask` no-legacy rechaza y no existe fila en `tasks`; mismo SOP con paso directo de lectura y con `save_artifact` → admite con fence; paso `capability` con id inexistente → rechazo o aviso según política del punto 2; tarea viva con fence anterior sigue reanudando tras el cambio (compatibilidad de digest).

Criterio de paso del gate: ningún SOP admitido en modo no-legacy puede fallar en ejecución por `SOP_GOVERNED_ADAPTER_REQUIRED` debido a una herramienta ya conocida en admisión; si el catálogo cambia entre admisión y ejecución, el fallo sigue siendo posible pero entonces es cambio de revisión (`SOP_CAPABILITY_REVISION_CHANGED`), que es verdad, no sorpresa.

## No verificado / siguiente

- Qué SOPs reales activos hoy caerían con la comprobación nueva: hace falta censo contra datos vivos, no inspección estática. Antes de activar el rechazo, censo de SOPs activos por herramienta sin ruta, para no parar la empresa al endurecer (enlaza CAP-06 vista «por qué no disponible» y CAP-08 censo ejecutable).
- Si `capabilityMode` en producción es legacy o no-legacy: no verificado en despliegue; el veredicto cubre ambos modos por código.
- CAP-03 bindings WorkspaceDispatcher: siguiente gate del orden, porque cada binding nuevo es una ruta gobernada nueva que este gate empezará a exigir.

## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
