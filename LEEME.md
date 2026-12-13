# Gordita: Pintar

Es una web estática (sin servidor ni base de datos). Se sube igual que "Gordita: Juegos":

1. Crea un repositorio nuevo en GitHub (por ejemplo `gordita-pintar`) y súbele todo el contenido de esta carpeta (arrastrar y soltar en la web de GitHub: `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`).
2. En Vercel: "Add New > Project", elige el repositorio y pulsa Deploy. (O GitHub Pages: Settings > Pages > rama main.)
3. En el iPad: Safari > Compartir > "Añadir a pantalla de inicio".

Si lo subes dentro de la misma web que Gordita: Juegos, como carpeta `pintar/`, compartirá los ajustes de voz.

Para actualizar: sustituye `index.html` y cambia el número de VERSION en `sw.js`.
La foto del dibujo: el botón de la cámara abre "Compartir" (iPad: Guardar imagen) o la descarga.

Borrar dibujos guardados: en el menú, mantén pulsada (casi 1 segundo) la miniatura del dibujo en la tira "mis dibujos" y confirma. Se borra para siempre.
La versión se ve flojita en la esquina inferior izquierda.
