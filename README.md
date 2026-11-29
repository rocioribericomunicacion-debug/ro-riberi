# Sitio web de Ro Riberi · Comunicación y Coaching

Landing lista para publicar gratis con GitHub Pages.

## Qué hay en esta carpeta
- `index.html`: la página.
- `img/`: fotos, stickers, imagen del rompecabezas y `compartir.jpg` (la vista previa cuando se comparte el link).
- `favicon.ico` y `apple-touch-icon.png`: el isotipo para la pestaña del navegador y el celular.
- `.nojekyll`: archivo vacío que GitHub Pages necesita para servir la página tal cual.

## Publicar en GitHub Pages
1. En GitHub, crear un repositorio público (por ejemplo `ro-riberi`).
2. Subir todo el contenido de esta carpeta a la raíz del repositorio.
3. En el repositorio: Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / `(root)` → Save.
4. A los pocos minutos queda en `https://USUARIO.github.io/ro-riberi/`.

## Cuando haya dominio propio
1. En Settings → Pages → Custom domain, escribir el dominio (por ejemplo `roriberi.com`) y guardar. GitHub crea un archivo `CNAME`.
2. En el proveedor del dominio, cargar estos registros DNS:
   - Cuatro registros `A` para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Un registro `CNAME` para `www` que apunte a `USUARIO.github.io`
3. Cuando el dominio funcione, tildar "Enforce HTTPS".
4. En `index.html`, cambiar `img/compartir.jpg` del `og:image` por la dirección completa (por ejemplo `https://roriberi.com/img/compartir.jpg`) para que la vista previa aparezca bien en WhatsApp y redes.

## Datos pendientes en la página
- Links de Instagram, TikTok, LinkedIn y YouTube (hoy llevan a la sección de contacto).
- Botón "Ver portfolio" (hoy queda en la misma sección hasta armar el portfolio).
