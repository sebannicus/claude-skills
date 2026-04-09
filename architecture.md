# Arquitectura SOLID+GRASP para Proyectos Web

Aplica esta arquitectura de capas en todos los proyectos. Separar datos de presentación desde el inicio.

## Principios clave

- **SRP** — Un archivo, una responsabilidad
- **Information Expert (GRASP)** — Los datos viven donde corresponde, en `content/`
- **OCP** — Los componentes se extienden con props/variantes, no se modifican
- **ISP** — Interfaces específicas, no genéricas

## Capa 1 — Tipos (src/types/)

Crear un archivo `.types.ts` por entidad:

**site.types.ts** — no necesario, usar `as const` directo

**service.types.ts:**
```typescript
export interface Service {
  icon?: string;
  title: string;
  description: string;
  features: string[];
  badge?: string;
}
```

**faq.types.ts:**
```typescript
export interface FaqItem {
  question: string;
  answer: string;
}
```

**testimonial.types.ts:**
```typescript
export interface Testimonial {
  name: string;
  initials: string;
  text: string;
  service: string;
  stars: number;
}
```

## Capa 2 — Content (src/content/)

**site.ts** — Fuente única de verdad global. Contiene: nombre, tagline, descripción SEO, URL, teléfono, WhatsApp, email, ubicación, horario, redes sociales, nav links.

Regla: cambiar datos de contacto, precios, keywords o copy siempre se hace SOLO en content/. Nunca hardcodear en componentes.

**services.ts** — Array exportado con todos los servicios del cliente
**faq.ts** — Array exportado con preguntas frecuentes (también usado para Schema FAQPage)
**testimonials.ts** — Array exportado con reseñas (placeholder hasta tener reales de GMB)

## Capa 3 — Estilos (src/styles/)

**tokens.css** → Solo variables CSS, zero estilos aplicados
**global.css** → Reset + base tipográfica + clases utilitarias
**animations.css** → Clases gs-* para GSAP + keyframes CSS decorativos

## Estructura de componente correcto

```astro
---
/**
 * NombreComponente.astro
 * Propósito: descripción en una línea
 * Principio: principio SOLID/GRASP aplicado
 */
import type { TipoRelevante } from '../../types/tipo.types';
import { DATOS } from '../../content/datos';

export interface Props {
  valor: string;
  opcional?: boolean;
}
const { valor, opcional = false } = Astro.props as Props;
---
<div class="componente"><!-- HTML semántico --></div>
<style>
  .componente { color: var(--color-text-primary); }
</style>
```

## Orden de construcción

```
1. src/types/*.types.ts
2. src/content/*.ts
3. src/styles/ (tokens → global → animations)
4. src/utils/animations.ts
5. src/components/ui/
6. src/components/layout/
7. src/components/sections/
8. src/layouts/BaseLayout.astro
9. src/pages/index.astro
```

## Checklist
- [ ] Tipos definidos antes de construir componentes
- [ ] site.ts con todos los datos del cliente
- [ ] Ningún componente tiene datos hardcodeados
- [ ] Cada componente tiene interface de Props tipada
- [ ] Cada archivo tiene comentario JSDoc de propósito

→ Siguiente: `/design-system` para definir tokens visuales.
