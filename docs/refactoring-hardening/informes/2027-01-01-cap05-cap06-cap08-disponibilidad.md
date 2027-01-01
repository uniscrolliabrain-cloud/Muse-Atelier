# CAP-05 / CAP-06 / CAP-08 — Disponibilidad: por qué no, y para quién

Fecha: 2027-01-01. `agente` solo lectura, main `4eb8c7257e546e411734deb4ce998b5657a03a5b`. Inspección estática; sin pruebas ejecutadas ni despliegue certificado.

Pregunta del gate: dada una capacidad, ¿puede el sistema decir en qué estado está —declarada, registrada, instalada, habilitada para el tenant, autorizada para este agente, ejecutable— y, si no está disponible, por qué y para quién?

## Veredicto

Los tres hallazgos quedan verificados en código, con matices. No falta autorización: falta que la disponibilidad sea una sola respuesta consultable antes de planificar y explicable después de rechazar. Hoy cada capa sabe un trozo y ninguna lo junta.

## CAP-05 — El planner conoce capacidades no autorizadas para el agente concreto: verificado

- `orchestrator.ts` monta el contexto con rol (`ctx.roleId`), pero pide las capacidades sin rol: `const capabilities = await this.deps.capabilities.list();` y se las pasa enteras al planner. La interfaz de deps ni siquiera admite filtrar por agente: `list(filter?: {kind, tag, risk})`.
- En modo no-legacy la lista sale del bundle del tenant (`service.ts`: `resolveBundle(scope.tenantId, true)`), o sea habilitada para el tenant, no autorizada para el rol. En legacy sale del registro global.
- La autorización por agente sí existe, pero llega tarde, en el límite del efecto: `AgentGovernance.canExecuteTool` (`governance.ts`) comprueba `allowedTools` del rol y PDP, y `CapabilityRunner` la invoca antes de ejecutar. Resultado: el planner puede planificar con una capacidad que ese rol no puede ejecutar, y el plan muere en ejecución, no en planificación.
- Matiz honesto: no es agujero de seguridad —el rechazo ocurre antes del efecto y con motivo (`Tool X not allowed by role Y`, `PDP denied tool X`)—. Es agujero de operabilidad: el agente no sabe de antemano qué es suyo, así que planifica a ciegas y el replanner recibe un error, no un mapa.
- Detalle que agrava: si el rol no declara `allowedTools` y no hay `requireExplicitTool`, la regla 1 no restringe nada; la autorización efectiva depende de cómo se montó governance, y eso tampoco se ve desde el planner.

## CAP-06 — No hay vista integral de por qué no está disponible: verificado

Lo que hay son piezas sueltas, cada una con su motivo y su formato:

- Censo de proceso (`engine/observation/capabilities.ts`): contratos, ejecutores, `withoutExecutor` (recortado a 50), evidencia de instalación de repos hijos. Pero es global del proceso: no recibe tenant, ni agente, ni perfil. No puede responder «para quién».
- Bundle del tenant (`registry.ts`): dice qué está habilitado para la empresa, con versión y digest de publicación. No dice qué falta ni por qué una capacidad registrada no entró en el bundle.
- Rechazos puntuales con motivo estable: `WORKSPACE_COMMAND_NOT_GOVERNED`, `WORKSPACE_COMMAND_RUNTIME_ADAPTER_PENDING` (CAP-03), `SOP_GOVERNED_ADAPTER_REQUIRED` (CAP-07), `CAPABILITY_SCOPE_REQUIRED`, `Tool X not allowed by role Y`, `PDP denied`. Buenos motivos, pero dispersos: nadie los reúne en una respuesta por capacidad.
- La lista del censo se recorta a 400 y `withoutExecutor` a 50 sin declarar el recorte en la salida: una capacidad ausente de la lista puede estar recortada, no ausente. Eso convierte una vista de observabilidad en una fuente de falsas conclusiones.
- Si la fuente no está registrada, el censo devuelve `null` y la lente dice «Fuente no registrada en este proceso»: honesto, pero es todo o nada.

