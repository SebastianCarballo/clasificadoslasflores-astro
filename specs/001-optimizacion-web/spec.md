# Feature Specification: Optimización de calidad y rendimiento web

**Feature Branch**: `001-optimizacion-web`

**Created**: 2026-12-05

**Status**: Draft

**Input**: User description: "mejora y optimizacion" de la web existente de Clasificados Las Flores.

## User Scenarios & Testing

### User Story 1 - Recorridos confiables (Priority: P1)

Como persona que busca un comercio o servicio, quiero poder encontrar una ficha y seguir
el camino de contacto o publicación esperado, para completar mi tarea sin errores.

**Why this priority**: La búsqueda, las fichas y la publicación son los recorridos
centrales del directorio. La suite E2E actual tiene cuatro fallos de expectativas
desactualizadas, por lo que hoy no distingue con fiabilidad una regresión real.

**Independent Test**: Ejecutar los recorridos de inicio, directorio, ficha y publicación
en Chromium; cada prueba debe validar el contenido y el destino visibles actuales.

**Acceptance Scenarios**:

1. **Given** la página principal, **When** la persona busca un rubro, **Then** llega al
   directorio con la consulta conservada.
2. **Given** una ficha de muestra, **When** la persona elige su llamada a la acción,
   **Then** llega a publicación con el plan correspondiente.
3. **Given** una pantalla móvil, **When** la persona usa los recorridos principales,
   **Then** no aparece desbordamiento horizontal ni se ocultan las acciones.

### User Story 2 - Experiencia rápida y medible (Priority: P2)

Como visitante, quiero que las páginas principales carguen con rapidez y sin cambios
visuales inesperados, también en móvil, para encontrar información sin demoras.

**Why this priority**: El proyecto ya declara presupuestos de tamaño y usa recursos
locales, pero el presupuesto CSS declarado no se aplica y no hay mediciones repetibles
de Web Vitals.

**Independent Test**: Ejecutar la auditoría de rendimiento documentada sobre inicio,
directorio, ficha y publicación, y comparar resultados con los límites acordados.

**Acceptance Scenarios**:

1. **Given** una compilación de producción, **When** se ejecuta la verificación de
   tamaño, **Then** falla si el HTML de inicio supera 88.000 bytes o el CSS emitido
   supera 70.000 bytes.
2. **Given** una compilación servida localmente, **When** se ejecuta la auditoría,
   **Then** informa LCP y CLS para las páginas críticas y permite verificar los
   objetivos de rendimiento.

### User Story 3 - Uso accesible (Priority: P2)

Como visitante que navega con teclado o tecnologías de asistencia, quiero comprender
la estructura de las páginas y activar sus controles, para usar el directorio sin
depender exclusivamente del mouse o del color.

**Why this priority**: El sitio ya incluye comprobaciones estructurales básicas, pero
no evalúa de forma automatizada las violaciones de accesibilidad en los recorridos
críticos.

**Independent Test**: Revisar las páginas principales con auditoría automatizada y
completar los recorridos de búsqueda y publicación usando solo el teclado.

**Acceptance Scenarios**:

1. **Given** una página crítica, **When** se ejecuta la auditoría de accesibilidad,
   **Then** no quedan violaciones críticas o serias sin justificar.
2. **Given** una persona que usa teclado, **When** navega y envía la búsqueda o el
   formulario, **Then** puede identificar el foco, activar controles y comprender
   errores y confirmaciones.

## Edge Cases

- La ficha de muestra ofrece un CTA según el plan del espacio publicitario; las
  pruebas deben validar el destino y plan reales, no asumir siempre “Publicar gratis”.
- El texto “negocios publicados” aparece en más de un lugar de inicio; las pruebas
  deben acotar su verificación a la sección de estadísticas.
- Si una auditoría automatizada señala un falso positivo, debe quedar documentado con
  evidencia y no ocultarse mediante exclusiones globales.
- Las mediciones de rendimiento deben usar la misma compilación y configuración para
  que las comparaciones sean reproducibles.

## Requirements

### Functional Requirements

- **FR-001**: El sitio MUST conservar los recorridos actuales de búsqueda, navegación
  por categorías, consulta de fichas y publicación.
- **FR-002**: Las pruebas automatizadas MUST comprobar el contenido visible y los
  destinos de los CTA según el comportamiento actual del sitio.
- **FR-003**: La verificación de compilación MUST aplicar los presupuestos declarados
  de HTML de inicio y CSS emitido.
- **FR-004**: El proyecto MUST ofrecer una forma repetible de medir LCP y CLS en las
  páginas principales.
- **FR-005**: Las páginas principales MUST tener una auditoría de accesibilidad
  automatizada y los recorridos críticos MUST poder completarse con teclado.
- **FR-006**: La documentación de desarrollo MUST describir correctamente el modo de
  salida y ejecución del sitio.

### Key Entities

- **Página crítica**: Inicio, directorio, ficha de comercio y página de publicación.
- **Presupuesto web**: Límite cuantitativo verificado para HTML, CSS o métricas de
  rendimiento.
- **Recorrido de usuario**: Búsqueda, consulta de ficha o publicación, incluyendo su
  resultado esperado.

## Success Criteria

### Measurable Outcomes

- **SC-001**: El 100% de las pruebas E2E existentes pasa sin relajar las verificaciones
  de los recorridos; la línea base actual es 21 de 25.
- **SC-002**: El HTML de inicio se mantiene en 88.000 bytes o menos y el CSS total
  emitido en 70.000 bytes o menos, con ambos límites aplicados automáticamente.
- **SC-003**: En una auditoría reproducible de compilación local, las páginas críticas
  alcanzan LCP de 2,5 s o menos y CLS de 0,1 o menos.
- **SC-004**: Las auditorías automatizadas de las páginas críticas no reportan
  violaciones de accesibilidad críticas o serias sin una excepción documentada.
- **SC-005**: La documentación permite a una persona desarrolladora ejecutar los
  chequeos y arrancar la salida correcta sin contradicciones sobre el renderizado.

## Assumptions

- El alcance es optimizar y reforzar la calidad de la web existente; no incluye
  rediseño, cambio de modelo de negocio, precios ni funcionalidades nuevas para clientes.
- Se mantiene Astro, TypeScript y Tailwind; Vercel sirve el sitio estático y ejecuta
  el endpoint de contacto como función serverless.
- Los objetivos de LCP/CLS se validan en una ejecución local controlada; no se presume
  que haya datos de usuarios reales disponibles.
- La línea base de pruebas se obtuvo con `pnpm check`, `pnpm smoke`,
  `pnpm design:lint` y `pnpm exec playwright test`.
- No se crearán ni recopilarán datos personales adicionales para medir calidad.
