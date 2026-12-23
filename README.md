# Wrestling Images

Base de imágenes de Wrestling Book. Por ahora solo contiene luchadores y logos (stables, PLEs y shows) de WWE.

| Carpeta | Contenido |
| --- | --- |
| `WWE/Roster/Active` | Luchadores actuales |
| `WWE/Roster/Legends` | Leyendas y versiones clásicas |
| `WWE/Roster/Managers` | Mánagers |
| `WWE/General Manager` | General managers |
| `WWE/Stables/Logos` | Logos de stables y equipos, actuales y anteriores |
| `WWE/PLE/Logos` | Logos de PLEs y PPVs, actuales, de NXT y clásicos |
| `WWE/Shows/Logos` | Logos de shows y marcas, actuales y clásicos |

Cada carpeta de personas tiene dos versiones de cada persona, con el mismo nombre de archivo:

- `torso/`: WebP de 480×569, fondo transparente. El mismo encuadre que `wwe-mymg-assets`.
- `full/`: WebP de 800×920, fondo transparente, hasta los muslos y apoyado en el borde inferior.

Los nombres van en minúsculas, sin espacios, acentos ni signos (`codyrhodes.webp`).
`WWE/roster.json` lista cada nombre con su grupo y sus dos rutas.

Los logos son WebP con fondo transparente, recortados al borde y de hasta 800 px por lado.
`WWE/stables.json`, `WWE/ples.json` y `WWE/shows.json` listan su nombre, ruta y medidas.
En PLEs, el archivo sin año (`backlash.webp`) es el logo por defecto y los que llevan año o número son ediciones concretas (`backlash2026.webp`). Lo que falta está en `PENDIENTES.md`.

Las fotos y marcas pertenecen a sus dueños (WWE y otros). Proyecto personal sin fines de lucro.
