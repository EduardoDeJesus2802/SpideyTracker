# Spidey Tracker · Finanzas

App personal de ingresos, gastos y adeudos por mes. Es una página estática (PWA): no necesita servidor.
Tus datos se guardan solo en el navegador del dispositivo donde la uses; **no se suben a GitHub**.

## Publicarla con GitHub Pages
1. Crea una cuenta en github.com e inicia sesión.
2. Crea un repositorio nuevo (por ejemplo `spidey-tracker`), **público**.
3. En el repositorio elige "uploading an existing file" y arrastra el CONTENIDO de esta carpeta
   (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll` y la carpeta `icons`). Presiona "Commit changes".
4. Ve a Settings → Pages. En "Build and deployment" elige "Deploy from a branch", rama `main`, carpeta `/ (root)` y Save.
5. En uno o dos minutos tendrás la dirección `https://TU-USUARIO.github.io/spidey-tracker/`.

## Instalarla en el celular
- iPhone (Safari): Compartir → "Agregar a pantalla de inicio".
- Android (Chrome): botón "Instalar app" dentro de la app, o menú ⋮ → "Instalar app".

## Actualizarla
Sube el `index.html` nuevo al mismo repositorio. Para que el celular lo tome de inmediato, cambia `spidey-v1`
por `spidey-v2` en `sw.js`.

## Respaldo
Al final de la app hay "Exportar respaldo" y "Restaurar respaldo". Exporta de vez en cuando: si borras los datos
del navegador o cambias de teléfono, el respaldo es la única copia.
