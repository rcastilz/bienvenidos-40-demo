# Multimedia del Hero y Sitio (`public/media/`)

Coloca aquí los archivos reales cuando estén listos (el sitio los detectará automáticamente):

1. **Animación inicial de Carolina descorchando champagne (Video IA Image-to-Video):**
   - `hero-carolina-poster.webp` (primer cuadro estático, `< 120 KB`)
   - `hero-carolina.webm` (VP9 sin audio, ideal `< 1.8 MB`)
   - `hero-carolina.mp4` (H.264 sin audio para iOS Safari, ideal `< 2.2 MB`)
   - Si el descorche ocurre en un segundo distinto a `1.15s`, ajusta `corkBurstTimestampSec` en `src/config/event.ts`.

2. **Música de fondo:**
   - `bg-music.mp3` (se reproduce solo al presionar el botón de música).

3. **Fotos reales del lodge (opcional):**
   - `lodge-parcela.jpg`, `lodge-piscina.jpg`, `lodge-cabanas.jpg`, `lodge-asado.jpg`.
