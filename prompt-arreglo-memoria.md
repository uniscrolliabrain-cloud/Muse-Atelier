# Prompt para el agente que implemente: memoria de los agentes

Trabaja en una rama desde `antesala`, propuesta hacia `antesala`, nunca
directo a `main`. No crees otra memoria ni otro motor: tus propios docs lo
prohíben y ya hay siete capas. El objetivo es que cada agente recuerde lo
suyo, lo hablado en todos los chats y lo que pasa en la empresa.

## Causas verificadas en main 6448c89 (no las redescubras, arréglalas)
1. `system-events` existe (append-only, ~150 tipos) pero el contexto solo
   incluye eventos si hay entityId; en chat normal, cero eventos.
2. Historial atado a hilo + persona + digest de perfil: republicar el
   perfil borra el historial visible. 9 pares, sin resumen rodante.
3. `remember_fact` existe pero el prompt no instruye usarla; escribe sin
   rol y se duplica entre turnos.
4. Recuperación V2 por palabra exacta, sin embeddings, query = solo el
   último mensaje, sin quitar acentos en memorias.
5. Dossier de cada profesional entra solo si sobra presupuesto Fast
   (32.000 bytes) y con regex de temas como puerta.
6. Memorias de sprint solo se renderizan de hoy o último día activo.
7. WhatsApp y voz no alimentan la memoria que el chat lee.
8. Longitudinal tras flag COGNITION_V2_LONGITUDINAL_ENABLED; verifica su
   estado real en producción y repórtalo, no lo asumas.
9. Sin consolidación: dedup sí, sueño no.

## Orden de arreglo, cada paso con examen que puede fallar
Paso 0. Examen de memoria: 20 preguntas fijas a Laia y Marcos (hecho dicho
en un chat, hecho de otro agente, hecho de empresa, hecho viejo, hecho
corregido). Publica la línea base de aciertos antes de tocar código.
Paso 1. Quita persona_digest del filtro de historial; mapea identidades
equivalentes (lucas/agntia-lucas) igual que identitiesOf.
Paso 2. Contexto siempre con empresa: inyecta últimos eventos relevantes
de system-events en formato hecho breve, con presupuesto reservado, sin
exigir entityId. Actor obligatorio en eventos de trabajo.
Paso 3. Instruye remember_fact en el prompt; escritura con rol, ámbito
(propia/común/privada), procedencia y dedupe por contenido.
Paso 4. Continuidad por agente a través de hilos y canales; resumen
rodante por agente+Alfonso inyectado siempre.
Paso 5. Query con historial (reutiliza reformulateQuery de V1), acentos
fuera, y embeddings híbridos reutilizando el RAG/pgvector existente.
Paso 6. Dossier con cuota reservada del presupuesto; regex elige detalle,
no presencia. Sprint: búsqueda por pregunta sobre todos los días.
Paso 7. WhatsApp, voz, email y SMS emiten evento al diario y tarjeta.
Paso 8. Consolidación nocturna en el loop de mantenimiento: fusiona
duplicados, marca contradicciones (gana lo reciente con procedencia),
caduca lo temporal, promueve lo importante. Con recibo auditable.
Paso 9. Dos memorias derivadas en tarjetas con procedencia: común de
empresa y por agente; legacy/sprint/longitudinal como fuentes, no capas
que el chat consulte por separado. private-memories sigue privado.

## Hecho cuando
- Le dices un dato solo a Marcos, reinicias, y días después en otro chat
  Marcos lo sabe; Laia sabe que Marcos lo sabe por la memoria común; el
  detalle privado no se filtra a Carla.
- Llega un WhatsApp y Laia lo menciona en el chat sin que se lo repitas.
- Republicas un perfil y el agente sigue recordando la conversación.
- El examen del paso 0 sube de forma medible y queda en tests.
Reporta por paso: qué cambió, examen antes/después, qué no probaste.
