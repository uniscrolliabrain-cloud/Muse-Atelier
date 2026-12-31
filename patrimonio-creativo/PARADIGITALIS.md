# PARADIGITALIS — todo lo hablado el 2026-12-31

> Estado: **invención en curso de Alfonso**. No es código hecho, no es producto
> lanzado, no es especificación cerrada. Este documento recoge la conversación
> del 2026-12-31 tal cual fue naciendo, distinguiendo en cada bloque:
>
> - **[Alfonso]** — idea, decisión o frase suya.
> - **[Muse]** — propuesta, nombre, estructura o desarrollo de Muse, no decidido
>   por Alfonso salvo que se diga lo contrario.
> - **[Código hoy]** — lo verificado en lectura del repo `agente` ese día.
>
> Nada de lo aquí escrito autoriza construirlo ni venderlo. Cuando Alfonso
> quiera, se bajará a especificación.

---

## 0. TOP — Cómo se crea jugando: rol con IAs, mundo autogenerativo

> **[Alfonso, 2026-12-31]** «Ahora con esos ingredientes hago como un juego
> de rol con una IA y yo como máster y como jugador y otras IAs como los
> otros jugadores, hago un guion interactivo y pongo RAG con perfiles
> cromáticos en cada elemento y JEV.ai con Slow lo selecciona, kernel
> aprueba, presentar lo sirve de contexto a las IAs y mientras voy jugando
> lo voy creando y renderizado en low poly con mis motores de 3D etc. y
> tengo como un mundo autogenerativo para PARADIGITALIS y luego lo pinto
> encima con más calidad».
>
> **[Alfonso, 2026-12-31]** «Guárdalo bien en el top. Voy a crear un repo
> de docu y lo movemos todo».

- **[Alfonso] La mesa de rol:** una IA y Alfonso como máster **y** como
  jugador a la vez; otras IAs hacen de los demás jugadores. No es un mundo
  generado entero antes de jugar: se crea **jugando**.
- **[Alfonso] Guion interactivo:** la partida se escribe como guion vivo,
  escena a escena, con lo que deciden máster, jugador humano y jugadores
  agénticos.
- **[Alfonso] Ingredientes ya guardados en esta rama:** villanos
  redimibles (`PARADIGITALIS/personajes/`, 27), personajes de luz
  (`personajes-luz/`, 65), seres neutros de todas las culturas (`seres/`,
  272), estructuras narrativas (`narrativas/`, 128) y lugares memorables
  (`lugares/`, 126). Son la despensa de la que tira la partida.
- **[Alfonso] RAG con perfiles cromáticos:** cada elemento —personaje, ser,
  lugar, narrativa, objeto, capa— lleva su ficha en el RAG con su perfil
  cromático, para que lo recuperado entre en escena con identidad visual y
  de tono coherentes, no como texto suelto.
- **[Alfonso] Selección y aprobación:** **JEV.ai con Slow selecciona** qué
  elementos entran; el **kernel aprueba**; **presentar** lo sirve como
  contexto a las IAs que juegan. Personalidad no es permiso: proponer,
  seleccionar y aprobar son pasos distintos (ver §4, §5 y §11).
- **[Alfonso] Render mientras se juega:** lo que entra en escena se crea y
  se renderiza en **low poly con sus motores 3D** al momento de jugarlo.
  Solo se materializa lo que la partida toca.
- **[Alfonso] Mundo autogenerativo:** de jugar así sale un mundo
  autogenerativo para PARADIGITALIS; lo jugado queda como canon del mundo
  y alimenta las siguientes sesiones.
- **[Alfonso] Pintar encima con más calidad:** después, sobre ese mundo ya
  jugado y renderizado en low poly, se pinta encima con más calidad
  (estilo más 3D Pixar en la flora, ver §12; misma lógica para el resto).
- **[Muse] Lectura de la idea, no decisión nueva:** la clave es no generar
  todo antes. Se juega → el sistema propone desde la despensa → Slow/JEV
  selecciona → kernel aprueba → presentar sirve el contexto → se renderiza
  justo lo que entra en escena → lo jugado queda canon. Personajes, seres,
  narrativas y lugares ya guardados son los ingredientes; la partida es la
  cocina.

