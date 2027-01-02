# Receipt, memoria y bus — 2027-01-02

Inspección estática, `agente` solo lectura, main `4e40c8e`. Sin pruebas ejecutadas ni despliegue certificado. Complementa `2027-01-01-recibo-tarjeta-chat.md`: aquel verificó la tarjeta en el chat; este mira el circuito entero — recibo de efecto, memoria que nace de él y bus que lo transporta.

## Veredicto corto

Este frente está mejor que en diciembre y mejor de lo que sugiere la lista de pendientes. La taxonomía de outcome es honesta, el recibo de operación junta pruebas sin guardar otra verdad, la memoria distingue aprobado/aceptado/incierto/confirmado al contarlo, y el bus cognitivo es durable de verdad: diario con secuencia, cursor por consumidor, lease con fence, inbox con reintentos y dead-letter que bloquea en vez de saltar. Lo que falta no es el mecanismo: es la unión entre almacenes de memoria, el replay operativo de proyecciones (no solo de turno) y la cobertura del recibo fuera de las herramientas del chat.

## Receipt de efecto: verificado

- `apps/server/src/engine/execution/outcome.ts`: cinco clases — rechazado antes de despacho, fallido sin efecto, aceptado, confirmado, desconocido. Solo hay `retrySafe` con declaración positiva de ausencia de efecto; un error genérico tras despacho, un `confirmed` declarado en un error o marcadores contradictorios caen a `unknown` y exigen conciliación. Un valor devuelto sin discriminante explícito también es `unknown`: devolver no prueba éxito.
- `apps/server/src/engine/authority/effects.ts`: una sola respuesta a «¿se hizo?» juntando decisión, tarea y reservas, sin guardar otra verdad. Aceptado no es confirmado; pruebas contradictorias dan incierto; una tarea que dice «hecho» sin reserva que lo respalde da incierto; paso confirmado sin claim confirmado da incierto. Etapas: pendiente, denegado, aprobado, en marcha, aceptado sin confirmar, confirmado, parcial, sin efecto, incierto, reconciliado ejecutado/no ejecutado.
- Manual `docs/manual/08-RUNTIME.md`: `GET /api/operations/receipts/:id` y reconciliación `POST …/reconcile` solo por quien puede aprobar, una vez, sin repetir ni deshacer; la reserva conserva lo que demostró y al lado queda quién lo aclaró. Checkpoint no sustituye recibo de efecto; idempotencia con binding exacto a operación y entrada.
- Recibo-tarjeta de chat ya verificado el 2027-01-01: se abre antes de ejecutar y si no abre no se ejecuta.

Cortes que quedan, ya anotados y no re-verificados en vivo: cobertura fuera de herramientas de chat (workers, SOP, cron, Code, juego, interfaz), botón «ver el recibo entero» pendiente según `docs/coherencia/pendientes.md` (29-12-2026, marcado D: afirmado por otro documento), y Presenter poniendo el recibo nuevo en el contexto de Fast en el mismo turno.

## Memoria: honesta, en almacenes separados

- `apps/server/src/engine/cognition/v2/receipt-kinds.ts`: qué recuerdos puede dejar un hecho. Decisión aprobada se recuerda como aprobada, no como hecha («Que esté aprobado no quiere decir que esté hecho»); aceptado se cuenta como aceptado sin confirmar; incierto se cuenta como «no se sabe, comprobar antes de repetir»; lección de fallo nunca de algo en duda. Validación de esquema y fuente antes de recordar; el resultado viaja como dato, nunca como orden.
- `receipt-memory.ts`: `ReceiptMemoryProjector` lee el diario con cursor propio (`receipt-memory-v1`), congela la marca canónica antes de procesar, no avanza más allá de un evento cuya proyección va detrás (`MEMORY_PROJECTION_PENDING`), comprueba revocación e identidad (tenant, actor, revisión de política) y digest antes de derivar. Consolidación acotada: solo episodios de la misma operación, máximo 8, nunca síntesis entre trabajos arbitrarios.
- Manual 08, tabla «Qué recuerda quien contesta»: lo decidido/hecho, lección de fallo, aviso de campana y decisión/reserva/recibo tienen escritor, lector, dueño y forma de quitarse distintos. Elia, Agntia Code y Gonzo tienen lo suyo aparte. Si la memoria se atasca, sale en Estado y no se da por recordado.
- Pendiente documentado: «Memorias en almacenes separados, con unión parcial. La de Elia está aparte a propósito» (`docs/coherencia/pendientes.md`). Es decir: la separación de Elia es diseño, la unión parcial del resto es el corte. Borrar un chat sin «olvidar» deja su resumen y el agente puede recordarlo en un chat nuevo: pregunta abierta al fundador en el mismo documento, no bug declarado.

