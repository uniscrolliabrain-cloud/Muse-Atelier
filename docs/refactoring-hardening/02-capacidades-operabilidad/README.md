# 02 Capacidades y operabilidad

Pregunta decisiva: ¿puede cada agente saber en qué estado está una capacidad y qué hacer para usarla?

Estados: declarada, registrada, instalada, habilitada tenant, autorizada agente, ejecutable. Cualidades: descubrible, comprensible, invocable, observable.

Ver CAP-01 a CAP-08 en informe inicial. CAP-02 y CAP-03 verificados en código main 4eb8c72; resto según auditoría pegada por Alfonso, a re-verificar antes de ejecutar.

## Gate CAP-02 + CAP-01 (2027-01-01)

Informe: `../informes/2027-01-01-cap02-cap01-capacidades-operabilidad.md`. CAP-01 y CAP-02 verificados en main 4eb8c72. Tres cortes en serie: la declaración nace con inputs/outputs vacíos y descripción igual al id (muestra gmail, patrón en workspaces y bootstrap), el puente `bridge.ts` descarta inputs/outputs y aplana kind/permissions/preconditions, y el servicio recorta a id/kind/descripción antes de un planner que pide `inputs` sin esquema. Descubrible y ejecutable están mejor: bundle por tenant fail-closed y solo se ofrece lo que tiene ejecutor. Gate propuesto: esquema real o derivado del ejecutor, puente fiel con test, planner con contrato, validación de inputs del plan antes de ejecutar y censo de huecos visible. Siguiente gate: CAP-07 admisión SOP.

## Gate CAP-03 (2027-01-01)

Informe: `../informes/2027-01-01-cap03-bindings-workspace-dispatcher.md`. CAP-03 verificado en main 4eb8c72: dos cierres en serie, ambos fail-closed. `BINDINGS` vacío a propósito en `governed-command-map.ts` (sin binding, rechazo auditado `WORKSPACE_COMMAND_NOT_GOVERNED`) y el `execute` inyectado en `app.ts:604` rechaza siempre `WORKSPACE_COMMAND_RUNTIME_ADAPTER_PENDING`. Añadir bindings hoy solo cambia el motivo de rechazo: primero adaptador de runtime que ejecute la capability vinculada por el camino gobernado con claim/aprobación/recibo e idempotencia, validación de bindings al arranque (huérfano o risk incoherente = fallo visible), payload validado contra esquema (CAP-01/02) y censo de comandos sin ruta. 37 workspaces declaran comandos que la ruta anuncia pero ninguno es invocable por esta vía. Siguiente gate: CAP-05/06/08 disponibilidad.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
