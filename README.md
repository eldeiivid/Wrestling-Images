# Wrestling Images

Base de imágenes de Wrestling Book. Por ahora solo contiene luchadores y logos de stables de WWE.

| Carpeta | Contenido |
| --- | --- |
| `WWE/Roster/Active` | Luchadores actuales |
| `WWE/Roster/Legends` | Leyendas y versiones clásicas |
| `WWE/Roster/Managers` | Mánagers |
| `WWE/General Manager` | General managers |
| `WWE/Stables/Logos` | Logos de stables y equipos, actuales y anteriores |

Cada carpeta de personas tiene dos versiones de cada persona, con el mismo nombre de archivo:

- `torso/`: WebP de 480×569, fondo transparente. El mismo encuadre que `wwe-mymg-assets`.
- `full/`: WebP de 800×920, fondo transparente, hasta los muslos y apoyado en el borde inferior.

Los nombres van en minúsculas, sin espacios, acentos ni signos (`codyrhodes.webp`).
`WWE/roster.json` lista cada nombre con su grupo y sus dos rutas.

Los logos son WebP con fondo transparente, recortados al borde y de hasta 800 px por lado.
`WWE/stables.json` lista su nombre, ruta y medidas. Lo que falta está en `PENDIENTES.md`.

Las fotos y marcas pertenecen a sus dueños (WWE y otros). Proyecto personal sin fines de lucro.
