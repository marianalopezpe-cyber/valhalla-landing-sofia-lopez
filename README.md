# Valhalla

Landing page para una empresa de consultoría de software enfocada en auditoría, calidad, seguridad y acompañamiento tecnológico.

El objetivo del proyecto es construir una página web moderna, responsive y accesible, utilizando HTML5, CSS3 y Bootstrap 5, procurando resolver las interacciones principales sin depender de JavaScript.

## Tecnologías utilizadas

- **HTML5:** estructura y organización del contenido.
- **CSS3:** estilos, diseño visual, animaciones y comportamiento responsive.
- **Bootstrap 5:** sistema de columnas y utilidades para facilitar la adaptación a diferentes tamaños de pantalla.
- **Bootstrap Icons:** biblioteca de iconos.
- **Google Fonts – DM Sans:** tipografía del proyecto.

## Decisiones técnicas

### 1. Uso de etiquetas semánticas en HTML

Utilicé etiquetas semánticas como `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` y `<footer>` para organizar el contenido de acuerdo con su función.

Esta decisión permite que el código sea más fácil de entender, mantener y modificar. También ayuda a los navegadores y tecnologías de asistencia a interpretar mejor la estructura de la página.

Por ejemplo, utilicé `<article>` para cada testimonio porque representa un contenido independiente dentro de la sección de opiniones de los clientes.

### 2. Uso de Grid y Flexbox para organizar los elementos

Elegí CSS Grid para la sección principal de presentación de la empresa (`hero-grid`), porque necesitaba distribuir el contenido en dos columnas: una para el texto y otra para el espacio visual.

Por otro lado, utilicé Flexbox en elementos como el menú de navegación, los botones y los servicios, porque necesitaba alinear elementos en una misma dirección, controlar sus espacios y facilitar su adaptación en pantallas pequeñas.

También utilicé el sistema de filas y columnas de Bootstrap 5 en secciones como preguntas frecuentes y servicios.

### 3. Interacciones sin JavaScript

Uno de los objetivos fue resolver las interacciones de la página sin utilizar JavaScript.

Para las preguntas frecuentes utilicé las etiquetas `<details>` y `<summary>`, que permiten mostrar y ocultar respuestas mediante funcionalidades nativas de HTML.

Para el carrusel de testimonios utilicé botones de tipo radio y etiquetas `<label>` asociadas a cada opción. Mediante selectores CSS como `:checked` y propiedades `transform`, se puede controlar el desplazamiento de las tarjetas sin utilizar JavaScript.

En el menú de navegación utilicé enlaces internos con identificadores de las secciones. Para dispositivos móviles, utilicé Flexbox y `overflow-x: auto` para permitir el desplazamiento horizontal del menú.

## Plus realizados

### Uso de framework CSS

Utilicé **Bootstrap 5** como framework CSS para apoyar la construcción del diseño responsive.

Lo elegí porque ofrece un sistema de rejilla, clases de utilidad y componentes que permiten organizar el contenido de manera eficiente. Además, facilita la adaptación de la interfaz a diferentes tamaños de pantalla.

También complementé Bootstrap con CSS personalizado para mantener el control sobre la identidad visual, los colores, las tarjetas, los efectos y las interacciones.

## Declaración de uso de inteligencia artificial

**Uso de inteligencia artificial: SÍ.**

Utilicé herramientas de inteligencia artificial como apoyo durante el desarrollo del proyecto, principalmente para:

- Comprender conceptos de HTML, CSS y Bootstrap.
- Consultar dudas sobre selectores y propiedades CSS.
- Revisar la estructura del código e identificar posibles errores.
- Recibir explicaciones sobre alternativas de implementación y diseño responsive.

La inteligencia artificial se utilizó como herramienta de consulta y acompañamiento técnico. Las decisiones de implementación, la revisión del resultado y la integración del código en el proyecto fueron parte de mi proceso de desarrollo.

La documentación de este uso se encuentra en el archivo README.md, en esta sección.

## Retos encontrados y cómo los resolví

### 1. Adaptación del menú a dispositivos móviles

Uno de los retos fue mantener los enlaces de navegación organizados sin que se desbordaran o se comprimieran en pantallas pequeñas.

Lo resolví utilizando Flexbox para organizar los elementos y `overflow-x: auto` para permitir el desplazamiento horizontal del menú en dispositivos móviles.

### 2. Construcción de un carrusel sin JavaScript

El reto fue conseguir que los usuarios pudieran cambiar entre testimonios sin utilizar JavaScript.

Para resolverlo, utilicé inputs de tipo radio, etiquetas asociadas y selectores CSS que permiten identificar la opción seleccionada y modificar la posición del carrusel.

### 3. Organización de las preguntas frecuentes

Necesitaba que las respuestas pudieran desplegarse sin implementar funciones adicionales con JavaScript.

Lo resolví utilizando `<details>` y `<summary>`, aprovechando las funcionalidades nativas de HTML y personalizando su apariencia mediante CSS.

### 4. Organización del diseño responsive

Otro reto fue mantener una distribución visual coherente entre escritorio, tablet y móvil.

Lo resolví combinando media queries de CSS con las herramientas de Bootstrap 5, ajustando la distribución de columnas, los espacios, los tamaños de texto y la disposición de los elementos.
