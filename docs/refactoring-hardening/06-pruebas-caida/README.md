# 06 Pruebas de caída

Matar proceso en peor sitio y exigir verdad al volver. Tests piezas no prueban sistema.

Escenarios: identidad revocada, aprobación concurrente, commit con respuesta perdida, capacidad cambia entre compile y stage, permiso revocado entre aprobaciones, replay bus, receipt tardío.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
