# Capacidades a medio construir — lista ultra sintetizada
agente main 6448c89, solo lectura, 2026-12-25. Producción no verificada.

## Memoria
1. Longitudinal apagada por defecto; solo texto humano. `engine/cognition/v2/runtime.ts:212`
2. Diario system-events no entra en contexto sin entityId. `engine/context/engine.ts:124`
3. Historial atado a hilo+persona+digest; republicar perfil = amnesia. `human-turns.ts:167`
4. Historial 9 pares, sin resumen rodante. `runtime.ts:538`
5. remember_fact sin instrucción en prompt, sin rol, se duplica. `conversation.ts:555`
6. Recall legacy 8 memorias truncadas a 500 caracteres, palabra exacta. `engine/memory.ts:12`
7. V2 sin embeddings; query = último mensaje; sin quitar acentos. `context.ts:64`, `storage.ts:428`
8. Dossier entra si sobra presupuesto 32KB; regex como puerta. `runtime.ts:674`, `professional-brief.ts:86`
9. Memorias de sprint solo hoy/último día. `professional-memories.ts:109`
10. Cuaderno de empresa: esencia 280 caracteres, detalle con rendija estrecha. `company-brief.ts`
11. Siete capas de memoria que no se hablan. `memory.ts`, `cognition/v2/memory.ts`, `professional-memories.ts`, `slow-observation.ts`
12. Slow: 60 tarjetas/hora, pausado sin presencia. `runtime.ts:253`, `workers.ts`
13. FiveMemories solo desde recibos estrechos, no de chats. `cognition/v2/memory.ts`
14. Sin consolidación tipo sueño; solo dedup. `kernel/graph/consolidate.ts:111`
15. Aprendizaje escrito sin leer: patrones y lecciones de fallo. `engine/learning/observer.ts:43`
16. Few-shots del verificador sin productor ni consumidor. `engine/verification/llm-verifier.ts:130`
17. WhatsApp/voz no alimentan memoria de chat. `whatsapp-inbound.ts:136`, `voice-routes.ts`
18. Tests por capa con hechos sembrados; sin examen entre agentes/canales. `tests/memory.test.ts`

## Interruptores y muertos
19. WhatsApp saliente gobernado tras flag. `whatsapp-routes.ts:144`, `engine/whatsapp-outbound.ts`
20. Voz saliente Vapi tras flag. `voice-routes.ts:80`
21. Correo envío condicionado a dominio+live+Resend. `app.ts:714`, `mail/service.ts:286`
22. Signup público completo apagado. `auth-signup.ts:46`
23. Computer apagado por defecto. `config.ts:215`, `computer.ts:304`
24. Code run tras dos llaves; adjuntos tras cadena de cinco. `app.ts:1082`, `code/bridge.ts:346`
25. Observer LLM tras dos interruptores, sin UI. `app.ts:1050`
26. Historial de registros: flag sin cablear. `config.ts:293`
27. Censo cognitivo sin tokens ni euros. `engine/observation/census.ts:138`
28. Marketplace skills fase 1 de 4, sin remoto. `engine/skills/marketplace.ts:4`
29. StubPlanner devuelve plan vacío en silencio. `engine/planner/planner.ts:64`
30. Kafka interfaz vacía. `engine/events/exporters/kafka.ts`
31. 192 eventos declarados, negocio sin emitir. `engine/events/types.ts`
32. Kinds escritos sin lector: verifier-fewshots, failure-lessons, learning-patterns. `observer/history.ts:24`
33. Multitenant compartido prohibido por certificación RLS pendiente. `app.ts:172`

