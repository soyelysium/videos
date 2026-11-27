# videos

MP4 finales de los canales de Ely, para que Metricool los publique por enlace directo.
Los videos NO van en el código del repo: van en **Releases** (hasta 2 GB por archivo, sin límite total).

| Release (tag) | Contenido |
|---|---|
| `irh-es` | It Really Happened — español |
| `irh-en` | It Really Happened — inglés |
| `eliseo-rewind` | Eliseo Rewind |

Nombre del archivo: `NNN-titulo-ES.mp4` / `NNN-titulo-EN.mp4` (sin espacios: GitHub cambia los espacios por puntos).
Enlace para Metricool: `https://github.com/soyelysium/videos/releases/download/<tag>/<archivo>`

Subir (desde cualquier chat, el proxy pone la autenticación):
```
GH_TOKEN= gh release upload irh-en "005-the-key-in-his-pocket-EN.mp4" -R soyelysium/videos
```
