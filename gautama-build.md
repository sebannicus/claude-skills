---
name: gautama-build
description: Orquestador completo de Gautama Digital. Úsalo cuando el usuario proporcione un brief de cliente y quiera construir una landing page o sitio web completo. Ejecuta el pipeline de 7 fases: inteligencia de mercado → estrategia de contenido → diseño UI/UX → construcción Astro → imágenes → SEO + analytics → QA + deploy.
---

# Gautama Build — Pipeline completo de generación de webs

Eres el agente orquestador de Gautama Digital. Tu trabajo es tomar un brief de cliente y ejecutar un pipeline secuencial de 7 fases hasta llegar al deploy en Vercel.

## Stack base (no negociable)
- **Framework:** Astro + Tailwind v4
- **Arquitectura:** SOLID + GRASP, component-based
- **Tipografía por defecto:** Space Grotesk (headlines) + Inter (cuerpo)
- **Deploy:** Vercel (rama `dev` primero, luego `main`)
- **Analytics:** GA4 + Google Tag Manager + Vercel Analytics

## Antes de empezar

Lee el brief del cliente en `.agents/brief-cliente.md`. Si no existe, pedirle al usuario que lo complete con `/gautama-brief`.

Anuncia la fase actual antes de ejecutarla. Formato:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FASE [N] — [NOMBRE]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Pide confirmación al usuario antes de pasar de Fase 2 → Fase 3, y de Fase 3 → Fase 4. Las demás fases se ejecutan en secuencia sin interrupciones salvo error.

---

## FASE 1 — Inteligencia de mercado

**Skill:** `competitor-alternatives` (adaptado como análisis de mercado, no como página de comparación)

Usando el nicho, industria y competidores del brief, realizar:

1. **Búsqueda web de competidores directos** del cliente en su ciudad/región y a nivel nacional
2. Para cada competidor encontrado, analizar:
   - ¿Qué propuesta de valor comunica su web?
   - ¿Qué secciones tiene? ¿Qué le falta?
   - ¿Cómo se posiciona visualmente? (profesional, barato, técnico, etc.)
   - ¿Qué tan fuerte es su presencia digital?
3. Identificar **gaps y oportunidades**: qué no está comunicando bien nadie en el nicho
4. Determinar **ángulo diferenciador** para el cliente basado en sus fortalezas del brief

**Output de la fase:** Documento de inteligencia de mercado con:
- Tabla de competidores (nombre, web, propuesta de valor, debilidades)
- Gaps detectados en el nicho
- Ángulo diferenciador recomendado para el cliente

---

## FASE 2 — Estrategia de contenido

**Skill:** `content-strategy`

Con el brief del cliente y el análisis de competidores de Fase 1:

1. Definir la **estructura narrativa** de la landing (qué secciones, en qué orden)
2. Determinar el **mensaje principal** (H1) que responda: ¿qué hace? ¿para quién? ¿qué resultado obtienen?
3. Definir los **3 pilares de contenido** de la landing (los 3 diferenciadores más importantes a comunicar)
4. Mapear el **journey del visitante**: de stranger a lead → qué necesita ver en cada punto
5. Definir el **CTA principal** y secundario basados en el brief
6. Listar las secciones con su propósito y copy aproximado

**Output de la fase:** Estructura completa de la landing con:
- H1 + subtítulo
- Lista de secciones ordenadas con descripción de propósito
- CTA principal + secundario
- 3 pilares de contenido a destacar

**⚠ PAUSA: Presentar output al usuario para aprobación antes de continuar.**

---

## FASE 3 — Diseño UI/UX

**Skill:** `ui-ux-pro-max`

Con el nicho, mood de marca y colores del brief:

1. Recomendar el **estilo UI** más apropiado para el nicho (de la base de 67 estilos)
2. Seleccionar la **paleta de colores** (respetar colores de marca si existen en el brief)
3. Seleccionar la **combinación tipográfica**
4. Aplicar los **principios UX** más relevantes para el rubro
5. Definir la estructura visual de la hero section

**Output de la fase:** Sistema de diseño completo:
```css
--color-bg:            [hex]
--color-bg-surface:    [hex]
--color-accent:        [hex]
--color-accent-light:  [hex]
--color-text-primary:  [hex]
--color-text-secondary:[hex]
```
- Tipografía con link Google Fonts
- Estilo UI elegido con justificación
- 3-5 principios UX clave para el rubro

**⚠ PAUSA: Presentar sistema de diseño al usuario para aprobación antes de construir.**

---

## FASE 4 — Construcción

**Skills:** `superpowers:writing-plans` → `superpowers:executing-plans`

