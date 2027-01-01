# 02 Capacidades y operabilidad

Pregunta decisiva: ¿puede cada agente saber en qué estado está una capacidad y qué hacer para usarla?

Estados: declarada, registrada, instalada, habilitada tenant, autorizada agente, ejecutable. Cualidades: descubrible, comprensible, invocable, observable.

Ver CAP-01 a CAP-08 en informe inicial. CAP-02 y CAP-03 verificados en código main 4eb8c72; resto según auditoría pegada por Alfonso, a re-verificar antes de ejecutar.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
