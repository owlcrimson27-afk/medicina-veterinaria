# VetMed — Clínica y Asistente Veterinario

Aplicación web instalable (PWA): expedientes clínicos SOAP, calculadoras farmacológicas, fluidoterapia, energía RER/DER, agenda, triaje y toxicología.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub.
2. Elige **Add file → Upload files**, sube todos los archivos de esta carpeta (no el .zip) y confirma con **Commit changes**.
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y guarda.
4. La app quedará en `https://TU-USUARIO.github.io/TU-REPOSITORIO/`.

## Probar en tu computadora

    python3 -m http.server 8000

Abre http://localhost:8000

## Actualizaciones

Al cambiar cualquier archivo, sube el número de `CACHE_NAME` en `sw.js` (por ejemplo, `vetmed-v2`). Si no, los dispositivos seguirán mostrando la versión guardada.

## Datos

Los datos se guardan en el navegador de cada dispositivo (`localStorage`); no se sincronizan y se pierden si se borran los datos del sitio.

## Aviso

Herramienta de apoyo. No sustituye el criterio de un médico veterinario; verifica siempre las dosis.
