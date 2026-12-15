# Activitat 7 — Guía de resolución y referencia HTML/CSS

Dec 15, 2026 · @Ivan Garces Martinez

## Cómo usar este documento

Este documento tiene dos partes: la **Parte 1** te guía fase a fase por la Activitat 7 (web de una agencia de viajes) y la **Parte 2** es una referencia general de HTML y CSS para consultar en cualquier ejercicio o examen de este tipo.

- La guía sigue los requisitos **visibles** del enunciado (texto, tabla de requisitos técnicos y criterios de evaluación).
- No es una web terminada para copiar: son esqueletos y fragmentos que tú adaptas con tu agencia, tus nombres de clase y tus textos. El profesor puede pedir una **validación oral** y cambios en directo, así que cada línea tiene que ser tuya y explicable.
- Los nombres de clase de los ejemplos (`.tarjeta-destino`, `.oferta-especial`…) son orientativos. Elige los tuyos, que describan la **función**, no el aspecto.
- Trabaja por fases y prueba en el navegador tras cada cambio (**Ctrl + F5**).
- Anota en el `control_de_canvis.docx` lo que pruebas y lo que consultas, con sinceridad: el enunciado evalúa que el control de cambios corresponda al proceso real.

## Parte 1 · Qué pide la Activitat 7

Hay que crear la web de una agencia de viajes inventada con **3 páginas** (`index.html`, `destinos.html`, `contacto.html`), un único `styles.css` y una carpeta `imagenes/`, usando solo HTML y CSS. Opcional: `quienes_somos.html` y una “oferta del mes” extra.

### Prohibido

- JavaScript, frameworks (Bootstrap, Tailwind…) y bibliotecas.
- Atributo `style="…"` y bloque `<style>`.
- `float` para maquetar (se evalúa “sin float”).
- Textos copiados de Wikipedia, de otras webs o de compañeros.

### Requisitos técnicos y dónde se cumplen

| Área | Qué tiene que verse | Dónde | Fase |
| --- | --- | --- | --- |
| Estructura semántica | `header`, `nav`, `main`, `footer`; un solo `h1` por página; `h2`/`h3` ordenados; listas | Las 3 páginas | 2 |
| Enlaces | Internos entre páginas y externos (sitios turísticos reales) con `target="_blank"`; texto descriptivo | Menú, destinos | 2 |
| Imágenes | `alt` descriptivo, `width` y `height`; en Destinos dentro de `figure` + `figcaption` | Todas | 2 |
| Tabla | `thead`, `tbody`, `tfoot`; el pie muestra el precio medio | destinos.html | 2 |
| Tipografía y color | `font-family` con alternativas, buen contraste, texto e imágenes centrados | styles.css | 3 |
| Cajas y selectores | `border`, `margin`, `padding`; mínimo 3 clases y 1 id propios | styles.css | 3 |
| Bloque destacado | “Oferta especial” con fondo y borde distintos | index.html | 3 |
| Flexbox | Menú horizontal + otro elemento (header, footer, tarjetas) | Todas | 4 |
| Grid | Rejilla de destinos de 3 columnas en escritorio | destinos.html | 4 |
| Responsive | `meta viewport` + 2 media queries: <900px → 2 columnas; <600px → 1 columna y menú vertical | styles.css | 5 |
| Hover y transiciones | Enlaces cambian de color; tarjetas/imágenes con efecto suave (0,3 s) al entrar y salir | styles.css | 5 |
| Modal | “Condiciones de reserva” con `:target`, fondo `rgba()`, caja centrada, enlace “Cerrar” | Cualquier página | 5 |
| Formulario | Nombre, correo, destino (`select`), mensaje (`textarea`); todos obligatorios; borde rojo/verde | contacto.html | 6 |
| Accesibilidad | `lang`, `alt`, `label` en cada campo, contraste, enlaces descriptivos | Todas | 7 |
| Contenido incrustado | Un `iframe` con `title`, `width` y `height` | contacto.html | 6 |

### Criterios de evaluación

| Bloque | Peso |
| --- | --- |
| HTML y semántica | 20 % |
| CSS e identidad visual | 20 % |
| Flexbox y grid | 20 % |
| Responsive, hover y modal | 20 % |
| Formulario y validación | 10 % |
| Accesibilidad y buenas prácticas | 5 % |
| Contenido propio | 5 % |

Además: mínimo **3 comentarios propios por fichero** explicando el *porqué* de una línea clave, y el control de cambios rellenado (declaración de IA, capturas de 2 errores reales y cuestionario).

## Parte 1 · Plan de resolución por fases

Sigue las 7 fases en orden y no pases a la siguiente sin probar la anterior en el navegador. Los fragmentos usan nombres de ejemplo: cámbialos por los tuyos.

### Fase 1 · Planificación y esqueleto

1. En papel: nombre de la agencia, lema, estilo (aventura, lujo, familia, escapadas…), paleta de 3 colores y 3–5 destinos. Boceto de la portada y foto.
2. Crea la carpeta:

