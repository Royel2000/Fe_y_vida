# Fundación Fe y Vida

Sitio web de la Fundación Fe y Vida — **Fe en Cristo, vida para el mundo**.
Construido con **Astro 7**, **Tailwind CSS 4** y desplegable en **Vercel**.

## Comandos

```bash
npm install        # instalar dependencias
npm run dev        # localhost:4321
npm run build      # generar ./dist/
npm run preview    # previsualizar build
npm run check      # validar tipos y componentes Astro
```

## Estructura

```
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── images/og-image.jpg
└── src/
    ├── assets/
    │   ├── global.css      # Tailwind 4 + tema, contenedor, secciones y marquee
    │   ├── images/         # hero, programas, historia, proyectos y equipo (JPEG fuente)
    │   └── originals/      # AVIF originales (no se publican)
    ├── data/site.ts        # contenido editable: navegación, valores, programas, pasos, equipo, stats, historia, proyectos y FAQs
    ├── layouts/Layout.astro
    ├── components/
    │   ├── Navbar.astro
    │   ├── Hero.astro       # hero editorial + marquee de valores
    │   ├── About.astro      # misión, visión y enfoque
    │   ├── Programs.astro   # alimento, educación, desastres
    │   ├── Project.astro    # próximo proyecto / brigada
    │   ├── History.astro    # historia y trayectoria de la fundación
    │   ├── UpcomingProjects.astro
    │   ├── Team.astro
    │   ├── FAQ.astro        # acordeón nativo con <details>
    │   ├── Contact.astro
    │   ├── DonationOptions.astro
    │   ├── Donate.astro
    │   ├── PageHeader.astro
    │   ├── PageCTA.astro
    │   ├── Footer.astro     # columnas + wordmark grande
    │   └── SectionHeading.astro
    └── pages/
        ├── index.astro      # inicio
        ├── nosotros.astro
        ├── programas.astro
        ├── proyectos.astro
        ├── equipo.astro
        ├── contacto.astro
        └── donar.astro
```

## Sistema de diseño

Organización inspirada en Makers y tipografías del sitio original:
**Playfair Display** para títulos y **Montserrat** para texto (auto-hospedadas
con Fontsource). Contenedor máximo de **1360px**, etiquetas de sección con
numeración, espaciado consistente y componentes con bordes y radios suaves.

- `.container-page` — ancho máximo y padding lateral `clamp(1.5rem, 5vw, 5rem)`
  para que el contenido nunca toque los bordes en móvil, tablet o escritorio
- `.section-pad` — espaciado vertical `clamp(5rem, 10vw, 9rem)`
- `.eyebrow` — etiquetas superiores en mayúsculas
- `.marquee-track` — animación del marquee (respeta `prefers-reduced-motion`)
- `body` usa `overflow-x: clip` para evitar scroll horizontal

## Personalización rápida

- **Textos, enlaces, equipo y estadísticas:** `src/data/site.ts`
- **Colores y tipografía:** bloque `@theme` en `src/assets/global.css`
  - `olive` = **#295c87** (color principal)
  - `forest` = #12304a · `sand` = #e6eef5 · `cream` = #f8fafc · `ink` = #13232f
- **Imágenes:** todas se importan desde `src/assets/images/` y usan el componente
  `<Image />` de `astro:assets`, que genera versiones optimizadas y `srcset`
  responsive. Los archivos fuente están en **JPEG**:
  - Hero: `src/assets/images/hero.jpg`
  - Programas: `src/assets/images/programs/*.jpg` (se asignan por `icon` en
    `Programs.astro`)
  - Directiva: `src/assets/images/team/*.jpg` (se asignan desde `team` en
    `src/data/site.ts` y se muestran en cards 4:5)
  - Historia: `src/assets/images/history/*.jpg`
  - Proyectos: `src/assets/images/projects/*.jpg`, `sonrisas.png` y `gran-regalo.png`
- **Reemplazar imágenes:** sustituye el `.jpg` manteniendo el nombre. Para las
  tarjetas de programas se recomienda 800×500 o mayor (16:10); el hero, horizontal
  y nítido.
- **Originales:** los AVIF originales están en `src/assets/originals/` y no se
  publican en el deploy.
- **Open Graph:** `public/images/og-image.jpg`.
- **Correo de contacto:** `email` en `src/data/site.ts` (usado en el footer).
- **Donaciones:** la página `/donar` ofrece **WhyDonate** (`donationUrl`) y
  **Zelle** desde Estados Unidos (`zelleUrl`, `donationEmail`). Los botones
  principales de apoyo abren directamente la campaña de WhyDonate. Cambia esas
  variables en `src/data/site.ts` si se usa otra campaña o plataforma.

## Despliegue en Vercel

1. Sube el repositorio a GitHub/GitLab.
2. En Vercel, importa el proyecto (framework **Astro** se detecta automáticamente).
3. Build command: `npm run build` · Output directory: `dist`.
4. Actualiza el dominio y `site` en `astro.config.mjs`; `robots.txt` usa
   `https://feyvidafundacion.org/sitemap-index.xml`.

Ya está incluido `vercel.json` con build, salida e instalación explícitos, y
`.nvmrc` con **Node 22** (Astro 7 requiere Node `>=22.12.0`). Vercel Analytics
está activo mediante `@vercel/analytics`.

Antes de desplegar:

```bash
npm run check   # 0 errores
npm run build   # genera dist/
```

## Próximos pasos sugeridos

- [ ] Formulario de contacto funcional (Formspree, Resend o Vercel Functions)
- [ ] Evaluar pasarela propia (Stripe, PayPal o Conekta) si se quiere integrar el checkout sin salir del sitio
- [ ] Versión en inglés (`/en`) y selector de idioma
- [ ] Open Graph por página
- [ ] Detalle individual por proyecto/brigada
