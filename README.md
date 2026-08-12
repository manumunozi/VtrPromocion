# Fibra 800 Megas — Landing Page

Landing page de una sola página para promocionar el plan de internet fibra óptica simétrica de 800 Megas en Puerto Montt, con contacto directo a Manuel.

## Contenido
- `index.html` — página completa (HTML + CSS + animaciones SVG en un solo archivo, sin dependencias de build).

## Cómo publicarla con GitHub Pages
1. Sube este repositorio a GitHub (o copia `index.html` a tu repo existente).
2. Ve a **Settings → Pages**.
3. En **Branch**, selecciona `main` (o la rama correspondiente) y la carpeta `/root`.
4. Guarda. GitHub te dará una URL del tipo `https://tu-usuario.github.io/tu-repo/`.

## Editar datos de contacto o precio
Todo el contenido (precio, ciudades, teléfono) está directamente en `index.html`:
- Precio y vigencia: sección `<div class="price-block">` y `<p class="price-sub">`.
- Teléfono / WhatsApp de Manuel: buscar `56973670014` (aparece en los botones de WhatsApp y en `tel:`).
- Ciudades con cobertura: lista `<ul class="city-list">`.

## Vista previa local
Simplemente abre `index.html` en tu navegador, no requiere servidor ni instalación.
