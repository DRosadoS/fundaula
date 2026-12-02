# Fundaula Orbital

Web estática de gestión de un hotel con temática espacial (recepción: habitaciones, huéspedes, incidencias y reservas). Está hecha solo con **HTML y CSS**, sin JavaScript ni TypeScript, y maquetada con **flex y grid**.

---

## 1. Estructura del proyecto

```
proyecto-dani/
├── index.html              Embarque (pantalla de acceso)
├── menu.html               Puente de mando (inicio)
├── habitaciones.html       Cabinas (listado)
├── habitacion-form.html    Nueva cabina (formulario)
├── huespedes.html          Pasajeros (listado)
├── huespedes-error.html    Pasajeros (listado con error)
├── huesped-form.html       Nuevo pasajero (formulario)
├── huesped-form-error.html Nuevo pasajero (formulario con errores)
├── incidencias.html        Averías a bordo (listado)
├── incidencia-form.html    Nueva avería (formulario)
├── reservas.html           Reservas de vuelo (listado)
├── reserva-form.html       Nuevo vuelo (formulario)
├── css/                    Un CSS por cada HTML (css/<nombre>.css)
└── img/
    ├── fondo.png           Fondo (nebulosa púrpura y azul)
    ├── icons/              Iconos de acciones (ver, editar, eliminar)
    └── logo/               logo-fundaula.png (logotipo actual) y versiones anteriores
```

**Un CSS por página.** Cada HTML tiene su propia hoja en `css/<nombre-del-html>.css`, sin hojas compartidas. Hay código repetido entre ellas, pero cada página se puede editar sin romper otra.

Todos los CSS empiezan igual, con un reset (`margin: 0; padding: 0; box-sizing: border-box`). Así el tamaño de las cajas incluye el padding y el borde, y los cálculos de maquetación son predecibles.

## 2. Concepto visual

**Logotipo:** `img/logo/logo-fundaula.png`, un planeta morado y azul con órbita de neón y el nombre «Fundaula Orbital». Sus colores coinciden con la paleta. Se usa en el menú lateral, en la pantalla de acceso y como favicon. Lleva `mix-blend-mode: screen` para que su fondo negro se funda con el del sitio. Como el logo ya incluye el nombre, en escritorio el texto «Fundaula Orbital» del menú queda solo para lectores de pantalla, y en móvil se muestra junto a un logo pequeño porque el rótulo sería ilegible.

La web se presenta como un **hotel galáctico**. Cada sección del programa tiene un nombre de ambientación, y debajo aparece el nombre real para que nadie se pierda:

| Nombre en el menú | Significa |
|---|---|
| Puente de mando | Inicio |
| Cabinas | Habitaciones |
| Pasajeros | Huéspedes |
| Averías a bordo | Incidencias |
| Reservas de vuelo | Reservas |

La ambientación da personalidad, pero la **función va primero**: el texto pequeño bajo cada opción mantiene el término profesional, porque quien trabaja en recepción tiene que reconocer la sección sin pensar.

### Layout
- **Menú lateral fijo a la izquierda** (grid de 260 px + contenido): la navegación siempre está en el mismo sitio y deja todo el ancho restante a las tablas, que son lo que más espacio necesita.
- **Cabecera de página** (flex): título a la izquierda y, a la derecha, contadores de estado y el botón de acción principal («+ Nueva reserva», «+ Nueva avería»…).
- **Panel claro con la tabla** sobre el fondo oscuro. El contenido de trabajo es una superficie clara y limpia.

## 3. Paleta de colores

La paleta sale de `img/paletacolores.png` y tiene **cinco colores**. Se declaran como variables CSS al inicio de cada hoja (`:root`).

| Color | Hex | Variable | Uso | Por qué |
|---|---|---|---|---|
| Morado | `#A200FF` | `--purple` | Opción activa del menú, botón principal, acción «Eliminar», estados «Abierta» | Es el color más intenso y vibrante de la paleta, así que lo reservo para lo que **más debe llamar la atención**: dónde estoy y qué acción importante puedo hacer. Evoca nebulosas y encaja con el espacio. |
| Azul | `#0E6BA8` | `--blue` | Bordes, cabeceras de tabla, acción «Ver», estados «Confirmada» o «En curso» | Es un azul sobrio que transmite confianza y orden. Lo uso para la **estructura** (marcos y cabeceras) y para estados neutros o en progreso, sin alarmar. |
| Crema | `#FFEEC7` | `--cream` | Subtítulos, texto secundario, botón «Salir», estado «Pendiente» | Es un blanco cálido, como una luz de cabina. Sobre fondo oscuro lee muy bien y resulta menos frío que un blanco puro. También marca lo «pendiente» o secundario. |
| Blanco | `#F9F9F9` | `--white` | Texto principal sobre fondo oscuro, fondo de los paneles con tablas | Un blanco roto, no `#FFF`, cansa menos la vista. Da el máximo contraste con el negro y hace de superficie de lectura en las tablas. |
| Negro | `#000000` | `--black` | Fondo base, texto sobre paneles claros, botón «Editar» | Es el color del espacio, y da el mayor contraste posible con el texto. |

