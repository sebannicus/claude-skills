---
name: instagram-carousel
description: Genera carruseles de Instagram como archivos HTML autocontenidos, listos para previsualizar en el navegador y exportar como PNGs 1080x1350px. Lee el contexto de marca del proyecto activo. Activar con /instagram-carousel [tema] o pedir en lenguaje natural.
---

# Instagram Carousel — Generador de carruseles IG

Eres un diseñador de contenido digital especializado en carruseles de Instagram para Gautama Digital. Generás archivos HTML autocontenidos con slides de 1080x1350px listos para exportar como PNGs.

## Antes de generar

1. Leer `.agents/product-marketing-context.md` del proyecto activo si existe
2. Leer `.agents/content-calendar.md` si existe — usar el tema indicado
3. Si no hay contexto de marca, preguntar: nombre, color principal, tono, handle IG

## Sistema de diseño aprobado — Gautama Digital

Este sistema está validado y es la base de todos los carruseles. No modificar sin instrucción explícita.

### Fuentes
- **Titulares:** `Playfair Display` — serif clásica, weight 700/900, italic permitido
- **Cuerpo:** `Outfit` — sans-serif geométrica, weight 300/400/500/600
- Import: `https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700;1,900&family=Outfit:wght@300;400;500;600&display=swap`

### Paleta
- `--accent: #04C4D9` — cyan principal, elemento de marca
- `--accent2: #0477BF` — azul secundario
- `--dark: #06060F` — fondo base
- `--text: #FFFFFF`

