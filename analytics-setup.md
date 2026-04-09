# Configuración de Métricas y Analytics

Un sitio sin métricas es un sitio a ciegas. Configurar el stack completo de visibilidad.

## Stack de métricas

```
Google Analytics 4   → Tráfico, usuarios, conversiones, comportamiento
Google Search Console → Posición en Google, impresiones, clicks, indexación
Vercel Analytics     → Core Web Vitals, rendimiento técnico
Google My Business   → Vistas en Maps, llamadas, clics en dirección
```

## 1. Google Analytics 4

**Crear la propiedad:**
1. analytics.google.com → Empezar a medir
2. Nombre de cuenta: nombre del cliente
3. Propiedad: dominio del sitio
4. Zona horaria: América/Santiago | Moneda: CLP
5. Tipo: Servicios profesionales | Plataforma: Web
6. URL del stream: www.dominiocliente.cl
7. Copiar el Measurement ID (G-XXXXXXXXXX)

**Instalar en BaseLayout.astro:**
```astro
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

**Verificar:** GA4 → Informes → Tiempo real → abrir el sitio → debe aparecer 1 usuario activo.

## 2. Google Search Console

**Crear y verificar:**
1. search.google.com/search-console → Agregar propiedad
2. Prefijo de URL → https://www.dominiocliente.cl
3. Método: Archivo HTML

```bash
# Crear archivo de verificación
echo "google-site-verification: googleXXXXXXXX.html" > public/googleXXXXXXXX.html
git add . && git commit -m "chore: verificacion Search Console"
git push origin main
# Esperar deploy → click Verificar en Search Console
```

**Enviar sitemap:**
Search Console → Sitemaps → Agregar: `sitemap-index.xml` → Enviar

## 3. Vercel Analytics

Dashboard → proyecto → Analytics → Enable. No requiere código adicional.

## 4. Google My Business

Vincular el GMB del cliente con el sitio web recién desplegado:
- GMB → Información → Sitio web → agregar URL
- Verificar que el nombre, dirección y teléfono en el sitio coincidan exactamente con el GMB

## Template de reporte mensual para el cliente

```markdown
## Reporte Digital — [Mes Año]
**Cliente:** [Nombre]

### Google Analytics
- Usuarios: X (↑/↓ X% vs mes anterior)
- Fuente principal: Orgánico / Directo / Social

### Search Console
- Clics desde Google: X
- Impresiones: X | CTR: X% | Posición promedio: X
- Keyword principal "[keyword]" → posición X

### Google My Business
- Vistas en búsqueda: X | Vistas en Maps: X | Llamadas: X

### Core Web Vitals
- LCP: Xms (Bueno < 2.5s) | CLS: X (Bueno < 0.1)

### Próximos ajustes
- [acción concreta 1]
- [acción concreta 2]
```

## Checklist Analytics
- [ ] GA4 creado con zona horaria Chile y moneda CLP
- [ ] Script GA4 en BaseLayout.astro
- [ ] GA4 verificado en tiempo real
- [ ] Search Console propiedad creada y verificada
- [ ] Sitemap enviado a Search Console
- [ ] Vercel Analytics activado
- [ ] GMB vinculado al sitio
- [ ] NAP (Name, Address, Phone) consistente entre GMB y sitio

✅ Proyecto completo — el sitio está live, medido y posicionado para crecer.
