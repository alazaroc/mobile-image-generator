# Mejoras detectadas

Fruto de la revisión del código y de la documentación. Solo lo pendiente: cuando una mejora se aplica, se borra de la lista.
Última revisión: 2026-12-11 (commit `8116b13`)

## Prioridad alta

## Prioridad media
- **GitHub Pages publica todo el repositorio.** El artefacto se sube con `path: "."`, así que además de `index.html` y `mockup.html` quedan públicos `.kiro/`, `Makefile`, `captions.json`, `images/` y `package.json`. Solo hacen falta las dos páginas. Evidencia: `.github/workflows/deploy-pages.yml:36`.
- **Imágenes `.jpg` y `.png` con el mismo nombre se pisan.** La salida siempre es PNG (`a.jpg` → `a.png`), por lo que `a.jpg` y `a.png` en la misma carpeta generan la misma ruta y la segunda sobrescribe a la primera sin aviso. Lo mismo ocurre en la conversión a WebP (`a.png` y `a.jpg` → `a.webp`). Evidencia: `scripts/generate-mobile-format.js:62`, `scripts/convert-images-to-webp.sh:88`.
- **`generate` depende de la red y de un CDN sin integridad.** `mockup.html` carga Google Fonts y `html2canvas` desde cdnjs sin atributo `integrity`, y el script espera `networkidle0`, por lo que sin conexión o con el CDN caído no genera o genera con otra tipografía. Evidencia: `mockup.html:6`, `mockup.html:492`, `scripts/generate-mobile-format.js:66`.
- **El script de conversión aborta sin mensaje ante un fallo.** Con `set -e`, un fallo de `sips` o `cwebp` (ambos con `&>/dev/null`) detiene todo el lote sin decir qué fichero falló. Evidencia: `scripts/convert-images-to-webp.sh:97`, `scripts/convert-images-to-webp.sh:98`.

## Prioridad baja
- **Chromium no se cierra si falla una imagen.** `browser.close()` solo se ejecuta al final feliz; un error en `page.goto` o `screenshot` deja el proceso abierto. Evidencia: `scripts/generate-mobile-format.js:53`, `scripts/generate-mobile-format.js:110`.
- **El CI solo comprueba sintaxis.** No ejecuta `generate` con la imagen de ejemplo ni comprueba que se produzca el PNG, así que un cambio en `mockup.html` que rompa los selectores no se detecta. Evidencia: `.github/workflows/ci.yml:30`, `.github/workflows/ci.yml:37`.
- **Mensaje inexacto.** Dice "No PNG files found" aunque el script también procesa JPG/JPEG. Evidencia: `scripts/convert-images-to-webp.sh:75`.
