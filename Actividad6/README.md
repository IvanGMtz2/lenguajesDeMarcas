# Actividad 6 — HTML y CSS avanzado: diseño e interacción

Guía en español para desarrollar los 10 ejercicios de la **Activitat 6** (DAW · ILERNA).

> **Cómo usar esta guía.** El enunciado pide intentar cada ejercicio solo **antes** de consultar ayuda y declarar el uso de IA. Por eso aquí no hay soluciones completas para copiar: hay explicaciones, esqueletos y **fragmentos de código** con las piezas clave. Tú los juntas, los pruebas y los comentas con tus palabras. Así podrás explicar cada línea si te preguntan.
>
> En el **full de lliurament** declara con sinceridad que usaste esta guía (ver el [apartado final](#declaración-de-uso-de-ia)).

---

## Índice

0. [Reglas generales y preparación](#0-reglas-generales-y-preparación)
1. [Layout de 2 columnas](#ejercicio-1--layout-de-2-columnas)
2. [Menú de navegación horizontal](#ejercicio-2--menú-de-navegación-horizontal)
3. [Galería de imágenes responsive](#ejercicio-3--galería-de-imágenes-responsive)
4. [Modal (ventana emergente)](#ejercicio-4--modal-ventana-emergente)
5. [Rejilla (grid layout)](#ejercicio-5--rejilla-grid-layout)
6. [Efectos hover en imágenes](#ejercicio-6--efectos-hover-en-imágenes)
7. [Tarjeta de perfil](#ejercicio-7--tarjeta-de-perfil)
8. [Formulario con validación visual](#ejercicio-8--formulario-con-validación-visual)
9. [Barra de progreso](#ejercicio-9--barra-de-progreso)
10. [Página con barra sticky](#ejercicio-10--página-con-barra-de-navegación-sticky)
11. [Cuestionario de autocomprobación](#cuestionario-de-autocomprobación)
12. [Entrega](#entrega)

---

## 0. Reglas generales y preparación

### Reglas obligatorias del enunciado

| Regla | Qué significa en la práctica |
|---|---|
| Solo HTML + CSS | Nada de `<script>` ni JavaScript. |
| Dos ficheros por ejercicio | Un `.html` y un `.css` con el **mismo nombre**, en la misma carpeta. |
| CSS enlazado | `<link rel="stylesheet" href="nombre.css">` dentro del `<head>`. |
| Prohibido `style="..."` y `<style>` | Todo el estilo va en el `.css`. Si necesitas algo distinto, crea una **clase**. |
| Comentarios | Mínimo **2 líneas clave comentadas** por ejercicio (el *por qué*, no el *qué*), más el comentario final que pide cada ejercicio. |
| Probar cada cambio | Refresca con **Ctrl + F5** si no ves el cambio (caché del navegador). |

Sintaxis de comentarios:

```html
<!-- Comentario en HTML -->
```

```css
/* Comentario en CSS */
```

### Estructura de carpetas recomendada

```
nombre_apellido_practica6/
├── imagenes/                     ← mínimo 6 imágenes libres de derechos (ej. 3, 6 y 7)
│   ├── foto1.jpg
│   ├── ...
│   └── foto6.jpg
├── layout_columnas.html          + layout_columnas.css         (ej. 1)
├── menu_horizontal.html          + menu_horizontal.css         (ej. 2)
├── galeria_responsive.html       + galeria_responsive.css      (ej. 3)
├── modal.html                    + modal.css                   (ej. 4)
├── grid_layout.html              + grid_layout.css             (ej. 5)
├── hover_imagenes.html           + hover_imagenes.css          (ej. 6)
├── tarjeta_perfil.html           + tarjeta_perfil.css          (ej. 7)
├── formulario_validacion.html    + formulario_validacion.css   (ej. 8)
├── barra_progreso.html           + barra_progreso.css          (ej. 9)
├── pagina_sticky.html            + pagina_sticky.css           (ej. 10)
└── declaracion_y_cuestionario.docx  (o .pdf / .txt)
```

> 💡 Imágenes libres de derechos: Unsplash, Pexels o Pixabay. Usa nombres sin espacios ni tildes (`foto1.jpg`, no `Foto Playa 1.JPG`), porque en las rutas importan mayúsculas y espacios.

### Plantilla HTML base (sirve para los 10 ejercicios)

Cambia el `title` y el nombre del `.css` en cada ejercicio.

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <!-- viewport: hace que la página use el ancho real del móvil (necesario para las media queries) -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Título del ejercicio</title>
    <link rel="stylesheet" href="NOMBRE_DEL_EJERCICIO.css">
</head>
<body>

    <!-- contenido del ejercicio -->

</body>
</html>
```

> Si tu actividad se entrega en catalán, usa `lang="ca"` y escribe los textos y comentarios en catalán. Lo importante es ser coherente.

### Truco que te ahorra problemas en casi todos los ejercicios

```css
/* box-sizing: border-box hace que padding y border queden DENTRO del width,
   así un 50% es de verdad un 50% */
* {
    box-sizing: border-box;
}
```

Sin esto, `width: 50%` + `padding: 10px` ocupa **más** del 50%. Volverás a esta idea en los ejercicios 1 y 3.

### Cómo comprobar que el CSS está enlazado

Pon temporalmente `body { background-color: yellow; }`. Si la página no se vuelve amarilla, revisa: nombre del fichero, que esté en la misma carpeta, y que el `href` esté bien escrito. Después borra la regla.

---

## Ejercicio 1 — Layout de 2 columnas

**Ficheros:** `layout_columnas.html` · `layout_columnas.css`
**Conceptos:** `float`, `width` en %, `calc()`, `margin`, limpiar flotantes (`overflow` / `clear`).

### Paso 1–2: estructura HTML

```html
<div class="contenedor">
    <div class="columna columna-izquierda">
        <h2>Columna 1</h2>
        <p>Texto de la primera columna...</p>
    </div>
    <div class="columna columna-derecha">
        <h2>Columna 2</h2>
        <p>Texto de la segunda columna...</p>
    </div>
</div>
```

Usa **dos clases** por columna: `columna` (lo común: float y ancho) y otra para lo particular (color de fondo).

### Paso 2: borde del contenedor

```css
.contenedor {
    border: 2px solid black;
}
```

### Paso 3: columnas flotando

```css
.columna {
    float: left;
    width: 50%;
}
```

### Paso 4: colores y separación de 20px

```css
.columna-izquierda {
    background-color: lightgray;
}
```

Ahora añade 20px de separación (por ejemplo `margin-right: 20px` en la izquierda)… y **mira qué pasa**: la segunda columna baja. Ese es el problema que el enunciado quiere que descubras.

### Paso 5: los dos problemas y cómo resolverlos

**Problema A — la segunda columna baja.**
50% + 50% + 20px > 100%, no cabe. Opciones:

```css
/* Opción 1: restar la separación con calc() (10px por columna = 20px en total) */
width: calc(50% - 10px);
```

Y luego pon el margen solo en una de las dos (o haz flotar la derecha con `float: right`, así el hueco queda en medio automáticamente).

**Problema B — el borde del contenedor no envuelve las columnas** (se ve como una línea plana arriba).
Los elementos flotantes no aportan altura a su padre. Soluciones:

```css
/* Opción 1: overflow en el contenedor */
.contenedor {
    overflow: hidden;   /* o overflow: auto */
}
```

```css
/* Opción 2: "clearfix" con un pseudoelemento */
.contenedor::after {
    content: "";
    display: block;
    clear: both;
}
```

Elige una, pruébala y explica en tu comentario cuál y por qué.

### Paso 6: comentario final (guíate con estas preguntas)

- ¿Qué viste al añadir el margen?
- ¿Por qué pasó (suma de anchos)?
- ¿Qué usaste para arreglarlo (`calc`, repartir márgenes…)?
- ¿Cómo arreglaste el borde del contenedor?

### ✅ Comprobación

- [ ] Las dos columnas están lado a lado.
- [ ] Hay un hueco visible entre ellas.
- [ ] El borde negro rodea a las dos columnas.
- [ ] Al estrechar la ventana siguen lado a lado.

---

## Ejercicio 2 — Menú de navegación horizontal

**Ficheros:** `menu_horizontal.html` · `menu_horizontal.css`
**Conceptos:** `list-style`, `display: flex` / `inline-block`, `display: block` en enlaces, `:hover`.

### Paso 2: estructura HTML

```html
<nav>
    <ul>
        <li><a href="#">Inicio</a></li>
        <li><a href="#">Servicios</a></li>
        <li><a href="#">Proyectos</a></li>
        <li><a href="#">Contacto</a></li>
    </ul>
</nav>
```

### Paso 3: quitar viñetas y espacios por defecto

```css
nav ul {
    list-style: none;   /* quita los puntos */
    margin: 0;
    padding: 0;         /* quita la sangría de la lista */
}
```

Para ponerlos en fila tienes dos técnicas (elige una y explícala en el comentario final):

```css
/* Técnica A: flex en la lista (los <li> se colocan en fila) */
nav ul {
    display: flex;
}
```

```css
/* Técnica B: inline-block en cada <li> */
nav li {
    display: inline-block;
}
```

> Con `inline-block` aparece un pequeño hueco entre elementos (por los espacios del HTML). Con `flex` no. Es una buena razón para elegir `flex`.

### Paso 4: colores

```css
nav {
    background-color: #333;
}

nav a {
    color: white;
    text-decoration: none;   /* quita el subrayado */
}
```

### Paso 5–6: padding, hover y altura completa

```css
nav a {
    display: block;          /* clave: así el padding vertical SÍ hace crecer el enlace */
    padding: 15px 20px;
}

nav a:hover {
    background-color: #555; /* más claro que #333 */
}
```

**Por qué `display: block`:** un `<a>` es *inline*; el padding vertical se pinta pero no ocupa espacio, así que el fondo del hover no coincide con la altura de la barra. Con `block` (o `inline-block`) la caja del enlace crece de verdad y llena la barra.

Haz la prueba: quita el `display: block`, pasa el ratón y compara.

### ✅ Comprobación

- [ ] Sin viñetas ni sangría.
- [ ] 4 enlaces en fila, texto blanco sin subrayado.
- [ ] El fondo del hover ocupa toda la altura de la barra.

---

## Ejercicio 3 — Galería de imágenes responsive

**Ficheros:** `galeria_responsive.html` · `galeria_responsive.css` · carpeta `imagenes/`
**Conceptos:** rutas relativas, `width` + `height: auto`, `@media`, `calc()`, `box-sizing`, `meta viewport`.

### Paso 2: estructura HTML

```html
<div class="galeria">
    <img src="imagenes/foto1.jpg" alt="Atardecer sobre un campo de cereal">
    <img src="imagenes/foto2.jpg" alt="Calle antigua con fachadas de piedra">
    <!-- ... hasta foto6 -->
</div>
```

El `alt` debe **describir** la imagen (no vale "imagen1").

### Paso 3: imágenes al 100% sin deformarse

```css
.galeria img {
    width: 100%;
    height: auto;        /* mantiene la proporción */
    margin-bottom: 10px;
}
```

> Las imágenes son *inline* por defecto y dejan un pequeño hueco debajo. Si te molesta, añade `display: block;`.

### Paso 4: media query para pantallas < 600px

Estructura general:

```css
@media (max-width: 600px) {
    /* reglas que solo se aplican si la ventana mide 600px o menos */
}
```

Dentro, las imágenes pasan a ocupar la mitad. El reto: **dos imágenes de 50% + márgenes no caben**. Igual que en el ejercicio 1:

```css
/* idea: restar el margen al ancho */
width: calc(50% - 10px);
```

Y para que se pongan en fila puedes usar `float: left` en las imágenes (recuerda limpiar el float del contenedor con `overflow: hidden`) o `display: inline-block`. Prueba cuál te resulta más claro. Reparte los márgenes para que la suma de cada fila sea ≤ 100%.

### Paso 5: cómo probarlo

1. Abre la página y pulsa **F12**.
2. Pulsa el icono de móvil/tablet (*Toggle device toolbar*, o **Ctrl + Shift + M**).
3. Cambia el ancho por encima y por debajo de 600px.

### Paso 6: comentario final (pistas)

- `max-width: 600px` → "aplica esto **hasta** 600px de ancho".
- Sin `meta viewport`, el móvil simula una pantalla de unos 980px de ancho y la media query **nunca** se activaría.

### ✅ Comprobación

- [ ] > 600px: una imagen por fila, a todo el ancho.
- [ ] < 600px: dos imágenes por fila, sin que la segunda salte abajo.
- [ ] Ninguna imagen se ve estirada.

---

## Ejercicio 4 — Modal (ventana emergente)

**Ficheros:** `modal.html` · `modal.css`
**Conceptos:** enlaces de anclaje (`#id`), `:target`, `position: fixed`, `rgba()`, `display: flex` para centrar.

### Cómo funciona (la idea clave)

1. El enlace "Abrir modal" apunta a `#mimodal`.
2. Al hacer clic, la URL termina en `#mimodal` → ese elemento pasa a ser el **objetivo** (`:target`).
3. En CSS: modal oculto por defecto, visible cuando es `:target`.
4. El enlace "Cerrar" apunta a `#` (otra ancla) → el modal deja de ser objetivo → se oculta.

### Paso 2–3: estructura HTML

```html
<a href="#mimodal" class="boton">Abrir modal</a>

<div id="mimodal" class="modal">
    <div class="modal-caja">
        <h2>Título del modal</h2>
        <p>Texto de la ventana emergente.</p>
        <a href="#" class="cerrar">Cerrar</a>
    </div>
</div>
```

### Paso 2: enlace con aspecto de botón

```css
.boton {
    display: inline-block;
    padding: 10px 20px;
    background-color: steelblue;
    color: white;
    text-decoration: none;
    border-radius: 5px;
}
```

### Paso 4: oculto por defecto / visible con :target

```css
.modal {
    display: none;
}

.modal:target {      /* también vale #mimodal:target */
    display: flex;
}
```

### Paso 5: cubrir la pantalla y centrar la caja

Piezas que necesitas en `.modal`:

```css
position: fixed;                      /* se fija a la ventana, no a la página */
top: 0;
left: 0;
width: 100%;
height: 100%;
background-color: rgba(0, 0, 0, 0.5); /* negro al 50% de transparencia */
justify-content: center;              /* centra horizontalmente */
align-items: center;                  /* centra verticalmente */
```

Y en `.modal-caja`: `width: 300px;`, un fondo blanco, `padding` y si quieres `border-radius`.

**¿Por qué `rgba` y no `opacity`?** `opacity` vuelve transparente **todo** el elemento, incluidos sus hijos: la caja blanca y el texto también quedarían semitransparentes. `rgba` solo afecta al color de fondo.

### Paso 6: cerrar

Ya está resuelto con `href="#"`. Pruébalo. (Al cerrar la página puede saltar arriba: es normal con esta técnica.)

### ✅ Comprobación

- [ ] Al cargar no se ve el modal.
- [ ] "Abrir modal" muestra el fondo oscuro y la caja centrada de 300px.
- [ ] El texto de la caja **no** es transparente.
- [ ] "Cerrar" lo oculta.

---

## Ejercicio 5 — Rejilla (grid layout)

**Ficheros:** `grid_layout.html` · `grid_layout.css`
**Conceptos:** `display: grid`, `grid-template-columns`, `repeat()`, unidad `fr`, `gap`, `:nth-child()`.

### Paso 2: estructura HTML

```html
<div class="rejilla">
    <div class="celda">1</div>
    <div class="celda">2</div>
    <div class="celda">3</div>
    <div class="celda">4</div>
    <div class="celda">5</div>
    <div class="celda">6</div>
</div>
```

### Paso 3: rejilla de 3 columnas iguales

```css
.rejilla {
    display: grid;
    grid-template-columns: repeat(3, 1fr);  /* = 1fr 1fr 1fr */
    gap: 10px;
}
```

Dale a `.celda` algo de `padding` y `text-align: center` para que se vean bien.

### Paso 4: un color diferente por celda sin 6 clases

```css
.celda:nth-child(1) { background-color: tomato; }
.celda:nth-child(2) { background-color: gold; }
/* ... sigue tú hasta el 6 */
```

### Paso 6: comentario final (pistas)

- Tú solo defines **columnas**. Las **filas** las crea el navegador automáticamente: 6 elementos ÷ 3 columnas = **2 filas**.
- `fr` = "fracción del espacio libre". `1fr 1fr 1fr` reparte el ancho disponible en 3 partes iguales (después de restar los `gap`).

### ✅ Comprobación

- [ ] 3 columnas × 2 filas.
- [ ] 10px de separación.
- [ ] Al redimensionar, las columnas se estiran o encogen por igual.

---

## Ejercicio 6 — Efectos hover en imágenes

**Ficheros:** `hover_imagenes.html` · `hover_imagenes.css` (reutiliza `imagenes/`)
**Conceptos:** `:hover`, `opacity`, `transform: scale()`, `transition`, `overflow: hidden`.

### Paso 2: estructura HTML

```html
<div class="marco">
    <img src="imagenes/foto1.jpg" alt="Descripción de la foto 1">
</div>
<div class="marco">
    <img src="imagenes/foto2.jpg" alt="Descripción de la foto 2">
</div>
<div class="marco">
    <img src="imagenes/foto3.jpg" alt="Descripción de la foto 3">
</div>
```

### Paso 2: tamaño

```css
.marco img {
    width: 250px;
    height: auto;
    display: block;   /* quita el hueco inferior de las imágenes inline */
}
```

(Si quieres los marcos en fila: `display: inline-block` en `.marco`, o `display: flex` en un contenedor que los envuelva.)

### Paso 3: el efecto

```css
.marco img:hover {
    opacity: 0.7;
    transform: scale(1.1);   /* 110% del tamaño */
}
```

### Paso 4: suavidad en la entrada **y** en la salida

La pregunta clave del ejercicio: ¿dónde va el `transition`?

```css
/* Pruébalo primero SOLO en :hover → verás que al entrar es suave y al salir es brusco */
/* Luego muévelo a la regla normal (.marco img) → suave en los dos sentidos */
transition: opacity 0.3s, transform 0.3s;
```

Explicación para tu comentario: la regla normal está activa **siempre** (también mientras vuelve al estado original); la regla `:hover` solo existe mientras el ratón está encima, así que al salir su `transition` desaparece.

### Paso 5: que el zoom no se salga

La imagen crece un 10% y pisa a las vecinas. Solución: que el **marco** recorte lo que sobresale.

```css
.marco {
    overflow: hidden;
    width: 250px;      /* el marco mide lo mismo que la imagen */
}
```

Resultado: efecto de "zoom hacia dentro" del marco.

### ✅ Comprobación

- [ ] Al pasar el ratón: más transparente y ampliada.
- [ ] Entrada y salida suaves (0,3 s).
- [ ] La imagen ampliada no invade a las vecinas.

---

## Ejercicio 7 — Tarjeta de perfil

**Ficheros:** `tarjeta_perfil.html` · `tarjeta_perfil.css`
**Conceptos:** `margin: auto`, `padding`, `border-radius`, `box-shadow`, `text-align`.

> ⚠️ Inventa el perfil (un personaje ficticio). No uses datos personales reales.

### Paso 2: estructura HTML

```html
<div class="tarjeta">
    <img src="imagenes/foto4.jpg" alt="Retrato de Marta Llobet, ilustradora ficticia">
    <h2>Marta Llobet</h2>
    <p>Ilustradora ficticia de Lleida. Dibuja mapas de ciudades imaginarias.</p>
</div>
```

### Paso 3: ancho, centrado en la página y padding

```css
.tarjeta {
    width: 300px;
    margin: 40px auto;   /* auto a izquierda y derecha = centrado horizontal */
    padding: 20px;
}
```

`margin: auto` solo centra elementos de **bloque** con un `width` definido.

### Paso 4: esquinas y sombra

```css
border-radius: 10px;
box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
/*           x  y  difuminado  color */
```

### Paso 5: centrar el contenido

```css
.tarjeta {
    text-align: center;
}

.tarjeta img {
    width: 120px;
    height: auto;
    border-radius: 50%;   /* opcional: foto redonda (mejor si la imagen es cuadrada) */
}
```

### Paso 6: comentario final (pistas)

- `<img>` es un elemento **inline** → se alinea como si fuera texto → `text-align: center` lo centra.
- Si fuera de **bloque** (`display: block`), `text-align` ya no lo movería; tendrías que usar `margin: 0 auto;` (con un `width` menor que el del padre).

### ✅ Comprobación

- [ ] Tarjeta de 300px centrada en la página.
- [ ] Esquinas redondeadas y sombra visibles.
- [ ] Imagen, nombre y descripción centrados.

---

## Ejercicio 8 — Formulario con validación visual

**Ficheros:** `formulario_validacion.html` · `formulario_validacion.css`
**Conceptos:** `<label for>` + `id`, `name`, `required`, `type="email"`, `:valid`, `:invalid`.

### Paso 2–3: estructura HTML

```html
<form>
    <label for="nombre">Nombre</label>
    <input type="text" id="nombre" name="nombre" required>

    <label for="correo">Correo electrónico</label>
    <input type="email" id="correo" name="correo" required>

    <button type="submit">Enviar</button>
</form>
```

Relación clave: el `for` del `<label>` tiene que ser **igual** al `id` del `<input>`. Compruébalo haciendo clic en el texto del label: el cursor debe saltar al campo.

- `required` → un campo vacío es **inválido**.
- `name` → el nombre con el que se enviaría el dato.

### Paso 4: bordes rojo / verde

```css
input:invalid {
    border: 2px solid red;
}

input:valid {
    border: 2px solid green;
}
```

Opcional para que se vea ordenado: `label` e `input` con `display: block` y algo de `margin-bottom`.

### Paso 5: prueba

1. Campos vacíos → rojo.
2. Escribe `ivan` en el correo → sigue rojo.
3. Escribe `ivan@correo.com` → verde.

### Paso 6: comentario final (pista)

Con `type="email"` el navegador comprueba el **formato**, no solo que haya texto. Sin `@` (o sin nada detrás) el valor no tiene forma de correo, así que el campo sigue siendo `:invalid`.

### ✅ Comprobación

- [ ] Cada `label` está enlazado a su `input`.
- [ ] Vacío = rojo, completo = verde.
- [ ] Correo sin `@` = rojo.

---

## Ejercicio 9 — Barra de progreso

**Ficheros:** `barra_progreso.html` · `barra_progreso.css`
**Conceptos:** % relativo al padre, clases reutilizables, `overflow: hidden`.

### Paso 2 y 5: estructura HTML (3 barras)

```html
<div class="barra">
    <div class="progreso progreso-25"></div>
</div>

<div class="barra">
    <div class="progreso progreso-50"></div>
</div>

<div class="barra">
    <div class="progreso progreso-75"></div>
</div>
```

Cada barra interna tiene **dos clases**: `progreso` (lo común) y `progreso-XX` (el ancho). Así no repites código y no usas `style`.

### Paso 3: contenedor

```css
.barra {
    width: 400px;
    height: 20px;
    background-color: lightgray;
    border-radius: 10px;
    margin-bottom: 15px;   /* separa las 3 barras */
}
```

### Paso 4: barra interna (regla común)

```css
.progreso {
    height: 100%;              /* toda la altura del contenedor */
    background-color: green;
}
```

### Paso 5: una clase por porcentaje

```css
.progreso-50 {
    width: 50%;
}
/* crea tú .progreso-25 y .progreso-75 */
```

> Detalle visual: la barra interna tiene esquinas rectas y "asoma" en las curvas del contenedor. Arréglalo con `overflow: hidden` en `.barra` o dándole también `border-radius` a `.progreso`.

### Paso 6: comentario final (pista)

Un `%` en `width` se calcula respecto al **elemento padre** (su bloque contenedor). El padre de `.progreso` es `.barra` (400px) → 50% = 200px, no la mitad de la pantalla.

### ✅ Comprobación

- [ ] 3 barras de 400px × 20px, grises y redondeadas.
- [ ] Rellenos al 25%, 50% y 75%.
- [ ] Ni un solo atributo `style` en el HTML.

---

## Ejercicio 10 — Página con barra de navegación sticky

**Ficheros:** `pagina_sticky.html` · `pagina_sticky.css`
**Conceptos:** anclas a secciones, `position: sticky` + `top`, `scroll-margin-top`.

### Paso 2–3: estructura HTML

```html
<nav>
    <a href="#seccion1">Sección 1</a>
    <a href="#seccion2">Sección 2</a>
    <a href="#seccion3">Sección 3</a>
</nav>

<section id="seccion1">
    <h2>Sección 1</h2>
    <p>Lorem ipsum dolor sit amet...</p>
    <p>...</p>
    <!-- mínimo 5 párrafos por sección -->
</section>

<!-- repite para seccion2 y seccion3 -->
```

> Para el texto de relleno usa "Lorem ipsum". Si en tu editor (VS Code) escribes `lorem` y pulsas Tab, te genera un párrafo.

### Paso 4: barra enganchada

```css
nav {
    position: sticky;
    top: 0;                    /* sin esto, sticky no hace nada */
    background-color: #333;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-right: 15px;
}
```

> Si la barra no se queda pegada, comprueba que el `<nav>` sea hijo directo del `<body>` y que ningún padre tenga `overflow: hidden`.

### Paso 5: margen de las secciones

```css
section {
    margin: 20px;
}
```

### Paso 6: el título queda tapado por la barra

Al saltar a `#seccion2`, el navegador pone la sección justo arriba del todo… debajo de la barra. Solución:

```css
section {
    scroll-margin-top: 60px;   /* aprox. la altura de tu barra; ajústalo */
}
```

Para saber la altura de tu barra: F12 → selecciona el `<nav>` → mira su altura en el panel de estilos/caja.

### Paso 7: comentario final (pistas)

| | `sticky` | `fixed` |
|---|---|---|
| Ocupa su sitio en la página | Sí | No (sale del flujo; el contenido se mete debajo) |
| Referencia | Se comporta normal hasta que llega al `top` indicado, y entonces se pega | Siempre pegado a la ventana |
| Necesita `top` | Sí, si no no sabe dónde pegarse | Normalmente sí, para colocarlo |

### ✅ Comprobación

- [ ] La barra se queda arriba al hacer scroll.
- [ ] Fondo gris oscuro y enlaces blancos.
- [ ] Al hacer clic en cada enlace, el título `<h2>` se ve entero.

---

## Cuestionario de autocomprobación

El enunciado pide responderlo **sin mirar el código ni la IA**. Si una pregunta se te atasca, vuelve a la sección indicada de esta guía, repásala y luego cierra la guía y responde con tus palabras.

| Pregunta | Repasa |
|---|---|
| 1. ¿Por qué dos columnas de 50% + 20px no caben? | Ejercicio 1 · Problema A |
| 2. Altura de un contenedor con hijos flotantes | Ejercicio 1 · Problema B |
| 3. `block` vs `inline` vs `inline-block` | Ejercicios 2 y 7 |
| 4. Media query, `max-width: 600px` y viewport | Ejercicio 3 · Pasos 4 y 6 |
| 5. Modal con CSS, `:target`, `rgba` vs `opacity` | Ejercicio 4 |
| 6. `repeat(3, 1fr)`, `gap`, número de filas | Ejercicio 5 |
| 7. Dónde va `transition` y por qué `overflow: hidden` | Ejercicio 6 · Pasos 4 y 5 |
| 8. `:valid` / `:invalid`, `required`, correo sin `@` | Ejercicio 8 |
| 9. ¿De qué es el 50% de la barra? | Ejercicio 9 · Paso 6 |
| 10. `fixed` vs `sticky`, por qué hace falta `top` | Ejercicio 10 |

---

## Declaración de uso de IA

Rellena una línea por ejercicio en el *full de lliurament*. Ejemplo de cómo podría quedar si hiciste el ejercicio y luego consultaste esta guía:

| Ej. | ¿Lo intenté solo primero? | ¿Consulté la IA? | Pregunta exacta |
|---|---|---|---|
| 1 | Sí | Sí | "Revisa el documento, quiero que hagas una guía en español para realizar los ejercicios, con ayudas de código y más detalle, dame un README con todo lo necesario para desarrollar esta actividad" |

Escribe lo que de verdad hiciste en cada ejercicio; si en alguno no la usaste, pon "No".

---

## Entrega

1. Comprueba la checklist final de abajo.
2. Mete todos los `.html`, `.css`, la carpeta `imagenes/` y el documento con la declaración y las respuestas del cuestionario en **una sola carpeta**.
3. Comprime en `.zip` con el nombre `nombre_apellido_practica6.zip`.
4. Súbelo a la tarea de **Blackboard**.

### Checklist final

- [ ] 10 parejas `.html` + `.css` con los nombres exactos del enunciado.
- [ ] Todos los HTML con `lang`, `meta charset`, `meta viewport`, `title` y `<link>` al CSS.
- [ ] Ningún `style="..."` ni bloque `<style>`, ni JavaScript.
- [ ] Carpeta `imagenes/` con al menos 6 imágenes, todas con `alt` descriptivo.
- [ ] Mínimo 2 comentarios de "por qué" en cada ejercicio.
- [ ] Comentario final de cada `.css` escrito con tus palabras.
- [ ] Todo probado en el navegador (Ctrl + F5) y en modo dispositivo (F12) para el ejercicio 3.
- [ ] Declaración de IA rellenada (10 líneas).
- [ ] Cuestionario respondido.
- [ ] `.zip` con nombre y apellido.

> Truco de búsqueda: en VS Code pulsa **Ctrl + Shift + F** y busca `style=` y `<style` en toda la carpeta antes de comprimir. Debe dar 0 resultados.
