# Implementación Técnica de SEO

Aplica el SEO técnico completo en BaseLayout.astro. El SEO se construye en el código, no se agrega después.

## Meta tags mínimos obligatorios

```astro
<title>{title}</title>                          <!-- máx 60 chars: Negocio — Keyword en Ciudad -->
<meta name="description" content={description} /> <!-- 145-160 chars con ciudad + propuesta de valor -->
<link rel="canonical" href={canonicalUrl} />
<meta name="geo.region" content="CL-CO" />       <!-- Coquimbo Region -->
<meta name="geo.placename" content="La Serena, Chile" />
```

## Open Graph completo

```astro
<meta property="og:type" content="website" />
<meta property="og:url" content={canonicalUrl} />
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:image" content="{url}/images/og-image.jpg" />  <!-- 1200×630px, JPG -->
<meta property="og:image:alt" content="descripción" />
<meta property="og:site_name" content={SITE.name} />
<meta property="og:locale" content="es_CL" />
```

## Schemas JSON-LD (3 obligatorios)

**1. LocalBusiness o ProfessionalService:**
```javascript
{
  '@context': 'https://schema.org',
  '@type': 'ProfessionalService',  // o AutoPartsStore, Restaurant, etc. según rubro
  '@id': `${url}/#business`,
  name, description, url, telephone, email,
  address: { '@type': 'PostalAddress', streetAddress, addressLocality, addressRegion, addressCountry },
  areaServed: [{ '@type': 'City', name: 'La Serena' }],
  openingHoursSpecification: [horarios si aplica],
}
```

**2. FAQPage** (importar FAQ_ITEMS):
```javascript
{ '@context': 'https://schema.org', '@type': 'FAQPage',
  mainEntity: FAQ_ITEMS.map(item => ({
    '@type': 'Question', name: item.question,
    acceptedAnswer: { '@type': 'Answer', text: item.answer }
  }))
}
```

**3. BreadcrumbList:**
```javascript
{ '@context': 'https://schema.org', '@type': 'BreadcrumbList',
  itemListElement: [{ '@type': 'ListItem', position: 1, name: 'Inicio', item: url }]
}
```

## H1 — La regla más importante del SEO local

- Solo un H1 por página
- Debe contener la ciudad exactamente como la buscan
- Debe contener la keyword principal del negocio
- Máximo 10-12 palabras

✅ "Equipamiento automotriz profesional en La Serena"
✅ "Tu clínica estética en La Serena — resultados reales"
❌ "Bienvenidos a nuestro sitio web"

## Sitemap XML

```javascript
// astro.config.mjs
import sitemap from '@astrojs/sitemap';
export default defineConfig({
  site: 'https://www.dominio.cl',  // OBLIGATORIO
  integrations: [sitemap()],
});
```

Genera: `dist/sitemap-index.xml` — enviar a Search Console.

## Jerarquía de headings

```
H1: Keyword principal + ciudad (uno solo)
  H2: Resultados / Servicios / Proceso / Preguntas frecuentes
    H3: Nombre de cada servicio / cada paso / cada pregunta
```

## Google Analytics 4

```astro
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Reemplazar G-XXXXXXXXXX con el Measurement ID del cliente.

## Core Web Vitals — Decisiones que garantizan buenas métricas

| Métrica | Decisión |
|---------|----------|
| LCP | Astro genera HTML estático — sin hidratación bloqueante |
| CLS | Dimensiones explícitas en imágenes (width + height) |
| FID/INP | Zero JS por defecto en Astro |
| GSAP | Carga diferida con `await import('gsap')` |
| Fonts | `display=swap` en Google Fonts |

## Imágenes — Reglas

- Siempre `width` y `height` explícitos para evitar CLS
- `alt` descriptivo en todas las imágenes (accesibilidad + SEO)
- OG image: 1200×630px, JPG, en `public/images/og-image.jpg`

## Checklist SEO Técnico
- [ ] Title < 60 chars con keyword + ciudad
- [ ] Meta description 145-160 chars con propuesta de valor
- [ ] Canonical URL
- [ ] OG completo con imagen 1200×630
- [ ] Schema LocalBusiness + FAQPage + BreadcrumbList
- [ ] H1 contiene ciudad + keyword
- [ ] Jerarquía H1→H2→H3 correcta
- [ ] Sitemap configurado en astro.config.mjs
- [ ] geo.region + geo.placename configurados
- [ ] GA4 instalado (si el cliente tiene ID)
- [ ] Imágenes con alt + width + height

→ Siguiente: `/git-setup` para configurar el repositorio.
