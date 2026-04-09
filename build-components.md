# Construcción de Componentes

Construye todos los componentes del sitio en el orden correcto. Siempre UI → Layout → Sections → BaseLayout → Pages.

## Orden obligatorio

```
1. src/components/ui/Button.astro
2. src/components/ui/SectionLabel.astro
3. src/components/ui/ServiceCard.astro
4. src/components/layout/Header.astro
5. src/components/layout/Footer.astro
6. src/components/sections/Hero.astro
7. src/components/sections/Authority.astro
8. src/components/sections/Services.astro
9. [secciones específicas del cliente]
10. src/components/sections/Testimonials.astro
11. src/components/sections/FAQ.astro
12. src/components/sections/LocalMap.astro
13. src/components/sections/CtaFinal.astro
14. src/layouts/BaseLayout.astro
15. src/pages/index.astro
```

## Button.astro — Reglas

- Si `href` definido → renderiza `<a>`, si no → `<button>`
- Variantes: `primary` (acento sólido), `secondary` (semitransparente), `ghost` (borde), `outline`
- Tamaños: `sm`, `md`, `lg`
- Props especiales: `pulse` (animación de pulso), `external` (target="_blank")
- Hover: `translateY(-2px)` siempre

## Header.astro — Reglas

- Posición fija, transparente en top
- Al hacer scroll (>60px): fondo con backdrop-filter blur + borde sutil
- Logo: NombreNegocio con acento de color en la última parte
- Nav desktop: links en uppercase con tracking-wide
- Mobile: hamburger → nav vertical con max-height animado
- CTA siempre en el lado derecho: botón WhatsApp principal

## Hero.astro — Reglas SEO críticas

- **H1 DEBE contener ciudad + keyword principal** (definida en seo-audit)
- Un solo H1 por página
- Subtítulo máximo 2-3 líneas, 580px max-width
- 2 CTAs: primary (WhatsApp con mensaje precompletado) + ghost (scroll a #servicios)
- Proof bar: 3 métricas rápidas separadas por "·"
- Marquee ticker con keywords SEO al fondo
- Animación GSAP: `initHeroAnimation()` con timeline secuencial
- Data attributes: `data-hero-label`, `data-hero-title`, `data-hero-sub`, `data-hero-cta`, `data-hero-scroll`
- Glows decorativos de fondo (`.bg-glow`) posicionados absolute

## Services.astro — Reglas de conversión

- Grid: 1 col mobile → 2 col tablet → 3 col desktop
- Cada ServiceCard consume un objeto tipado del array `SERVICES`
- Si hay un servicio destacado: borde acento + badge + botón primary + pulse
- Mostrar precios si el cliente lo autoriza (es diferenciador vs competencia)
- Nota inferior: enlace a WhatsApp para consultas

## FAQ.astro — Reglas de accesibilidad

- Usar `<details>/<summary>` nativo — accesible sin JS
- `name="faq"` en details — solo uno abierto a la vez (HTML nativo)
- Icono "+" que rota 45deg al abrir con `[open] .icon { transform: rotate(45deg) }`
- Las preguntas deben cerrar las objeciones principales del negocio

## BaseLayout.astro — Checklist

- title + description + canonical + OG completo
- Schema JSON-LD: LocalBusiness/ProfessionalService + FAQPage + BreadcrumbList
- Google Fonts con preconnect
- GA4 script (si el cliente tiene Measurement ID)
- `initScrollReveal()` con `setTimeout(300ms)` — no compite con hero
- theme-color con el color de fondo del cliente

## index.astro — Solo orquestación

```astro
<BaseLayout>
  <Hero />
  <Authority />
  <Services />
  [secciones específicas]
  <Testimonials />
  <FAQ />
  <LocalMap />
  <CtaFinal />
</BaseLayout>
```

Ninguna lógica en index.astro — solo importar y componer.

## Mensaje de WhatsApp precompletado

```typescript
const msg = encodeURIComponent('Hola, quiero [acción específica del cliente].');
const url = `https://wa.me/${SITE.whatsapp}?text=${msg}`;
```

Cada sección tiene su propio mensaje contextual diferente.

## Checklist final
- [ ] npm run build sin errores
- [ ] Responsive verificado en 375px, 768px, 1200px
- [ ] Todos los CTAs apuntan a WhatsApp con mensaje precompletado
- [ ] H1 contiene ciudad + keyword
- [ ] Ningún dato hardcodeado en componentes
- [ ] Footer incluye crédito "Desarrollado por Gautama Digital"

→ Siguiente: `/seo-implementation` para SEO técnico completo.
