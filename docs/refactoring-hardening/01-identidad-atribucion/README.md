# 01 Identidad y atribución

Objetivo: una sola resolución identidad chat/correo/webhook/cron/Code/juego/voz; sin identidad, error tipado fail-closed, nunca tenant/persona/owner inventados.

Atribución: propuesta con persona, conversación, causa, correlación fuera de HTTP. Receipt sin atribución prueba que algo pasó, no quién lo causó.

Hipótesis a verificar por superficie, no bug afirmado.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.
