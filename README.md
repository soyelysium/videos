# videos

MP4 finales de los canales de Ely, para que Metricool los tome por enlace directo. Repo **público** a propósito (si fuera privado, Metricool no podría descargarlos).

| Carpeta | Contenido |
|---|---|
| `irh-es/` | It Really Happened — español |
| `irh-en/` | It Really Happened — inglés |
| `eliseo-rewind/` | Eliseo Rewind |

- Nombre: `NNN-titulo-ES.mp4` / `NNN-titulo-EN.mp4` (minúsculas, guiones, sin espacios ni tildes), en la carpeta de su canal e idioma.
- **Máximo 100 MB por archivo** (límite de GitHub). Si pesa más, recomprimir en H.264 (`ffmpeg -c:v libx264 -preset slow -crf 20 -c:a aac -b:a 192k -movflags +faststart`) hasta que baje de 95 MB.
- Enlace para Metricool: `https://github.com/soyelysium/videos/raw/main/<carpeta>/<archivo>`
- Releases NO: las sesiones de Claude no pueden crear releases (403).
- Subir: `git pull`, copiar el MP4 a su carpeta, `git add`, `git commit`, `git push` (nunca `--force`).
- Limpieza: cuando un video ya salió en todas las redes, se puede borrar (`git rm`); Metricool guarda su propia copia al programar.
