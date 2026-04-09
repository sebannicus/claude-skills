# Despliegue en Vercel

Vercel es el hosting ideal para sitios Astro estáticos. Free tier suficiente para cualquier cliente local chileno.

## Setup inicial (primera vez)

```bash
# Instalar Vercel CLI si no está instalado
npm install -g vercel

# Login
vercel login
# Abre browser — autenticar con cuenta del proyecto (no la personal)

# Primer deploy desde la carpeta del proyecto
cd C:/Users/crman/Downloads/Claude/NOMBRE-CLIENTE
vercel --yes
# Vercel detecta Astro automáticamente
```

## Agregar dominio del cliente

```bash
vercel domains add www.dominiocliente.cl
vercel domains add dominiocliente.cl
```

Vercel devuelve los registros DNS necesarios → ir a `/dns-setup`.

## Deploys siguientes

```bash
# Deploy a producción manual
vercel --prod

# O automático via push a main (una vez conectado a GitHub)
git push origin main
```

## Configuración en dashboard de Vercel

**Build & Development Settings:**
- Framework Preset: Astro
- Build Command: npm run build
- Output Directory: dist

**Domain Settings:**
- Primary: www.dominiocliente.cl
- Redirect: dominiocliente.cl → www (Vercel lo maneja automáticamente)

## Activar Vercel Analytics

Dashboard → proyecto → Analytics → Enable

Métricas gratuitas hasta 2,500 eventos/mes:
- LCP, CLS, FID/INP (Core Web Vitals)
- Visitantes únicos, páginas más visitadas

## Comandos útiles

```bash
vercel ls                          # Ver deployments
vercel domains ls                  # Ver dominios configurados
vercel domains inspect dominio.cl  # Estado del dominio
vercel redeploy URL                # Redesplegar deployment específico
vercel inspect URL --logs          # Ver logs de un deployment
```

## Estructura de cuentas recomendada

Usar cuenta única (gautamadigital33@gmail.com) en Vercel, con cada cliente como proyecto separado. Al terminar el proyecto, se puede transferir el ownership al cliente.

## Checklist Vercel
- [ ] vercel CLI instalado
- [ ] Login con cuenta del proyecto
- [ ] Primer deploy exitoso
- [ ] Dominio agregado en Vercel
- [ ] DNS configurado (ver `/dns-setup`)
- [ ] SSL activo (HTTPS verde)
- [ ] GitHub conectado para auto-deploy
- [ ] Auto-deploy verificado
- [ ] Vercel Analytics activado

→ Siguiente: `/dns-setup` para configurar registros DNS.
