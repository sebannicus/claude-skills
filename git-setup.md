# Flujo Git Profesional para Proyectos de Cliente

Configura el repositorio con estrategia de ramas main/dev para control total sobre producción.

## Estrategia de ramas

```
main → Producción (lo que ven los visitantes del sitio live)
dev  → Taller de trabajo (donde siempre se trabaja)
```

Regla de oro: NUNCA trabajar directamente en main.

## Setup inicial

```bash
# 1. Inicializar en la carpeta del proyecto
git init

# 2. Primer commit en main
git add .
git commit -m "feat: proyecto inicial [nombre-cliente]"

# 3. Crear repo en GitHub (con gh CLI)
gh repo create nombre-cliente --public --source=. --remote=origin

# 4. Push main
git branch -M main
git push -u origin main

# 5. Crear y subir rama dev
git checkout -b dev
git push -u origin dev
git checkout main
```

## Flujo de trabajo diario

```bash
# Siempre empezar en dev
git checkout dev

# ... hacer cambios ...

git add .
git commit -m "tipo: descripción corta"
git push origin dev
# → Vercel genera preview URL automáticamente

# Cuando el cambio está OK → pasar a producción
git checkout main
git merge dev
git push origin main   # → Vercel despliega a producción
git checkout dev        # → Volver a dev
```

## Convención de commits

| Tipo | Cuándo |
|------|--------|
| `feat` | Nueva sección o funcionalidad |
| `fix` | Corrección de error visual o funcional |
| `style` | Colores, tipografía, espaciado |
| `content` | Textos, precios, datos del cliente |
| `seo` | Meta tags, schema, keywords |
| `chore` | Configuración, dependencias |
| `perf` | Optimizaciones de rendimiento |

Ejemplos:
```bash
git commit -m "feat: agregar sección testimonios"
git commit -m "content: actualizar precio paquete starter"
git commit -m "fix: corregir menú mobile en iOS Safari"
git commit -m "seo: actualizar H1 con keyword local"
```

## Conectar GitHub con Vercel para auto-deploy

1. Vercel Dashboard → Proyecto → Settings → Git
2. Connect Git Repository → GitHub
3. Si el repo no aparece: github.com/settings/installations → Vercel → Configure → agregar repo
4. Una vez conectado: push a `main` → deploy a producción automático

## Comandos de emergencia

```bash
# Deshacer último commit SIN perder cambios
git reset --soft HEAD~1

# Deshacer cambios en archivo específico
git checkout -- src/content/site.ts

# Ver diferencias antes de commit
git diff

# Sincronizar dev con main
git checkout dev && git merge main && git push origin dev
```

## Checklist Git
- [ ] .gitignore creado antes del primer commit
- [ ] Rama main creada y pusheada
- [ ] Rama dev creada y pusheada
- [ ] GitHub conectado a Vercel
- [ ] Auto-deploy verificado con push de prueba

→ Siguiente: `/deploy-vercel` para el despliegue.
