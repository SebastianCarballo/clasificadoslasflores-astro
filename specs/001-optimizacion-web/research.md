# Research: Optimización de calidad y rendimiento web

**Date**: 2026-12-05

## Existing Project Baseline (before implementation)

- `astro.config.mjs` configura `output: 'server'` y el adaptador Node standalone.
- El contacto se valida en el servidor; el contenido de negocios, categorías y planes
  continúa en Content Collections.
- `pnpm check`: 48 archivos Astro, 0 errores, 0 warnings y 0 hints.
- `pnpm design:lint`: 0 errores y 0 warnings.
- `pnpm smoke`: pasa; HTML de inicio medido en 82.025 bytes frente al presupuesto de
  88.000 bytes.
- Playwright: 21 de 25 pruebas pasan. Los cuatro fallos observados son aserciones
  incompatibles con la experiencia actual:
  - `home.spec.ts` y `mobile.spec.ts` buscan “Todo Las Flores”; el H1 actual es
    “Lo que necesitás, más cerca.”
  - `home.spec.ts` cuenta la frase “negocios publicados” sin limitarla a la sección
    de estadísticas, aunque aparece también en la tarjeta flotante del hero.
  - `ficha.spec.ts` espera “Publicar gratis” en un slot configurado para ofrecer el
    plan Plata; el CTA actual es “Elegir plata”.
- `scripts/smoke.mjs` declara `BUDGETS.cssBytes` en 70.000 bytes, pero no lo consulta
  en ninguna aserción.
- `README.md` describe correctamente la salida server en la introducción y luego
  afirma “SSG 100%”; esa afirmación contradice la configuración actual.

## Decisions

### Servir estáticos en Vercel con una función puntual

**Decision**: compilar las páginas y `/bot-index.json` como archivos estáticos; usar
`api/contact.ts` como única función Vercel y configurar su caché del índice en
`vercel.json`. Eliminar el adaptador Node y no instalar el adaptador Astro de Vercel.

**Rationale**: el contenido público se resuelve en build y no necesita un proceso
Node persistente. El endpoint de contacto usa APIs Web estándar y puede ejecutarse
como función independiente, sin cargar el runtime SSR de Astro.

**Trade-off**: el rate limit existente es un mapa en memoria por instancia de función;
no comparte contadores entre instancias Vercel. Un límite global requeriría un almacén
compartido como Redis/KV y su configuración operativa.

### Mantener los recorridos y corregir las pruebas

**Decision**: actualizar selectores y expectativas para validar los textos, regiones
y destinos que el sitio ofrece actualmente.

**Rationale**: no hay evidencia de que el H1 o el CTA del plan Plata sean defectos;
las aserciones existentes están desactualizadas o no delimitan su ámbito.

**Alternatives considered**: cambiar la interfaz para coincidir con las pruebas.
Rechazada porque cambiaría copy/CTA sin una necesidad de producto validada.

### Aplicar ambos límites de tamaño

**Decision**: medir todos los CSS emitidos en la compilación con el umbral ya declarado
de 70.000 bytes.

**Rationale**: evita introducir un nuevo umbral arbitrario y hace efectivo el contrato
existente del smoke test.

### Medir rendimiento de laboratorio

**Decision**: usar Lighthouse CI como auditoría local repetible para LCP y CLS,
registrar rutas y configuración, y validar objetivos de 2,5 s y 0,1 respectivamente.

**Rationale**: el repositorio no muestra configuración de métricas de campo. La
dependencia se limita a desarrollo y no se debe presentar una medición local como
experiencia real de todos los usuarios.

### Ampliar accesibilidad

**Decision**: añadir una auditoría automatizada a las cuatro páginas críticas y
documentar una comprobación manual de teclado.

**Rationale**: las pruebas actuales verifican estructura básica, pero no detectan una
amplia variedad de problemas de contraste, nombre accesible o relaciones ARIA.

## Alternatives Rejected

- Introducir telemetría de usuarios reales: fuera de alcance y requeriría decisiones
  adicionales de privacidad, consentimiento y retención.
- Cambiar de framework o instalar dependencias de producción para medir calidad:
  innecesario para estos objetivos.
