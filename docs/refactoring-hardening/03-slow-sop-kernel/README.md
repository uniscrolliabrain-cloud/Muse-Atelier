# 03 Slow, SOP y kernel

Slow propone SOPs, no solo capabilities. Catálogo único tipado, huecos declarados, aprobación por riesgo no por origen, kernel dispone, Alfonso no cuello de botella.

CAP-04 borradores SOP activación y CAP-07 admisión ruta gobernada son gates prioritarios.

## CAP-07 — verificado 2027-01-01

Informe: `../informes/2027-01-01-cap07-admision-sop-ruta-gobernada.md` (`agente` main `4eb8c72`, solo lectura).

- Compilador de patrones sí exige `sopGovernedPath` por paso (`pattern-compiler.ts:50`); admisión `createTask` no-legacy firma fence con `sopCapabilityFence`, que solo exige entrada en snapshot, `sopCompatible` y `allowedTools`. Herramienta compatible sin ruta gobernada pasa admisión y falla en ejecución con `SOP_GOVERNED_ADAPTER_REQUIRED`.
- Ruta gobernada real hoy: directo 8 lecturas idempotentes; runner `save_artifact` y `code_run`. Paso `tool:"capability"` va por CapabilityRunner, pero admisión tampoco valida su `capabilityId` fijo.
- Gate: fence/admisión reutiliza `governedSopPath` y rechaza antes de encolar con motivo por paso, cuidado con digest de fence en tareas vivas; política `when`/`required:false` escrita; censo de SOPs activos sin ruta antes de activar el rechazo. Criterio: ningún SOP admitido no-legacy falla por ruta ya conocida en admisión.
- Siguiente gate: CAP-03 bindings WorkspaceDispatcher, porque cada binding es una ruta gobernada nueva.

## CAP-03 — verificado 2027-01-01

Informe: `../informes/2027-01-01-cap03-bindings-workspace-dispatcher.md` (`agente` main `4eb8c72`, solo lectura).

- Dos cierres en serie: `BINDINGS` vacío a propósito y `execute` inyectado en `app.ts:604` que rechaza siempre `WORKSPACE_COMMAND_RUNTIME_ADAPTER_PENDING`. Un binding sin adaptador no es ruta gobernada: no debe contar para `sopGovernedPath` ni para el censo CAP-07 hasta que el adaptador ejecute con claim/aprobación/recibo.
- Orden: adaptador primero, validación de bindings al arranque, primer binding real uno solo con prueba de integración, censo visible, después bindings por familias. Nunca rellenar el mapa en bloque desde manifests.
- Siguiente gate: CAP-05/06/08 disponibilidad, vista de por qué una capacidad/comando no está disponible.


## CAP-04 — verificado 2027-01-01

Informe: `../informes/2027-01-01-cap04-activacion-borradores-sop.md` (`agente` main `4e40c8e`, solo lectura).

- Circuito conectado hasta borrador: LearningObserver propone al quinto éxito confirmado (dedupe durable, authority none, design-only), revisión solo propietario tras interruptores `AGNTIA_LEARNING_REVIEW`/`VITE_AGNTIA_LEARNING_REVIEW` (false por defecto), approve con especificación explícita crea borrador inactivo vinculado por digests. La firma aprendida nunca se auto-convierte: diseño, no bug.
- Corte: `stageApprovedPattern`/`activateApprovedPattern` sin llamador productivo (solo definición y test), sin implementación de `assertApproved`, UI dice «Pendiente de publicación» sin botón. Además la especificación aprobada no se persiste (solo `inputDigest`) y stage/activate necesitan recompilar desde ella: los borradores actuales no serían publicables tal cual.
- Gate: persistir especificación o verificar contra borrador, aprobación de producto tipo tarjeta permiso/recibo con dos aprobaciones independientes, ruta stage→activate con reconcile, UI de estados y especificación propuesta por el sistema, re-revisión de stale, censo. Criterio: recorrido completo en app real hasta activo con evento y recibo, con negativas de misma aprobación, drift y replay.
- Siguiente: circuito completo/pruebas de caída, o ejecutar primer corte CAP-02+01.

## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
