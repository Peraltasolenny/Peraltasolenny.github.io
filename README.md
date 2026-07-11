# psolenny.com — Portafolio de Solenny Peralta López

Sitio web personal de Solenny Peralta López — Gerente de Proyectos de Innovación y Servicios TI, Scrum Master y líder de PyLadies SDQ.

**Sitio en vivo:** https://peraltasolenny.github.io

## Stack

HTML, CSS y JavaScript puro. Sin dependencias ni build. Tipografías: [Fraunces](https://fonts.google.com/specimen/Fraunces) + [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts).

## Estructura

```
index.html      Página principal (una sola página)
css/style.css   Estilos (variables de diseño al inicio del archivo)
js/main.js      Menú móvil, animaciones de scroll
assets/         Imágenes y otros recursos
```

## Desarrollo local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8080
```

## Publicación

Se publica automáticamente con GitHub Pages desde la rama `main`. Cada `git push` actualiza el sitio en 1-2 minutos.