No localizada ninguna función o ruta que, dado tenant + agente + capacidad, devuelva estado y motivo. Si existe fuera de lo buscado (censo, planner, governance, runner, bundle), queda como hipótesis a re-verificar, no como hecho.

## CAP-08 — El censo puede presentar como ejecutable lo que no lo está en el perfil activo: verificado en el censo, con matiz

- `capabilityCensus` marca `executor: true` si hay ejecutor general **o** si el id está en `POR_OTRA_VIA` (11 ids: `import_pdf`, `inspect_pdf`, `fill_pdf`, `code_await`, `calculate`, `capability`, `run_sop`, `investigar-leads`, `send_email`, `send_whatsapp`, `create_calendar_event`). Es una lista fija en código: no comprueba que esa otra vía esté montada, habilitada para el tenant ni autorizada para nadie.
- El test `tests/capacidades-vivas.test.ts` protege parte de esto: exige que cada `POR_OTRA_VIA` de tipo tool aparezca como paso en `sop-executor.ts`. Eso prueba que la vía existe en el código, no que esté disponible en el perfil/tenant activo.
- El perfil sí cambia lo ejecutable: `capabilityRunnerProfile` y `CapabilityRunnerProfile` (`legacy_v1` / `governed_v2`) endurecen lecturas y exigen principal/PDP/claims; un montaje incompleto no se degrada en silencio, bien. Pero el censo no conoce el perfil, así que su `executor: true` no distingue «ejecutable aquí» de «ejecutable en otro montaje».
- Matiz: el censo se presenta como «qué capacidades hay de verdad en este proceso», y para eso es correcto. El fallo es de lectura: quien lo use como respuesta de disponibilidad para un tenant/agente concreto obtendrá verdades del proceso disfrazadas de verdades de su empresa.

## La respuesta que falta: disponibilidad como contrato

Una sola función consultable, sin efectos, que junte lo que hoy está disperso. Entrada: tenant, agente/rol, capacidad (o todas). Salida por capacidad:

- estado: declarada / registrada / instalada / habilitada tenant / autorizada agente / ejecutable aquí;
- si no llega a ejecutable: motivo estable y capa que lo decidió (sin ejecutor, sin binding, adaptador pendiente, fuera de bundle, rol sin grant, PDP deniega, perfil exige gobernanza, esquema vacío CAP-01/02, ruta SOP no gobernada CAP-07);
- qué haría falta para usarla y quién puede hacerlo (propietario instala/habilita, rol recibe grant, adaptador se monta), sin conceder nada por consultar;
- evidencia: versión/digest de bundle, perfil activo, fuente de cada afirmación y recortes declarados, nunca silenciosos.

Consumidores: el planner (solo planifica con lo autorizado para ese rol, o marca lo demás como no suyo), Presenter/Fast (explica en el chat por qué no, con recibo del motivo), Observabilidad (censo por tenant/agente, no solo por proceso) y el propietario (qué falta para activar).

## Gate de ejecución propuesto (puede fallar)

1. Función de disponibilidad de solo lectura reutilizando bundle, governance/PDP en modo consulta, registro de ejecutores, bindings CAP-03 y ruta gobernada CAP-07; sin segunda verdad paralela.
2. Planner filtrado por rol: lo no autorizado no se ofrece como disponible; si se muestra, va marcado con motivo.
3. Censo con tenant/perfil y recortes declarados; `POR_OTRA_VIA` deja de contar como ejecutable sin comprobar la vía en el montaje activo, o se renombra a «vía especial declarada».
4. Pruebas: mismo tenant, dos roles, una capacidad solo para uno — el planner del otro no la usa y la consulta explica por qué; capacidad en `POR_OTRA_VIA` sin vía montada no sale ejecutable; lista recortada lo declara.

Criterio de paso: para cualquier capacidad y agente, el sistema responde estado + motivo + qué falta antes de planificar, y ningún plan muere en ejecución por una indisponibilidad que ya se conocía al planificar. Si el estado cambia entre planificación y ejecución, el rechazo es cambio de revisión con evidencia, no sorpresa.

Siguiente gate del orden: CAP-04 activación de borradores de SOP aprendidos.