## Pantallas
34. Solo 14 espacios conectados, solo lectura. `apps/web/src/lib/connected-spaces.ts:14`
35. WhatsApp se lee, no se contesta; cliente API sin pantalla. `comunicacion-v1/WhatsApp.tsx:45`, `api/whatsapp.ts:16`
36. Teléfono/SMS: pestaña vacía real, simulación demo, dos workspaces. `comunicacion-v1/Comunicacion.tsx:20`
37. Reservas inexistente; agenda real sin puerta pública. `api/agenda.ts:15`
38. Botones voz/vídeo deshabilitados duplicando llamada viva. `components/ChatInput.tsx:294`
39. Chip SOPs botón muerto sin onClick. `components/ChatInput.tsx:324`
40. Correo completo, envío según activación de buzón. `correo-v1/ComposeWorkspace.tsx:211`
41. Documentos real visor; Drive completo demo. `documents-explorer/LiveDocumentsExplorer.tsx:29`
42. Equipo real solo lectura; crear/pausar demo. `product/company/TeamDirectory.tsx:27`
43. Tareas real sin crear/mover; editor flujos demo. `tasks-automations-v1/LiveTaskBoard.tsx:14`
44. Conocimiento piloto; wiki editable demo. `knowledge-v1/KnowledgeWorkspace.tsx:32`
45. Analítica negocio demo con KPIs sintéticos. `analytics-v1/AnalyticsWorkspace.tsx:8`
46. Cartera solo proyectos con filtros de cliente/factura. `cartera-v1/LivePortfolio.tsx:32`
47. Launcher sin instalación ni ejecución; 34 apps escenario. `apps-launcher/LiveAppsLauncher.tsx:13`
48. Observabilidad piloto con secciones en construcción. `observability-v1/RealObservability.tsx`
49. Navegación promete pantallas recicladas. `components/SidebarV2.tsx:128`
50. Stripe sin pantalla. `apps/server/src/billing-routes.ts`
51. Navegador/computadora agente sin superficie. `computer-routes.ts`
52. Drive/calendario Google backend sin pantalla. `/api/drive/files`, `/api/calendar/events`
53. Redes/GMB backend sin pantalla. `social-routes.ts`, `gmb-routes.ts`
54. Formularios, admin, asignaciones, skills sin superficie. `form-routes.ts`, `kernel-routes.ts`
55. Vídeo completo pero escondido en workspace código. `code-v1/components/VideoPanel.tsx:23`

## Agentes y SOPs
56. Carla no publica ni mide; publish 501. `capabilities/redes-package.ts:79`, `social-routes.ts:22`
57. Ana sin ads ni bucle de resultados. `marketing-package.ts:12`, `clientes/agntia/sops/captar.ts:291`
58. Antonio sin finanzas vivas; query ignora WHERE. `engine/business.ts:99`
59. Juan sin fill_pdf ni triggers de vencimiento. `packages/domain/src/sop.ts:6`
60. Pedro prepara encargos, no produce. `docs/operaciones/agentes/pedro/README.md:16`
61. Marcos sin transiciones de pipeline ni follow-up temporal. `docs/operaciones/agentes/marcos/README.md:25`
62. Laia delega genérico sin recibo; organigrama al fundador. `conversation.ts:506`, `founder-organization.ts:22`
63. Gonzo sin persona.json, SOPs, agenda ni herramienta mundo. `loader.ts:79`
64. Sprint redacta informe sobre el sprint; SOPs no se lanzan. `sprint-sop.ts:22`, `sprint-runtime.ts:96`
65. Patrimonio personas no cargado por código. `persona.json`, `MASTER-PROMPT`, `training/`
66. V2 pierde 24 herramientas de V1 sin aviso. `runtime.ts:666`
67. prepare_whatsapp borradores imposibles de aprobar. `conversation.ts:571`, `whatsapp-outbound.ts:241`
68. Capacidades registradas sin executor. `capability-runner.ts:271`
69. Sin permisos por persona; GitHub escritura para cualquiera. `github.ts:123`
70. 9 de 14 tools no mencionadas en prompt. `conversation.ts:707`
71. SOPs gobernados denegados; solo legacy. `execution/sop-fence.ts:36`
72. Triggers cron/email casi sin uso; 62 recetas api. `sop-triggers.ts:217`
73. Pattern Factory sin publicar ni activar. `sop-routes.ts:32`
74. UI sin ejecutar SOPs; modelo ve 20 de 62. `product/procedures/ProcedureLibrary.tsx`
75. Capacidades hijas opcionales que nunca ocurren. `index.ts:29`
76. Relevo entre SOPs es texto; nada encadena. `recibeDe/alimentaA`

## Integraciones y mundo
77. Correo no despierta agentes; rebotes no vuelven. `docs/manual/CORREO.md:14`
78. WhatsApp piloto cerrado, sin plantillas ni media. `whatsapp-outbound.ts`
79. SMS solo pantalla, cero proveedor. `comunicaciones/telefono/TelefonoWorkspace.tsx:41`
80. Telefonía sin webhook: resultado no vuelve. `voice-routes.ts`
81. Drive propio sin compartir externo ni permisos. `documents-explorer/model.ts`
82. OAuth propio solo diseño; cliente de Google/GitHub. `auth-signup.ts:46`
83. Social/GMB stubs 501 sin importar. `packages/integrations/src/stubs/social.ts`
84. Stripe webhook guarda evento, nada activa. `billing-routes.ts`
85. Mundo: vecinos script, sin conversación IA. `world-studio-v1/live/doc.ts:64`
86. Gonzo no construye desde chat en el mundo. `world-studio-v1/live/engine.ts`
87. Sin multijugador ni sonido en el mundo. `world-studio-v1/live/`
88. README mundo desactualizado: dice sin motor. `world-studio-v1/README.md`
89. Vídeo agentes solo preview, no editan. `VideoPanel.tsx:23`
90. Agenda sin sincronizar calendario externo. `/api/calendars`, `api/google.ts:25`