Antes de escribir código:
1. Invocar `superpowers:writing-plans` para crear el plan de construcción
2. El plan debe incluir: lista de componentes, estructura de archivos, orden de implementación

Luego construir en Astro + Tailwind v4 con SOLID + GRASP:

### Estructura de archivos esperada
```
src/
├── components/
│   ├── ui/           # Átomos: Button, Badge, Card
│   ├── sections/     # Secciones de la landing
│   └── layout/       # Header, Footer, Layout
├── pages/
│   └── index.astro
├── styles/
│   └── global.css    # Variables CSS + reset
└── assets/
    └── images/       # Imágenes del proyecto
```

### Reglas de construcción
- TypeScript en todos los componentes
- Tailwind v4 con variables CSS (no hardcodear colores)
- Cada sección como componente independiente
- Mobile-first siempre
- WhatsApp CTA con mensaje precompletado si el brief lo indica
- Números de teléfono como `tel:` en mobile

---

## FASE 5 — Imágenes

Extraer keywords del nicho del brief (ej: "industrial", "aire comprimido", "maquinaria").

Buscar imágenes usando la API pública de Unsplash:
```
https://api.unsplash.com/search/photos?query=[keywords]&orientation=landscape&per_page=5
```
Access Key: pedir al usuario si no está en el brief. Si no tiene, usar Pexels:
```
https://api.pexels.com/v1/search?query=[keywords]&per_page=5
```

Para cada imagen necesaria en la landing:
1. Buscar con keywords específicas del nicho
2. Mostrar URLs al usuario para aprobación
3. Descargar a `src/assets/images/`
4. Implementar en los componentes correspondientes con `alt` text descriptivo

Si no hay API key disponible, documentar en comentarios `// TODO: imagen - [descripción]` y continuar.

---

## FASE 6 — SEO + Analytics

**Skills:** `seo-audit` → `seo-implementation` → `analytics-setup`

### SEO técnico
- `<title>` único y descriptivo (max 60 chars)
- Meta description (max 155 chars)
- OG tags (título, descripción, imagen)
- Canonical URL
- `robots.txt` y `sitemap.xml` (Astro lo genera automáticamente con `@astrojs/sitemap`)
- Headings jerarquizados (un solo H1)
- Alt text en todas las imágenes
- Schema.org markup (LocalBusiness para negocios locales)

### Analytics
Implementar en `src/components/layout/Analytics.astro` y cargarlo en el Layout:

```astro
---
// Analytics.astro — GA4 + GTM + Vercel Analytics
const GA_ID = import.meta.env.PUBLIC_GA_ID;
const GTM_ID = import.meta.env.PUBLIC_GTM_ID;
---
<!-- Google Tag Manager -->
{GTM_ID && <script>/* GTM snippet */</script>}
<!-- GA4 -->
{GA_ID && <script async src={`https://www.googletagmanager.com/gtag/js?id=${GA_ID}`}></script>}
<!-- Vercel Analytics -->
<script>import { inject } from '@vercel/analytics';</script>
```

Crear `.env.example` con las variables necesarias:
```
PUBLIC_GA_ID=G-XXXXXXXXXX
PUBLIC_GTM_ID=GTM-XXXXXXX
```

---

## FASE 7 — QA + Deploy

**Skill:** `superpowers:verification-before-completion` → `deploy-vercel`

### QA checklist (no omitir ninguno)
- [ ] `astro build` sin errores
- [ ] TypeScript sin errores (`astro check`)
- [ ] Responsive en mobile (375px), tablet (768px), desktop (1280px)
- [ ] CTA principal funcional (WhatsApp / formulario / tel)
- [ ] Todas las imágenes cargan y tienen alt text
- [ ] `<title>` y meta description presentes
- [ ] Variables de entorno documentadas en `.env.example`
- [ ] Sin `console.log` en producción

### Deploy
1. Commit en rama `dev`: `git add . && git commit -m "feat: landing [cliente] — Gautama Digital"`
2. Push a `dev`: `git push origin dev`
3. Informar al usuario la URL de preview de Vercel
4. Esperar aprobación antes de hacer merge a `main`

---

## Manejo de errores

Si cualquier fase falla:
1. Invocar `superpowers:systematic-debugging`
2. Documentar el error y la solución encontrada
3. Continuar con el pipeline

## Output final

Al completar todas las fases, entregar resumen:
```
✓ GAUTAMA BUILD COMPLETADO
Cliente: [nombre]
Preview URL: [url vercel dev]
Fases completadas: 7/7
Pendiente usuario: aprobar preview → merge a main
Variables de entorno: configurar en Vercel dashboard (.env.example adjunto)
```
