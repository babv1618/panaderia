# Panadería — Control de Producción

App para anotar diariamente las latas que hace cada trabajador, llevar el inventario de producción por producto, y ver cuánto se le debe  a cada quien.

## Archivos

- `index.html` — la app completa (ábrela para usarla día a día).
- `migrar-datos.html` — **solo se usa una vez**, para copiar los trabajadores/productos/datos ya cargados. Después de usarla, bórrala del repositorio (o déjala, no hace daño si no la vuelves a abrir).
- `manifest.json` y `sw.js` — hacen que el navegador pueda "instalar" la app en el celular como si fuera una app normal.
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — íconos de la app.

## Cómo publicarla (GitHub Pages)

1. Sube estos archivos a tu repositorio en GitHub (arrastrándolos en "Add file → Upload files").
2. Ve a **Settings → Pages** del repositorio.
3. En "Source" elige la rama `main` y la carpeta `/ (root)`, luego **Save**.
4. En un par de minutos tu app queda publicada en algo como:
   `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`

## Primer uso

1. Abre `TU-ENLACE/migrar-datos.html` **una sola vez** y dale clic a "Importar datos".
2. Luego entra a `TU-ENLACE/index.html` (o solo `TU-ENLACE/`) para usar la app normal.
3. En el celular, abre ese enlace en Chrome y usa el menú → "Agregar a pantalla de inicio" para que quede instalada como app.

## Datos

Todo se guarda en Firebase (Firestore), bajo tu propio proyecto de Google — independiente de Claude.
