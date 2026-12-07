# Hotel Boutique Castillo del Mar — Landing Page
El Quisco · Costanera Sur 302

Landing estática, moderna, elegante, minimalista y enfocada en conversión.
Sin build, sin React, sin dependencias. Solo HTML + CSS + JS.

## Cómo usar
1. Abre `index.html` en el navegador para previsualizar.
2. Para publicar en Vercel:
   - Sube esta carpeta completa a GitHub (o arrástrala en vercel.com → New Project → Import)
   - Framework: **Other / Static** — no hay comando de build.
   - O desde VS Code con Kilo Code / terminal:
     ```
     npm i -g vercel
     vercel
     ```
3. Para publicar en WordPress: crea una página nueva y pega el contenido de `index.html`, sube la carpeta `assets/` a Medios y ajusta las rutas `assets/...` si es necesario.

## Archivos
- `index.html` — toda la landing (estructura, estilos y JS del formulario)
- `assets/` — 4 fotos reales usadas en la landing
  - `fachada-castillo.jpg` — fachada de piedra
  - `salon-vista-mar.jpg` — salón con vista al mar
  - `habitacion-vista-mar.jpg` — habitación con balcón
  - `atardecer-el-quisco.jpg` — atardecer en El Quisco
- `vercel.json` — config para deploy estático

## Conversión
- Formulario de reserva → abre WhatsApp a +56 9 7240 6427 con mensaje prellenado (fechas, huéspedes, habitación).
- Botones "Consultar esta habitación" preseleccionan la habitación en el formulario.
- Botón flotante de WhatsApp siempre visible.
- Teléfono clicable: tel:+56972406427

## Datos
Dirección, teléfono, habitaciones, servicios, normas y valoraciones desde fuentes públicas de reserva y sitio oficial castillodelmar.jimdosite.com.
Precios "desde $64 USD / noche aprox." — confirmar precio final directo con el hotel.
Fotos: referenciales publicadas en plataformas de reserva del hotel.
