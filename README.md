# VitalSense — Equipo Jaguar
Sitio informativo estático para GitHub Pages o Vercel. No necesita Node.js, dependencias ni compilación.

## Publicar en GitHub Pages
1. Descomprimir el ZIP.
2. Subir `index.html`, `style.css`, `app.js`, `assets/`, `.nojekyll` y este README a la raíz del repositorio.
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Vercel
Importar el repositorio, elegir Other como framework y dejar sin comando de build. El directorio de salida es la raíz.

## Monitor local
El sitio abre el servidor HTTP del ESP32 en una pestaña nueva usando la IPv4 privada que ingrese el visitante. No incrusta HTTP en HTTPS ni intenta leer datos del ESP32 desde la web pública. El visitante debe estar conectado a INNOVA y la red debe permitir comunicación entre clientes. No se incluyen claves WiFi. No hay historial persistente de pacientes.

## Contenido
Identidad, diagramas, metas y equipo proceden de la presentación Inspirómetro Digital Taller, 26 de noviembre de 2026. Las vistas exterior/interior/futuro usan sus ilustraciones originales. El botón de visor 3D dirige al enlace provisto en la presentación; su disponibilidad externa no fue comprobada. La demostración es simulada, no una medición clínica. La lógica LED corresponde al firmware actual (rojo: soplado/error, amarillo: adquisición, verde: finalización), no al esquema inicial de la presentación. La página distingue las metas de las capacidades actuales.