### Migración futura a repo de documentación — preparada, sin mover aún

- **[Alfonso]** Va a crear un repo de documentación y **moveremos todo**
  allí. Hasta que ese repo exista y Alfonso lo diga, **no se mueve nada**:
  todo sigue en Muse-Atelier, rama `paradigitalis`.
- **[Muse] Inventario listo para mover, tal cual está hoy:**
  - `patrimonio-creativo/PARADIGITALIS.md` — este documento principal.
  - `patrimonio-creativo/PARADIGITALIS/README.md` — índice de la carpeta.
  - `patrimonio-creativo/PARADIGITALIS/personajes/` — 27 villanos
    redimibles + índice.
  - `patrimonio-creativo/PARADIGITALIS/personajes-luz/` — 65 personajes de
    luz + índice.
  - `patrimonio-creativo/PARADIGITALIS/seres/` — 272 seres neutros +
    índice.
  - `patrimonio-creativo/PARADIGITALIS/narrativas/` — 128 estructuras
    narrativas + índice.
  - `patrimonio-creativo/PARADIGITALIS/lugares/` — 126 lugares + índice.
- **[Muse] Al migrar:** mover la carpeta entera conservando rutas
  relativas internas y enlaces entre fichas; verificar conteos (27 + 65 +
  272 + 128 + 126 fichas, 5 índices de familia + este índice) en destino
  antes de borrar nada en origen; dejar en Muse-Atelier una nota con el
  nuevo repo y la fecha del traslado. Nada de esto se hace hasta que
  Alfonso cree el repo y dé la orden.

---

## 1. Qué es PARADIGITALIS

- **[Alfonso]** «Sería PARADIGITALIS un mundo de avatares mitológicos en un
  futuro cercano o una realidad paralela, no lo especifica, y para ganar
  puntos vas a un mundo parecido al actual pero con puntos distópico, un poco
  cíborg, y contribuyendo con tu avatar que vas undercover ayudas a ese mundo
  jodido y ganas fuerza y dinero para disfrutar en PARADIGITAL world».
- **[Alfonso]** «Lo estoy inventando todavía».
- **[Muse]** La gracia es el contraste: arriba paraíso digital, abajo misión
  encubierta. Lo que haces ayudando abajo se convierte en estatus, fuerza y
  disfrute arriba. No es farmear por farmear, es contribuir y volver con
  botín moral y material.
- **[Muse]** Nombre de trabajo en la conversación: PARADIGITALIS para el
  mundo/concepto; PARADIGITAL (world) para el nivel de disfrute; PARADIGITAL
  también para la serie botánica de árboles (ver §12). Si los tres nombres
  conviven o se separan, lo decide Alfonso.

## 2. Las capas verticales

- **[Alfonso]** «Abajo hay también más abajo infiernos y cosas así, y todavía
  más arriba de PARADIGITAL hay como nivel mágico de energías, espiritualidad
  y física cuántica, pero no es religioso, es solo un juego».
- **[Muse]** Vertical completa propuesta a partir de eso:
  1. **Infiernos** (más abajo): capas duras, miedos, villanos.
  2. **Mundo distópico cíborg** (abajo): parecido al actual, jodido; se entra
     undercover con el avatar y se ayuda.
  3. **PARADIGITAL / PARADIGITALIS** (arriba): avatares mitológicos, disfrute,
     gastar fuerza y dinero ganados abajo.
  4. **Nivel mágico** (más arriba): energías, espiritualidad, física
     cuántica. No religioso: solo juego.
- **[Muse]** Subir no es rezar: es jugar mejor y contribuir más.

## 3. Edades: esto es solo +18

- **[Alfonso]** «No menores, hay un mundo para niños, adolescentes y adultos,
  esto solo es el mundo más 18».
- **[Muse]** Cada edad su tenant capado, sus reglas y su puerta: niños en
  Sol World/familia, adolescentes en su capa, adultos en PARADIGITALIS con
  villanos, infiernos y redención. Eso baja mucho el riesgo y aclara el
  diseño (ver §11).

## 4. Tenant capado, como el juego de Sol pero tipo propio

- **[Alfonso]** Preguntó si PARADIGITALIS, como tenant capado con usuarios
  agénticos y humanos, no sería como el juego de su hijo.