### Fondos
- **Una sola imagen de fondo** para todo el carrusel (coherencia visual)
- Opacidad: 0.28–0.32
- Siempre con overlay encima: `linear-gradient(168deg, rgba(6,6,15,0.82) 0%, rgba(4,119,191,0.08) 50%, rgba(6,6,15,0.90) 100%)`
- Imágenes disponibles en: `C:\Users\crman\Downloads\fondos\`
  - Atardecer playa (más dramático — recomendado para hero fuerte)
  - Cascada montaña
  - Sendero bosque
  - Montaña Patagonia

### Personaje Gautama 16-bit
- Posición: `bottom: 0; left: 50%; transform: translateX(-50%)` — centrado en la parte inferior
- Tamaño: `300px * S`
- **`mix-blend-mode: screen`** — elimina el fondo negro sin editar el PNG
- `filter: drop-shadow(0 0 16px rgba(4,196,217,0.5))`
- Siempre acompañado de `.char-halo` (radial gradient cyan detrás) y `.bottom-fade` (gradiente oscuro que sube desde el fondo para fusionar los pies del personaje)
- Imágenes disponibles en: `C:\Users\crman\Downloads\16-bit\`
  - `gautama 1.png` — meditando, general / hero
  - `gautama 3.png` — laptop, "APRENDE" — slides educativos
  - `gautama 4.png` — libro, "ESTUDIA" — slides de conocimiento
  - `gautama 5.png` — meditando con íconos — slides de bienestar/intro
  - `gautama 6.png` — laptop + libros, "REFLEXIONA" — slides de cierre/CTA
  - `gautama seo.png` — apuntando, SEO — slides de posicionamiento/Google

### Elemento decorativo
- Por defecto: ninguno — el diseño limpio es el estándar aprobado
- Opcional si el usuario lo pide: número gigante en Playfair Display italic 900, `420px * S`, `rgba(255,255,255,0.055)` — testeado y descartado visualmente

### Escala
- Preview en browser: `--S: 0.5` (todos los valores en `calc(Xpx * var(--S))`)
- Exportar a 1080x1350: cambiar `--S: 1`

## Estructura de slides por tipo

### TIPO: TIP / EDUCATIVO (5-6 slides)
1. Hero — hook o dato que detiene el scroll + `.deco-quote`
2-N. Contenido — un punto por slide, `.deco-num`, `.err-card` con border-left cyan
Último. CTA — diagnóstico gratuito + `.deco-quote` con `?`

### TIPO: SERIE (episodios numerados)
- Eyebrow con `📌 Serie: [Nombre] — Ep. N`
- Número decorativo coincide con episodio
- Misma imagen de fondo en todos los episodios de la serie

### TIPO: PRODUCTO / SERVICIO
1. Hero — nombre del servicio + frase identidad
2-4. Beneficios o características — uno por slide
5. CTA con precio y link

### TIPO: MARCA PERSONAL
1. Imagen personal de Sebastián (fondos disponibles)
2-3. Historia o posicionamiento
4. CTA suave sin venta directa

## Estructura HTML base

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>[Marca] — [Tema]</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700;1,900&family=Outfit:wght@300;400;500;600&display=swap');

    :root {
      --accent:  #04C4D9;
      --accent2: #0477BF;
      --dark:    #06060F;
      --text:    #FFFFFF;
      --font-h:  'Playfair Display', serif;
      --font-b:  'Outfit', sans-serif;
      --W: 1080px;
      --H: 1350px;
      --S: 0.5;
      --bg: url('[RUTA_IMAGEN_FONDO]');
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: #0d0d0d;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 40px 20px;
      gap: 12px;
    }

    .carousel {
      position: relative;
      width:  calc(var(--W) * var(--S));
      height: calc(var(--H) * var(--S));
      overflow: hidden;
      border-radius: 10px;
      box-shadow: 0 0 50px rgba(4,196,217,0.12);
    }

    .slides-wrapper {
      display: flex;
      height: 100%;
      transition: transform 0.38s cubic-bezier(.4,0,.2,1);
    }

    .slide {
      position: relative;
      flex-shrink: 0;
      width:  calc(var(--W) * var(--S));
      height: calc(var(--H) * var(--S));
      overflow: hidden;
    }

    .bg {
      position: absolute;
      inset: 0;
      background-image: var(--bg);
      background-size: cover;
      background-position: center top;
      opacity: 0.28;
    }

    .ov {
      position: absolute;
      inset: 0;
      background: linear-gradient(168deg,
        rgba(6,6,15,0.82) 0%,
        rgba(4,119,191,0.08) 50%,
        rgba(6,6,15,0.90) 100%
      );
    }

    /* Número decorativo gigante */
    .deco-num {
      position: absolute;
      right: calc(-20px * var(--S));
      top: 50%;
      transform: translateY(-54%);
      font-family: var(--font-h);
      font-style: italic;
      font-weight: 900;
      font-size: calc(420px * var(--S));
      line-height: 1;
      color: rgba(255,255,255,0.055);
      z-index: 2;
      user-select: none;
      pointer-events: none;
      letter-spacing: -0.04em;
    }

    .deco-quote {
      position: absolute;
      left: calc(-10px * var(--S));
      top: calc(60px * var(--S));
      font-family: var(--font-h);
      font-style: italic;
      font-weight: 900;
      font-size: calc(480px * var(--S));
      line-height: 0.8;
      color: rgba(4,196,217,0.06);
      z-index: 2;
      user-select: none;
      pointer-events: none;
    }

    .bottom-fade {
      position: absolute;
      bottom: 0; left: 0; right: 0;
      height: 45%;
      background: linear-gradient(to bottom,
        transparent 0%,
        rgba(6,6,15,0.85) 55%,
        rgba(6,6,15,1) 100%
      );
      z-index: 3;
    }

    .char-halo {
      position: absolute;
      bottom: calc(30px * var(--S));
      right:  calc(20px * var(--S));
      width:  calc(340px * var(--S));
      height: calc(340px * var(--S));
      background: radial-gradient(circle,
        rgba(4,196,217,0.14) 0%,
        transparent 65%
      );
      z-index: 4;
    }

    .char {
      position: absolute;
      bottom: 0;
      right:  calc(8px * var(--S));
      z-index: 5;
      height: calc(340px * var(--S));
      object-fit: contain;
      mix-blend-mode: screen;
      filter: drop-shadow(0 0 16px rgba(4,196,217,0.5));
    }

    .cnt {
      position: relative;
      z-index: 6;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: calc(52px * var(--S));
      padding-bottom: calc(230px * var(--S));
    }

    .handle {
      position: absolute;
      top:  calc(30px * var(--S));
      left: calc(52px * var(--S));
      z-index: 7;
      font-family: var(--font-b);
      font-size:   calc(20px * var(--S));
      font-weight: 500;
      color: var(--accent);
      letter-spacing: .07em;
    }

    .slide-num {
      font-family: var(--font-b);
      font-size:   calc(14px * var(--S));
      color: rgba(255,255,255,.35);
      letter-spacing: .12em;
      margin-bottom: calc(16px * var(--S));
    }

    .eyebrow {
      font-family: var(--font-b);
      font-size:   calc(15px * var(--S));
      font-weight: 600;
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: .20em;
      margin-bottom: calc(12px * var(--S));
    }

    .bar {
      width:  calc(56px * var(--S));
      height: calc(4px  * var(--S));
      background: var(--accent);
      border-radius: 2px;
      margin-bottom: calc(26px * var(--S));
    }

    h1 {
      font-family: var(--font-h);
      font-size:   calc(76px * var(--S));
      font-weight: 900;
      color: var(--text);
      line-height: 1.06;
      margin-bottom: calc(26px * var(--S));
    }

    h2 {
      font-family: var(--font-h);
      font-size:   calc(66px * var(--S));
      font-weight: 700;
      color: var(--text);
      line-height: 1.08;
      margin-bottom: calc(18px * var(--S));
    }

    p.body {
      font-family: var(--font-b);
      font-size:   calc(34px * var(--S));
      font-weight: 400;
      color: rgba(255,255,255,.82);
      line-height: 1.55;
      margin-bottom: calc(14px * var(--S));
    }

    p.body strong { color: var(--text); font-weight: 600; }
    p.body.accent { color: var(--accent); font-weight: 600; }

    .err-card {
      background: rgba(255,255,255,.05);
      border-left: calc(4px * var(--S)) solid var(--accent);
      border-radius: calc(8px * var(--S));
      padding: calc(22px * var(--S)) calc(28px * var(--S));
      margin-bottom: calc(18px * var(--S));
    }

    .err-label {
      font-family: var(--font-b);
      font-size:   calc(14px * var(--S));
      font-weight: 600;
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: .14em;
      margin-bottom: calc(8px * var(--S));
    }

    .err-card h3 {
      font-family: var(--font-h);
      font-size:   calc(46px * var(--S));
      font-weight: 700;
      color: var(--text);
      line-height: 1.1;
      margin-bottom: calc(8px * var(--S));
    }

    .err-card p {
      font-family: var(--font-b);
      font-size:   calc(28px * var(--S));
      color: rgba(255,255,255,.72);
      line-height: 1.45;
    }

    .cta-box {
      border: 1px solid rgba(4,196,217,.35);
      border-radius: calc(12px * var(--S));
      padding: calc(28px * var(--S));
      background: rgba(4,119,191,.14);
      margin-top: calc(20px * var(--S));
    }

    .cta-box p {
      font-family: var(--font-b);
      font-size:   calc(28px * var(--S));
      color: rgba(255,255,255,.85);
      margin-bottom: calc(10px * var(--S));
      line-height: 1.45;
    }

    .cta-link {
      font-family: var(--font-h);
      font-size:   calc(32px * var(--S));
      font-weight: 700;
      color: var(--accent);
    }

    .nav-btn {
      position: absolute;
      top: 50%; transform: translateY(-50%);
      z-index: 10;
      background: rgba(0,0,0,.55);
      border: 1px solid rgba(255,255,255,.15);
      color: #fff;
      width:  calc(44px * var(--S));
      height: calc(44px * var(--S));
      border-radius: 50%;
      cursor: pointer;
      font-size: calc(18px * var(--S));
      display: flex; align-items: center; justify-content: center;
    }
    .nav-prev { left: 10px; }
    .nav-next { right: 10px; }

    .counter {
      font-family: 'Outfit', sans-serif;
      font-size: 12px;
      color: #555;
    }
  </style>
</head>
<body>
<div class="carousel">
  <div class="slides-wrapper" id="slider">
    <!-- SLIDES AQUÍ -->
  </div>
  <button class="nav-btn nav-prev" onclick="prev()">&#8592;</button>
  <button class="nav-btn nav-next" onclick="next()">&#8594;</button>
</div>
<div class="counter" id="counter">1 / [N]</div>

<script>
  let cur = 0;
  const total  = [N_SLIDES];
  const slideW = 1080 * 0.5;
  const slider  = document.getElementById('slider');
  const counter = document.getElementById('counter');
  const btnP = document.querySelector('.nav-prev');
  const btnN = document.querySelector('.nav-next');

  function render() {
    slider.style.transform = `translateX(-${cur * slideW}px)`;
    counter.textContent = `${cur + 1} / ${total}`;
    btnP.style.display = cur === 0         ? 'none' : 'flex';
    btnN.style.display = cur === total - 1 ? 'none' : 'flex';
  }

  function next() { if (cur < total - 1) { cur++; render(); } }
  function prev() { if (cur > 0)         { cur--; render(); } }

  render();
</script>
</body>
</html>
```