### Colores semánticos: verde, amarillo y rojo

Además de la paleta de marca, los estados y botones usan los colores que la gente ya asocia por costumbre con una acción (semáforo). Así se entienden sin leer. Se declaran también como variables CSS.

| Color | Hex | Variable | Significa | Dónde |
|---|---|---|---|---|
| Verde | `#22C55E` | `--green` | Bien, positivo, crear | Botones «Guardar», «+ Nuevo…» y «Embarcar»; estados Disponible, Confirmada y Cerrada |
| Amarillo | `#FFD60A` | `--yellow` | Atención, pendiente, en proceso | Estados Pendiente, En curso y Limpieza; botón Editar |
| Rojo | `#E5202E` | `--red` | Peligro, problema, salir | Botón Eliminar y «Salir»; estados Abierta, Ocupada y Cancelada; avisos y errores de formulario |

El texto va en **negro sobre verde y amarillo** y en **blanco sobre rojo**, para mantener el contraste. Los contadores de cabecera y los ojos de buey de las cabinas siguen el mismo código. El morado y el azul quedan para la marca, el menú y la estructura, y el botón Ver es azul, por ser una acción neutra.

### Criterios de uso
- **Contraste y legibilidad.** El texto va siempre claro sobre oscuro (blanco/crema sobre negro) u oscuro sobre claro (negro sobre el panel blanco). Los datos se leen en un panel claro, no sobre la imagen.
- **El color significa algo y se repite.** Morado = atención o acción fuerte, azul = estructura o en curso, crema = pendiente o secundario. Así el usuario aprende el código sin leer leyendas.
- **El color nunca es la única señal.** Los estados llevan **texto** en la etiqueta («Confirmada», «Cancelada»), y las canceladas o cerradas usan además un **borde discontinuo**. Así se distinguen también si alguien no percibe bien los colores. Las prioridades usan estrellas (★★★ alta, ★★ media, ★ baja).

## 4. Tipografías

Se cargan desde Google Fonts, en `<head>` de cada HTML.

### Orbitron (500, 700, 900) · títulos, números y marca
- **Qué es:** una tipografía geométrica de estética futurista y tecnológica.
- **Por qué:** refuerza al instante la temática espacial y de «panel de nave» sin necesidad de ilustraciones.
- **Dónde:** el nombre de la marca, los títulos `h1`, los números de los contadores y los números de cabina.
- **Por qué solo ahí:** es una letra muy llamativa y cansaría en párrafos largos o tablas. Se limita a textos **cortos y grandes**, donde luce y no estorba. Los números de cabina en Orbitron se identifican de un vistazo.

### Exo 2 (400, 600, 800) · texto general
- **Qué es:** una sans-serif de la misma familia estética, con formas redondeadas y técnicas.
- **Por qué:** combina bien con Orbitron, de modo que la página se ve coherente, pero es **mucho más legible** en tamaños pequeños, así que sirve para tablas, formularios, menús y botones.
- **Pesos:** 400 para texto corrido, 600 para texto secundario y 800 para botones, etiquetas y menú, donde necesito énfasis.

**Combinación:** una tipografía de **carácter** para lo que se mira (títulos, cifras) y una de **lectura** para lo que se trabaja (datos y formularios). Se usa `font-display: swap` en la URL de Google Fonts para que el texto aparezca de inmediato, y `sans-serif` como alternativa si no carga.

## 5. Fondo

El fondo es `img/fondo.png`: un espacio muy oscuro con nebulosas púrpura y azul en las esquinas y una pequeña galaxia arriba a la derecha. Se aplica en el `body` con `cover` y `fixed`, así que no se mueve al hacer scroll.

