# CAP-02 + CAP-01 — capacidades comprensibles e invocables

Fecha: 2027-01-01. Alcance: `agente` main `4eb8c7257e546e411734deb4ce998b5657a03a5b`, solo lectura. Inspección estática; sin ejecutar pruebas ni certificar despliegue. Este informe verifica CAP-01 y CAP-02 y deja el gate de ejecución; no escribe en `agente`.

## Veredicto

CAP-01 y CAP-02 quedan **verificados en código**. Y aparece un matiz que cambia el arreglo: no basta recablear el puente, porque gran parte de las declaraciones de workspace ya nacen con `inputs: {}` / `outputs: {}` y descripción igual al id. Hay tres cortes en serie, no uno:

1. La declaración no dice cómo se invoca.
2. El puente descarta lo poco que la declaración diga.
3. El servicio recorta el contrato a id/kind/descripción antes del planner, y el planner pide `inputs` a ciegas.

Arreglar solo un corte deja la capacidad igual de incomprensible.

## Corte 1 — la declaración nace vacía

- Contrato de declaración: `packages/workspaces/src/contracts/capability-declaration.ts` admite `inputs`/`outputs` como record libre, con default `{}`. El esquema exige el campo, no su contenido.
- Muestra verificada: `packages/workspaces/01-gmail/src/application/capabilities.ts` declara 8 capacidades (`email.read`, `email.send`, …) todas con `inputs: {}`, `outputs: {}` y `description` igual al propio id. El comentario del archivo lo admite: los campos ampliados «se rellenan aquí para no romper el contrato».
- Búsqueda en `packages/workspaces`: 37 archivos con `inputs: {` frente a 39 con `inputs:` en total. Patrón general, no caso aislado. No afirmo que las 37 estén vacías sin leerlas todas; sí que el vacío es la norma declarada.
- Bootstrap tampoco salva: `apps/server/src/engine/capabilities/bootstrap.ts` registra las tools de SOP sin inputs/outputs (2 ocurrencias de `inputs:`, ambas `{}`).

## Corte 2 — CAP-02: el puente descarta

`apps/server/src/engine/workspaces/bridge.ts` (`bridgeWorkspaceCapabilities`, registra los 34 workspaces):

- Registra `inputs: {}` y `outputs: {}` literales, ignorando `c.inputs`/`c.outputs` de la declaración.
- También aplana: `kind: "tool"` siempre (la declaración distingue query/action/composite), `version: "1.0.0"` fija, `preconditions: []`, `permissions: []`, `cost: {}`.
- Lo que sí respeta tras BRIDGE_SIDE_EFFECTS_V1: sideEffects, idempotencia at-most-once si escribe, risk, requiresApproval, tags workspace/familia/módulo.
- IDs ambiguos entre workspaces (p. ej. `refund.issue` en stripe y shopify): no se registra ninguno y se avisa por `onAmbiguous`. Correcto como seguridad; como operabilidad, esa capacidad desaparece del registro plano sin que el agente sepa por qué (enlaza CAP-06).

El registro en sí no es el problema: `CapabilityRegistry.register` (`apps/server/src/engine/capabilities/registry.ts`) valida con `capabilityContractSchema`, rechaza colisión de id con contrato distinto y `registerNewBatch` publica el lote entero o nada. El contrato de dominio (`packages/domain/src/capability.ts`) admite inputs/outputs/permissions/preconditions/cost: el recipiente existe, llega vacío.

## Corte 3 — CAP-01: el planner recibe solo id, kind y descripción

- Tipo de entrada cerrado: `PlannerInput.capabilities: Array<{id, kind, description?}>` en `apps/server/src/engine/planner/planner.ts`. Aunque el registro tuviera esquemas, el tipo no los deja pasar.
- Recorte en el servicio: `apps/server/src/engine/service.ts` (capacidades del orquestador) mapea cada contrato a `{id, kind, description}` y descarta el resto. Dos cosas buenas ahí: filtra por bundle del tenant según modo (published/tenant/legacy) y solo ofrece lo ejecutable (`toolExecutors.has(c.id)`, CAPACIDADES_VIVAS_V1). Es decir, descubrible y ejecutable están mejor que comprensible.
- Prompt a ciegas: `LlmPlanner` (`llm-planner.ts`) lista `- id (kind): descripción` y pide pasos `{id, title, capabilityId, inputs, dependsOn}`. El modelo debe inventar los nombres y tipos de `inputs` sin esquema. Con descripciones tipo `email.send`, ni la descripción ayuda.
- Validación posterior parcial: el orquestador comprueba que los `capabilityId` del plan existan entre las ofrecidas; no valida que los `inputs` de cada paso cumplan contrato alguno, porque no hay contrato que cumplir. El fallo, si lo hay, aparece al ejecutar.

