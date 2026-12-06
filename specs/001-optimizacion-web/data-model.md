# Data Model: Optimización de calidad y rendimiento web

No se agregan ni modifican entidades persistentes en esta iniciativa.

La auditoría se limita a contenido y páginas existentes:

- **Business**: ficha comercial validada por el esquema actual en
  `src/content.config.ts` y tipada en `src/types.ts`.
- **Category**: categoría del directorio definida por el contenido y los tipos actuales.
- **Plan**: plan comercial actual; la optimización no modifica nombres, precios ni
  características.
- **QualityMeasurement**: resultado efímero de una ejecución local de rendimiento o
  accesibilidad. No se almacena como dato de usuario ni se envía a servicios externos.
