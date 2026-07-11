# psolenny.com — Portafolio de Solenny Peralta López

Sitio web personal de Solenny Peralta López — Gerente de Proyectos de Innovación y Servicios TI, Scrum Master y líder de PyLadies SDQ.

**Sitio en vivo:** https://peraltasolenny.github.io

## Stack

HTML, CSS y JavaScript puro. Sin dependencias ni build. Identidad visual: berry + oro sobre marfil. Tipografías: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) + [Inter](https://fonts.google.com/specimen/Inter) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (Google Fonts).

## Estructura

```
index.html            Página principal (una sola página)
css/style.css         Estilos (variables de diseño al inicio del archivo)
js/main.js            Menú móvil, animaciones de scroll
blog/index.html       Portada del blog
blog/*.html           Artículos
blog/_plantilla.html  Plantilla para nuevos artículos (instrucciones dentro)
assets/               Imágenes y otros recursos
```

## Publicar un artículo nuevo

1. Copia `blog/_plantilla.html` con un nombre descriptivo (ej. `mi-articulo.html`).
2. Completa título, categoría, fecha y contenido.
3. Agrega su tarjeta en `blog/index.html`.
4. `git add . && git commit && git push` — en 1-2 minutos está en vivo.
5. Comparte en LinkedIn un resumen con enlace al artículo.

## Desarrollo local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8080
```

## Publicación

Se publica automáticamente con GitHub Pages desde la rama `main`. Cada `git push` actualiza el sitio en 1-2 minutos.
