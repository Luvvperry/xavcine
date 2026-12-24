# XavCine v3

Sitio de streaming estilo Netflix, estático (HTML, CSS y JavaScript puros, sin build y sin backend). Interfaz 100 % en español neutro, mobile-first.

## Contenido

- **1.205 películas y series clásicas en dominio público**, servidas desde Internet Archive (archive.org) con reproductor de video nativo (`<video>`), con retomar donde quedé y botones −10 s / +10 s. Años 1903–2015; 411 títulos de cine latino (México, Argentina, Brasil, Chile, Colombia, Perú, Cuba, Venezuela, España y más).
- **Cine latino mudo** (Argentina y México, anteriores a 1930): 13 títulos verificados en el Archive.
- **Cine de Oro en YouTube**: 8 películas clásicas mexicanas con embed oficial verificado por oEmbed, más una transmisión 24/7 en vivo.
- **En vivo: 90 canales abiertos de América Latina** (19 países, 8 categorías) de iptv-org, con CORS abierto: se reproducen **dentro del sitio** con hls.js. Si un canal falla, el reproductor muestra el error en español y ofrece abrir el stream directo. Filtros por país y categoría, con carga progresiva.
- **Pluto TV como opción secundaria**: sus 10 canales quedan en una sección aparte al final de En vivo y en Dónde ver; nunca son el destaque. No se reproducen dentro del sitio (el CORS de Pluto TV lo impide): el botón «Ver en Pluto TV» abre el deep link oficial `pluto.tv/latam/live-tv/<slug>` en una pestaña nueva, gratis y sin registro.
- **Dónde ver**: ViX, Canela TV, Tubi, Plex y Pluto TV (secundario) como tarjetas con enlace oficial (modelo JustWatch). Solo enlaces, nunca embed ni streams extraídos.
- **Mi lista**: favoritos guardados solo en el dispositivo (localStorage).
- **Sorpresa**: abre un título aleatorio.
- **Top 10**, filas por género con «Ver más», búsqueda con debounce y filtros por género/año/tipo/fuente. Con 1.205 títulos, las filas cargan 12 títulos por vez y los resultados de búsqueda/filtros cargan 24 por vez («Cargar más»).

## Estructura

```
xavcine/
├── index.html        # Toda la aplicación (HTML + CSS + JS)
├── catalogo.json     # Catálogo completo (1.205 títulos, en_vivo, en_vivo_pluto, youtube_en_vivo, donde_ver)
├── README.md         # Este archivo
└── notes/            # Investigación y notas de verificación
```

## Cómo probar en local

```bash
cd ~/workspace/xavcine
python3 -m http.server 8000
```

Luego abre en el navegador: **http://localhost:8000**

> No abras `index.html` directamente con doble clic (`file://`): el catálogo se carga con `fetch('catalogo.json')` y eso solo funciona desde un servidor HTTP.

Para verificar que los videos del catálogo responden:

```bash
curl -sIL -o /dev/null -w "%{http_code}\n" "https://archive.org/download/NightOfTheLivingDead-MPEG/NightOfTheLivingDead_512kb.mp4"
```

## Cómo publicar (paso a paso)

1. Crea un repositorio en GitHub y sube el contenido de esta carpeta.
2. En [Render](https://render.com) crea un **Static Site** conectado a ese repositorio (o usa GitHub Pages / Netlify, el sitio es estático y funciona en cualquiera).
3. Configura la rama principal y deja la carpeta raíz como directorio de publicación. No hay comando de build.
4. Abre el dominio publicado y prueba: hero, búsqueda, un título de cada fila, el reproductor (reproducir, −10 s / +10 s, continuar donde quedé), la sección En vivo (un canal iptv-org en el reproductor interno) y Dónde ver.

## Notas

- No hay claves de API ni backend. Todo el estado (Mi lista, progreso de reproducción, historial) vive en el navegador del visitante.
- Los títulos de archive.org son obras en dominio público según la legislación de los Estados Unidos (publicadas antes de 1930, o con licencia de dominio público registrada en el Archive); la expansión v3 aplicó además un corte en 1977 y una blocklist de títulos famosos aún con derechos, con 10 excepciones de licencia libre documentadas. El pie de página lo explica. Ver `notes/expansion-verificacion.md`.
- La guía «ahora / después» de Pluto TV es una foto del momento en que se generó el catálogo (`epg_actualizado_em` en `catalogo.json`): hay que regenerarla periódicamente desde la API de Pluto TV. Ver `notes/verificacion-v2.md`.
- Los streams en vivo son de terceros (iptv-org) y pueden dejar de funcionar: las URLs cambian con frecuencia. Se recomienda re-verificar la grade periódicamente. Ver `notes/iptv-verificacion.md`.
- Si un video de archive.org falla, el reproductor muestra un aviso y el progreso se guarda localmente para retomar después.
- Reproductor en vivo con hls.js 1.5.13 (CDN jsDelivr, licencia Apache-2.0). En Safari/iOS se usa el HLS nativo del navegador.
- `catalogo.json` pesa ~0,76 MB; la página carga el catálogo completo en un solo `fetch` y pagina la vista (12 por fila, 24 por búsqueda, 30 por canales en vivo).
