# Documento de decisiones de diseño

> Proyecto académico ficticio: PádelComunidad · Caso 05, Urbanización Los Olivos. Cada decisión indica qué se eligió, por qué y qué alternativa se descartó.

## Ruta de trabajo

- [ ] Ruta A · Figma
- [x] Ruta B · VS Code: diseño directamente en `guia.html` y estilos en Sass.

## 1. Color (RA1 · CE b)

- **Elección:** escala de acento cálido para el caso 05, cuyo tono de referencia es **52° en OKLCH**. Se definen seis niveles (50, 300, 400, 700, 800 y 950) en `$primitivos` de `scss/abstracts/_tokens.scss`. La escala mantiene como referencia el tono OKLCH de 52°.
- **Uso:** `$tema` asigna `acento-700` al tema claro y `acento-400` al oscuro; para hover utiliza 800 y 300. `sobre-acento` define el texto del botón y `acento-tenue` su fondo suave. Los componentes solo consultan variables semánticas como `var(--color-acento)`.
- **Accesibilidad:** `$pares-contraste` exige al menos 4,5:1 en los pares de texto declarados y 3:1 para foco y bordes de control. `npm run check` verifica estos pares en ambos temas; `guia.html` recoge las muestras y sus contrastes. Hay que contrastar las cifras de la guía con los valores finales del código.
- **Alternativa descartada:** escribir colores hexadecimales directamente en los componentes o usar el mismo tono de acento para ambos temas, porque dificultaría mantener la coherencia y el contraste.

## 2. Tipografía (RA1 · CE b)

- **Familia:** `system-ui`, para buena legibilidad, compatibilidad con cada sistema y ausencia de descarga de fuentes externas. La fuente monoespaciada se reserva para datos como el concepto del pago.
- **Escala:** base de 16 px y razón 1,2 en móvil; base de 18 px y razón 1,25 en escritorio. Sass genera siete pasos (−1 a 5) mediante `clamp()` y `rem`, para adaptar la jerarquía sin tamaños fijos por dispositivo. Interlineado: 1,5 en texto y 1,15 en títulos.
- **Lectura:** los párrafos tienen `max-inline-size: 65ch` y `text-wrap: pretty`, para limitar la longitud de línea y mejorar los saltos.
- **Alternativa descartada:** tamaños fijos en `px` y fuentes web sin necesidad justificada, por peor adaptabilidad o mayor coste de carga.

## 3. Espaciado y forma

- **Escala:** 4, 8, 12, 16, 24, 32, 48 y 64 px (tokens `3xs` a `2xl`, publicados en `rem`). Mantener la escala de la plantilla evita separaciones arbitrarias y facilita la consistencia.
- **Radios:** 8 px en controles, 12 px en tarjetas y formato píldora para elementos redondeados. Se usan los tokens `--radio-control`, `--radio-tarjeta` y los que publica la plantilla.
- **Alternativa descartada:** asignar márgenes, rellenos y radios independientes a cada componente, porque dificultaría modificar el sistema de forma global.

## 4. Componentes (RA1 · CE f)

| Componente | Estados o variantes | Resolución en CSS |
| --- | --- | --- |
| Botón | Normal, hover, foco, desactivado y secundario | Clase `.boton`, pseudoclases y modificador `.boton--secundario`; tokens semánticos. |
| Tarjeta de turno | Disponible, seleccionado, ocupado y foco | Radio accesible; `.turno:has(:checked)`, `:has(:disabled)` y `:has(:focus-visible)`. Ocupado añade borde discontinuo y texto. |
| Contador de invitados | 0–3 invitados, marcado, foco y desactivado | `fieldset` y radios con el mismo `name`; `.invitados__opcion:has(...)`. No requiere JavaScript. |
| Aviso de pago | Ejemplo normal en Fase 1; aparición condicional en Fase 4 | `.aviso` y elementos BEM con importe, teléfono y concepto ficticios. En Fase 4 se mostrará con `:has()` según los radios. |

Todos los estados interactivos deben poder identificarse sin depender solo del color y los objetivos táctiles deben alcanzar 44 × 44 px.

## 5. Comparativa de tecnologías (RA1 · CE e)

| Criterio | Figma | Penpot | Diseño en código |
| --- | --- | --- | --- |
| Coste / licencia | Plan gratuito con límites; herramienta propietaria | Código abierto; opción de alojamiento propio | VS Code y herramientas del proyecto disponibles sin coste de licencia |
| Traslado a código | Requiere trasladar o sincronizar decisiones | Requiere trasladar o sincronizar decisiones | La guía y los componentes usan directamente los tokens de Sass |
| Mantenimiento | Variables y componentes visuales | Bibliotecas y componentes visuales | Una fuente de verdad en `_tokens.scss` |

