# Auditoría SEO Pre-construcción

Ejecuta la auditoría SEO completa antes de escribir código. Sigue este proceso exacto:

## 1 — Recopilar datos del cliente

Solicitar al usuario (si no se proporcionaron):
- Servicio o producto principal
- Ciudad/zona de cobertura exacta
- Competidores conocidos con sitio web
- ¿Tiene Google My Business?
- ¿Tiene dominio comprado?

## 2 — Analizar el sitio del cliente (si existe)

Usar WebFetch en la URL del cliente para extraer:
- Estructura de secciones y headings
- Propuesta de valor y copy principal
- Servicios ofrecidos
- Datos de contacto
- Paleta visual inferida del HTML/CSS
- CTAs y diferenciadores

## 3 — Investigar keywords locales

Construir lista de búsquedas objetivo con el patrón:
- `[servicio] [ciudad]`
- `[servicio] en [ciudad]`
- `[servicio] [ciudad] precio`
- `mejor [servicio] [ciudad]`

Clasificar en:
- **TIER 1** — Keyword principal (ciudad + servicio, alta intención, va en H1)
- **TIER 2** — Keywords secundarias por servicio específico (van en H2)
- **TIER 3** — Long tail para FAQ (preguntas de Google Suggest)

Criterio para keyword principal: intención de compra clara + geolocalizada + baja competencia + volumen mínimo de 50 búsquedas/mes locales.

## 4 — Identificar el GAP competitivo

Buscar qué NO hace la competencia que el cliente podría hacer. Patrones frecuentes en mercados locales chilenos:
- Nadie muestra precios → mostrar precios es diferenciador
- Nadie tiene personal branding → poner cara visible es diferenciador
- Solo tienen Instagram → tener sitio propio es diferenciador
- No tienen reseñas visibles → mostrar Google reviews es diferenciador

## 5 — Entregar el brief SEO

Al terminar, generar este documento:

```markdown
## Estrategia SEO — [Cliente] — [Fecha]

**Keyword principal (H1):** [texto exacto — ciudad + servicio]
**Keywords secundarias:** [lista]
**H1 definitivo:** [frase exacta para el H1 del sitio]
**Gap competitivo:** [qué NO hace la competencia que nosotros SÍ haremos]
**GMB:** [estado actual]
**Estructura de secciones sugerida:** [lista ordenada]
**FAQs a cubrir:** [lista de preguntas desde la investigación]
```

→ Siguiente: `/scaffold` para crear el proyecto.
