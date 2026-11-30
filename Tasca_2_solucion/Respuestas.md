# Tarea 2 – Recuperación: HTML5 y CSS3

**Alumno:** Javier Martínez Díaz
**Módulo:** M06 – Lenguajes de marcas  
**Entrega:** 2   
**Fecha:** 30/11/2026

## Ejercicio 1 – Detectar y corregir errores HTML (3 puntos)

La parte de entrega pide una lista de diez puntos. Algunos son errores y otros son cambios para que el HTML se lea mejor.

1. **Idioma:** Añadí `lang="es"` a `<html>` porque la página corregida está en castellano.
2. **Codificación:** Añadí `<meta charset="UTF-8">` para que se lean bien las tildes.
3. **Viewport:** Añadí `initial-scale=1` para indicar la escala inicial en el móvil. La etiqueta original también era válida.
4. **Título:** Faltaba `</title>`. Sin ese cierre, el navegador sigue leyendo el resto del código como parte del título.
5. **Encabezados:** Dejé «Las mejores recetas» como `<h1>` y pasé «Cocina casera y tradición» a un párrafo porque funciona como subtítulo.
6. **Primer ingrediente:** Cerré «Arroz» con `</li>`. En este caso HTML permite omitirlo, pero así queda igual que los otros ingredientes.
7. **Imagen:** Añadí `alt` para describir la ilustración de la paella.
8. **Pie de foto:** A `<figcaption>` le faltaban el texto y su etiqueta de cierre.
9. **Primer paso:** Escribí `</li>` en minúsculas para que coincida con el resto. El navegador también acepta `</lI>`.
10. **Párrafo del pie:** Cambié el segundo `<p>` por `</p>`; la etiqueta original abría otro párrafo.

También puse comillas en el `href` y cerré `</body>` de forma explícita. El enlace original sin comillas y el `DOCTYPE` en mayúsculas eran válidos. La imagen `paella.jpg` no venía con el enunciado, así que usé el SVG incluido en la carpeta `imatges`.

### `ejercicio1/index_corregit.html`

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Recetas de cocina</title>
</head>
<body>
  <header>
    <h1>Las mejores recetas</h1>
    <p>Cocina casera y tradición</p>
  </header>
  <main>
    <section>
      <h2>Ingredientes de la paella</h2>
      <ul>
        <li>Arroz</li>
        <li>Pollo</li>
        <li>Tomate</li>
      </ul>
    </section>
    <figure>
      <img src="imatges/paella.svg" width="400" alt="Ilustración de una paella de arroz con pollo y tomate">
      <figcaption>Paella casera</figcaption>
    </figure>
    <section>
      <h2>Pasos de preparación</h2>
      <ol>
        <li>Sofreír el pollo.</li>
        <li>Añadir el tomate.</li>
        <li>Incorporar el arroz y el caldo.</li>
      </ol>
    </section>
    <a href="https://www.receptes.cat" target="_blank" rel="noopener noreferrer">Más recetas</a>
  </main>
  <footer>
    <p>Autora: Maria García · 2025</p>
  </footer>
</body>
</html>
```

**GitHub:** [Añadir URL del repositorio o ZIP]  
**Loom:** [Añadir URL del vídeo]

## Ejercicio 2 – Diseño CSS (3 puntos)

Dejé el HTML en catalán y apliqué el diseño desde `css/estil.css`. Con Flexbox, los artículos ocupan el 70 % y los consejos el 28 %, con un hueco entre las dos columnas. En pantallas de hasta 700 px, los consejos pasan debajo de los artículos. La cabecera también usa Flexbox para poner el título a la izquierda y el menú a la derecha.

### `ejercicio2/index.html`

```html
<!doctype html>
<html lang="ca">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="description" content="Blog sobre viatges per Catalunya." />
  <title>Viatges per Catalunya</title>
  <link rel="stylesheet" href="css/estil.css" />
