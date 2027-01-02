# 04 Receipt, memoria y bus

Receipt de efecto, no aceptación. Incierto se reconcilia, no se reintenta a ciegas. Memoria no afirma envío/cobro/publicación sin evidencia.

Puente memorias con permisos/procedencia/revocación. Bus checkpoint, replay, atraso y outcome desconocido visibles.


## Reglas de campaña
- `agente` solo lectura para Muse; este árbol vive en Muse-Atelier.
- No acortar ni cambiar código por gusto: terminar lo interminado y recablear. El repo solo gana.
- Intervención grande = diagnóstico para auditoría cruzada antes de ejecutar.
- Cada gate debe poder fallar: prueba, evidencia y criterio de paso escritos antes.
- Distinguir verificado / documentado / hipótesis. No inventar bugs.

## Recibo-tarjeta chat verificado 2027-01-01
Ver informe `../informes/2027-01-01-recibo-tarjeta-chat.md`: quedó en main de agente, commit 4de1216. Falta probar en vivo despliegue, cobertura fuera de herramientas chat, Presenter contexto pensamientos/informes completos y replay.

## Receipt, memoria y bus verificado 2027-01-02
Ver informe `../informes/2027-01-02-receipt-memoria-bus.md`: outcome honesto (desconocido no reintenta), recibo de operación sin segunda verdad, memoria que distingue aprobado/aceptado/incierto/confirmado, bus cognitivo durable con cursor/lease/fence/inbox/dead-letter que bloquea, censo con lag y replay de turno. Cortes: memorias en almacenes separados con unión parcial (Elia aparte a propósito), replay operativo de proyección no demostrado, recibo fuera de herramientas de chat y botón de recibo entero pendientes. Gate: censo consumidores, replay en base desechable por digest, unión de lectura sin fusionar, recibo en workers/SOP/cron/Code/juego/interfaz, incierto visible hasta reconciliar.
