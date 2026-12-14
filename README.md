# Zambrano Service – App del taller

App web (un solo `index.html`) para Hernán Zambrano, mecánico de motos a domicilio.

- **Hoy:** citas del día y recordatorios de cambio de aceite por WhatsApp.
- **Motos:** carnet digital de cada moto con QR, sellos de fidelidad e historial.
- **Agenda:** citas agrupadas por día y sector.
- **Caja:** ingresos, repuestos, gastos y ganancia del mes.
- **Marketing:** imágenes antes/después para estados, clientes dormidos, mensajes listos.

## Datos
Fuera de claude.ai los datos se guardan en el navegador (localStorage) del celular donde se use.
Para la versión final se puede conectar a Supabase y así no perder nada si cambia de celular.

## Publicar en Netlify
Conectar este repo en Netlify → sin comando de build → carpeta de publicación: `/`.
