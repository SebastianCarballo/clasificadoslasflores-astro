# Tasks: Optimización de calidad y rendimiento web

**Input**: Design documents from `specs/001-optimizacion-web/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`,
`quickstart.md`

## Phase 1: User Story 1 - Recorridos confiables (Priority: P1)

**Goal**: Alinear las pruebas E2E con los recorridos y el contenido actual, manteniendo
las verificaciones funcionales existentes.

**Independent Test**: `pnpm exec playwright test` pasa para inicio, directorio, ficha,
publicación y móvil.

- [ ] T001 [P] [US1] Actualizar la expectativa del H1 y acotar el conteo de estadísticas a la sección de confianza en `tests/e2e/home.spec.ts`
- [ ] T002 [P] [US1] Actualizar la expectativa del H1 móvil al contenido actual en `tests/e2e/mobile.spec.ts`
- [ ] T003 [P] [US1] Verificar en `tests/e2e/ficha.spec.ts` el CTA “Elegir plata” y su destino `/publicar?plan=plata`
- [ ] T004 [US1] Ejecutar `pnpm exec playwright test` y corregir regresiones reales en `tests/e2e/home.spec.ts`, `tests/e2e/ficha.spec.ts` o `tests/e2e/mobile.spec.ts`

## Phase 2: User Story 2 - Experiencia rápida y medible (Priority: P2)

**Goal**: Aplicar los presupuestos de tamaño existentes y habilitar mediciones
reproducibles de rendimiento sin código de telemetría en producción.

**Independent Test**: Ejecutar el smoke test y la auditoría local sobre las páginas
críticas; comprobar los límites de HTML/CSS, LCP y CLS.

- [ ] T005 [P] [US2] Medir el total de CSS emitido y hacer cumplir `BUDGETS.cssBytes` en `scripts/smoke.mjs`
- [ ] T006 [US2] Añadir Lighthouse CI para inicio, directorio, ficha y publicación con objetivos LCP/CLS en `.lighthouserc.cjs`, `package.json` y `pnpm-lock.yaml`
- [ ] T007 [US2] Documentar en `specs/001-optimizacion-web/quickstart.md` la configuración de laboratorio, resultados y umbrales de rendimiento

## Phase 3: User Story 3 - Uso accesible (Priority: P2)

**Goal**: Detectar regresiones automatizables de accesibilidad y validar manualmente
los recorridos principales con teclado.

**Independent Test**: Ejecutar auditorías en las cuatro páginas críticas y completar
búsqueda/publicación sin mouse.

- [ ] T008 [P] [US3] Añadir auditorías automatizadas de accesibilidad para páginas críticas en `tests/e2e/a11y.spec.ts` y las dependencias de desarrollo necesarias en `package.json` y `pnpm-lock.yaml`
- [ ] T009 [US3] Verificar foco, orden de tabulación, activación y mensajes de error/éxito en búsqueda y publicación; documentar excepciones en `specs/001-optimizacion-web/checklists/accessibility.md`

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Mantener la documentación alineada con la ejecución real.

- [x] T010 [P] Actualizar README y quickstart para documentar páginas estáticas en Vercel, la función `api/contact.ts` y la caché del índice del asistente
- [ ] T011 Ejecutar `pnpm check`, `pnpm smoke`, `pnpm exec playwright test` y `pnpm design:lint`; actualizar resultados finales en `specs/001-optimizacion-web/quickstart.md`

## Dependencies & Execution Order

### Phase Dependencies

- **User Story 1**: puede comenzar inmediatamente y es el primer MVP.
- **User Story 2**: independiente de US1; el smoke y el reporte final se ejecutan después
  de su implementación.
- **User Story 3**: independiente de US1 y US2; puede desarrollarse en paralelo después
  de la revisión de dependencias de desarrollo.
- **Polish**: ejecutar luego de completar las historias seleccionadas.

### Parallel Opportunities

- T001, T002 y T003 editan archivos distintos y pueden realizarse en paralelo.
- T005 puede avanzar en paralelo con T001-T003.
- T008 puede avanzar en paralelo con T005-T006 si los cambios de dependencias se
  coordinan en un solo lockfile.
- T010 es independiente de las tareas de pruebas.

## Implementation Strategy

### MVP First

1. Completar US1 y ejecutar Playwright.
2. Completar T005 para que ambos presupuestos de tamaño se apliquen.
3. Validar US1 y el smoke antes de comenzar las auditorías adicionales.

### Incremental Delivery

1. US1 restablece una señal fiable de regresiones.
2. US2 añade límites y mediciones reproducibles de rendimiento.
3. US3 amplía la cobertura de accesibilidad.
4. Polish corrige documentación y ejecuta la verificación integral.

## Notes

- No se cambia código de comportamiento de negocio en esta fase de planificación.
- Las tareas de rendimiento deben limitar herramientas nuevas a dependencias de
  desarrollo y justificar cualquier cambio de `package.json`.
- Los cuatro fallos E2E de la línea base se describen en `research.md`.
