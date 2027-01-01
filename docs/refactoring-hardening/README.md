# Refactoring y hardening por circuito y frontera

Árbol de auditoría para ejecutar después en serio. No es backlog de verticales de negocio: AgntiaPro es inteligencia distribuida ultra interconectada. La unidad útil es el recorrido completo con evidencia.

Circuito: Slow propone → Kernel valida/autoriza → Runtime ejecuta → Fast comunica → receipt/memoria → otro rol continúa.

## Árbol
- `00-circuito/` recorrido completo y fronteras
- `01-identidad-atribucion/` identidad fail-closed y atribución
- `02-capacidades-operabilidad/` CAP-01 a CAP-08, estados de capacidad
- `03-slow-sop-kernel/` Slow propone SOPs, kernel dispone
- `04-receipt-memoria-bus/` efecto, memoria, bus durable
- `05-contexto-presenter-interfaz/` contexto Fast, Presenter, interfaz a medida
- `06-pruebas-caida/` matar en el peor sitio y exigir verdad
- `07-operacion/` backup, observabilidad, coste, segunda empresa
- `informes/` auditoría inicial

## Estados de capacidad
Declarada ≠ registrada ≠ instalada ≠ habilitada para tenant ≠ autorizada para agente ≠ ejecutable. Una capacidad útil debe ser descubrible, comprensible, invocable y observable por quien debe usarla, con motivo cuando no está disponible.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
