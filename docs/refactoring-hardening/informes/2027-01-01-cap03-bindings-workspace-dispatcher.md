# CAP-03 — bindings WorkspaceDispatcher: comandos cerrados, adaptador pendiente

Fecha: 2027-01-01. Alcance: `agente` main `4eb8c7257e546e411734deb4ce998b5657a03a5b`, solo lectura. Inspección estática; sin ejecutar pruebas ni certificar despliegue. No se escribe en `agente`.

## Veredicto

CAP-03 queda **verificado en código**, y con un matiz que cambia el orden de trabajo: no hay un corte, hay **dos cierres en serie**, ambos deliberados y fail-closed.

1. **El mapa está vacío a propósito.** `apps/server/src/engine/workspaces/governed-command-map.ts`: `BINDINGS` es `Object.freeze([])`. Comentario propio: «ningún comando se considera gobernado por estar declarado en un manifest. Cada entrada nueva debe nombrar una capability con ejecutor real, su version y su riesgo, y llega con la compilacion de la empresa (aspecto 12)». Sin binding, el puerto rechaza con `WORKSPACE_COMMAND_NOT_GOVERNED` y lo audita.
2. **Aunque hubiera binding, el ejecutor inyectado rechaza siempre.** En `apps/server/src/app.ts:604`, el `execute` del puerto es literal: `async () => ({ status: "rejected", reason: "WORKSPACE_COMMAND_RUNTIME_ADAPTER_PENDING" })`. Comentario en `:593-595`: «El mapa esta vacio y no hay ejecutores ws-* en tool-executors, asi que un vinculo futuro sin adaptador de runtime se rechaza en vez de llamar a module.handle».

Es decir: añadir bindings hoy no abre ninguna ruta. Primero tiene que existir el adaptador de runtime que ejecute la capability vinculada por el camino gobernado (claim, aprobación si el contrato la exige, recibo), y solo después cada binding es una ruta nueva. Esto enlaza con CAP-07: cada binding nuevo será una ruta gobernada que la admisión SOP empezará a exigir y reconocer.

No es un bug de seguridad; es lo contrario. El riesgo no es que se ejecute algo sin gobierno, es de operabilidad: 37 workspaces en `ALL_WORKSPACES` (`packages/workspaces/src/index.ts`, 01-gmail a 34-trello más 3 acme) declaran comandos y capacidades —p. ej. gmail declara 8 capacidades `email.*` y sus `COMMANDS` en el contrato—, la ruta `GET /:id` los anuncia (`commands: Object.keys(m.commands)` en `apps/server/src/routes/workspaces.ts`), pero ningún comando de workspace puede ejecutarse por esta vía. Declarado y descubrible, sí; invocable, no. Y la interfaz/agente no recibe el porqué de forma integral (eso es CAP-06).

## El circuito tal como está cableado

- **Dispatcher** (`apps/server/src/engine/workspaces/dispatcher.ts`, `dispatchCommand`): parsea contexto y sobre con esquemas estrictos, exige `bound` (workspace coincidente, `actorKind:"user"`, `permissions` vacío) y `authorizeRead` vigente; comando desconocido → `WORKSPACE_COMMAND_UNKNOWN`; versión distinta → `WORKSPACE_COMMAND_VERSION`; sin puerto inyectado → `WORKSPACE_GOVERNED_COMMAND_REQUIRED`. Nunca llama a `module.handle`: el catálogo es descriptivo, la ejecución pertenece al runtime (cabecera del archivo).
- **Puerto** (`governed-command-port.ts`): busca binding por `workspaceId + commandId + version` exactos; sin binding → denegado auditado `workspace.command.denied` / `WORKSPACE_COMMAND_NOT_GOVERNED`; con binding exige `authorize(context)` —en `app.ts:598-603`: membership vigente, usuario activo y permiso `actions.approve` del tenant—; si no, `WORKSPACE_COMMAND_FORBIDDEN` auditado. Con binding y autoridad, llama al `execute` inyectado y audita `workspace.command.ok|rejected|deferred` con `capabilityId` y motivo.
- **Ruta HTTP** (`routes/workspaces.ts`, `POST /:id/command`): principal humano resuelto por middleware, sobre con `workspaceId` forzado al módulo de la ruta, y traducción de motivos a HTTP: `WORKSPACE_GOVERNED_COMMAND_REQUIRED` y `WORKSPACE_COMMAND_RUNTIME_ADAPTER_PENDING` → 503; scope/forbidden → 403; resto de rechazos (incluido `NOT_GOVERNED`) → 409.
- **Puente de capacidades** (`bridge.ts`, CAP-02): registra las capacidades declaradas de los workspaces en el registro plano con `inputs:{}`/`outputs:{}`, sin ejecutor detrás para las `ws-*`. Una capability registrada por el puente no es una ruta ejecutable: es declaración. Por eso un binding que apuntara a una de esas capabilities seguiría sin ejecutor real aunque el adaptador existiera, salvo que el adaptador resuelva contra ejecutores reales y rechace lo que no los tenga.

## Qué está bien y no hay que tocar

- Fail-closed en las dos capas, rechazo explícito con motivo estable y auditoría de la denegación. Nada se ejecuta por estar declarado.
- El test escrito `tests/workspaces/governed-command.test.ts` cubre exactamente el contrato: con el mapa vacío todo se rechaza y audita sin ejecutar ni llamar `handle`; con binding sin autoridad se deniega antes del runtime; con binding y autoridad ejecuta el ejecutor gobernado inyectado, no `module.handle`; otra versión no está gobernada. Tests escritos, no ejecutados en esta auditoría.
- La autoridad exigida (`actions.approve`) es humana y vigente, no un permiso guardado en el sobre: `permissions` del contexto debe venir vacío y el dispatcher lo exige.

