# Scaffolding Proyecto Astro

Crea la estructura completa del proyecto desde cero. Stack: Astro 4.x + TypeScript strict + GSAP + CSS Custom Properties + Vercel.

## 1 — Crear directorio y proyecto

```bash
# Reemplazar NOMBRE-CLIENTE con el nombre real (kebab-case)
mkdir -p C:/Users/crman/Downloads/Claude/NOMBRE-CLIENTE
cd C:/Users/crman/Downloads/Claude/NOMBRE-CLIENTE
```

## 2 — package.json

Crear con:
- `"astro": "^4.15.0"`
- `"gsap": "^3.12.5"`
- Scripts: dev, build, preview

## 3 — Estructura de carpetas

```
src/
├── components/
│   ├── layout/       → Header.astro, Footer.astro
│   ├── sections/     → Hero, Services, FAQ, Testimonials, LocalMap, CtaFinal, etc.
│   └── ui/           → Button, SectionLabel, ServiceCard, MetricCard
├── content/          → site.ts, services.ts, faq.ts, testimonials.ts
├── layouts/          → BaseLayout.astro
├── pages/            → index.astro
├── styles/           → tokens.css, global.css, animations.css
├── types/            → *.types.ts
└── utils/            → animations.ts
public/
├── images/
└── favicon.svg
```

## 4 — astro.config.mjs

```javascript
import { defineConfig } from 'astro/config';
export default defineConfig({
  site: 'https://www.DOMINIO.cl',
  output: 'static',
  compressHTML: true,
});
```

## 5 — tsconfig.json

```json
{
  "extends": "astro/tsconfigs/strict",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@components/*": ["src/components/*"],
      "@content/*": ["src/content/*"],
      "@utils/*": ["src/utils/*"],
      "@styles/*": ["src/styles/*"]
    }
  }
}
```

## 6 — .gitignore

Incluir: dist/, node_modules/, .astro/, .env, .DS_Store, .vercel

## 7 — Verificación

```bash
npm install
npm run dev    # → http://localhost:4321 sin errores
npm run build  # → "Complete!" sin errores
```

## Checklist
- [ ] package.json con Astro 4.x + GSAP
- [ ] Estructura de carpetas completa
- [ ] astro.config.mjs con dominio correcto
- [ ] tsconfig.json con path aliases
- [ ] .gitignore configurado
- [ ] npm run dev sin errores
- [ ] npm run build sin errores

→ Siguiente: `/architecture` para definir tipos y content layer.
