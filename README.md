# Zambrano Service

Sitio web + panel del equipo para Hernán Zambrano, mecánico de motos a domicilio.

## Estructura
- `index.html` — página pública: portada cinemática, moto que se desarma por servicios, contadores,
  antes/después, trabajos, sobre Hernán, consulta de carnet por placa y agendar por WhatsApp.
- `admin/index.html` — panel del equipo: servicios, carnet con QR, agenda, caja y marketing.

## Pendiente antes de entregar
- Fotos reales, historia de Hernán, cifras y sectores (hoy son de ejemplo, marcados como tal).
- Conectar a Supabase: login del equipo en `/admin`, carnet por placa y citas desde la web.
  Sin eso, el panel guarda los datos solo en el navegador del celular.

## Publicar en Netlify
Conectar este repo → sin comando de build → carpeta de publicación: `/`.