## Estados de una capacidad, hoy

| Estado | Dónde vive | Estado verificado |
|---|---|---|
| Declarada | `packages/workspaces/*/capabilities.ts`, bootstrap | Sí, pero inputs/outputs/descripción vacíos en la norma |
| Registrada | `CapabilityRegistry` + puente | Sí, con aplanado del puente; ambiguas fuera |
| Instalada | `capability-installations.ts` (paquetes hijos, evidencia `state:"installed"`) | Existe composición explícita del host; no verificado qué paquetes entran por defecto |
| Habilitada tenant | bundle `capability-bundles/active`, modos published/tenant/legacy | Sí, con fail-closed `CAPABILITY_SCOPE_REQUIRED` fuera de legacy |
| Autorizada agente | — | No localizado filtro por agente/rol en la lista que recibe el planner: se filtra por tenant y por ejecutor, no por quién planifica (CAP-05 sigue hipótesis a verificar en su gate) |
| Ejecutable | `toolExecutors.has(id)` al ofrecer | Sí al planificar; ruta gobernada por paso es CAP-07, otro gate |

Cualidades: descubrible parcial (solo ejecutables del tenant), comprensible no (sin esquemas ni descripción real), invocable a ciegas (inputs inventados por el modelo), observable por recibo en chat para herramientas de chat (informe recibo), no demostrado para pasos de plan/SOP.

Inventario relacionado ya existente, no duplicar: `capability-inventory.ts` reconcilia declaraciones de workspace con catálogo y candidatos SOP sin otorgar autoridad (`authority:"none"`, madurez unmapped/unavailable/not-sop-compatible/catalog-match). Sirve como censo editorial; no responde «qué puede invocar este agente y cómo».

## Gate de ejecución propuesto (puede fallar)

Orden, sin acortar código, solo terminar y recablear:

1. **Esquema real en la declaración o derivado del ejecutor.** Cada capacidad ofrecida al planner declara inputs/outputs con nombre, tipo y requerido, o se derivan del contrato del comando/ejecutor que ya los valida. Prohibido rellenar a mano descripciones inventadas: si el ejecutor no valida inputs, eso se declara como hueco, no se disimula.
2. **Puente fiel.** `bridge.ts` pasa `c.inputs`/`c.outputs` y mapea kind sin aplanar; test que registra una declaración con esquema y exige verlo idéntico en el registro.
3. **Planner con contrato.** `PlannerInput` y el mapeo en `service.ts` dejan pasar inputs/outputs/risk/requiresApproval; el prompt los incluye por capacidad ofrecida. Test: el prompt construido contiene el esquema de una capacidad conocida.
4. **Validación de inputs del plan antes de ejecutar.** Paso con inputs que no cumplen el esquema = plan bloqueado con motivo, no fallo en ejecución. Test con inputs inventados por el modelo simulado.
5. **Censo de huecos.** Lista generada de capacidades ofrecidas sin esquema o sin descripción real, como deuda visible que baja; no como verde falso.

Criterio de paso del gate: una capacidad de workspace con efectos (p. ej. `email.send`) se puede planificar desde el prompt sin que el modelo invente ningún nombre de input, y un plan con inputs incorrectos se bloquea antes de ejecutar con recibo del motivo.

## No verificado / siguiente

- Qué paquetes hijos se instalan por defecto y qué puertos del host exigen (enlaza CAP-08).
- Filtro por agente/rol al ofrecer capacidades (CAP-05) y vista «por qué no disponible» (CAP-06), incluidos IDs ambiguos descartados por el puente.
- Admisión SOP con ruta gobernada por paso (CAP-07): siguiente gate del orden.

## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
