# PádelComunidad 2.0 · Urbanización Los Olivos

Proyecto académico de **Diseño de Interfaces Web (0615) · 2.º DAW · Curso 2026–2027**. Caso 05: Comunidad de Propietarios Urbanización Los Olivos. **Todos los datos son ficticios.**

## Fase 1: sistema de diseño

`guia.html` presenta paleta, tokens semánticos, tipografía, espaciado y componentes reutilizables. La arquitectura SCSS emplea `@use`, `@forward`, BEM y capas CSS.

## Fase 2: estructura del portal

| Archivo | Página |
|---|---|
| `index.html` | Turnos: seleccionar fecha, pista y horario |
| `reserva.html` | Confirmar reserva: invitados, Bizum y aceptación de normas |
| `justificante.html` | Justificante: referencia, PIN, turno y estado de pago |
| `mis-turnos.html` | Mis turnos: tabla y acciones de cancelación |
| `normas.html` | Normas de uso |
| `aviso-legal.html` | Aviso legal LSSI |
| `privacidad.html` | Privacidad RGPD |
| `incidencias.html` | Comunicación de incidencias (integrada en Fase 3) |

Las dos plantillas originales de trabajo están en `plantilla-tarea.html` y `plantilla-lectura.html`. El mapa editable en diagrams.net es `docs/mapa-navegacion.drawio`; su versión exportable SVG está en `docs/mapa-navegacion.svg`.

## Arranque y comprobación

Instala dependencias si es necesario con `npm ci` y ejecuta:

```bash
npm run dev    # Sass en vigilancia
npm run check  # compila Sass + pasa Stylelint
```

Abre `index.html` en navegador/Live Preview y recorre las ocho páginas. Para ver el sistema de diseño original, abre `guia.html`.

**Importante:** la Fase 2 es una **maqueta HTML de navegación**. No contiene backend ni JavaScript. Los formularios pasan a la siguiente página pero no registran reservas, los ejemplos de justificante no se generan a partir de los datos elegidos y los botones de cancelación son ilustrativos. La funcionalidad real deberá implementarse en una fase posterior.

## Accesibilidad y validación

- Un `<h1>` y un `<main>` por página, landmarks HTML5 y dos navegaciones con nombre.
- Primer enlace de teclado «Saltar al contenido»; enlace activo marcado con `aria-current="page"`.
- Radios agrupados en `fieldset` con `legend`, controles etiquetados; turnos ocupados sin nombres de viviendas.
- Estilos SCSS comprobables con `npm run check`; contraste integrado en Sass.
- **Validación HTML:** se incluyen las capturas de resultados del validador W3C de las fases anteriores en `docs/validacion/`. `npm run check` valida Sass y Stylelint; la validación HTML se realiza por separado.

Más información: `docs/ficha-caso.md`, `docs/decisiones.md` (Fase 1) y `docs/fase2-decisiones.md` (Fase 2).

## Fase 3: layout responsive

Las páginas se construyen Mobile-First. El mismo menú HTML es una barra fija inferior
por debajo de `md` (768 px) y vuelve a la cabecera desde ese ancho. La reserva
cambia a dos columnas desde `lg` (1024 px); su resumen queda en la columna derecha
mediante `position: sticky`. Los documentos legales muestran el índice a un lado
desde `lg`, mientras que la lista de turnos se adapta sola con CSS Grid.

### Mediciones de `<main>`

Se utiliza la intersección visible del rectángulo de `<main>` con el viewport,
dividida entre la superficie total de la pantalla. La medida se obtiene sin scroll,
con los tamaños indicados en el enunciado.