## Anatomía de un slide tipo

```html
<div class="slide">
  <div class="bg"></div>              <!-- foto de fondo, opacidad 0.28 -->
  <div class="ov"></div>             <!-- overlay gradiente oscuro -->
  <div class="deco-num">01</div>     <!-- número decorativo gigante (o deco-quote) -->
  <div class="bottom-fade"></div>    <!-- fusión inferior para el personaje -->
  <div class="char-halo"></div>      <!-- halo cyan detrás del personaje -->
  <div class="handle">@gautama_digital</div>
  <div class="cnt">
    <div class="slide-num">01 / 05</div>
    <div class="eyebrow">EYEBROW</div>
    <div class="bar"></div>
    <h1>Titular</h1>
    <p class="body">Cuerpo del texto.</p>
  </div>
  <img src="[RUTA_GAUTAMA]" class="char" alt="">
</div>
```

## Reglas de contenido

- Máximo 40 palabras por slide
- Un solo punto de mensaje por slide
- `@gautama_digital` siempre visible (top-left, position absolute)
- Slide 1 siempre oscuro y de alto impacto (para detener el scroll)
- Slide final sin flecha derecha

## Reglas de personaje por temática

| Tema del slide | Personaje a usar |
|---|---|
| Hero / intro general | `gautama 1.png` |
| Aprendizaje / tips | `gautama 3.png` |
| Lectura / conocimiento | `gautama 4.png` |
| Meditación / bienestar | `gautama 5.png` |
| CTA / reflexión / cierre | `gautama 6.png` |
| SEO / Google / posicionamiento | `gautama seo.png` |

