# Quickstart: Verificación de calidad del sitio

## Requisitos

- Node.js 20 o posterior.
- pnpm según `package.json`.
- Dependencias instaladas (`pnpm install`).

## Validación actual

Desde la raíz del repositorio:

```powershell
pnpm check
pnpm smoke
pnpm exec playwright test
pnpm design:lint
pnpm lighthouse:ci
```

Resultados de la línea base del 2026-12-05:

- `pnpm check`: correcto, 0 errores.
- `pnpm smoke`: correcto; el HTML de inicio midió 82.025 bytes, con presupuesto de
  88.000 bytes.
- `pnpm design:lint`: correcto, 0 errores y 0 warnings.
- `pnpm exec playwright test`: 21 pasaron y 4 fallaron por expectativas desactualizadas
  documentadas en [research.md](research.md).

## Validación objetivo tras completar las tareas

- Todos los tests Playwright pasan sin debilitar los recorridos.
- El smoke test falla si el HTML/CSS excede sus presupuestos.
- Las auditorías locales reportan LCP y CLS de inicio, directorio, ficha y publicación.
- La auditoría de accesibilidad no deja violaciones críticas o serias sin documentar.
- `pnpm lighthouse:ci` informa LCP y CLS en las cuatro rutas configuradas.
- Se puede completar búsqueda y publicación usando teclado.

El servidor de desarrollo se ejecuta con `pnpm dev`. En producción, Vercel sirve los
archivos prerenderizados y ejecuta `api/contact.ts` como función serverless; desplegá
con la integración Git de Vercel para que detecte Astro y compile el sitio.