| Página | Viewport | Superficie visible | Evidencia |
| --- | --- | ---: | --- |
| Turnos | 390 × 844 | **81,3 %** | [Captura](docs/medidas/index-390.png) |
| Turnos | 768 × 1024 | **84,1 %** | [Captura](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | **74,8 %** | [Captura](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | **81,3 %** | [Captura](docs/medidas/reserva-390.png) |
| Confirmar reserva | 768 × 1024 | **84,1 %** | [Captura](docs/medidas/reserva-768.png) |
| Confirmar reserva | 1440 × 900 | **75,5 %** | [Captura](docs/medidas/reserva-1440.png) |
| Turnos (Fase 4) | 390 × 844 | **75,0 %** | Medición en Chromium con selector de tema |
| Confirmar reserva (Fase 4) | 390 × 844 | **75,0 %** | Medición en Chromium con selector de tema |

Con el selector de tema, la cabecera mide 121,94 px a 390 × 844. Las dos páginas mantienen el intervalo exigido del 50 al 85 %. Las seis filas anteriores y sus capturas corresponden a la Fase 3.

**Barra fija en móvil (Fase 3).** El cálculo del enunciado cuenta la franja ocupada por
la navegación inferior como parte de `<main>` cuando sus rectángulos se solapan.
A 390 × 844 la barra mide aproximadamente 69 px de alto: al descontar esa franja,
la superficie realmente despejada del contenido es de **aproximadamente 74,1 %**
(81,3 % menos `342 × 69 / (390 × 844) × 100`). El relleno inferior de `.pagina`
evita que la barra tape el pie cuando se llega al final.

Las imágenes presentan una **captura real de la página en Chromium y la salida del
cálculo ejecutado en ese navegador**. La columna de resultados está compuesta para
facilitar la lectura y no pretende ser una captura literal de la interfaz de DevTools.
Los datos de medición están también en `docs/medidas/mediciones.json`.

### Cascada y especificidad

**Conflicto n.º 1: rejilla de turnos (Fase 3).** Al introducir `.turnos__lista`, se sustituyó en `index.html` la clase antigua
`.formulario__tarjetas`, que establecía `display: flex` en la capa `components`.
La nueva clase `.turnos__lista` establece `display: grid` en `layout`.
**Ambos selectores tienen especificidad `(0,1,0)`, pero `components` está declarada
después de `layout`**, de manera que, si se dejaran ambas clases sobre el mismo
nodo, ganaría `display: flex`. La solución es usar exclusivamente `.turnos__lista`
en el contenedor de turnos, no aumentar especificidad ni recurrir a `!important`.

La Fase 3 empleaba `prefers-reduced-motion` como preferencia de accesibilidad, no como breakpoint. En la Fase 4 se añade `@media print` para el papel. Para las anchuras solo se utiliza `@include desde("md"|"lg"|"xl")`.

Decisiones y alternativas descartadas: `docs/decisiones.md`, apartado
**Decisiones por dispositivo**.

### Conflicto n.º 2: aviso de pago condicional (Fase 4)

Desglose de los selectores que ocultan el aviso:

- `.reserva__formulario:has([name="invitados"][value="0"]:checked) .aviso`: clase (0,1,0) + dos atributos (0,2,0) + pseudoclase (0,1,0) dentro de :has() + clase (0,1,0) = **(0,5,0)**. Stylelint lo rechaza porque supera (0,2,0).
- `.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso`: clase (0,1,0) + :has(:where(...)) (0,0,0) + clase (0,1,0) = **(0,2,0)**. :where() anula la especificidad de su contenido.

**Capas:** si la regla condicional se coloca en `layout`, pierde contra `.aviso { display: grid; }` (0,1,0) de `components`, aunque sea más específica. Por eso las dos están en `components` y la condición (0,2,0) gana al componente (0,1,0).

**Orden:** `.reserva__formulario .aviso__total` y el selector generado para `.aviso__total--2` tienen (0,2,0) y ambos están en `components`. Si el bucle va primero, gana el `display: none` posterior y no se ve ningún importe. El bucle va después para mostrar solo el output correspondiente.

### Conflicto n.º 3: impresión y tema oscuro (Fase 4)

Con Oscuro marcado, `:where(:root:has([name="tema"][value="oscuro"]:checked))` (0,0,0) declara `color-scheme: dark` en la capa `tokens`. Al imprimir, `:root` (0,1,0) declara `color-scheme: light` y los colores del papel en `impresion`. Gana la capa `impresion`, que está después de `tokens`; el papel es negro sobre blanco independientemente de la selección de tema. La especificidad no se compara entre capas distintas.

El selector `a:where([href]:not([href^="#"], [href^="mailto:"], .cabecera__marca))::after` tiene (0,0,2): etiqueta (0,0,1), :where() (0,0,0) y pseudoelemento (0,0,1).

## Estilos en línea

Fuera de la guía de estilo, el único uso de `style` pasa el dato de ocupación de cada fila: `style="--ocupacion: 75%"`. El componente decide el tamaño, el borde y el degradado a partir de ese dato. Escribir `style="width: 75%; background: …"` mezclaría aspecto y contenido, dificultaría el cambio de tema y evitaría la reutilización del componente. La guía emplea la misma idea con las muestras de los tokens.

## Fase 4: interfaz y hojas alternativas

Los campos usan validación nativa del navegador; :user-invalid muestra el error después de interactuar o intentar enviar. Los tres importes de invitados se encuentran en HTML y las reglas de :has() muestran el correspondiente. El tema es independiente en cada página; el justificante tiene una [versión de impresión A4](docs/justificante.pdf). No hay JavaScript ni persistencia. La barra fija reserva espacio de desplazamiento mediante `scroll-padding-block-end`, para que el elemento enfocado con Tab no quede detrás de ella.