## Huecos que sí importan para el hardening

1. **Adaptador antes que bindings.** El orden «rellenar el mapa» es trampa: con el `execute` actual, un binding solo cambia el motivo de rechazo de `NOT_GOVERNED` (409) a `RUNTIME_ADAPTER_PENDING` (503). El trabajo real es el adaptador: resolver `binding.capabilityId` contra el registro vivo, exigir ejecutor real, ejecutar por CapabilityRunner/kernel con claim, aprobación según contrato y recibo, y devolver `CommandResult` con `entityId`/motivo. Sin eso, CAP-03 no se cierra.
2. **Binding sin validación cruzada.** `GovernedCommandBinding` es solo `{workspaceId, commandId, version, capabilityId, risk}`. Nada comprueba al arrancar que el workspace y comando existan, que la capability exista con ejecutor, ni que `risk` coincida con el contrato de la capability. Un binding mal escrito fallaría en silencio como `NOT_GOVERNED` (si el id no casa) o como rechazo del adaptador. Hace falta censo/validación de arranque que pueda fallar: binding huérfano = error visible, no comando muerto.
3. **Riesgo duplicado.** El `risk` del binding y el del contrato de capability pueden divergir; la fuente de verdad debe ser el contrato, y el binding como mucho declararlo para que la validación lo contraste. Si manda el binding, alguien puede rebajar el riesgo de una escritura editando el mapa.
4. **Payload sin esquema en el puerto.** El sobre lleva `payload` libre; el handler del módulo lo parseaba con su zod (p. ej. `crm_upsert_leadPayload.parse`), pero ese handler ya no se llama. El adaptador tiene que validar inputs contra el esquema de la capability (CAP-01/CAP-02: hoy esos esquemas nacen vacíos) antes de ejecutar, o el binding abre una ruta sin contrato de entrada.
5. **Descubribilidad engañosa.** La ruta anuncia comandos y capacidades sin estado de gobierno: un agente o la interfaz ven `commands` y concluyen que se puede. Hasta CAP-06, al menos el censo de comandos sin binding debería ser visible en el informe de capacidades: declarado ≠ gobernado ≠ ejecutable.
6. **Idempotencia.** El sobre admite `idempotencyKey` y los handlers la usaban para no duplicar registros `ws-*`. El adaptador debe propagarla al claim del runner; si no, reintentar un comando gobernado puede duplicar el efecto que antes el handler deduplicaba.

## Gate de ejecución propuesto (puede fallar)

Sin acortar código; terminar lo interminado y recablear, en este orden:

1. **Adaptador de runtime** en `app.ts` sustituyendo el `execute` literal: resuelve capability por `binding.capabilityId`, exige ejecutor real registrado, valida payload contra esquema de inputs, ejecuta por el camino gobernado existente (claim, aprobación si `requiresApproval`, recibo) propagando `idempotencyKey` y correlación del sobre, y mapea el resultado a `CommandResult`. Capability sin ejecutor → rechazo tipado auditado, nunca `module.handle`.
2. **Validación de bindings al arranque**: cada binding casa con workspace y comando declarados, capability existente con ejecutor y `risk` coherente con el contrato; binding huérfano o incoherente = fallo de arranque o informe de salud degradado visible, no silencio.
3. **Primer binding real, uno solo**, de una capability que ya tenga ejecutor real fuera de workspaces, con prueba de integración: comando → binding → autoridad → adaptador → efecto → recibo/auditoría `workspace.command.ok` con `capabilityId`; mismo comando sin `actions.approve` → `FORBIDDEN` sin efecto; reintento con misma `idempotencyKey` → un solo efecto.
4. **Censo visible**: comandos declarados por workspace con estado gobernado/no gobernado y motivo, para agente e interfaz (enlaza CAP-06/CAP-08). Criterio: ningún comando se anuncia como disponible si su única ruta es un rechazo.
5. **Después, bindings por familias**, cada uno con su capability y ejecutor reales; nunca rellenar el mapa en bloque desde los manifests, que es justo lo que el comentario del mapa prohíbe.

Criterio de paso del gate: existe al menos un comando de workspace que ejecuta de verdad por binding+adaptador con recibo y auditoría, los bindings inválidos se detectan antes de servir tráfico, y todo comando sin ruta sigue rechazado con motivo estable y auditable. Rellenar `BINDINGS` sin adaptador no cuenta como avance.

## No verificado / siguiente

- Cuántos comandos declaran en total los 37 workspaces y cuántas de sus capabilities tienen ejecutor real hoy: hace falta censo contra el registro vivo, no inspección estática. La muestra (gmail, hubspot) y el comentario de `app.ts` («no hay ejecutores ws-* en tool-executors») apuntan a cero rutas `ws-*` ejecutables, pero no lo certifico sin censo.
- Si alguna otra vía ejecuta comandos de workspace fuera de `dispatchCommand` (p. ej. herramientas del chat que llamen handlers directamente): no localizado en esta pasada; la búsqueda de `dispatchCommand` solo da dispatcher, rutas y tests, pero no es prueba exhaustiva.
- Siguiente gate del orden: CAP-05/CAP-06/CAP-08 disponibilidad —quién puede usar qué capacidad y por qué no está disponible—, porque el censo de este gate y el de CAP-07 necesitan esa vista.

## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