- **[Código hoy]** Exploración solo lectura de `uniscrolliabrain-cloud/agente`,
  main `dfa01836e592dba34b297977238084b36d9cc20b`, 2026-12-31: **no existen
  tenants anidados padre-hijo en main**. Hay multitenant plano (empresas
  hermanas separadas por `tenantId`) y un tenant especial capado, `juego`,
  para Sol/familia, sin relación padre registrada.
  - `apps/server/src/juego.ts`: `JUEGO_TENANT = "juego"`, tipo `juego`;
    `esJuego` solo pasa si el id es `juego` y el registro tiene
    `tipo === "juego"`. Crear otro tenant con tipo juego **no** abre otro
    espacio de juegos.
  - Alta `POST /api/juego`: solo fundador, nombre + dueño + colaborador con
    direcciones distintas y clave inicial; un solo espacio, segundo alta
    409. Roles: `owner` dirige, `member` colabora. Familia se añade dentro
    con enlace de un solo uso; mamá/papá dirigen, hija/hijo colaboran.
  - Allowlist servidor (`abiertoEnJuego` + middleware): solo `/api/auth`,
    `/api/cuenta`, `/api/app-brand`, `/api/perfil`, `/api/juego`,
    `/api/threads`, `/api/copilotkit`, `/api/agent-personas`, `/api/mundos`,
    `/api/code`, `/api/files`, `/api/notifications`, `/api/drive`,
    `/api/hojas` y llamadas concretas (`GET /api/calls`, speech/ear/hear/
    hearing/ahead/times). Todo lo demás 403 `NOT_IN_THIS_SPACE`, correo
    incluido, también para owner. Colaborador no borra chats
    (`DELETE /api/threads/*`).
  - Aislamiento por `tenantId` (`db-tenant.ts`, `tenant-scope.ts`,
    `engine/tenant.ts`); suspender `juego` corta a todos; sin cascada
    padre-hijo porque no hay padre.
  - Límites menor/cuidado (`juego-cuidado.ts`): revisa entrada antes del
    modelo; falta revisar salida de Maya/Gonzo según manual. Dibujos con
    límite diario; Agntia Code del juego con puente propio
    (`CODE_BRIDGE_URL_JUEGO`/`CODE_BRIDGE_TOKEN_JUEGO`), sin puente 503.
  - Tenant genérico hoy: `POST /api/admin/tenants` + members, o script
    `provisionCompany`. Crea empresa hermana completa, no hija capada, sin
    padre ni allowlist. Ojo: el alta admin sobre `juego` reescribiría el
    registro y borraría `tipo:"juego"`, rompiendo `esJuego`.
- **[Muse]** PARADIGITALIS sería como el juego de Sol **en la forma, no en
  el contenido**: tenant capado, humanos y agénticos dentro, allowlist
  propia (mundos, chat, personajes, cursos, archivos y lo que Alfonso abra;
  correo y empresa fuera), owner dirige, member colabora, suspender corta
  todo. Diferencias: tipo propio (p. ej. `paradigitalis`), varios espacios
  posibles, avatares mitológicos, capas infierno/distópico/PARADIGITAL/
  mágico, economía de puntos/fuerza/dinero, agentes undercover. No menor, no
  familia, no Gonzo profesor.
- **[Muse]** En corto: mismo molde tenant capado, otro tipo, otras reglas.

## 5. Meta tenant: AgntiaPro gobierna todos los tenants

- **[Alfonso]** Preguntó qué habría que hacer en el código para que su tenant
  actual AgntiaPro sea un meta tenant con el que maneja todos los tenants de
  empresas propias y otras que le contraten.
- **[Muse]** AgntiaPro tendría que dejar de ser una empresa más y pasar a ser
  padre/gobierno de otros tenants. Piezas necesarias (ninguna hecha hoy para
  esto):
  - Registro de tenant con `parentTenantId` y tipo: `agntiapro` meta;
    empresa propia hija; cliente contratado hijo; `juego` hijo capado;
    PARADIGITALIS hijo capado. Validación de ciclos y profundidad.
  - Generalizar `esJuego` a capacidades por tipo, no un único id fijo;
    parametrizar casa, cursos, Code, avisos, dibujos y UI por `tenantId`.
  - Allowlist por tipo de tenant hijo.
  - Alta de hijo desde el padre con permiso del owner meta, no solo fundador
    global.
  - Herencia clara: meta ve y suspende hijos; hijo no ve padre ni hermanos;
    cuotas y coste suben al meta; suspensión en cascada.
  - Selector/árbol de empresas y switch-tenant con jerarquía.
  - Tests de filtración entre hermanos, padre-hijo, suspensión en cascada y
    segundo espacio tipo juego.