| Criterio | Sass + CSS propio | CSS nativo | Bootstrap / Tailwind |
| --- | --- | --- | --- |
| Tokens y temas | Mapas Sass y Custom Properties | Custom Properties escritas manualmente | Sistema de configuración o utilidades del framework |
| CSS final | Solo las reglas que se diseñan y compilan | Sin compilación Sass | Depende de la configuración y de las clases utilizadas |
| Cascada | `@layer` y selectores propios | `@layer` y selectores propios | Convenciones y estilos del framework que hay que integrar |

**Decisión:** Ruta B con VS Code, Sass modular y CSS propio. Se ajusta a la plantilla y a la prohibición de frameworks CSS y JavaScript de esta fase. Sass organiza mapas, mixins y compilación; las Custom Properties permiten cambiar de tema en el navegador. Se descarta hacer primero el diseño en Figma o Penpot porque añadiría un paso de traspaso de valores sin aportar una ventaja necesaria en este encargo.


## Decisiones por dispositivo (Fase 3)

### Navegación móvil y escritorio

La navegación principal conserva un único `<nav class="menu">` y las mismas tres
opciones en todas las anchuras. Por debajo de 768 px se fija abajo para facilitar
el acceso con el pulgar; desde `md` vuelve a la cabecera y aprovecha la anchura
adicional sin duplicar enlaces. La propiedad local `--altura-menu` y el relleno
inferior de `.pagina` impiden que el pie quede debajo de la barra.

**Orden del foco:** al pulsar Tab se sigue el orden del HTML: marca, menú y luego
contenido. En móvil el menú está representado abajo, por lo que existe un salto
visual del foco desde arriba hasta abajo y de nuevo al cuerpo. No altera el
orden lógico de lectura ni elimina controles, pero conviene mantener un foco
claramente visible y comprobarlo solo con teclado.

### Resumen y formulario de reserva

En móvil, el resumen se muestra antes del formulario: primero se verifica el
turno y después se eligen invitados y se aceptan las normas. Desde `lg`, CSS Grid
sitúa el formulario a la izquierda y el resumen a la derecha sin modificar ese
orden del documento. `position: sticky`, `align-self: start` y `align-content:
start` conservan el resumen a la vista sin estirar la tarjeta verticalmente.
Esta solución mantiene la lectura accesible y permite reutilizar los componentes.

### Rejilla de turnos sin puntos de corte

La lista utiliza `repeat(auto-fill, minmax(min(100%, 14rem), 1fr))` para crear
columnas solo cuando existe espacio suficiente. `min(100%, 14rem)` impide que
una tarjeta fuerce un ancho mayor que su contenedor si se amplía el texto.
Así no hacen falta reglas diferentes para cada tipo de dispositivo.

### Índice en los documentos de lectura

Las normas y los textos legales presentan índice superior y secciones en una
columna en móvil. Desde `lg`, el índice pasa al lateral y permanece visible al
desplazarse. El breakpoint `xl` aumenta ligeramente el ancho reservado al
índice para evitar líneas demasiado cortas en pantallas amplias.

### Alternativa descartada y comparación

Se valoró ocultar el menú de móvil detrás de un botón desplegable. Se descartó
porque solo hay tres destinos y la barra fija permite acceder a ellos con una
acción, sin JavaScript y con objetivos táctiles de al menos 44 px. La contrapartida
es que ocupa una franja de la pantalla: por eso se reserva espacio al final del
contenido y se explica su efecto en las mediciones del README.

La comparación visual se puede observar en las capturas de [Turnos a 390 px]
(medidas/index-390.png) y [Turnos a 1440 px](medidas/index-1440.png), y en
[Confirmar reserva a 390 px](medidas/reserva-390.png) frente a
[1440 px](medidas/reserva-1440.png). La versión móvil prioriza el flujo vertical;
la versión de escritorio reduce el desplazamiento del resumen sin duplicar el HTML.
La arquitectura se mantiene en `scss/layout/` y los componentes conservan sus
estilos en `scss/components/`, por lo que el mantenimiento no depende de modificar
múltiples páginas para cada anchura.

## Hojas alternativas (Fase 4)

- **Tema:** se mantienen los mismos componentes en claro y oscuro; solo cambian los tokens de color mediante `light-dark()` y `color-scheme`. De este modo no se duplican estilos y se conserva la comprobación de contraste.
- **Al navegar:** se vuelve a Sistema porque los documentos no comparten el estado de los radios. Se resiente la heurística de Nielsen de consistencia y estándares (también el control y libertad de la persona al tener que repetir su elección). Sistema respeta la preferencia del dispositivo sin imponer un color ni necesitar guardar datos.
- **Impresión:** el justificante mantiene la marca, el contenido de la reserva y los datos de contacto. Se ocultan menú, salto, selector de tema, enlaces de navegación legal y botones porque no tienen función interactiva en papel. Se evita la rejilla de pantalla, se usa A4 con 15 mm de margen y se imprimen las direcciones de los enlaces ordinarios. Los tokens del papel garantizan negro sobre blanco incluso si se marca Oscuro.
