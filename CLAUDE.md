# CLAUDE.md — tubot-cdn

CDN de assets de la landing `tubot.es`. Repo **público**, servido por GitHub Pages en `https://alexelautentiko.github.io/tubot-cdn/`. Aquí no se desarrolla nada: es la salida de un build.

## Reglas

- **Nada sensible aquí, nunca.** Todo lo que se commitea es público y descargable al instante: ni claves, ni tokens, ni `.env`, ni datos de leads o clientes, ni borradores. Este archivo también es público.
- **No editar a mano.** `tubot-landing.css`, `tubot-landing.js` y `assets/` los genera `build-webflow.ps1` en el repo hermano `..\landing-ads-tubot` (salida en `dist/cdn/`, que se copia aquí). Un cambio hecho aquí se pierde en el siguiente release. Los fuentes, el flujo de release completo y las reglas de la landing viven en el `CLAUDE.md` de ese repo: léelo antes de tocar nada.
- **Push = producción.** `tubot.es` (Webflow) carga estos archivos en vivo; no hay entorno de pruebas ni paso intermedio.
- **El JS va con hash SRI en Webflow.** GitHub Pages ignora el `?v=N` y sirve siempre los bytes nuevos, así que si cambia `tubot-landing.js` hay que recalcular el sha384 de los bytes servidos, actualizar el script registrado en Webflow y publicar el sitio (pasos en el `CLAUDE.md` de la landing). Si no, el navegador bloquea el script y se caen el chat animado y el tracking de clics a WhatsApp.
- `.nojekyll` se queda: hace que GitHub Pages sirva los archivos tal cual, sin pasar por Jekyll.

## Commits

Un commit por release, en el formato que ya usa el historial: `área: qué cambió (CSS vN, JS vN)`, con los mismos `?v=N` que el `index.html` de la landing.