## Bus: durable el cognitivo, con apartados el de listeners

- Diario cognitivo (`storage.ts`): `cognition_v2_events` con secuencia por tenant asignada bajo lock en la misma transacción, unicidad por `event_id`, índices de censo y replay por correlación. `cognition_v2_cursors` por consumidor con fence y lease; `DurableProjector.batch` procesa de uno en uno en orden estricto (secuencia = posición+1 o error de integridad), cursor+recibo+proyección confirman juntos, inbox con `retry` y backoff, a los 4 intentos `dead_letter`, y un dead-letter bloquea el avance: no se salta un evento fallido para seguir con el siguiente.
- Observación (`observation/circuit.ts`): censo del bus con cursor, lag frente al último evento, inbox por estado y problemas (retry/dead_letter, límite 30); cadena causal de un evento con estado por consumidor; `retryDeadLetter` devuelve la carta muerta a retry sin adelantarla. Replay de turno en la UI (`ReplayPanel.tsx`): recorrido Fast/Slow/conocimiento sin re-ejecutar y sin mostrar texto del chat.
- Bus de listeners (`events/bus.ts`): publicación con sobre causal gobernado, dedupe con binding, notificación post-commit con outcome honesto si la transacción queda incierta; lo que un oyente deja aparte queda en `events-set-aside` y se lista en observación; eventos sin empresa en bandeja aparte. Este bus no tiene cursor por consumidor como el cognitivo: su garantía es apartado visible, no replay ordenado.
- Pendientes documentados: Observatorio diario no conectado (bus, grafo y Slow sin datos en producción, 29-12-2026) y cinco piezas retiradas el 26-12-2026 sin equivalente completo, entre ellas repetición de eventos y resumen del bus, en la etiqueta `antes-del-cierre`.

Hipótesis, no bugs: que el lag y los dead-letter del censo lleguen a una superficie que Alfonso mire a diario (Estado/campana) y no solo a observabilidad de administrador; que exista replay operativo de una proyección desde una secuencia dada sin tocar producción; que todo consumidor relevante esté en el diario cognitivo y ninguno crítico dependa solo del bus de listeners con apartados.

## Gate de ejecución, puede fallar

1. Censo de consumidores: cada consumidor con su bus, cursor o apartado, lag y dead-letter visibles en una sola vista por tenant; recortes declarados (hoy problemas a 30).
2. Replay de proyección en base desechable: desde secuencia X, un consumidor reconstruye y el resultado coincide por digest con el estado vivo; dead-letter en el camino bloquea y se ve, no se salta.
3. Unión de memorias sin fusionar almacenes: lectura recableada con permisos, procedencia y revocación cruzadas; lo hecho por un rol lo recupera otro solo si puede, y olvidar retira también lo derivado en el otro almacén. Elia sigue aparte a propósito.
4. Recibo fuera del chat: workers/SOP/cron/Code/juego/interfaz dejan recibo de efecto consultable con la misma etapa y el mismo «sin recibo no está hecho», y botón de recibo entero.
5. Incierto visible hasta reconciliar: ningún incierto caduca en silencio ni se reintenta solo; la campana/Estado lo mantiene hasta que una persona lo aclara o se reconcilia con evidencia.

Criterio de paso: matar el proceso entre despacho y confirmación en una operación real de prueba deja etapa incierta, memoria que dice «no se sabe», bus sin saltar el evento y reconciliación que cierra con quién y cuándo; y un segundo rol, mañana, recuerda eso mismo con su procedencia sin afirmar que se hizo.

Siguiente frente: contexto/Presenter/interfaz. Quedan después pruebas de caída y operación.
