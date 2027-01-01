# 03 Slow, SOP y kernel

Slow propone SOPs, no solo capabilities. Catálogo único tipado, huecos declarados, aprobación por riesgo no por origen, kernel dispone, Alfonso no cuello de botella.

CAP-04 borradores SOP activación y CAP-07 admisión ruta gobernada son gates prioritarios.

## CAP-07 — verificado 2027-01-01

Informe: `../informes/2027-01-01-cap07-admision-sop-ruta-gobernada.md` (`agente` main `4eb8c72`, solo lectura).

- Compilador de patrones sí exige `sopGovernedPath` por paso (`pattern-compiler.ts:50`); admisión `createTask` no-legacy firma fence con `sopCapabilityFence`, que solo exige entrada en snapshot, `sopCompatible` y `allowedTools`. Herramienta compatible sin ruta gobernada pasa admisión y falla en ejecución con `SOP_GOVERNED_ADAPTER_REQUIRED`.
- Ruta gobernada real hoy: directo 8 lecturas idempotentes; runner `save_artifact` y `code_run`. Paso `tool:"capability"` va por CapabilityRunner, pero admisión tampoco valida su `capabilityId` fijo.
- Gate: fence/admisión reutiliza `governedSopPath` y rechaza antes de encolar con motivo por paso, cuidado con digest de fence en tareas vivas; política `when`/`required:false` escrita; censo de SOPs activos sin ruta antes de activar el rechazo. Criterio: ningún SOP admitido no-legacy falla por ruta ya conocida en admisión.
- Siguiente gate: CAP-03 bindings WorkspaceDispatcher, porque cada binding es una ruta gobernada nueva.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
