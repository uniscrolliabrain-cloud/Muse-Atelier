# Auditoría inicial refactoring/hardening

Fecha: 2027-01-01. Alcance: `agente` main 4eb8c7257e546e411734deb4ce998b5657a03a5b, solo lectura; manual, mapa, coherencia, Presenter interfaz y enfoque CAP pegado por Alfonso. Inspección estática, sin ejecutar pruebas ni certificar despliegue.

## Verificado en código/documentos
- Circuito y fronteras escritos en manual arquitectura/runtime/cognición.
- CAP-02: `apps/server/src/engine/workspaces/bridge.ts` registra capacidades workspace con `inputs: {}` y `outputs: {}`; descarta esquemas declarados. También respeta sideEffects tras BRIDGE_SIDE_EFFECTS_V1.
- CAP-03: `governed-command-map.ts` BINDINGS vacío a propósito; `governed-command-port.ts` rechaza WORKSPACE_COMMAND_NOT_GOVERNED sin binding y audita. Cerrado por diseño, operabilidad pendiente de bindings reales.
- Presenter interfaz: existe voz por nombre, LivePresenter, vistas catálogo cerrado, puente, buscador, pantalla dividida; falta registro app, relacionar chats, chat pequeño, colocar varias cosas.
- Coherencia 29-12: observatorio no conectado, copia fuera, grafo no elige contexto Fast, memorias separadas unión parcial. Documentado, no re-verificado en producción.

## CAP-01 a CAP-08, estado
- CAP-01 P1 planner sin esquemas invocación: auditoría pegada, hipótesis fuerte a verificar en planner.
- CAP-02 P1 puente descarta inputs/outputs: verificado.
- CAP-03 P1 WorkspaceDispatcher comandos cerrados sin bindings: verificado vacío intencional.
- CAP-04 P1 aprendizaje borradores SOP sin circuito activación localizado: a verificar composición.
- CAP-05 P2 planner conoce capacidades tenant no autorizadas agente: a verificar filtrado.
- CAP-06 P2 sin vista integral por qué no disponible: a verificar UI/catálogo.
- CAP-07 P1 admisión SOP no comprueba ruta gobernada todos pasos: a verificar createTask vs SOPExecutor con prueba integración.
- CAP-08 P2 censo ejecutable perfil no disponible: a verificar censo/perfil.

## Debilidades patrón
Circuito interrumpido, no falta features: contexto, autorización, efecto, memoria y presentación deben cerrar juntos. Capacidad invisible/incomprensible es bug operabilidad aunque código exista.

## Orden ejecución propuesto
1 CAP-02 esquemas puente + CAP-01 planner. 2 CAP-07 admisión SOP. 3 CAP-03 bindings gobernados reales. 4 CAP-05/06/08 vista disponibilidad por agente/tenant/perfil. 5 CAP-04 activación SOP. 6 Circuito completo pruebas caída.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
