# Web oficial de SERVITEK Servicios Informáticos (servitek.es)

Web estática lista para publicar en GitHub Pages bajo `https://servitek.es/` con:
- Logotipo oficial de SERVITEK en versión clara (`assets/logo-servitek-light.png`), oscura (`assets/logo-servitek-dark.png`) y favicon (`assets/favicon.png`).
- Cambio automático de tema según la hora local del visitante: **modo claro de día (07:00–19:59)** y **modo oscuro de noche (20:00–06:59)**, con botón manual en la cabecera para alternar en cualquier momento.
- Contacto actualizado: `serviciotecnico@servitek.es`, móvil/WhatsApp `615 86 26 22` y fijo `868 96 10 17`.
- SEO técnico: `<link rel="canonical" href="https://servitek.es/" />`, `CNAME`, `sitemap.xml`, `robots.txt` y datos estructurados `Schema.org`.

## Publicación rápida en GitHub Pages
1. Crea un repositorio aparte (ej. `liver20/servitek-web`) y sube el contenido de `servitek-web/` a la rama `main`.
2. En **Settings → Pages**: `Deploy from a branch` → `main` / `/(root)` → activa **Enforce HTTPS**.
3. En **DonDominio**: borra la redirección 301 antigua a Framer y configura en **Zona DNS** (manteniendo intactos los registros de otros subdominios que ya tengas):
   - 4 registros `A` en `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` `www` → `liver20.github.io`
