# Auditoría recibo-tarjeta en chat — 2027-01-01

Agente solo lectura, main `4eb8c7257e546e411734deb4ce998b5657a03a5b`. Inspección estática, sin ejecutar pruebas ni certificar despliegue en vivo.

## Veredicto
Sí quedó hecho en main. Commit `4de1216b7909cc4dc3f73ce764c18d3bb378ce15` (2026-12-31T22:54:07Z) «Recibos en el chat: cada cosa que hace un agente deja constancia, y sin recibo no está hecho», y `7627f9d` tarjetas blancas relieve iconos morados (2027-01-01).

## Cableado verificado
- Dominio `packages/domain/src/recibo.ts`: estados hecho/ya_estaba/encargado/preparado/espera_si/a_medias/no_hecho/no_se_sabe, messageId/person/app/que/at/motivo/igualQue.
- Servidor `apps/server/src/recibos.ts` RECIBOS_DEL_CHAT_V1: abre recibo antes de ejecutar, si no abre no ejecuta; herramienta no listada en LECTURAS deja recibo; cierra con respuesta herramienta; idempotencia mismo mensaje; estado vivo de trabajo/creación/acción aprobada; recibos conocidos entran en instrucciones agente.
- Entrada chat `apps/server/src/engine/conversation.ts:856-859` conRecibo salvo juego/ownAgent/sin mensaje; otra ruta `apps/server/src/app.ts:1423-1426,1813` conRecibo y `/api/chat-views` recibosDe.
- Ruta `apps/server/src/routes/chat-views.ts`, API web `apps/web/src/api/chat-views.ts`.
- UI `apps/web/src/product/composition/Recibos.tsx` ReciboCard/SinRecibo, `ChatViews.tsx` lo pinta, `apps/web/src/lib/recibos.ts` posición y diceHecho.
- Diario `apps/server/src/lo-hizo.ts` alRecibo + bus agent.did.
- Tests escritos `tests/chat-views.test.ts:124-196`: herramienta, posición, chat real LAIA/profesional, no duplicar, mirar/hablar sin recibo, encargo cambia, sin recibo no hace, aislamiento otra persona. No ejecutados en esta auditoría.
- Otra tarjeta distinta `apps/web/src/product/decisions/ReceiptCard.tsx` EffectReceipt/Ver comprobante; no confundir con ReciboCard chat.
- Permisos/aprobación: ApprovalModal y estado preparado/espera_si; recibo sigue acción aprobada hasta hecho/no_hecho/no_se_sabe.

## Qué falta / no verificado
1. Despliegue vivo y prueba real en app de Alfonso: si no le salió, mirar tenant/hilo/mensaje, herramienta en LECTURAS, juego/ownAgent, respuesta sin herramienta, chat-views cargando, recibos_desde.
2. Presenter: recibos conocidos van a instrucciones, no verificado Presenter ponga recibo recién creado en contexto Fast mismo turno ni dos Fast hablante/presentador.
3. Cobertura fuera herramientas chat: workers/SOP/runtime sin ChatTool, interfaz manual, cron/webhook/Code/juego pueden hacer sin ReciboCard aunque haya diario/bus.
4. Informe completo cognition/thoughts/decisiones/aprobadas replayable: recibo prueba efecto, no pensamiento ni cadena Slow/kernel/SOP/worker completa.
5. Cerrar recibo si guarda falla: guarda captura backgroundFailure, efecto podría quedar abierto/no_se_sabe; gate caída.
6. LECTURAS manual: herramienta lectura nueva deja recibo falso; escritura mal clasificada lectura no deja. Gate censo capacidades.
7. Límite sirve 200, delHilo 1000: historial largo puede perder recibos viejos en UI/contexto.

## Gate siguiente
Pedir en chat real una escritura pequeña y una lectura, comprobar tarjeta, SinRecibo al decir hecho sin herramienta, repetir mismo mensaje, aprobación pendiente→hecho, otro rol recuerda, informe con cadena completa. Cada gate puede fallar.