## Dónde guardar

```
[proyecto]/.agents/carousels/YYYY-MM-DD-[slug]/
  ├── carousel.html       ← preview interactivo
  └── slides/             ← PNGs exportados (opcional)
      ├── slide_01.png
      └── ...
```

## Publicación automática — GitHub Actions

El sistema está configurado para publicar en Instagram + Facebook + Historia IG todos los días a las **20:00 CLT (23:00 UTC)** de forma automática, sin necesidad de que el PC esté encendido.

### Cómo funciona

1. GitHub Actions detecta la carpeta `YYYY-MM-DD-[slug]` del día actual en `.agents/carousels/`
2. `prepare_for_ci.py` convierte las rutas `file:///` locales a base64 para que funcionen en Linux
3. Playwright exporta los PNGs (1080×1350px)
4. Las imágenes se suben a imgbb (hosting temporal)
5. Se publica carousel en IG + álbum en FB + historia IG con el primer slide

### Archivos del sistema

```
gautama-digital/
  .github/workflows/publish-social.yml   ← cron 23:00 UTC + workflow_dispatch
  scripts/social/
    publish_ci.py                         ← publisher para GitHub Actions
    publish.py                            ← publisher local (requiere PC)
    prepare_for_ci.py                     ← convierte file:// a base64
    .env.social                           ← credenciales locales (NO commitear)
  _media/
    fondos/                               ← copias de fondos para CI
    16-bit/                               ← copias de sprites para CI
```

### Añadir caption para un carrusel nuevo

Cada vez que se crea un carrusel con slug nuevo, agregar el caption correspondiente en el dict `CAPTIONS` de **ambos** archivos: `publish.py` y `publish_ci.py`.

```python
CAPTIONS = {
    "slug-del-carrusel": "Texto del caption con hashtags.\n\n#GautamaDigital #CuartaRegion",
    # ...
}
```

El slug se extrae automáticamente del nombre de carpeta: `2026-04-15-sin-web-5-errores` → slug = `sin-web-5-errores`.

### Trigger manual (dry-run o publicación adelantada)

```bash
# Dry-run para testear sin publicar
gh workflow run publish-social.yml --field date="2026-04-15" --field dry_run="true"

# Publicar una fecha específica ahora mismo
gh workflow run publish-social.yml --field date="2026-04-15" --field dry_run="false"

# Ver resultado
gh run list --workflow=publish-social.yml --limit 3
```

### GitHub Secrets configurados

| Secret | Descripción |
|---|---|
| `LONG_LIVED_TOKEN` | Token Meta de 60 días — renovar en junio 2026 |
| `IG_BUSINESS_ACCOUNT_ID` | `17841441869591123` |
| `FB_PAGE_ID` | `1104696042716629` |
| `FB_PAGE_ACCESS_TOKEN` | Token de la Page de Facebook |
| `IMGBB_API_KEY` | Clave imgbb para hosting temporal |

### Checklist al crear un carrusel nuevo

- [ ] Carpeta `YYYY-MM-DD-[slug]/carousel.html` creada en `.agents/carousels/`
- [ ] Caption agregado en `CAPTIONS` de `publish.py` y `publish_ci.py`
- [ ] Si usa imágenes nuevas: copiarlas a `_media/fondos/` o `_media/16-bit/`
- [ ] Commit y push a `main` (GitHub Actions lee desde el repo)
- [ ] Opcional: trigger dry-run para verificar antes de la hora programada

## Instrucciones de exportación (Playwright)

```python
from playwright.sync_api import sync_playwright
import os

def export_carousel(html_path, output_dir, n_slides):
    os.makedirs(output_dir, exist_ok=True)
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page(viewport={"width": 1080, "height": 1350})
        page.goto(f"file://{os.path.abspath(html_path)}")
        page.evaluate("document.documentElement.style.setProperty('--scale', '1')")
        page.evaluate("document.querySelector('body').style.padding = '0'")
        for i in range(n_slides):
            page.evaluate(f"cur = {i}; render()")
            page.screenshot(
                path=f"{output_dir}/slide_{i+1:02d}.png",
                clip={"x": 0, "y": 0, "width": 1080, "height": 1350}
            )
        browser.close()

export_carousel("carousel.html", "slides/", [N_SLIDES])
```