```
nombre_apellido_agencia/
├── index.html
├── destinos.html
├── contacto.html
├── styles.css
└── imagenes/
```

3. Plantilla común para las 3 páginas (cambia el `title`):

```html
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inici | Nom de l'agència</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>…</header>
    <nav>…</nav>   <!-- o dentro del header, ver Fase 4 -->
    <main>…</main>
    <footer>…</footer>
</body>
</html>
```

4. Abre la plantilla `control_de_canvis.docx` (guárdala **fuera** de la carpeta del proyecto) y rellénala al final de cada fase.

### Fase 2 · Las 3 páginas en HTML, sin estilo

**Cabecera y menú (iguales en las 3 páginas).** Logo a la izquierda y menú a la derecha (lo colocarás con flex en la Fase 4):

```html
<header class="cabecera">
    <img src="imagenes/logo.png" alt="Logotip de Nom de l'agència" width="80" height="80">
    <h1>Nom de l'agència</h1>
    <nav>
        <ul class="menu">
            <li><a href="index.html">Inici</a></li>
            <li><a href="destinos.html">Destinacions</a></li>
            <li><a href="contacto.html">Contacte</a></li>
        </ul>
    </nav>
</header>
```

**Pie (igual en las 3 páginas).** Copyright con la entidad `&copy;`, correo con `mailto:` y fuentes de las imágenes:

```html
<footer class="pie">
    <p>&copy; 2026 Nom de l'agència</p>
    <p><a href="mailto:info@agencia-inventada.com">info@agencia-inventada.com</a></p>
    <p>Imatges: <a href="https://unsplash.com" target="_blank">Unsplash</a></p>
</footer>
```

**index.html** dentro de `<main>`: un `h2` + párrafos de presentación, una `ul` con 3 motivos para elegiros y el bloque de oferta especial (por ejemplo una `section` con su clase).

**destinos.html**: un contenedor con un `article` por destino. Estructura de cada uno:

```html
<div class="rejilla-destinos">
    <article class="tarjeta-destino">
        <h3>Roma</h3>
        <figure>
            <img src="imagenes/roma.jpg" alt="Coliseu de Roma al capvespre" width="400" height="260">
            <figcaption>El Coliseu, símbol de la ciutat</figcaption>
        </figure>
        <p>Descripció pròpia del destí…</p>
        <ul>
            <li>Durada: 5 dies</li>
            <li>Millor època: primavera</li>
        </ul>
        <a href="https://www.turismoroma.it" target="_blank">Més informació sobre Roma</a>
    </article>
    <!-- repite para cada destino -->
</div>
```

**Tabla de precios** con cabecera, cuerpo y pie; el pie lleva el precio medio (súmalos y divide tú a mano):

```html
<table class="tabla-precios">
    <thead>
        <tr><th>Destí</th><th>Durada</th><th>Preu</th></tr>
    </thead>
    <tbody>
        <tr><td>Roma</td><td>5 dies</td><td>650 €</td></tr>
        <!-- más filas -->
    </tbody>
    <tfoot>
        <tr><td colspan="2">Preu mitjà</td><td>…</td></tr>
    </tfoot>
</table>
```

**contacto.html**: datos básicos (dirección inventada, `<a href="tel:+34…">`, `<a href="mailto:…">`) y debajo el formulario. Cada campo con `label for` = `id` del campo, y `name`:

```html
<form action="#" class="formulario">
    <label for="nom">Nom</label>
    <input type="text" id="nom" name="nom" required>

    <label for="correu">Correu electrònic</label>
    <input type="email" id="correu" name="correu" required>

    <label for="desti">Destí</label>
    <select id="desti" name="desti" required>
        <option value="">Tria un destí</option>
        <option value="roma">Roma</option>
    </select>

    <label for="missatge">Missatge</label>
    <textarea id="missatge" name="missatge" minlength="20" required></textarea>

    <button type="submit">Enviar</button>
</form>
```

La primera `option` con `value=""` hace que el `select` sea inválido hasta que se elige un destino.

