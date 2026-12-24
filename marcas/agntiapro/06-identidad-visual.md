# 06. Identidad visual

Referencia vigente: **Guía Maestra V4**, del 20-12-2026. Se escribió para la aplicación; las notas marcadas «para redes» son una propuesta de adaptación.

## La sensación

**Calma ejecutiva.** Blanco con aire, una onda lavanda suave y un solo protagonista. Cálida y editorial, nada de panel de control futurista.

## Colores

| Color | Código | Uso |
|---|---|---|
| Blanco | `#FFFFFF` | Fondo principal |
| Ciruela | `#2A1638` | Textos y títulos |
| Violeta | `#7A3FD0` | Marca y detalles |
| Oro | `#C9A13A` | Acento y acción principal |
| Oro profundo | `#B8862A` | Final del degradado dorado |
| Oro suave | `#FBF0C9` | Bandas y avisos amables |
| Lila | `#EFE8F8` | Fondos de apoyo |
| Lavanda muy clara | `#F6F3FB` | Fondos secundarios |
| Gris cálido | `#857F88` | Texto secundario |
| Línea | `#EBE4F3` | Separadores |

- **Ciruela para leer, violeta para reconocer y oro para decidir.**
- Si una pieza se pasa de morado, se baja a lavanda.
- El degradado violeta a arena (`#7A3FD0` → `#E9C08E`) se reserva para el logo y detalles de marca.
- Para redes: sobre dorado, mejor texto ciruela que blanco, porque se lee bastante mejor en el móvil.

## Letra

| Tipografía | Uso |
|---|---|
| **Manrope** | Casi todo: titulares, texto y botones |
| **Fraunces** | Acento editorial: una cabecera o una frase especial |

Para redes: un titular grande, pocas palabras y mucho margen. Si hay que ampliar para leer, sobra texto.

## Logo

Una **cinta que se pliega formando una A**, de violeta a dorado.

- [Emblema en vector (SVG)](logo/agntiapro-emblema.svg)
- [Emblema en PNG transparente](logo/agntiapro-emblema.png)

Reglas:

- No redibujarlo ni pedir a una IA que lo genere. Se coloca después, encima de la imagen.
- No deformarlo, girarlo ni cambiar el orden del pliegue.
- Dejar aire alrededor; como mínimo, una cuarta parte de su ancho (propuesta).
- En texto: **AgntiaPro**, con «Pro» destacado si el diseño lo permite.

Hay variantes de color (arcoíris, neón, cristal, fuego, eclipse) en `agente`. Falta decidir si se usan fuera; mientras tanto, la versión violeta y arena es la segura.

## Imágenes

**Sí:**

- Personas y negocios creíbles, con luz natural.
- Escenas cotidianas que cuenten el problema.
- Capturas reales, limpias y con permiso.
- Ondas fluidas violeta y oro sobre lavanda.
- Geometría cuando ayude a explicar una idea.

**No:**

- Robots genéricos, cerebros luminosos, hologramas y estética «cyborg».
- Ejecutivos de banco de imágenes dándose la mano.
- Capturas falsas presentadas como reales.
- Copiar el estilo reconocible de otro estudio o marca.
- Texto generado dentro de la imagen: se compone después.

Las imágenes se generan **una a una**, nunca en paralelo ni en mosaico.

## Dos estilos conviviendo

La V4 es blanca y tranquila. Los carteles de «Una empresa que crece sin romperse» y «No compras funciones» son negros, con el logo arcoíris y mucho brillo. No está escrito cuál manda en redes. Hasta que Alfonso decida, las piezas comerciales van en V4.

## Comprobación rápida

- [ ] Se entiende en dos segundos y en pantalla pequeña.
- [ ] Hay un solo protagonista.
- [ ] El morado no lo invade todo.
- [ ] El logo es el original.
- [ ] Lleva texto alternativo o subtítulos.
- [ ] Si es una demo o una dramatización, lo pone.

---
Fuentes en `agente`: `apps/ui-lab/projects/agntiapro/branding/claude-v4/GUIA-MAESTRA-BRANDING-UX-V4.md`, `apps/web/src/components/BrandMark.tsx`, `apps/ui-lab/projects/agntiapro/assets/`, `MASTER-PROMPT.md` de Ana.