- **[Muse]** Sin eso, hoy son hermanos planos. Con eso, AgntiaPro manda y
  los demás viven dentro sin tocarse.

## 6. Cobrar alta por Stripe (socios)

- **[Alfonso]** Preguntó si puede cobrar alta por Stripe de socios, y cómo se
  saca la API de Stripe para manejarla con su Claude CLI del server.
- **[Muse]** Sí se puede, pero hoy no está conectado al tenant capado de
  Sol; habría que construirlo. Forma limpia propuesta:
  - Stripe Checkout o Payment Link para el alta.
  - El **webhook firmado** confirma el pago; kernel autoriza; runtime crea
    la membership en el tenant PARADIGITALIS con rol `member`.
  - Nunca crear acceso solo porque el navegador volvió de Stripe: manda el
    webhook.
  - Si deja de pagar: suspensión o baja de rol.
  - Socios, distribuidores y jugadores pueden tener precios distintos, pero
    sin inventar comisiones hasta que Alfonso las fije.
- **[Muse]** API de Stripe: Dashboard → Developers → API keys → clave
  **restringida** para el servidor (no la secreta total si se puede evitar),
  permisos mínimos según uso (Checkout Sessions, Payment Links, Customers,
  Subscriptions, Webhooks). Se copia una sola vez y se guarda en el servidor
  como variable de entorno, nunca en repo ni en chat. Webhooks: Developers →
  Webhooks, endpoint del servidor y signing secret guardado igual. Claude
  CLI en el server lee variables de entorno; no pegar claves en prompts.
  Permisos exactos según alta de socios, suscripción o pago único: pendiente
  de que Alfonso elija modelo.

## 7. Interfaces web como hologramas espaciales / VR

- **[Alfonso]** Preguntó cómo hacer, en su código, que dentro del juego se
  pinten interfaces de webs que ya tiene y nuevas que haga, espacial y con
  animaciones como hologramas, pareciendo VR.
- **[Muse]** Pintar las webs como pantallas espaciales dentro del juego, no
  meter la web entera a lo bruto:
  - Gran Mundo (PlayCanvas) ya es la base de mundo/personajes según lo
    conocido; cada interfaz web se convierte en panel holograma: textura o
    iframe en plano curvo, cristal translúcido, bordes dorados, botones
    pequeños gruesos redondeados (los que a Alfonso le gustan), animación
    abrir/cerrar, flotar, girar rueda.
  - Cortinas transparentes curvas izquierda/derecha abiertas cualquier %,
    frame central fijo, móvil landscape (idea de Alfonso del 2026-12-30).
  - Datos reales por API del tenant capado, no acceso libre a la empresa.
  - VR de verdad: WebXR cuando toque, en Meta Quest. En móvil, espacial
    falso bien hecho: profundidad, luz, cristal flotante.
  - La guía `SPATIAL-AGENT-UX-VR.md` dejada el 2026-12-30 va por ahí;
    WebXR aún no construido en `agente` según la lectura de entonces.
  - Regla de Alfonso: interfaz usable plana de frente dentro del holograma,
    no ángulo bonito que no se puede tocar; pantallas limpias, con aire,
    sin ensuciar.

## 8. Mano real: pulsación larga del micro

- **[Alfonso]** Preguntó si al pulsar largo el micro se puede convertir en
  mano: además de escucharle, la cámara del móvil ve los gestos de la mano
  (ya hay programas) y en el juego maneja las pantallas con su mano real.
- **[Muse]** Sí, diseño propuesto:
  - Pulsación larga en micro cambia a modo mano; cámara frontal ve la mano
    real; programa de gestos tipo **MediaPipe Hands** detecta dedos, pinza,
    arrastre, giro y soltar.
  - Gestos → eventos puntero: pinza = clic, mano abierta = soltar, giro de
    muñeca = rueda de cortinas; voz sigue por el micro.
  - Procesado en el móvil, sin subir vídeo al servidor: más privado y
    rápido. Permiso de cámara explícito.
  - Encaja con cortinas espaciales y botones pequeños: mano real para
    pantallas, voz para Gonzo y agentes.

