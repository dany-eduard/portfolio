# Daniel Eduardo Almagro - Portfolio

Portafolio personal desarrollado con **Astro 5**, **React 19** y **Tailwind CSS 3**. Diseño "Architectural Noir" con estética minimalista, alto contraste y enfoque en ingeniería de software.

## Requisitos previos

- **Node.js** >= 18.0.0
- **npm** >= 9.0.0

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/portfolio.git
cd portfolio

# Instalar dependencias
npm install
```

## Variables de entorno

Crea un archivo `.env` en la raíz del proyecto (ya existe un `.env.example` como plantilla):

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `SITE_URL` | URL del sitio web | `https://danyeduard.com` |
| `SITE_TITLE` | Título del sitio para SEO | `Daniel Eduardo Almagro \| Full Stack Developer` |
| `SITE_DESCRIPTION` | Descripción del sitio para SEO | `Full Stack Developer especializado en aplicaciones web escalables...` |
| `CONTACT_EMAIL` | Correo electrónico de contacto | `hola@danielalmagro.com` |
| `CALENDLY_URL` | URL de perfil de Calendly | `https://calendly.com/danielalmagro` |
| `GITHUB_URL` | URL del perfil de GitHub | `https://github.com/danielalmagro` |
| `LINKEDIN_URL` | URL del perfil de LinkedIn | `https://linkedin.com/in/danielalmagro` |
| `TWITTER_URL` | URL del perfil de X (Twitter) | `https://twitter.com/danielalmagro` |
| `PROJECT_AI_FIT_COUNTER_DEMO` | URL demo del proyecto AI Fit Counter | `https://ai-fit-counter.danielalmagro.com` |
| `PROJECT_AI_FIT_COUNTER_GITHUB` | URL del repositorio AI Fit Counter | `https://github.com/danielalmagro/ai-fit-counter` |
| `PROJECT_GET_MENUS_DOCS` | URL de documentación de Get Menus API | `https://get-menus-api.danielalmagro.com/docs` |
| `PROJECT_GET_MENUS_GITHUB` | URL del repositorio Get Menus API | `https://github.com/danielalmagro/get-menus-api` |
| `PROJECT_FPB_CLI_GITHUB` | URL del repositorio FPB CLI | `https://github.com/danielalmagro/fpb-cli` |
| `CV_DOWNLOAD_URL` | Ruta o URL para descargar el CV | `/cv-daniel-almagro.pdf` |

## Comandos

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build` | Genera el build de producción en `dist/` |
| `npm run preview` | Vista previa del build de producción |

## Estructura del proyecto

```
portfolio/
├── public/                     # Archivos estáticos (favicon, CV, etc.)
│   └── favicon.svg
├── src/
│   ├── components/             # Componentes Astro por sección
│   │   ├── Navbar.astro        # Barra de navegación fija
│   │   ├── Hero.astro          # Sección principal con métricas
│   │   ├── TechStack.astro     # Carrusel de tecnologías
│   │   ├── About.astro         # Trayectoria y timeline
│   │   ├── Services.astro      # Tarjetas de servicios
│   │   ├── Projects.astro      # Proyectos destacados
│   │   ├── Testimonials.astro  # Testimonios
│   │   ├── CTA.astro           # Llamada a la acción final
│   │   └── Footer.astro        # Pie de página
│   ├── layouts/
│   │   └── BaseLayout.astro    # Layout base con SEO y meta tags
│   ├── pages/
│   │   ├── index.astro         # Página principal
│   │   ├── 404.astro           # Página de error
│   │   └── sitemap.xml.ts      # Sitemap dinámico
│   └── styles/
│       └── global.css          # Estilos globales y Tailwind
├── .env                        # Variables de entorno (no commitear)
├── .env.example                # Plantilla de variables de entorno
├── astro.config.mjs            # Configuración de Astro
├── tailwind.config.mjs         # Configuración de Tailwind con design tokens
├── package.json
└── tsconfig.json
```

## SEO

El proyecto incluye optimización completa para motores de búsqueda:

- **Meta tags** - title, description, robots, canonical URL
- **Open Graph** - tipo, URL, título, descripción, imagen, locale
- **Twitter Card** - summary_large_image con metadatos completos
- **JSON-LD** - Structured Data schema.org (Person) con habilidades, contacto y redes sociales
- **Sitemap XML** - Generado automáticamente en `/sitemap.xml`
- **HTML comprimido** - Compresión habilitada en Astro
- **Imágenes lazy loading** - Atributo `loading="lazy"` en imágenes below the fold
- **Semantic HTML** - Estructura correcta con `<header>`, `<main>`, `<section>`, `<footer>`

## Despliegue

### Vercel (Recomendado)

1. Conecta el repositorio a Vercel
2. Vercel detecta Astro automáticamente
3. Configura las variables de entorno en el dashboard de Vercel
4. Despliegue automático en cada push a `main`

### Netlify

1. Conecta el repositorio a Netlify
2. Build command: `npm run build`
3. Publish directory: `dist`
4. Configura las variables de entorno en el dashboard de Netlify

### Cloudflare Pages

1. Conecta el repositorio a Cloudflare Pages
2. Build command: `npm run build`
3. Build output directory: `dist`
4. Configura las variables de entorno en el dashboard de Cloudflare

## Tecnologías

- **Astro 5** - Framework estático con Islands Architecture
- **React 19** - Para componentes interactivos
- **Tailwind CSS 3** - Utility-first CSS con design tokens personalizados
- **TypeScript** - Tipado estricto

## Licencia

Este proyecto es un portafolio personal. Los derechos de contenido pertenecen a Daniel Eduardo Almagro.