Elegí esta imagen por tres motivos:
- **Los colores son los de la paleta.** El morado y el azul de las nebulosas coinciden con `--purple` y `--blue`, y la galaxia dorada recuerda al crema.
- **El centro es casi negro.** Los elementos visuales están en los bordes, y las tablas y formularios, que ocupan el centro, se leen bien sin necesidad de un velo encima.
- **Es decorativa y no compite.** La página sigue siendo la protagonista.

## 6. Componentes

- **Menú lateral:** lista de cinco opciones, cada una con su nombre temático y debajo el real. La página actual se marca con `aria-current="page"` y con fondo morado, de modo que el estado no depende solo del color para los lectores de pantalla.
- **Contadores (`.stat`):** pequeñas tarjetas con el total por estado (confirmadas, pendientes, canceladas…) para tener la situación de un vistazo.
- **Etiquetas de estado (`.pill`):** píldoras con color y texto. Las cerradas o canceladas llevan borde discontinuo.
- **Tablas (`.data-table`):** cabecera azul, filas separadas por una línea fina, ID atenuado, número de cabina en Orbitron y nombre con apellidos en una segunda línea más pequeña.
- **Botones:** el principal es morado y relleno, y el secundario, de contorno crema.
- **Acciones de fila:** son **iconos** y no palabras, para que se entiendan rápido y sin depender del idioma.
  - 👁 ojo = **Ver** (azul)
  - ✏ lápiz = **Editar** (negro)
  - 🗑 papelera = **Eliminar** (morado)

  Cada botón es circular y grande (40 px) para que sea fácil de pulsar. Lleva `title` (texto al pasar el ratón) y `aria-label` (lectores de pantalla), y un contorno crema al recibir el foco con el teclado. Los iconos son SVG propios en `img/icons/`, con trazo blanco y estilo uniforme.
- **Formularios:** una página por formulario, y en huéspedes hay una variante con errores (`huesped-form-error.html`, `huespedes-error.html`) para mostrar cómo se comunican los fallos.

## 7. Accesibilidad

- Idioma declarado (`<html lang="es">`).
- Contraste alto entre texto y fondo en todas las zonas.
- El estado se transmite con texto, forma (borde discontinuo) o símbolo (estrellas), además de con el color.
- Los iconos tienen alternativa textual (`aria-label` y `title`); las imágenes decorativas llevan `alt=""` para que se ignoren.
- Objetivos táctiles de al menos 40 px y foco visible con teclado.
- HTML semántico: `aside`, `nav`, `main`, `section`, `table` con `thead` y `tbody`, `hgroup` y listas.

## 8. Responsive (móvil primero)

La web se adapta a tablet y móvil solo con CSS (media queries, flex y grid), sin JavaScript. Hay dos puntos de corte: **1100 px** (tablet) y **720 px** (móvil). El móvil es el diseño al que más cuidado le he dedicado.

- **Menú:** el lateral pasa a una barra superior fija con el logo, el usuario y «Salir», y debajo las secciones como botones redondos que se deslizan con el dedo. La página actual sigue en morado.
- **Cabecera:** el título, los tres contadores en fila y el botón principal a todo el ancho, fácil de pulsar con el pulgar.
- **Tablas:** en móvil cada fila de `reservas.html` e `incidencias.html` pasa a ser una **tarjeta**, con su etiqueta sobre cada dato (`data-label` en el HTML) y los tres botones de acción grandes abajo. Así no hay scroll horizontal ni texto minúsculo.
- **Tarjetas y menú de inicio:** las cabinas y los pasajeros pasan a 2 columnas en tablet y 1 en móvil. Los cuatro accesos de `menu.html` quedan en 2 × 2.
- **Formularios:** una sola columna, campos de 52 px de alto y los botones a todo el ancho, con «Guardar» arriba.
- **Avisos:** el aviso rojo apila sus botones a todo el ancho.
- **Acceso:** el logo, el texto y el formulario se centran en una columna.
- **Táctil:** los botones de acción miden al menos 46 px.
- **Texto:** el cuerpo baja a 16 px y los campos usan 16 px o más, para que el móvil no haga zoom al escribir.
- **Créditos:** por espacio, el texto de créditos del fondo se oculta en tablet y móvil.

## 9. Cómo verla

No hace falta instalar nada. Abre `index.html` en el navegador (necesita conexión para cargar las tipografías de Google Fonts). Desde ahí se navega por el resto de páginas con el menú lateral.

Se adapta a escritorio, tablet y móvil.

## 10. Notas

- Las carpetas `mockups*` y `fotos-ejemplo` contienen pruebas y propuestas de diseño previas, y no forman parte de la web final.
- Los datos que aparecen son de ejemplo.
