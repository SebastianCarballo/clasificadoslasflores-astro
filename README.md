# Clasificados Las Flores — Astro

Directorio local de Las Flores (Buenos Aires). Astro 5 + Tailwind 4 + TypeScript strict.

Las páginas públicas basadas en contenido local se pre-renderizan durante el build y
Vercel las sirve como archivos estáticos. Solo `api/contact.ts` necesita una función
bajo demanda; `/bot-index.json` se genera en build y Vercel le asigna caché de una hora
desde `vercel.json`. No hace falta mantener un servidor Node activo. Desplegá conectando el repositorio a
Vercel; su integración detecta Astro y compila el sitio.

## Arquitectura

```
src/
  types.ts              # Business, Category, Plan (+ CategorySlug, PlanTier)
  content.config.ts     # Schemas zod: businesses, categories, plans
  content/
    businesses/*.json   # 1 archivo = 1 ficha (agregar negocio = agregar archivo)
    categories/*.json
    plans/*.json
  data/                 # Capa de acceso async sobre getCollection()
  utils/site.ts         # SEO, Schema.org, WhatsApp, formato ARS
  layouts/BaseLayout.astro  # SEO, OG, fonts self-hosted, header/footer
  components/           # Header, Footer, CategoryGrid, BusinessCard (<Image>), PlanCard, SectionHeading
  pages/
    index.astro         # Home: hero + buscador, categorías, Oro, recientes, planes
    directorio.astro    # Búsqueda 100% cliente con índice + normalización de acentos
    comercio/[slug].astro   # Ficha SEO con LocalBusiness+geo+BreadcrumbList, mapa OSM, WhatsApp
    categoria/[slug].astro
    planes.astro / publicar.astro / contacto.astro / nosotros.astro / 404.astro
    bot-index.json.ts  # Índice prerenderizado; caché Vercel de una hora
    sitemap.xml.ts      # Prerenderizado desde collections durante el build
api/contact.ts         # Función Vercel: validación, honeypot y rate limit básico
vercel.json            # Cache de una hora para /bot-index.json
scripts/smoke.mjs       # 30+ smoke tests + budgets (cero dependencias)
mcp-server/             # MCP server (stdio): buscar_negocios, ver_negocio, listar_categorias, ver_planes
.opencode/agent/asistente-clasificados.md  # Agente del negocio (usa el MCP)
opencode.json           # Registra el MCP en opencode (reiniciar sesión para activar)
public/robots.txt, favicon.svg, og-cover.png y og-cover.svg
```

## Agente + bot + WhatsApp

- **MCP server:** `mcp-server/server.mjs` lee `src/content/*.json` y expone 4 tools.
  Probar: `cd mcp-server && pnpm install && node test.mjs`.
- **Agente:** `.opencode/agent/asistente-clasificados.md` — responde como el negocio
  (voseo, ranking por plan, derivación a WhatsApp). Requiere reiniciar opencode.
- **Bot web:** `src/components/Asistente.astro` (en todas las páginas vía `BaseLayout`).
  Sin IA externa ni costo: busca en `/bot-index.json` (se pide solo al abrir y se
  cachea por una hora), explica planes con precios, recomienda Oro primero y deriva a
  WhatsApp con mensaje prediseñado. Eventos: `bot_open`, `bot_pregunta`.
```

## Buenas prácticas aplicadas

- **Rendimiento:** páginas públicas e índice del asistente pre-renderizados; solo el
  contacto requiere una función Vercel bajo demanda. JavaScript de interacción acotado
  y carga de imágenes lazy + async decode.
- **SEO local:** canonical, OG/Twitter, sitemap, robots, breadcrumb, JSON-LD `LocalBusiness` por ficha y `WebSite+SearchAction` en home.
- **Accesibilidad:** skip-link, landmarks, labels, `aria-current`, focos visibles, contraste.
- **Mobile-first + responsive**, cards con jerarquía Oro > Plata > Bronce > Gratis.
- **CRO WhatsApp:** mensaje prediseñado `wa.me` en cada ficha con plan habilitado.
- **Contacto:** validación compartida en cliente y servidor, límites de longitud, honeypot,
  comprobación de origen y rate limit básico por instancia antes de abrir WhatsApp.
- **TypeScript strict** con alias `@/*`.
- **Imágenes:** vendorizadas en `src/assets/negocios` (fuente HD) + `astro:assets`
  (responsive webp + fallback jpg, metadata tipada, cero CLS). Re-vendorizar:
  `node scripts/vendor-images.mjs`.

El MCP server es una herramienta independiente para OpenCode, no un proceso necesario
para servir la web. No lo ejecutes junto al servidor de producción salvo que lo uses
explícitamente.

## Comandos

```bash
pnpm install
pnpm dev         # Vercel local, sitio + función: http://localhost:4322
pnpm dev:astro   # solo frontend Astro
pnpm build       # dist/
pnpm preview
pnpm check       # tipos (0 errores exigido)
pnpm smoke       # build + preview + 30+ asserts + budgets
pnpm test:e2e    # build + suite Playwright (25 tests, Chromium)
pnpm verify      # check + smoke
pnpm verify:full # verify + e2e
pnpm design:lint # valida tokens y contraste WCAG de DESIGN.md
pnpm design:export # exporta tokens al formato @theme de Tailwind 4
```

`pnpm dev` prueba el sitio y la función Vercel localmente. `pnpm dev:astro` y
`pnpm preview` sirven solo el frontend estático.

## Librerías (solo las que pagan su peso)

- **Reveals con IntersectionObserver propio + CSS** (cero deps, con fallbacks
  sin-JS y sin-IO: el contenido nunca queda oculto).
- **@formkit/auto-animate** — FLIP al filtrar el directorio (solo esa página).
- Rechazadas con criterio: motion (55 KB por un reveal que el IO nativo resuelve),
  shadcn/daisyUI (runtime React + pelean con el design system), swiper (el
  scroll-snap nativo ya gana), pagefind (rompería el ranking por plan), lenis
  (riesgo de accesibilidad).

## Sistema visual

`DESIGN.md` es la fuente de verdad visual para agentes de código y futuras
iteraciones del sitio. Define colores, tipografías, espaciado, radios,
componentes y reglas de uso alineadas con `src/styles/global.css`.

Después de cambiar la identidad visual, ejecutá `pnpm design:lint` para detectar
referencias rotas, contraste insuficiente y tokens huérfanos. La exportación
`pnpm design:export` permite revisar el equivalente de tokens en CSS `@theme`
de Tailwind 4.

## Siguiente paso

Conectar `src/data/*` a un CMS (Sanity/Strapi/Supabase) o a Content Collections y agregar `astro:assets` + View Transitions.
# clasificadoslasflores-astro
