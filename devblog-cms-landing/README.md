# Vinilo CMS — Landing page

Página de presentación del panel de escritura (CMS) del dev-blog: qué hace, cómo funciona y los enlaces a todos los sitios del proyecto.

Es un sitio estático (HTML + CSS + un poco de JavaScript).

## Antes de subirla

Abre `public/config.js` y cambia cada `TU-...` por la dirección real de tus proyectos en Vercel. Los botones y la sección "Enlaces del proyecto" se llenan solos con esos datos.

Si pones la dirección de la API de métricas, la landing también cuenta sus visitas (sitio `cms-landing`).

## Correr en local

```powershell
npm run dev   # http://localhost:4300
```

## Desplegar en Vercel

Sube la carpeta a un repo de GitHub, impórtalo en Vercel y pulsa **Deploy**. No necesita variables.