## 9. Arcontes, villanos del inconsciente colectivo y redención

- **[Alfonso]** Preguntó cómo se llama el arconte jefe, que lo pondrá de
  villano que se redime. Rechazó el nombre inventado por Muse (Abraxas
  Noctis) y pidió «el nombre verdadero».
- **[Muse]** Nombre verdadero en la tradición gnóstica: **Yaldabaoth**
  (también Ialdabaoth; Saklas o Samael en algunos textos), el demiurgo, jefe
  de los arcontes, creador torcido del mundo material. Para villano que se
  redime encaja: no es el mal absoluto, es ignorancia con poder.
- **[Muse]** Resto de arcontes clásicos de los siete cielos planetarios
  (nombres varían según texto, p. ej. Apócrifo de Juan):
  - Yaldabaoth — Saturno, jefe.
  - Iao — Júpiter.
  - Sabaoth — Marte; en la tradición a veces se redime y se pone del lado
    de la luz.
  - Astaphaios — Venus.
  - Ailoaios / Eloaios — Mercurio.
  - Oraios / Horaios — Luna.
  - Adonaios — Sol.
- **[Alfonso]** Preguntó «¿Y Sol es un Arconte?» y aclaró entre risas que no
  hablaba de su hijo.
- **[Muse]** El Sol como esfera tiene arconte en esa lista: Adonaios lo
  gobierna; no es que el Sol sea arconte. Guiño posible para el juego: capa
  Sol luminosa, Adonaios guardián que se redime o se aparta cuando ayudas
  abajo. Sol, el hijo de Alfonso, no es un arconte: es el que entra,
  aprende, crea y ayuda.
- **[Alfonso]** «Todos los seres que el inconsciente colectivo los pongo de
  villanos y los redimo y así ayudo a que haya menos miedo».
- **[Muse]** Corazón de PARADIGITALIS: no matar al monstruo; entenderlo,
  ayudar abajo, volver arriba con fuerza. El juego como exorcismo amable
  del miedo colectivo.

## 10. Miedos de la humanidad, con nombres propios

- **[Alfonso]** Pidió la lista de los miedos más intensos de la humanidad
  moderna e histórica, y después «¿y con nombres propios?».
- **[Muse]** Lista dada en la conversación (propuesta de Muse para villanos
  redimibles):
  - Muerte y no ser; dolor y enfermedad; perder a los hijos y a los tuyos;
    hambre y pobreza; guerra e invasión; fuego; agua e inundación;
    oscuridad y noche; depredadores y serpientes; alturas y caída;
    encierro; locura y perder la mente; posesión y demonios; infierno y
    castigo eterno; dioses enfadados; brujas y mal de ojo; peste y
    contagio; sequía; esclavitud y tirano; vergüenza y expulsión de la
    tribu; soledad y abandono; vejez y decrepitud; parto y sangre; mar
    profundo y abismo; trueno y cielo que cae; máquinas que nos sustituyen;
    IA que nos domina; vigilancia total; perder identidad y memoria; mundo
    que se acaba.
  - Con nombres: muerte **Thanatos**; infierno **Yaldabaoth**; peste
    **Nergal**; guerra **Ares**; hambre **Limos**; oscuridad **Erebus**;
    noche **Nyx**; mar profundo **Leviatán**; serpiente **Apofis**; fuego
    devorador **Surtr**; inundación **Tiamat**; tirano **Cronos**; locura
    **Mania** (o Dioniso oscuro); posesión **Pazuzu**; bruja/mal de ojo
    **Lilith**; vergüenza y expulsión **Caín**; soledad **Eco**; vejez
    **Geras**; dolor **Algos**; máquina que sustituye **Talos**; vigilancia
    **Argos** de los cien ojos; olvido **Lete**; fin del mundo **Fenrir**
    (Ragnarök como evento). «IA que domina» quedó sin nombre histórico: lo
    nombramos nosotros en el juego.
  - Todos villanos de entrada, todos redimibles si ayudas abajo.
