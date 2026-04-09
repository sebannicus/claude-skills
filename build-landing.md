# Build Landing Page — Flujo Completo Gautama Digital

Construye un sitio web completo para un cliente desde cero hasta producción.
Sigue exactamente este flujo en orden. Stack: Astro 4.x + TypeScript + GSAP + Vercel.

## PASO 0 — Obtener datos del cliente

Solicitar al usuario si no se proporcionaron:
- URL del sitio actual del cliente (si tiene)
- Nombre del negocio
- Servicio principal
- Ciudad de operación
- Teléfono WhatsApp
- Email de contacto
- Paleta de colores preferida (o extraer de su sitio)

Si tiene URL, hacer WebFetch completo para extraer: servicios, paleta visual, copy, contacto, diferenciadores.

## PASO 1 — Auditoría SEO

Ejecutar el proceso de `/seo-audit`:
- Analizar el negocio del cliente
- Identificar keyword principal (ciudad + servicio) para H1
- Keywords secundarias para H2 y FAQs
- Identificar el GAP competitivo (qué no hace la competencia)
- Definir estructura de secciones según los servicios reales

## PASO 2 — Scaffolding

Ejecutar `/scaffold`:
- Crear proyecto en `C:/Users/crman/Downloads/Claude/NOMBRE-CLIENTE`
- Estructura de carpetas completa
- package.json con Astro 4.x + GSAP
- astro.config.mjs, tsconfig.json, .gitignore
- npm install + verificar build limpio

## PASO 3 — Arquitectura y Content Layer

Ejecutar `/architecture`:
- Crear tipos TypeScript en src/types/
- Crear src/content/site.ts con TODOS los datos del cliente (teléfono, WhatsApp, email, dirección, horario, redes)
- Crear src/content/services.ts con los servicios reales del cliente
- Crear src/content/faq.ts con 5+ preguntas relevantes al negocio
- Crear src/content/testimonials.ts con placeholders (cliente reemplazará con reales de GMB)

## PASO 4 — Design System

Ejecutar `/design-system`:
- Adaptar tokens.css con la paleta del cliente (NO la paleta de Gautama Digital)
- Secciones alternadas entre --color-bg y --color-bg-surface
- Google Fonts apropiado para el rubro
- Configurar animaciones en animations.ts

Para recomendaciones de paleta por industria: invocar `/ui-ux-pro-max` con el rubro del cliente.

## PASO 5 — Construcción de componentes

Ejecutar `/build-components` en este orden:
1. UI: Button, SectionLabel, ServiceCard (+ MetricCard si hay métricas)
2. Layout: Header (con nav + hamburger + CTA WhatsApp), Footer (con WhatsApp flotante)
3. Sections en orden: Hero → Authority → Services → [secciones específicas del cliente] → Testimonials → FAQ → LocalMap → CtaFinal
4. BaseLayout con SEO completo
5. index.astro que solo orquesta secciones

**Sección Hero — regla crítica:** H1 = ciudad + keyword principal definida en el paso 1

**Sección específica por rubro:**
- Automotora: Differentiator para diferenciador legal/técnico
- Clínica/salud: Process para mostrar el proceso de atención
- Servicios profesionales: CaseStudy con resultados reales
- Retail/tienda: Brands para mostrar marcas que manejan

## PASO 6 — SEO Técnico

Ejecutar `/seo-implementation`:
- BaseLayout con meta tags completos
- Schemas JSON-LD: tipo correcto para el rubro del cliente
- Sitemap en astro.config.mjs
- Verificar jerarquía H1→H2→H3

## PASO 7 — Git + Deploy

Ejecutar `/git-setup` y `/deploy-vercel`:
- Repo GitHub creado
- Ramas main y dev
- Deploy a Vercel
- Dominio configurado

## PASO 8 — Analytics

Ejecutar `/analytics-setup`:
- GA4 con zona horaria Chile
- Search Console verificado + sitemap enviado
- Vercel Analytics activado
- GMB del cliente vinculado al sitio

## PASO 9 — Checklist final de entrega

- [ ] npm run build sin errores
- [ ] H1 contiene ciudad + keyword
- [ ] Todos los CTAs apuntan a WhatsApp real del cliente
- [ ] Testimonios marcados como placeholder para reemplazar
- [ ] Mapa con iframe real de Google Maps del negocio
- [ ] Footer: crédito "Desarrollado por Gautama Digital"
- [ ] SSL activo
- [ ] GA4 verificado en tiempo real
- [ ] Search Console verificado
- [ ] URL de producción entregada al cliente

## Nota sobre velocidad

Cada iteración debería tomar menos tiempo que la anterior. El playbook existe precisamente para eliminar decisiones repetidas y construir cada vez más rápido con mejor calidad.
