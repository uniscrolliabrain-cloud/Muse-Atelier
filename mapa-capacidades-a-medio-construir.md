# Mapa de capacidades a medio construir — agente main 6448c89

Auditoría solo lectura, 2026-12-25. Tres ángulos: interruptores, pantallas,
promesas. Producción no verificada: flags reales en Fly/Doppler pendientes.

## Patrón general
Construir entero y dejar apagado o sin conectar el último metro. Casi no
hay TODOs (6). Pantallas duplicadas: demo rica editable en local, real de
solo lectura; solo 14 espacios conectados y la mitad que falta es la
escritura gobernada. Agentes: redactan, revisan y guardan artefacto; el
oficio prometido rara vez ejecuta fuera del texto. De 284 pasos de SOP,
103 llm_generate y solo 10 capability.

## A un interruptor o un cable (S)
- Memoria longitudinal apagada por defecto; encender y verificar.
- Patrones de aprendizaje y lecciones de fallo escritos y nunca leídos.
- WhatsApp saliente gobernado con aprobación, tras flag; pantalla sin
  caja de respuesta aunque el cliente API ya existe.
- Voz saliente Vapi tras flag; correo si cumple dominio+live+Resend.
- Signup público completo tras flag apagado.
- Historial de registros: flag sin cablear, encender no hace nada.
- Few-shots del verificador: sin productor ni consumidor; conectar o borrar.
- query_business ignora el WHERE y devuelve todo sin filtrar (Antonio).
- prepare_whatsapp crea borradores imposibles de aprobar; dos caminos.
- Chip SOPs sin onClick; botones voz/vídeo deshabilitados duplicando la
  llamada en vivo que sí existe.

## Conectar mitades existentes (M)
- Escritura gobernada en pantallas reales: Documentos (subir, carpetas,
  compartir), Equipo (crear/pausar agentes), Tareas (crear/mover).
- Backend sin pantalla: Stripe, redes sociales, formularios, Drive y
  calendario Google, navegador/computadora del agente.
- Laia: delegación dirigida con recibo; hoy delegate_task genérico y el
  organigrama cuelga a todos del fundador, no de Laia.
- Gonzo: sin persona.json, SOPs, agenda ni herramienta de mundo; decidir
  profesional pleno o personaje de chat.
- Triggers cron/email implementados y casi sin uso: follow-up de Marcos,
  vencimientos de Juan y recordatorios no se disparan solos.
- Correo que despierta agentes al recibir; rebotes que vuelven.
- Patrimonio de personas no cargado: MASTER-PROMPT, training, knowledge
  no los lee ningún código; Marcos 49 archivos, Carla 5.
- V2 pierde 24 herramientas de V1 sin aviso en el prompt.
- Pattern Factory sin publicar ni activar; UI sin ejecutar SOPs.
- Reservas: no existe; agenda de agentes real y editable es la mitad útil.

## Brechas grandes (L)
- Sprint que hace trabajo: hoy redacta un informe sobre el sprint, los
  SOPs del plan entran como títulos y nunca se lanzan. Brecha central.
- SOPs en modo gobernado: casi las 62 recetas caen en
  SOP_GOVERNED_ADAPTER_REQUIRED; solo corren en legacy.
- Carla publicar/medir, Ana ads con bucle, Antonio finanzas vivas,
  Pedro producción real, Marcos pipeline que cambia estados.
- Eventos de negocio declarados sin emitir (facturas, leads, posts):
  el diario no cuenta la empresa.
- SMS sin proveedor; Drive propio sin compartir externo; OAuth propio
  solo diseño; social/GMB stubs 501; launcher 34 apps, 3 implementadas.
- Mundo social: vecinos sin conversación IA, Gonzo no construye desde
  chat, sin multijugador ni sonido.

## Orden sugerido
1. Interruptores y cables S, verificando producción.
2. Memoria: diario en contexto + escritura con rol (prompt aparte).
3. Escritura gobernada en las pantallas de uso diario.
4. Sprint que dispara SOPs reales con recibos.
5. Oficio por agente, uno a uno, empezando por el que venda servicios.