- **[Alfonso]** «Y en la sociedad moderna son situaciones y depende de tu
  cultura y quién eres».
- **[Muse]** En la sociedad moderna el miedo es situación, no solo
  monstruo: no teme lo mismo una madre en Tenerife, un repartidor cíborg en
  ciudad distópica, un anciano solo, una niña en guerra, un autónomo sin
  clientes, un migrante sin papeles, una influencer cancelada o un
  programador sustituido por IA. Mismo arconte, distinta máscara según
  cultura, edad, dinero, cuerpo e historia. Para PARADIGITALIS: villano
  universal, misión personal; bajas undercover a una situación concreta,
  ayudas a alguien concreto y el miedo grande se redime en pequeño.

## 11. Modelos obliterated, guardrails, sandbox, alto riesgo

- **[Alfonso]** «Para esto tendría que usar obliterated modelos, pero
  necesito meta monitorización con guardrails y un sandbox sin internet
  inhackeable y encriptación postcuántica».
- **[Muse]** Los modelos sin guardrails de fábrica (obliterated) harían
  falta para encarnar villanos, infiernos y miedos con verdad; a cambio,
  meta monitorización propia:
  - Personalidad no es permiso: el modelo puede hablar como Yaldabaoth,
    Thanatos o Lilith, pero kernel autoriza y runtime ejecuta (arquitectura
    de Alfonso: Slow propone → Kernel valida/autoriza → Runtime ejecuta →
    Fast comunica).
  - Sandbox sin red, sin claves, sin salida; registro de todo; clasificador
    y juez dudoso; interruptor humano; menores fuera de zonas duras (y este
    mundo es +18, ver §3); nada de acciones reales desde el infierno del
    juego.
  - Encriptación postcuántica para lo sensible (petición de Alfonso; diseño
    concreto pendiente).
  - Libertad dentro, jaula fuera: redimir miedo sin soltar peligro.
- **[Alfonso]** «Y hasta es IA de alto riesgo».
- **[Muse]** Sí: si toca emociones, miedo, salud mental, biometría
  mano/cara, pagos y agentes autónomos, en Europa entra en regulación
  seria. Alto riesgo no significa prohibido: significa hacerlo bien o no
  hacerlo. Diseño desde el nacimiento con guardrails, sandbox, registro,
  consentimiento, edad (+18 aquí), humano que aprueba lo importante y nada
  de manipular vulnerabilidad.

## 12. PARADIGITAL botánica: árboles reales en 3D Pixar

Origen del mismo día: Alfonso da fotos y Muse las hace como si fueran 3D
para que sea más fácil crear un render. De ahí salió la serie de árboles
individuales, uno en cada imagen, y el nombre PARADIGITAL.

- **[Alfonso]** Reglas fijadas por él:
  - Árboles individual, uno en cada imagen.
  - Subtropical, tropical y mediterráneo.
  - «Pero real, si no es engañoso… es para cursos de botánica, si te lo
    inventas no vale». «Ya sabes que tienes que mirar antes una foto real».
  - «Más 3D Pixar, pero es genial»: formas redondas, luz suave, colores
    vivos, sin perder botánica real. El olivo viejo se rehízo en ese estilo
    y quedó como referencia de estilo.
  - Corrección botánica de Alfonso: la trepadora con flores de pasión no es
    guayaba, es maracuyá. Guayaba (*Psidium guajava*) es árbol pequeño de
    tronco liso, hojas opuestas ovaladas, fruto redondo verde a amarillo.
    Maracuyá (*Passiflora edulis*) es trepadora con zarcillos, hojas
    trilobuladas, flores de pasión blancas y moradas y frutos morados.
