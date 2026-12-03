## PARTE A

### A1
La clamp() función  DE CSS se utiliza para establecer un valor que se ajustará de forma adaptable entre un valor mínimo, un valor preferido y un valor máximo, dependiendo del tamaño de la ventana gráfica.
La conversión es 200 px, al 20% y 650px
```
Aclaración docente: 1rem=16px 1.125rem=18px
```

La función var() se utiliza para insertar el valor de una variable CSS. En este caso se incerta --color-acento
```
Aclaraciones docente:
Podrías haberme indicado que la función var permite acceder al valor de una variable css, en este caso --color-acento. y que --color-acento es una varibale que sirve entre otras cosas para que si mañana cambia el color corporativo, solo se toca esta variable y esta línea sigue igual
```
### A2
En mi caso se perfectamente que es mucho mejor utilizar la tecnologia que hemos usado en este proyect, pero si la empresa fuera mia y decidiera yo, usaria el flujo html +  css porque lo entiendo mucho mejor y se manejarme mucho mejor.

Ventajas Sass:Sass cuenta con características que aún no existen en CSS, como anidamiento, mixins, herencia y otras funciones útiles que facilitan la escritura de código CSS robusto y fácil de mantener . 

Desventajas: menos conocido, menos documentación y comunidad.

Ventajas CSS: más conocido, mucha más documentación y comunidad y sencillez.

Desventaja CSS: más ficheros, más código, menos escalabilidad, redundancia de código y no adopta funcionalidades descritas anteriormente.

### A3
color: var(--color-acento);
Viaja de estilos.css a main.scss que es donde se compila y una vez hecho esto último pasa a la plantilla y ahi usa forward para el componente.
```
Aclaraciones docente: Es justo al contrario, el fichero main.scss se compila a estilos.css
Podrías haberme indicado que la función var permite acceder al valor de una variable css, en este caso --color-acento. y que --color-acento es una varibale que sirve entre otras cosas para que si mañana cambia el color corporativo, solo se toca esta variable y esta línea sigue igual
```
La plantilla usa use y forward. En las plantillas forward para indicar nombre y el use se usa en cada archivo para @use "../abstracts" as *;, es decir usa ../abstracts 

Ejemplo del mio: 
@use "capas";
@use "tokens";
@use "base";
@use "layout";
@use "components";
@use "utilities";
```
Aclaraciones docente: No usa @import porque está obsoleto y no se recomienda su uso
```

Falso : El navegador no interpreta Saas, solo CSS;

### A4

Se llegara desde todo el footer mientras navegues por donde sea con un enlace tipo <a>, como los que hay puestos ya.

El usuario podrá volver aprentando en la barra de navegación donde desee. 

Tiene que ir en el footer ya que se trata de una página importante. 

## B5

El estilo de la textarea ya está implementado, porque coje text del formulario. Así que hacer otro seria redundante.


