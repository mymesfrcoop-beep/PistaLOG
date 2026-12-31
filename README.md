# PistaLog - Diario de Espada

Aplicación web progresiva (PWA) optimizada para **iPhone (Safari)** para registrar entrenamientos, valorar sensaciones, hacer *scouting* de rivales y controlar material de esgrima (espada).

## Archivos incluidos
- `index.html`: Aplicación completa (HTML, CSS y JS) con soporte para Safe Area (notch/Dynamic Island) y modo standalone de iOS.
- `manifest.json`: Configuración de la PWA (nombre, colores e iconos).
- `sw.js`: Service Worker para que la app funcione sin conexión en la pista.
- `apple-touch-icon.png` (180×180): Icono para pantalla de inicio de iPhone.
- `icon-192.png` y `icon-512.png`: Iconos PWA estándar.

## Cómo subirla a GitHub Pages (gratis, con HTTPS)
1. Crea un repositorio nuevo en GitHub (por ejemplo, `pistalog`).
2. Sube **todos estos archivos** a la raíz del repositorio (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`).
3. Ve a **Settings > Pages**.
4. En **Build and deployment > Branch**, elige `main` y `/ (root)` y pulsa **Save**.
5. Espera 1–2 minutos y abre la URL `https://TU-USUARIO.github.io/pistalog/` desde **Safari** en tu iPhone.
6. En Safari, pulsa **Compartir → Añadir a pantalla de inicio**.