</head>
<body>
  <header>
    <h1>Viatges per Catalunya</h1>
    <nav>
      <ul>
        <li><a href="#">Inici</a></li>
        <li><a href="#">Rutes</a></li>
        <li><a href="#">Contacte</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <article>
      <h2>La Vall de Boí</h2>
      <p>Un conjunt romànic Patrimoni de la Humanitat envoltat de natura espectacular.</p>
    </article>
    <article>
      <h2>El Delta de l'Ebre</h2>
      <p>Parc natural amb arrossars, llacunes i una rica biodiversitat d'aus.</p>
    </article>
    <article>
      <h2>El Montseny</h2>
      <p>Reserva de la Biosfera amb boscos centenaris i cims que superen els 1.700 m.</p>
    </article>
  </main>
  <aside>
    <h2>Consells de viatge</h2>
    <ul>
      <li>Reserva l'allotjament amb antelació.</li>
      <li>Porta roba d'abric a la muntanya.</li>
      <li>Respecta el medi natural.</li>
    </ul>
  </aside>
  <footer>
    <p>&copy; 2025 Viatges per Catalunya</p>
  </footer>
</body>
</html>
```

### `ejercicio2/css/estil.css`

```css
/* Flexbox permite colocar main y aside en la misma fila. */
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f6f7;
  color: #263238;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
  row-gap: 24px;
  min-height: 100vh;
}
/* El título y el menú quedan en extremos opuestos. */
header {
  flex: 0 0 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 28px;
  background: #2c3e50;
  color: white;
}
header h1 { margin: 0; }
nav ul { display: flex; gap: 20px; list-style: none; padding: 0; margin: 0; }
nav a { color: white; text-decoration: none; }
nav a:hover, nav a:focus-visible { color: #a9e8bc; text-decoration: underline; }
/* Tarjetas del blog. */
main { flex: 0 0 70%; min-width: 0; padding: 0 0 0 20px; }
article {
  background: white;
  border-left: 4px solid #27ae60;
  box-shadow: 0 2px 8px rgba(0,0,0,.12);
  padding: 20px;
  margin-bottom: 16px;
}
article:last-child { margin-bottom: 0; }
article h2 { margin-top: 0; }
article p { margin-bottom: 0; line-height: 1.6; }
/* Consejos de viaje y viñetas verdes. */
aside { flex: 0 0 28%; min-width: 0; background: #ecf0f1; padding: 20px; }
aside h2 { color: #196b3b; margin-top: 0; }
aside li { margin-bottom: 12px; line-height: 1.5; }
aside li::marker { color: #27ae60; }
/* El pie ocupa una fila entera. */
footer { flex: 0 0 100%; background: #2c3e50; color: #ecf0f1; text-align: center; padding: 16px; margin-top: auto; }
/* En móvil, los consejos pasan debajo de los artículos. */
@media (max-width: 700px) {
  header { flex-direction: column; gap: 16px; text-align: center; }
  main, aside { flex-basis: 100%; }
  main { padding: 0 16px; }
}
```

### Captura de pantalla

![Página renderizada del ejercicio 2](ejercicio2/captura.png)

**GitHub:** [Añadir URL]  
**Loom:** [Añadir URL]

## Ejercicio 3 – Sitio web de cuatro páginas (4 puntos)

Repartí el dossier en cuatro páginas: inicio con la cita de la UNESCO, una tabla de bienes culturales, una lista de espacios naturales y una página de recursos. Todas usan el mismo CSS y el mismo menú. En cada página marqué su enlace con `aria-current="page"` para que destaque en el menú.

La página de recursos busca el vídeo en `videos/patrimoni.mp4`. El enunciado indica esa ruta, pero el archivo no venía adjunto.

### `ejercicio3/index.html`

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Introducción al patrimonio de la humanidad en España.">
  <title>Inicio | Patrimonio de la Humanidad en España</title>
  <link rel="icon" href="imatges/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="css/estil.css">
</head>
<body>
  <header class="cabecera">
    <h1>Patrimonio de la Humanidad en España</h1>
    <nav aria-label="Navegación principal">
      <ul>
        <li><a href="index.html" aria-current="page">Inicio</a></li>
        <li><a href="culturals.html">Bienes culturales</a></li>
        <li><a href="naturals.html">Bienes naturales</a></li>
        <li><a href="recursos.html">Recursos</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <section>
      <h2>Introducción</h2>
      <p>España es el tercer país del mundo con más bienes declarados Patrimonio de la Humanidad por la UNESCO.</p>
      <blockquote cite="https://www.unesco.org">
        <p>«El patrimonio es el legado que recibimos del pasado, vivimos en el presente y transmitimos a las generaciones futuras».</p>
        <footer>— UNESCO</footer>
      </blockquote>
    </section>
  </main>
  <footer class="pie"><p>Patrimonio de la Humanidad en España · Trabajo de clase</p></footer>
</body>
</html>
```

### `ejercicio3/culturals.html`

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Selección de bienes culturales del dossier.">
  <title>Bienes culturales | Patrimonio de la Humanidad en España</title>
  <link rel="icon" href="imatges/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="css/estil.css">
</head>
<body>
  <header class="cabecera">
    <h1>Patrimonio de la Humanidad en España</h1>
    <nav aria-label="Navegación principal">
      <ul>
        <li><a href="index.html">Inicio</a></li>
        <li><a href="culturals.html" aria-current="page">Bienes culturales</a></li>
        <li><a href="naturals.html">Bienes naturales</a></li>
        <li><a href="recursos.html">Recursos</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <section>
      <h2>Bienes culturales</h2>
      <table>
        <caption>Selección de bienes culturales</caption>
        <thead><tr><th scope="col">Nombre</th><th scope="col">Comunidad</th><th scope="col">Año de declaración</th></tr></thead>
        <tbody>
          <tr><td>Cuevas de Altamira</td><td>Cantabria</td><td>1985</td></tr>
          <tr><td>Alhambra de Granada</td><td>Andalucía</td><td>1984</td></tr>
          <tr><td>Camino de Santiago</td><td>Galicia</td><td>1993</td></tr>
          <tr><td>Barrio Gótico</td><td>Cataluña</td><td>1984</td></tr>
          <tr><td>Lonja de la Seda</td><td>Comunidad Valenciana</td><td>1996</td></tr>
          <tr><td>Ruta de la Plata</td><td>Varias CCAA</td><td>Pendiente</td></tr>
        </tbody>
        <!-- El recuento va en el pie de la tabla. -->
        <tfoot><tr><th scope="row" colspan="2">Total de entradas</th><td>6</td></tr></tfoot>
      </table>
    </section>
  </main>
  <footer class="pie"><p>Patrimonio de la Humanidad en España · Trabajo de clase</p></footer>
</body>
</html>
```

### `ejercicio3/naturals.html`

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Selección de espacios naturales del dossier.">
  <title>Bienes naturales | Patrimonio de la Humanidad en España</title>
  <link rel="icon" href="imatges/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="css/estil.css">
</head>
<body>
  <header class="cabecera">
    <h1>Patrimonio de la Humanidad en España</h1>
    <nav aria-label="Navegación principal">
      <ul>
        <li><a href="index.html">Inicio</a></li>
        <li><a href="culturals.html">Bienes culturales</a></li>
        <li><a href="naturals.html" aria-current="page">Bienes naturales</a></li>
        <li><a href="recursos.html">Recursos</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <section>
      <h2>Bienes naturales</h2>
      <ul>
        <li>Parque Nacional de Doñana (Andalucía, 1994)</li>
        <li>Parque Nacional de Garajonay (Canarias, 1986)</li>
        <li>Pirineos – Monte Perdido (Aragón/Navarra, 1997)</li>
      </ul>
      <!-- La ilustración tiene su propio pie de foto. -->
      <figure>
        <img src="imatges/pirineus.svg" alt="Ilustración de montañas nevadas y un valle verde" width="640" height="320">
        <figcaption>Ilustración de un paisaje de montaña.</figcaption>
      </figure>
    </section>
  </main>
  <footer class="pie"><p>Patrimonio de la Humanidad en España · Trabajo de clase</p></footer>
</body>
</html>
```

### `ejercicio3/recursos.html`

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Enlaces externos y vídeo introductorio.">
  <title>Recursos | Patrimonio de la Humanidad en España</title>
  <link rel="icon" href="imatges/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="css/estil.css">
</head>
<body>
  <header class="cabecera">
    <h1>Patrimonio de la Humanidad en España</h1>
    <nav aria-label="Navegación principal">
      <ul>
        <li><a href="index.html">Inicio</a></li>
        <li><a href="culturals.html">Bienes culturales</a></li>
        <li><a href="naturals.html">Bienes naturales</a></li>
        <li><a href="recursos.html" aria-current="page">Recursos</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <section>
      <h2>Recursos y enlaces</h2>
      <ul>
        <li><a href="https://www.unesco.org">Web oficial de la UNESCO</a></li>
        <li><a href="https://www.patrimoni.cat">Web patrimoni.cat</a></li>
        <li><a href="https://www.cultura.gob.es">Ministerio de Cultura</a></li>
      </ul>
      <h3>Vídeo introductorio</h3>
      <!-- El MP4 se carga desde la carpeta videos. -->
      <video controls preload="metadata" width="640">
        <source src="videos/patrimoni.mp4" type="video/mp4">
        Tu navegador no permite reproducir este vídeo.
      </video>
    </section>
  </main>
  <footer class="pie"><p>Patrimonio de la Humanidad en España · Trabajo de clase</p></footer>
</body>
</html>
```

### `ejercicio3/css/estil.css`

```css
/* El contenido crece para dejar el pie al final de la ventana. */
* { box-sizing: border-box; }
body { margin: 0; font-family: Arial, sans-serif; color: #263238; background: #f4f3ef; line-height: 1.6; min-height: 100vh; display: flex; flex-direction: column; }
/* Menú común: el enlace activo se resalta con un fondo claro. */
.cabecera { background: #25483c; color: white; padding: 24px; text-align: center; }
.cabecera h1 { margin: 0 0 16px; }
nav ul { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; padding: 0; margin: 0; list-style: none; }
nav a { display: block; padding: 8px 14px; color: white; text-decoration: none; border-radius: 4px; }
nav a:hover, nav a:focus-visible, nav a[aria-current="page"] { background: #e8dfc7; color: #25483c; }
/* Ancho del contenido y formato de la cita. */
main { width: min(94%, 960px); margin: 28px auto; flex: 1; background: white; padding: 24px; border-radius: 8px; overflow-x: auto; }
h2 { color: #25483c; }
blockquote { border-left: 4px solid #527b65; margin: 20px 0; padding: 12px 20px; background: #eef4ed; }
blockquote footer { font-style: italic; }
/* Las filas alternan el color para que sea más fácil seguirlas. */
table { width: 100%; border-collapse: collapse; }
caption { font-weight: bold; padding: 12px; }
th, td { border: 1px solid #c8d0c8; padding: 10px; text-align: left; }
thead { background: #25483c; color: white; }
tbody tr:nth-child(even), tfoot { background: #eef4ed; }
/* La imagen y el vídeo se ajustan al ancho disponible. */
figure { margin: 24px 0; }
img, video { max-width: 100%; height: auto; }
figcaption { color: #46564d; }
main a { color: #245c43; }
/* Pie de página. */
.pie { text-align: center; background: #25483c; color: white; padding: 12px; }
@media (max-width: 600px) { main { padding: 14px; } th, td { padding: 6px; } }
```

**GitHub:** [Añadir URL]  
**Loom:** [Añadir URL]