Al terminar la fase, valida las 3 páginas en el [validador HTML del W3C](https://validator.w3.org/#validate_by_upload) y apunta los errores.

### Fase 3 · Estilo base e identidad visual

Empieza `styles.css` con lo global y la paleta. Usar variables CSS es opcional; si no las habéis visto en clase, escribe los colores directamente.

```css
/* border-box: el padding y el borde quedan dentro del width */
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    color: #1f2933;
    background-color: #f7f5f0;
}

h1, h2, h3 {
    font-family: Georgia, "Times New Roman", serif;
}

main {
    max-width: 1100px;
    margin: 0 auto;   /* centra el contenido */
    padding: 20px;
}

img {
    max-width: 100%;  /* la imagen nunca sobresale */
    height: auto;
}
```

- **Contraste:** comprueba tus pares de colores en un verificador en línea (por ejemplo el de WebAIM). Busca un ratio de al menos 4,5:1 para el texto normal.
- **Imágenes centradas:** `text-align: center` en el contenedor (la imagen es inline) o `display: block; margin: 0 auto;` en la imagen.
- **Tabla:** `border-collapse: collapse;` en la tabla y `border` + `padding` en `th` y `td`.
- **Clases e id propios:** mínimo 3 clases y 1 id con nombre de función (`.tarjeta-destino`, no `.caja-azul`). Un id puede ir, por ejemplo, en el modal.
- **Bloque destacado:** fondo y borde distintos al resto, con buen contraste.

```css
.oferta-especial {
    background-color: #fff4d6;
    border: 3px solid #d97706;
    padding: 20px;
    border-radius: 10px;
}
```

- **Enlaces:** color propio, sin subrayado y cambio en hover.

```css
a {
    color: #0b6e75;
    text-decoration: none;
}

a:hover {
    color: #d97706;
}
```

### Fase 4 · Maquetación con flexbox y grid

**Menú horizontal con flex:**

```css
.menu {
    display: flex;
    gap: 20px;
    list-style: none;
    margin: 0;
    padding: 0;
}
```

**Cabecera: logo a la izquierda, menú a la derecha, alineados en vertical:**

```css
.cabecera {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 20px;
}
```

**Rejilla de destinos con grid, 3 columnas iguales:**

```css
.rejilla-destinos {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}
```

**3 tarjetas “Por qué elegirnos” en index.html con flex y `flex-wrap`:** el contenedor con `display: flex; flex-wrap: wrap; gap: …;` y cada tarjeta con `flex: 1 1 250px;` (crece, encoge y su base es 250px; si no caben, bajan de línea).

**Footer en columnas con flex:** `display: flex; justify-content: space-between; flex-wrap: wrap;`.

Comprueba con anchos distintos que **no aparece scroll horizontal**. Si aparece, busca el elemento culpable con F12 (suele ser una imagen sin `max-width: 100%` o un `width` fijo).

### Fase 5 · Responsive, efectos y modal

**Media queries** (al final del CSS, la de 900px antes que la de 600px):

```css
@media (max-width: 900px) {
    .rejilla-destinos {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 600px) {
    .rejilla-destinos {
        grid-template-columns: 1fr;
    }
    .menu {
        flex-direction: column;  /* menú vertical */
    }
    .cabecera {
        flex-direction: column;
    }
}
```

Prueba con F12 → modo dispositivo (Ctrl + Shift + M) en móvil y tablet.

**Hover y transiciones en tarjetas.** La `transition` va en la regla normal para que sea suave al entrar y al salir:

```css
.tarjeta-destino {
    transition: transform 0.3s, box-shadow 0.3s;
}

.tarjeta-destino:hover {
    transform: scale(1.03);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}

.tarjeta-destino img {
    transition: opacity 0.3s;
}

.tarjeta-destino:hover img {
    opacity: 0.85;
}
```

**Modal “Condiciones de reserva”** (mismo mecanismo que en la Activitat 6):

```html
<a href="#condicions" class="boton">Condicions de reserva</a>

<div id="condicions" class="modal">
    <div class="modal-caja">
        <h2>Condicions de reserva</h2>
        <p>Text propi amb les condicions…</p>
        <a href="#">Tancar</a>
    </div>
</div>
```

```css
.modal {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.6);
    justify-content: center;
    align-items: center;
}

.modal:target {
    display: flex;
}

.modal-caja {
    width: 90%;
    max-width: 450px;   /* en móvil no sobresale */
    background-color: white;
    padding: 24px;
    border-radius: 10px;
}
```

El `h2` dentro del modal mantiene la jerarquía si el modal está en una página cuyo `h1` ya existe.

### Fase 6 · Formulario y validación visual

- Todos los campos `required`, el correo `type="email"` y el mensaje con `minlength`.
- Bordes según el estado y estilo de campos y botón:

```css
.formulario input,
.formulario select,
.formulario textarea {
    display: block;
    width: 100%;
    padding: 10px;
    margin-bottom: 16px;
    border: 2px solid #ccc;
    border-radius: 6px;
}

.formulario input:invalid,
.formulario select:invalid,
.formulario textarea:invalid {
    border-color: #c0392b;
}

.formulario input:valid,
.formulario select:valid,
.formulario textarea:valid {
    border-color: #2e8b57;
}

/* focus visible para quien navega con teclado */
.formulario input:focus,
.formulario select:focus,
.formulario textarea:focus {
    outline: 3px solid #0b6e75;
}
```

- **Datos + formulario en dos columnas:** un contenedor con `display: grid; grid-template-columns: 1fr 2fr; gap: 30px;` (o flex) y, en la media query de 600px, `grid-template-columns: 1fr;`.
- **iframe** en contacto.html, por ejemplo un mapa de tu oficina inventada o un vídeo del destino. Siempre con `title`, `width` y `height`; en CSS, `max-width: 100%` para que no rompa el móvil.

```html
<iframe src="https://www.openstreetmap.org/export/embed.html?bbox=0.60,41.60,0.65,41.63"
        title="Mapa de la ubicació de l'agència" width="600" height="350"></iframe>
```

- Prueba el formulario a mano en 3 casos (vacío, correo sin @, todo correcto) y apunta lo que ves en el control de cambios.

### Fase 7 · Revisión final

1. Valida las 3 páginas en el [validador HTML del W3C](https://validator.w3.org/) y el CSS en el [validador CSS del W3C](https://jigsaw.w3.org/css-validator/). Apunta cuántos errores y avisos salieron la primera vez y cuántos quedan.
2. Accesibilidad: `alt` en todas las imágenes, `label` en todos los campos, contraste, `lang` y enlaces descriptivos.
3. Mueve la carpeta a otro sitio del ordenador y abre la web: si algo se rompe, tienes una ruta absoluta (`C:\...`) en vez de relativa (`imagenes/foto.jpg`).
4. Completa el control de cambios: declaración de uso de IA, capturas de 2 errores reales y cuestionario.

## Parte 1 · Checklist de entrega

Repasa esta lista antes de comprimir. Se entrega todo de una vez en Blackboard: el `.zip` y el `control_de_canvis.docx`.

**Estructura y HTML**

- [ ] Carpeta `nombre_apellido_agencia` con `index.html`, `destinos.html`, `contacto.html`, `styles.css` e `imagenes/`.
- [ ] Las 3 páginas con `lang`, `meta charset`, `meta viewport`, `title` y `link` a `styles.css`.
- [ ] `header`, `nav`, `main` y `footer` en todas; mismo menú en todas.
- [ ] Un solo `h1` por página; `h2` y `h3` sin saltos de nivel.
- [ ] Enlaces internos y externos (`target="_blank"`) con texto descriptivo.
- [ ] Todas las imágenes con `alt`, `width` y `height`; en Destinos dentro de `figure` + `figcaption`.
- [ ] Tabla con `thead`, `tbody` y `tfoot` (precio medio).
- [ ] Footer con `&copy;`, `mailto:` y fuentes de las imágenes.
- [ ] Contacto con `tel:`, `mailto:`, formulario completo e `iframe` con `title`, `width` y `height`.

**CSS**

- [ ] Ningún `style="…"`, ningún `<style>`, ningún JavaScript ni framework, ningún `float`.
- [ ] `font-family` con alternativas y contraste comprobado.
- [ ] Mínimo 3 clases y 1 id propios con nombre de función.
- [ ] Bloque de oferta especial con fondo y borde distintos.
- [ ] Flex en menú, header, tarjetas de index y footer; grid en destinos.
- [ ] Media queries de 900px y 600px funcionando; sin scroll horizontal.
- [ ] Hover en enlaces y tarjetas, transición suave al entrar y salir.
- [ ] Modal que abre, se ve centrado en móvil y se cierra.
- [ ] Validación visual roja/verde en todos los campos; focus visible.

**Calidad y entrega**

- [ ] Mínimo 3 comentarios propios por fichero (el porqué, no el qué).
- [ ] Código bien indentado.
- [ ] HTML y CSS pasados por los validadores del W3C.
- [ ] La web funciona tras mover la carpeta (rutas relativas).
- [ ] Textos, destinos y precios propios.
- [ ] Control de cambios completo: declaración de IA, 2 capturas de errores reales y cuestionario.
- [ ] `nombre_apellido_agencia.zip` subido junto al control de cambios.

Truco final: en VS Code, **Ctrl + Shift + F** y busca `style=`, `<style`, `<script` y `float` en toda la carpeta. Deben dar 0 resultados.

## Parte 2 · Referencia general de HTML

Esta referencia sirve para cualquier ejercicio de HTML y CSS. Cada apartado tiene la sintaxis mínima y la regla que más se evalúa.

### Estructura base de una página

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Resumen de la página">
    <title>Título que sale en la pestaña</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- contenido visible -->
</body>
</html>
```

| Elemento | Para qué sirve |
| --- | --- |
| `<!DOCTYPE html>` | Indica HTML5. Siempre la primera línea. |
| `lang` | Idioma de la página (`es`, `ca`, `en`). Accesibilidad y lectores de pantalla. |
| `meta charset="UTF-8"` | Muestra bien tildes, ñ, ç y símbolos. |
| `meta viewport` | Usa el ancho real del móvil. Sin él no funcionan las media queries en móvil. |
| `title` | Título de la pestaña y de los buscadores. |
| `link rel="stylesheet"` | Enlaza el CSS externo. Va en el `head`. |

### Etiquetas semánticas

| Etiqueta | Uso |
| --- | --- |
| `header` | Cabecera de la página o de una sección (logo, título, menú). |
| `nav` | Bloque de navegación principal. |
| `main` | Contenido principal. Solo uno por página. |
| `section` | Sección temática con su propio título. |
| `article` | Contenido independiente (una tarjeta de destino, una noticia). |
| `aside` | Contenido secundario (barra lateral, notas). |
| `footer` | Pie de página o de sección. |
| `figure` + `figcaption` | Imagen (o gráfico) con su pie descriptivo. |

Regla de títulos: un solo `h1` por página, después `h2`, después `h3`, sin saltarse niveles. Los títulos se eligen por jerarquía, no por tamaño (el tamaño se cambia en CSS).

### Texto y listas

```html
<p>Párrafo con <strong>importancia</strong> y <em>énfasis</em>.</p>
<br>   <!-- salto de línea, úsalo poco -->
<hr>   <!-- separación temática -->

<ul>            <!-- lista sin orden -->
    <li>Elemento</li>
</ul>

<ol>            <!-- lista numerada -->
    <li>Paso 1</li>
</ol>

<dl>            <!-- lista de definiciones -->
    <dt>Duración</dt>
    <dd>5 días</dd>
</dl>
```

Entidades útiles: `&copy;` ©, `&euro;` €, `&amp;` &, `&lt;` <, `&gt;` >, `&nbsp;` espacio que no se parte.

### Enlaces

```html
<a href="destinos.html">Ver los destinos</a>                       <!-- interno -->
<a href="https://www.example.com" target="_blank" title="Web oficial">Web oficial de turismo de Roma</a>  <!-- externo, pestaña nueva -->
<a href="#contacto">Ir a contacto</a>                              <!-- ancla dentro de la página -->
<a href="mailto:info@agencia.com">info@agencia.com</a>             <!-- correo -->
<a href="tel:+34600000000">600 000 000</a>                          <!-- teléfono -->
```

- **Rutas relativas** (`imagenes/foto.jpg`, `../index.html`) para todo lo de tu proyecto. Nunca `C:\Users\...`.
- Texto descriptivo: «Más información sobre Roma», no «clica aquí».

### Imágenes y multimedia

```html
<img src="imagenes/roma.jpg" alt="Coliseo de Roma al atardecer" width="400" height="260">

<figure>
    <img src="imagenes/roma.jpg" alt="Coliseo de Roma al atardecer" width="400" height="260">
    <figcaption>El Coliseo, símbolo de la ciudad</figcaption>
</figure>

<iframe src="https://…" title="Descripción del contenido" width="560" height="315"></iframe>

<video src="video.mp4" controls width="560"></video>
<audio src="audio.mp3" controls></audio>
```

- `alt` describe lo que se ve; si la imagen es decorativa, `alt=""`.
- `width` y `height` en el HTML reservan el espacio y evitan saltos al cargar; en CSS añades `max-width: 100%; height: auto;`.
- `iframe` siempre con `title` (accesibilidad).

### Tablas

```html
<table>
    <caption>Precios por destino</caption>
    <thead>
        <tr><th>Destino</th><th>Precio</th></tr>
    </thead>
    <tbody>
        <tr><td>Roma</td><td>650 €</td></tr>
    </tbody>
    <tfoot>
        <tr><td>Media</td><td>…</td></tr>
    </tfoot>
</table>
```

| Atributo / etiqueta | Uso |
| --- | --- |
| `tr` | Fila. |
| `th` | Celda de cabecera (negrita y centrada por defecto). |
| `td` | Celda de datos. |
| `colspan="2"` | La celda ocupa 2 columnas. |
| `rowspan="2"` | La celda ocupa 2 filas. |
| `caption` | Título de la tabla. |

Las tablas son para datos, nunca para maquetar la página.

### Formularios

```html
<form action="#" method="post">
    <label for="nombre">Nombre</label>
    <input type="text" id="nombre" name="nombre" required>

    <label for="edad">Edad</label>
    <input type="number" id="edad" name="edad" min="18" max="99">

    <fieldset>
        <legend>Tipo de viaje</legend>
        <input type="radio" id="playa" name="tipo" value="playa">
        <label for="playa">Playa</label>
        <input type="radio" id="montana" name="tipo" value="montana">
        <label for="montana">Montaña</label>
    </fieldset>

    <input type="checkbox" id="acepto" name="acepto" required>
    <label for="acepto">Acepto las condiciones</label>

    <button type="submit">Enviar</button>
</form>
```

| Tipo de `input` | Para qué |
| --- | --- |
| `text` | Texto corto. |
| `email` | Correo; el navegador exige formato con @. |
| `password` | Oculta lo que se escribe. |
| `number` | Números; admite `min`, `max`, `step`. |
| `tel` | Teléfono (teclado numérico en móvil). |
| `date` | Selector de fecha. |
| `radio` | Una opción de varias (mismo `name`). |
| `checkbox` | Casillas independientes. |
| `hidden` | Valor que se envía pero no se ve. |
| `submit` / `button type="submit"` | Envía el formulario. |

| Atributo de validación | Efecto |
| --- | --- |
| `required` | Vacío = inválido. |
| `minlength` / `maxlength` | Longitud mínima / máxima de texto. |
| `min` / `max` | Valor mínimo / máximo en números y fechas. |
| `pattern="[0-9]{5}"` | Debe cumplir una expresión regular (ej. código postal). |
| `placeholder` | Texto de ejemplo; **no** sustituye al `label`. |

Regla de oro: cada campo con su `label`, y el `for` del label igual al `id` del campo. El `name` es el nombre del dato que se envía.

### Validar HTML

- [Validador HTML del W3C](https://validator.w3.org/): sube el fichero o pega el código.
- Errores típicos: etiqueta sin cerrar, `id` repetido, `alt` que falta, `li` fuera de `ul`/`ol`, atributos sin comillas.

## Parte 2 · Referencia general de CSS

CSS se escribe en un fichero externo enlazado con `link`. Una regla = selector + llaves + pares `propiedad: valor;`.

```css
/* comentario: explica el porqué */
selector {
    propiedad: valor;
}
```

### Selectores

| Selector | Selecciona | Ejemplo |
| --- | --- | --- |
| `p` | Todas las etiquetas `p` | `p { color: gray; }` |
| `.clase` | Elementos con `class="clase"` (reutilizable) | `.tarjeta { … }` |
| `#id` | El elemento con ese `id` (único en la página) | `#modal { … }` |
| `a, button` | Varios a la vez | `a, button { … }` |
| `nav a` | `a` dentro de `nav` (a cualquier nivel) | `nav a { … }` |
| `ul > li` | `li` hijos directos de `ul` | `ul > li { … }` |
| `*` | Todo | `* { box-sizing: border-box; }` |
| `[type="email"]` | Por atributo | `input[type="email"] { … }` |

**Pseudoclases** (estado o posición):

| Pseudoclase | Cuándo se aplica |
| --- | --- |
| `:hover` | Ratón encima. |
| `:focus` | El campo o enlace tiene el foco (teclado o clic). |
| `:active` | Mientras se pulsa. |
| `:visited` | Enlace ya visitado. |
| `:target` | El elemento cuyo `id` está en la URL (`#id`). Base del modal sin JS. |
| `:valid` / `:invalid` | Campo que cumple / no cumple su validación. |
| `:required` | Campo con `required`. |
| `:first-child` / `:last-child` | Primer / último hijo. |
| `:nth-child(2)`, `:nth-child(odd)` | Hijo en esa posición (impares, pares, el 3n…). |

**Pseudoelementos:** `::before`, `::after` (con `content: ""`), `::first-letter`, `::selection` (texto seleccionado), `::placeholder`.

**Especificidad** (quién gana si dos reglas chocan): `id` > `clase`/pseudoclase > etiqueta. Con la misma fuerza, gana la regla escrita **más abajo**. Evita `!important`.

### Unidades y colores

| Unidad | Relativa a | Uso típico |
| --- | --- | --- |
| `px` | Fija | Bordes, sombras. |
| `%` | El elemento padre | Anchos fluidos. |
| `em` | Tamaño de letra del propio elemento | Espaciado ligado al texto. |
| `rem` | Tamaño de letra del `html` (16px por defecto) | Tamaños de letra y espacios coherentes. |
| `vw` / `vh` | 1 % del ancho / alto de la ventana | Secciones a pantalla completa. |
| `fr` | Fracción del espacio libre (solo grid) | Columnas. |

Colores: nombre (`white`), hexadecimal (`#1f2933`), `rgb(31, 41, 51)`, `rgba(0, 0, 0, 0.5)` (con transparencia), `hsl(200, 50%, 40%)`. Cuida el contraste: texto oscuro sobre fondo claro o al revés.

### Texto y tipografía

```css
body {
    font-family: "Open Sans", Arial, sans-serif;  /* alternativas si la primera falla */
    font-size: 1rem;
    line-height: 1.6;       /* interlínea */
    color: #222;
}

h1 {
    font-weight: bold;
    text-align: center;     /* left | right | center | justify */
    text-transform: uppercase;
    letter-spacing: 1px;
}

a {
    text-decoration: none;  /* quita el subrayado */
}
```

Fuente externa (Google Fonts): copia el `<link>` que te da la web dentro del `head` y después usa el nombre en `font-family`.

### Modelo de caja

Cada elemento es una caja: **contenido → padding → border → margin** (de dentro a fuera).

```css
.caja {
    width: 300px;
    padding: 20px;            /* espacio interior */
    border: 2px solid #333;   /* grosor estilo color */
    margin: 20px auto;        /* exterior: 20px arriba/abajo, centrado horizontal */
    border-radius: 10px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);  /* x y difuminado color */
}
```

- Abreviaturas: `margin: 10px` (4 lados) · `10px 20px` (vertical horizontal) · `10px 20px 30px 40px` (arriba derecha abajo izquierda, como las agujas del reloj).
- Sin `box-sizing: border-box`, el ancho real = `width` + padding + border. Con él, `width` es el ancho total.
- `margin: 0 auto` centra un bloque **con ancho definido**.
- `overflow: hidden` recorta lo que sobresale; `overflow: auto` añade scroll si hace falta.

### Display y position

| `display` | Comportamiento |
| --- | --- |
| `block` | Ocupa toda la línea; acepta width, height, margin y padding (`div`, `p`, `h1`, `section`). |
| `inline` | Va en línea con el texto; ignora width/height y el padding vertical no empuja (`a`, `span`, `strong`). |
| `inline-block` | En línea pero acepta medidas y padding. |
| `none` | No se muestra ni ocupa espacio. |
| `flex` | Coloca los hijos en fila o columna. |
| `grid` | Coloca los hijos en una rejilla de filas y columnas. |

| `position` | Comportamiento |
| --- | --- |
| `static` | Por defecto, en el flujo normal. |
| `relative` | En el flujo, desplazable con `top`/`left`; sirve de referencia a hijos `absolute`. |
| `absolute` | Sale del flujo; se coloca respecto al ancestro posicionado más cercano. |
| `fixed` | Sale del flujo; fijo a la ventana aunque hagas scroll (modales, botones flotantes). |
| `sticky` | Normal hasta llegar al `top` indicado; entonces se queda pegado. Necesita `top`. |

`z-index` decide quién queda encima entre elementos posicionados (mayor = delante).

### Flexbox (una dimensión: fila o columna)

Se aplica al **contenedor**; afecta a sus hijos directos.

```css
.contenedor {
    display: flex;
    flex-direction: row;          /* row | column */
    justify-content: space-between; /* eje principal */
    align-items: center;          /* eje cruzado */
    flex-wrap: wrap;              /* permite bajar de línea */
    gap: 20px;                    /* espacio entre hijos */
}

.hijo {
    flex: 1 1 250px;              /* crecer encoger base */
}
```

| `justify-content` | Resultado (en fila) |
| --- | --- |
| `flex-start` | Todo a la izquierda. |
| `center` | Centrado. |
| `flex-end` | A la derecha. |
| `space-between` | Primero y último en los extremos, resto repartido. |
| `space-around` / `space-evenly` | Espacio repartido alrededor / igual entre todos. |

Centrar algo en horizontal y vertical: `display: flex; justify-content: center; align-items: center;` en el padre.

### Grid (dos dimensiones: filas y columnas)

```css
.rejilla {
    display: grid;
    grid-template-columns: repeat(3, 1fr);  /* 3 columnas iguales */
    gap: 20px;
}

/* variantes útiles */
grid-template-columns: 200px 1fr;                        /* lateral fijo + resto */
grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); /* se adapta solo */

/* un hijo que ocupa 2 columnas */
.destacado {
    grid-column: span 2;
}
```

Las filas se crean solas según el número de hijos (6 hijos en 3 columnas = 2 filas). `grid-template-rows` las define a mano si hace falta.

**¿Flex o grid?** Flex para una fila o columna de cosas (menú, cabecera, botones). Grid para una rejilla con filas y columnas (galería, tarjetas, layout de página).

### Responsive

```css
/* estilos de escritorio arriba */

@media (max-width: 900px) {   /* tablet: 900px o menos */
    .rejilla { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 600px) {   /* móvil: 600px o menos */
    .rejilla { grid-template-columns: 1fr; }
    .menu { flex-direction: column; }
}
```

- `max-width` = «hasta este ancho» (escritorio primero). `min-width` = «desde este ancho» (móvil primero).
- Las media queries van **al final** del CSS para que ganen a las reglas generales.
- Imágenes fluidas: `img { max-width: 100%; height: auto; }`.
- Prueba: F12 → Ctrl + Shift + M.

### Efectos: hover, transiciones y animaciones

```css
.tarjeta {
    transition: transform 0.3s, box-shadow 0.3s;  /* en el estado normal */
}

.tarjeta:hover {
    transform: scale(1.05);   /* también translateY(-5px), rotate(5deg) */
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}

img:hover {
    opacity: 0.8;             /* 0 invisible, 1 opaco */
}
```

- La `transition` en el estado normal hace suave la entrada **y** la salida; solo en `:hover` es suave al entrar y brusca al salir.
- Para que un zoom no se salga de su marco: `overflow: hidden` en el contenedor.
- `opacity` vuelve transparente el elemento **y sus hijos**; `rgba()` solo el color donde lo pones.

Animación sencilla con `@keyframes` (por si la piden):

```css
@keyframes aparecer {
    from { opacity: 0; }
    to   { opacity: 1; }
}

.banner {
    animation: aparecer 1s ease-in;
}
```

### Validar CSS

- [Validador CSS del W3C](https://jigsaw.w3.org/css-validator/).
- Errores típicos: falta `;` o `}`, propiedad mal escrita (`colour`), unidad olvidada (`width: 300`), valor inválido.

## Parte 2 · Patrones de examen y errores frecuentes

Estos son los componentes que se repiten en las actividades 6 y 7 y que es probable que vuelvan a salir. Cada uno: la idea en una línea y lo mínimo que tienes que saber escribir sin mirar.

### Patrones que tienes que saber escribir de memoria

| Patrón | Idea clave | Lo mínimo |
| --- | --- | --- |
| Menú horizontal | Lista sin viñetas en fila | `ul { display: flex; list-style: none; padding: 0; gap: … }` |
| Enlace que llena la barra | El `a` es inline; hay que darle caja | `a { display: block; padding: … }` |
| Cabecera logo + menú | Flex con espacio entre | `display: flex; justify-content: space-between; align-items: center;` |
| Rejilla de tarjetas | Grid de columnas iguales | `display: grid; grid-template-columns: repeat(3, 1fr); gap: …` |
| Fila de tarjetas que baja | Flex que se parte | `display: flex; flex-wrap: wrap;` + `flex: 1 1 250px;` en los hijos |
| Responsive | Cambiar columnas por ancho | `@media (max-width: 600px) { … 1fr … }` + `meta viewport` |
| Modal sin JS | Ancla + `:target` | `href="#id"`, `.modal { display: none; position: fixed; … rgba() }`, `.modal:target { display: flex; }`, cerrar con `href="#"` |
| Centrar en la pantalla | Flex en el padre | `justify-content: center; align-items: center;` |
| Tarjeta centrada | Bloque con ancho + márgenes auto | `width: 300px; margin: 0 auto;` |
| Hover suave | Transition en el estado normal | `transition: transform 0.3s;` + `:hover { transform: scale(1.05); }` |
| Zoom dentro del marco | Recortar el exceso | `overflow: hidden` en el contenedor |
| Validación visual | Pseudoclases de estado | `required`, `type="email"`, `input:invalid { border-color: red; }` |
| Barra de progreso | % del padre | Padre con ancho y alto; hijo `height: 100%; width: 50%;` (clase por porcentaje) |
| Barra pegada arriba | Sticky + top | `position: sticky; top: 0;` + `scroll-margin-top` en las secciones |
| Dos columnas sin float | Grid o flex | `display: grid; grid-template-columns: 1fr 1fr; gap: 20px;` |

### Errores frecuentes y cómo detectarlos

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| El CSS no se aplica | Ruta o nombre del `link` mal escrito, o caché | Revisa el `href`; Ctrl + F5 |
| La segunda columna baja | Anchos + márgenes > 100 % | `box-sizing: border-box`, `calc()` o usa `gap` en flex/grid |
| El borde del contenedor no envuelve | Hijos flotantes | Cambia a flex/grid, o `overflow: hidden` en el padre |
| El hover del enlace no llena la barra | `a` es inline | `display: block` o `inline-block` |
| La media query no hace nada | Falta `meta viewport` o está antes de la regla general | Añade el meta y mueve las media queries al final |
| Scroll horizontal en móvil | Imagen o elemento con ancho fijo | `img { max-width: 100%; }`; busca el culpable con F12 |
| El modal no aparece | El `href` no coincide con el `id`, o falta `:target` | `href="#condiciones"` ↔ `id="condiciones"` |
| El texto del modal es transparente | Se usó `opacity` en el fondo | Usa `background-color: rgba(…)` |
| La transición solo es suave al entrar | `transition` solo en `:hover` | Ponla en la regla normal |
| Sticky no se pega | Falta `top` o un padre tiene `overflow` | `top: 0`; revisa los padres |
| El título queda tapado al saltar a una sección | La barra fija tapa el inicio | `scroll-margin-top` en las secciones |
| Una regla no gana | Especificidad u orden | Selector más específico o escríbela más abajo |
| Una imagen no carga | Mayúsculas, espacios o carpeta en la ruta | Nombres simples en minúscula, ruta relativa |

### Método para un ejercicio tipo examen

1. Lee el enunciado entero y marca cada requisito con un número.
2. Escribe primero todo el HTML semántico, sin estilos, y valídalo.
3. Añade CSS por bloques: global → tipografía y color → maquetación (flex/grid) → responsive → efectos → formulario.
4. Prueba en el navegador tras cada bloque, también en modo dispositivo.
5. Comenta las líneas clave con tu porqué mientras las escribes, no al final.
6. Repasa la lista de requisitos numerada y marca cada uno en el código.

### Para la validación oral

Prepárate para explicar sin mirar:

- Por qué `box-sizing: border-box`.
- Diferencia entre `block`, `inline` e `inline-block`.
- Cuándo flex y cuándo grid, y qué hacen `justify-content` y `align-items`.
- Qué hace `repeat(3, 1fr)` y quién decide el número de filas.
- Qué significa `max-width: 600px` y por qué hace falta el `meta viewport`.
- Cómo funciona `:target` y por qué el fondo del modal usa `rgba()`.
- Por qué la `transition` va en el estado normal.
- Qué hacen `required`, `type="email"`, `:valid` e `:invalid`.
- Diferencia entre `fixed` y `sticky`.

Un ejercicio de práctica: cambia en directo el número de columnas de la rejilla, el color del bloque destacado o el punto de corte de una media query. Si puedes hacerlo sin dudar, dominas tu código.
