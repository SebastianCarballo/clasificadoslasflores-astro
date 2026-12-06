# Implementation Plan: Optimización de calidad y rendimiento web

**Branch**: `001-optimizacion-web` | **Date**: 2026-12-05 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-optimizacion-web/spec.md`

## Summary

Reforzar la confianza en los recorridos existentes corrigiendo pruebas E2E
desactualizadas, hacer efectivo el presupuesto CSS declarado, añadir mediciones
reproducibles de rendimiento y ampliar la verificación de accesibilidad. Corregir
también la descripción contradictoria del modo de renderizado en la documentación.
Pre-renderizar durante el build las páginas basadas en contenido local; conservar en
Vercel solo `POST /api/contact` como función y servir `/bot-index.json` estático con
caché de una hora. No se cambia el comportamiento de negocio ni se rediseñan las páginas.

## Technical Context

**Language/Version**: TypeScript, JavaScript y Astro 5; Node.js 20 o posterior para
build y funciones serverless de Vercel.

**Primary Dependencies**: Astro, Tailwind CSS 4 y Playwright existentes. Cualquier
nueva dependencia de auditoría debe limitarse a desarrollo y justificarse.

**Storage**: Sin cambios; los datos actuales continúan en Content Collections y
archivos JSON.

**Testing**: `pnpm check`, `pnpm smoke`, `pnpm exec playwright test` y
`pnpm design:lint`; añadir medición automatizada de accesibilidad y rendimiento.

**Target Platform**: Vercel (sitio estático más una función serverless) y navegadores
modernos, con foco en móvil.

**Project Type**: Sitio Astro estático con una función Vercel independiente para el
endpoint de contacto.

**Performance Goals**: LCP ≤ 2,5 s y CLS ≤ 0,1 en auditoría local reproducible;
HTML de inicio ≤ 88.000 bytes y CSS total ≤ 70.000 bytes.

**Constraints**: Preservar rutas, contenidos, precios, jerarquía de planes y
conversión a WhatsApp. Pre-renderizar las páginas y el índice del asistente; mantener
`POST /api/contact` como función Vercel. Evitar JavaScript de producción y dependencias
de ejecución adicionales para instrumentación de pruebas.

**Scale/Scope**: Cuatro páginas de auditoría: inicio, directorio, ficha y publicación;
sin cambios de datos ni de servicios públicos.

## Constitution Check

- Principios de utilidad local, veracidad comercial, accesibilidad, rendimiento y
  seguridad: **PASS**; el alcance preserva los recorridos y datos actuales.
- Stack y dependencias: **PASS**; se conserva Astro/TypeScript/Tailwind. Herramientas
  nuevas se limitan a desarrollo y requieren justificación.
- Calidad: **PASS**; las pruebas existentes se corrigen por expectativas obsoletas,
  sin eliminar verificaciones de comportamiento.
- Privacidad: **PASS**; no se añade telemetría ni recopilación de datos personales.

## Project Structure

### Documentation (this feature)

```text
specs/001-optimizacion-web/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/requirements.md
└── tasks.md
```

### Source Code (repository root)

```text
src/
├── pages/
│   ├── index.astro
│   ├── directorio.astro
│   ├── publicar.astro
│   └── comercio/[slug].astro
└── components/
    └── SlotPublicitario.astro
scripts/
└── smoke.mjs
tests/e2e/
├── home.spec.ts
├── ficha.spec.ts
├── mobile.spec.ts
└── a11y.spec.ts
```

**Structure Decision**: Mantener el proyecto web único y su organización existente.
Las pruebas nuevas o ajustadas viven junto a la suite Playwright y los chequeos de
presupuesto permanecen en el smoke test actual.

## Design Decisions

- Alinear las pruebas con el contenido y las rutas actuales; no cambiar texto o CTA
  válidos solo para satisfacer aserciones antiguas.
- Enforzar el límite CSS sobre todos los archivos CSS emitidos por la compilación,
  usando bytes sin comprimir para mantener coherencia con el presupuesto HTML actual.
- Usar una auditoría local reproducible para LCP/CLS; los objetivos no representan
  telemetría de campo. Lighthouse CI se limita a desarrollo y se configura con
  `.lighthouserc.cjs`.
- Auditar accesibilidad en páginas críticas y documentar excepciones específicas,
  evitando exclusiones generales.
- No crear contratos ni entidades persistentes nuevos. Las interfaces públicas y los
  modelos permanecen sin cambios.

## Risks

- Las mediciones de laboratorio varían entre máquinas; registrar configuración y usar
  tolerancias estables para que el CI no sea intermitente.
- Las auditorías automatizadas no prueban por sí solas conformidad WCAG completa;
  conservar una validación manual de teclado en los recorridos principales.
- El HTML de inicio actual usa 82.025 bytes frente a un límite de 88.000 bytes, por lo
  que cualquier cambio de contenido debe revisar el margen restante.
