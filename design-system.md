# Sistema de Diseño — Tokens y Paleta Visual

Antes de construir componentes, definir el sistema visual completo en tokens.css. Todo el sitio consume variables — cero valores hardcodeados en componentes.

## Paso 1 — Identificar la paleta del cliente

Si el cliente tiene sitio existente, extraer de su HTML/CSS:
- Color de fondo principal
- Color de acento/primario (botones, CTAs)
- Color de texto
- Color hover

Si no tiene sitio, proponer paleta basada en su industria usando `/ui-ux-pro-max` para recomendaciones.

## Paso 2 — Adaptar tokens.css

Variables obligatorias en cualquier proyecto:

```css
:root {
  /* Fondos */
  --color-bg:          [color fondo principal];
  --color-bg-surface:  [fondo secciones alternadas];
  --color-bg-overlay:  [fondo elementos elevados];

  /* Primario (CTAs, acentos) */
  --color-gold:        [color acento principal];
  --color-gold-light:  [hover del acento];
  --color-gold-dim:    [versión apagada];

  /* Texto */
  --color-text-primary:   [texto principal];
  --color-text-secondary: [texto cuerpo];
  --color-text-muted:     [texto silenciado];
  --color-text-inverse:   [texto sobre fondos oscuros/claros];

  /* Bordes */
  --color-border:       rgba(acento, 0.15);
  --color-border-hover: rgba(acento, 0.35);

  /* Tipografía — Lato por defecto */
  --font-headline: 'Lato', sans-serif;
  --font-body:     'Lato', sans-serif;

  /* Espaciado — sistema 4px */
  --space-[1-40]: [escala rem];
  --section-padding-y: var(--space-24);
  --section-padding-x: var(--space-6);
  --container-max: 1200px;

  /* Radio */
  --radius-sm: 4px; --radius-md: 8px; --radius-lg: 12px;
  --radius-xl: 16px; --radius-2xl: 24px; --radius-full: 9999px;

  /* Sombras */
  --shadow-card: 0 4px 24px rgba(acento, 0.08);
  --shadow-gold: 0 0 40px rgba(acento, 0.15);
  --shadow-gold-hover: 0 0 60px rgba(acento, 0.28);

  /* Transiciones */
  --transition-fast: 150ms ease;
  --transition-base: 250ms ease;
  --transition-slow: 400ms ease;
  --transition-spring: 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

## Reglas de diseño universales

1. **Secciones alternadas** — background alterna entre `--color-bg` y `--color-bg-surface`
2. **Un solo CTA primario por sección** — no dos botones del mismo color en el mismo bloque
3. **H1 máximo 8-10 palabras** — impacto sobre cantidad
4. **Tipografía fluida** — `clamp(min, preferred, max)` en H1 y H2
5. **Zero valores hardcodeados** en componentes — todo desde tokens
6. **Scrollbar personalizada** — usa el color acento del cliente

## Tipografía fluida

```css
/* H1 */
font-size: clamp(var(--text-4xl), 6vw, var(--text-7xl));
/* H2 */
font-size: clamp(var(--text-3xl), 4vw, var(--text-5xl));
```

## Animaciones CSS (animations.css)

Clases de estado inicial para GSAP (empieza oculto, GSAP activa al scroll):
- `.gs-fade-up` — opacity:0 + translateY(40px)
- `.gs-fade-in` — opacity:0
- `.gs-scale-in` — opacity:0 + scale(0.92)
- `.gs-slide-left` — opacity:0 + translateX(-40px)
- `.gs-slide-right` — opacity:0 + translateX(40px)

Keyframes CSS decorativos:
- `float-glow` — glows animados de fondo
- `pulse-gold` — pulso en dots de atención
- `marquee` — ticker horizontal infinito
- `shimmer` — borde brillante en cards destacadas

## Checklist
- [ ] tokens.css con paleta del cliente (no la de Gautama Digital)
- [ ] global.css con reset + base tipográfica + utilidades
- [ ] animations.css con clases gs-* + keyframes
- [ ] animations.ts con funciones GSAP: initHeroAnimation, initScrollReveal, initStaggerReveal, initCounterAnimation
- [ ] Google Fonts cargado con preconnect
- [ ] Scrollbar personalizada con color del cliente

→ Siguiente: `/build-components` para construir todos los componentes.