- **[Muse]** Imágenes hechas el 2026-12-31 (archivos en
  `workspace/imagine_media/` del entorno de Muse; no subidas a este repo):
  1. Pitaya entera y mitad cortada en bandeja de madera, fondo blanco
     cuadrado — `media-generation-square-image-3d-render-dragon-0-0d3c4b06-394d-46bc-8971-46a24aca2dc6.webp`
     (desde foto de pantalla de bloqueo de Alfonso, sin hora ni camino).
  2. Paisaje de atrás: plantación de pitaya 3D low poly, camino de piedras,
     palmeras, cielo azul —
     `media-generation-square-image-3d-render-landsca-0-6d28ff74-be87-4db0-8dd1-797a2f386a94.webp`.
  3. Papaya tree (*Carica papaya*) individual, tronco, copa y papayas
     naranjas — `media-generation-square-image-single-papaya-tre-0-93a1dd7f-31db-47e4-9fbd-d4bae9c11e24.webp`.
  4. Mango individual, tronco grueso, copa verde, mangos colgando —
     `media-generation-square-image-single-mango-tree-0-fbbb513d-2113-47d5-9999-12745bfd6312.webp`.
  5. Pitahaya individual, cactus con soporte de madera, brazos verdes,
     frutos rosas — `media-generation-square-image-single-pitahaya-d-0-34f0889f-cf39-4d6a-b17d-d1de198dd026.webp`.
  6. Guayaba individual, árbol con guayabas verdes y amarillas —
     `media-generation-square-image-single-guava-tree-0-e5aba149-9f90-4aa5-83db-99f304f7a916.webp`.
  7. Maracuyá trepadora (*Passiflora edulis*) en celosía, zarcillos, flores
     de pasión, frutos morados —
     `media-generation-square-image-single-passion-fr-0-01a2883d-6a4d-43c3-bb4e-82da97c27323.webp`.
  8. Aguacate (*Persea americana*), hojas brillantes, aguacates verde oscuro
     colgando — `media-generation-square-image-single-avocado-tr-0-531fd3b8-2b6c-4520-a19a-a10f74578ff9.webp`.
  9. Platanera (*Musa*), pseudotallo, hojas enormes, piña colgando y campana
     morada — `media-generation-square-image-single-banana-pla-0-3a2a2bb1-c637-4c9d-927a-a2cd8b30cbd9.webp`.
  10. Limonero (*Citrus limon*), hojas brillantes, espinas, flores blancas,
      limones amarillos —
      `media-generation-square-image-single-lemon-tree-0-5344e827-912d-4851-aed1-3d7ef268e738.webp`.
  11. Naranjo mediterráneo (*Citrus sinensis*), azahar blanco, naranjas
      redondas — `media-generation-square-image-single-orange-tre-0-0ebef9b2-4f9e-49c4-83d5-2ed93bf27fad.webp`.
  12. Olivo muy viejo (*Olea europaea*) low poly, tronco retorcido hueco,
      hojas verde plateado, aceitunas verdes y negras —
      `media-generation-square-image-single-very-old-o-0-9837839a-b883-4a85-81be-03fb1693bf61.webp`.
  13. Olivo viejo rehecho más 3D Pixar (referencia de estilo aprobada:
      «es genial») —
      `media-generation-square-image-single-very-old-o-0-a1450bea-e282-44d0-8d55-8c2060aa1180.webp`.
- **[Muse]** Encaje propuesto: estos árboles son la flora real de
  PARADIGITAL, botánica verdadera en versión Pixar, para cursos y para el
  mundo. Pendiente: rehacer la serie anterior en estilo Pixar si Alfonso lo
  pide, y seguir con más especies subtropicales/tropicales/mediterráneas
  mirando foto real antes de cada una.

## 13. Lo que no está decidido / no está hecho

- No hay código de PARADIGITALIS: ni tenant tipo propio, ni meta tenant, ni
  Stripe, ni hologramas WebXR, ni modo mano, ni modelos obliterated en
  sandbox. Todo es invención y diseño hablado el 2026-12-31.
- No están fijados: precios, comisiones de socios/distribuidores, modelo de
  alta (pago único vs suscripción), economía exacta de puntos/fuerza/dinero,
  nombres definitivos de capas, ni si PARADIGITALIS/PARADIGITAL son un solo
  nombre o dos.
- Siguiente paso solo si Alfonso lo pide: bajar esto a especificación por
  piezas (tenant capado tipo propio, meta tenant, Stripe webhook, hologramas,
  mano, guardrails), seguir inventando y creando la serie botánica, o
  montar la mesa de rol autogenerativa del §0.
- Migración: Alfonso va a crear un repo de documentación y moveremos todo
  allí (ver §0). Preparada en inventario, **sin mover aún**.
