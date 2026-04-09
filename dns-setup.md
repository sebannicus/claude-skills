# Configuración DNS

Conecta el dominio del cliente con Vercel. Sin esta configuración el dominio no carga el sitio.

## Registros DNS necesarios (universales para Vercel)

```
Tipo    Nombre    Valor                    TTL
─────────────────────────────────────────────
A       @         76.76.21.21              900
CNAME   www       cname.vercel-dns.com     900
```

- `@` = dominio raíz (dominio.cl)
- `www` = subdominio (www.dominio.cl)
- TTL 900 = propaga en ~15 minutos

## Donweb (registrador .cl más común en Chile)

1. Login en donweb.com
2. Panel de control → buscar el dominio → Gestionar DNS
3. Modificar registro A existente con `@` → cambiar valor a `76.76.21.21`, TTL 900
4. Agregar/modificar CNAME para `www` → `cname.vercel-dns.com`, TTL 900

Nota: TTL disponibles en Donweb: 900 / 1000 / 14400 / 28000. Usar 900.

## Otros registradores

**NIC.cl:** Mis dominios → Gestionar → DNS → mismo proceso
**GoDaddy:** Panel → Mis dominios → Administrar → DNS
**Namecheap:** Dashboard → Manage → Advanced DNS → Host Records

## Verificar propagación

```bash
# Verificar registro A
nslookup dominiocliente.cl 8.8.8.8
# Debe retornar: 76.76.21.21

# Verificar CNAME
nslookup www.dominiocliente.cl 8.8.8.8
# Debe retornar: cname.vercel-dns.com

# Desde Vercel CLI
vercel domains inspect dominiocliente.cl
```

También verificar en: `whatsmydns.net` o `dnschecker.org`

## Tiempos de propagación

| TTL | Tiempo |
|-----|--------|
| 900 | 15-30 minutos |
| 3600 | 1-2 horas |
| 14400 | 4-6 horas |

## SSL automático

Vercel genera el certificado SSL automáticamente cuando detecta el DNS correcto. Proceso:
1. DNS configurado → Vercel verifica propiedad → Let's Encrypt genera certificado → HTTPS activo (~5-10 min)

Si SSL no activa después de 30 min: verificar que ambos registros DNS están correctos y esperar propagación completa.

## Redirect www ↔ raíz

Vercel lo maneja automáticamente. En Settings → Domains, elegir el primario (recomendado: www.dominio.cl). El otro queda como redirect.

## Checklist DNS
- [ ] Registro A: `@` → `76.76.21.21` (TTL 900)
- [ ] Registro CNAME: `www` → `cname.vercel-dns.com` (TTL 900)
- [ ] nslookup confirma los valores correctos
- [ ] Vercel detecta configuración (verde en dashboard)
- [ ] SSL activo (https:// funciona)
- [ ] Redirect www ↔ raíz configurado

→ Siguiente: `/analytics-setup` para configurar métricas.
