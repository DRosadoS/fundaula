# Hotel Fundaula · versión GTA VI

Web estática (HTML y CSS, sin JavaScript) basada en las imágenes de la carpeta `mockups/`: atardecer retro con ciudad y palmeras, tipografía condensada en cursiva y rótulos en caligrafía.

La única diferencia respecto a los mockups son los **botones**, que usan colores de semáforo:

| Color | Hex | Dónde |
|---|---|---|
| Verde | `#22C55E` | Entrar, «+ Nueva…», Guardar, Ver, «Ver reservas» |
| Amarillo | `#FFD60A` | Editar, Volver, «Volver al menú», Entendido |
| Rojo | `#E5202E` | Eliminar y Salir |

La prioridad del formulario de incidencias también sigue el semáforo al elegirla (baja verde, media amarilla, alta roja).

Resto de la paleta: morado `#A200FF`, azul `#0E6BA8`, crema `#FFEEC7`, blanco `#F9F9F9` y negro.

## Páginas
`index.html` (acceso) · `menu.html` · `habitaciones.html` · `huespedes.html` · `huespedes-error.html` · `incidencias.html` · `reservas.html` · `habitacion-form.html` · `huesped-form.html` · `huesped-form-error.html` · `incidencia-form.html` · `reserva-form.html`

Cada HTML tiene su propio CSS en `css/<nombre>.css`. Las ilustraciones (ciudad, escena del hotel, piscina e iconos) son SVG propios en `img/`.

Pensada para escritorio (`min-width: 1280px`). Las fuentes (Barlow Condensed y Yellowtail) vienen de Google Fonts.
