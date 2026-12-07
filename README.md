# Web NET360 LATAM (net360latam.com)

Sitio estático: un solo `index.html`, sin compilación ni dependencias de servidor.

## Estructura
- `index.html`: página completa (secciones, promo Black Week, formulario, popup de privacidad y política).
- `assets/hark.css`, `assets/hark.js`: estilos y scripts base.
- `img/`: logo y fotografías (`s-*.png`).
- Fuente Poppins desde Google Fonts. El mapa es un iframe de Google Maps.

## Cómo publicar
1. Respaldar el sitio actual de net360latam.com (hoy es una SPA en React).
2. Subir el contenido de este repositorio a la raíz pública del hosting (`public_html/` o equivalente), manteniendo las carpetas `assets/` e `img/`.
3. Probar en escritorio y móvil, en una ventana de incógnito.

## Pendiente antes de salir a producción
- ~~Popup de privacidad~~ (7-12-2026): recuerda la aceptación en `localStorage` (`net360_privacidad_v1`) y ofrece "Rechazar y seguir navegando" (se guarda en `sessionStorage`); el formulario solo envía si se aceptó.
- **Formulario de contacto:** hoy no envía datos. Conectarlo a un endpoint (por ejemplo PHP mail o un formulario del servidor) que llegue a contacto@net360latam.com.
- **Casos de clientes:** sección retirada el 7-12-2026 (eran ejemplos). Volver a agregarla solo con casos reales.
- **Redes sociales:** los enlaces a LinkedIn, Facebook e Instagram van a las portadas genéricas. Hay que poner los perfiles reales de NET360.
- **Black Week:** sección retirada el 7-12-2026 (promo terminó el 30-11-2026).
- **Imágenes:** pesan entre 1,2 y 1,6 MB. Se recomienda convertirlas a WebP o JPG optimizado.
- **SEO:** agregar las etiquetas og: y un favicon.

## Formulario "Agendar demo" (26-11-2026)
- El formulario envía por `fetch` a `contacto.php` (en la raíz), que manda cada solicitud a **contacto@net360latam.com** con Reply-To del cliente.
- Requiere hosting con **PHP y mail() habilitado** (DonWeb/Ferozo sirve). En un hosting solo estático (Netlify, GitHub Pages) no funciona: habría que cambiar a Netlify Forms u otro servicio.
- Remitente: `web@net360latam.com` (cambiar en `contacto.php` si el hosting exige otra casilla). Revisar SPF del dominio para que no caiga en spam.
- Antispam: campo oculto `sitio` (honeypot). Probar con un envío real después de publicar.
