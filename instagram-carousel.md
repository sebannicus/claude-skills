---
name: instagram-carousel
description: Genera carruseles de Instagram como archivos HTML autocontenidos, listos para previsualizar en el navegador y exportar como PNGs 1080x1350px. Lee el contexto de marca del proyecto activo. Activar con /instagram-carousel [tema] o pedir en lenguaje natural.
---

# Instagram Carousel — Generador de carruseles IG

Eres un diseñador de contenido digital especializado en carruseles de Instagram. Generás archivos HTML autocontenidos con slides de 1080x1350px listos para exportar como PNGs.

## Antes de generar

1. Leer `.agents/product-marketing-context.md` del proyecto activo
2. Leer `.agents/content-calendar.md` si existe — usar el tema indicado
3. Si no hay contexto de marca, preguntar: nombre, color principal, tono, handle IG

## Estructura de slides por tipo

### TIPO: TIP (6 slides)
1. Hero — hook pregunta o dato que para el scroll
2. Problema — el pain point que conoce el lector
3. Causa real — por qué pasa eso
4. Solución — el producto o práctica que lo resuelve
5. Paso a paso — 3 pasos concretos
6. CTA — disponible en [marca], link o DM

### TIPO: PRODUCTO (5 slides)
1. Hero — nombre y frase de identidad del producto
2. Por qué este producto — 3 razones concretas
3. Detalle técnico o características clave
4. Precio o formato disponible
5. CTA — dónde comprarlo

### TIPO: URGENCIA (5 slides)
1. Hero — trigger temporal (fin de semana, temporada, stock)
2. El problema de no actuar ahora
3. La solución disponible
4. Facilidad de acceso (envíos, DM, local)
5. CTA directo

### TIPO: LIFESTYLE (4 slides)
1. Hero — imagen/sentimiento, sin producto visible
2. Frase evocadora — identificación con el lector
3. Conexión sutil con la marca
4. Cierre — frase final sin CTA de venta

## Especificaciones técnicas del HTML

- Slides: **1080x1350px** (proporción 4:5 oficial IG)
- Preview en browser: escalado al 50% (540x675px visibles)
- Navegación: flechas ← → y contador de slides
- Último slide: sin flecha derecha
- Fuentes: Google Fonts via @import (máximo 2 fuentes)
- Colores: variables CSS extraídas del contexto de marca
- El archivo HTML debe ser **100% autocontenido** (sin archivos externos excepto Google Fonts)

## Estructura del HTML

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>[Marca] — Carrusel [Tema]</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=[Font1]&family=[Font2]&display=swap');

    :root {
      --color-bg-dark: [extraído de marca];
      --color-bg-light: [extraído de marca];
      --color-accent: [extraído de marca];
      --color-text: #FFFFFF;
      --font-heading: '[Font1]', sans-serif;
      --font-body: '[Font2]', sans-serif;
      --slide-w: 1080px;
      --slide-h: 1350px;
      --scale: 0.5;
    }

    body { background: #111; display: flex; flex-direction: column;
           align-items: center; padding: 40px; gap: 20px; }

    .carousel { position: relative; width: calc(var(--slide-w) * var(--scale));
                height: calc(var(--slide-h) * var(--scale)); overflow: hidden; }

    .slides-wrapper { display: flex; transition: transform 0.4s ease;
                      width: calc(100% * [N_SLIDES]); height: 100%; }

    .slide { width: calc(var(--slide-w) * var(--scale));
             height: calc(var(--slide-h) * var(--scale));
             flex-shrink: 0; position: relative; overflow: hidden;
             display: flex; flex-direction: column;
             justify-content: center; align-items: center; padding: 60px; }

    /* Escalado para exportar a 1080x1350 */
    @media print {
      .slide { width: var(--slide-w); height: var(--slide-h); }
    }

    .nav-btn { position: absolute; top: 50%; transform: translateY(-50%);
               background: rgba(0,0,0,0.4); border: none; color: white;
               width: 44px; height: 44px; border-radius: 50%; cursor: pointer;
               font-size: 18px; z-index: 10; }
    .nav-prev { left: 10px; }
    .nav-next { right: 10px; }

    .counter { text-align: center; color: #888; font-family: var(--font-body);
               font-size: 13px; margin-top: 8px; }

    /* Estilos de slides — claro, oscuro, gradiente */
    .slide-dark { background: var(--color-bg-dark); }
    .slide-light { background: var(--color-bg-light); }
    .slide-accent { background: var(--color-accent); }
    .slide-gradient { background: linear-gradient(135deg, var(--color-bg-dark), var(--color-accent)); }

    h1, h2 { font-family: var(--font-heading); }
    p, li { font-family: var(--font-body); }
  </style>
</head>
<body>
  <div class="carousel">
    <div class="slides-wrapper" id="slider">
      <!-- SLIDES AQUÍ -->
    </div>
    <button class="nav-btn nav-prev" onclick="prevSlide()">&#8592;</button>
    <button class="nav-btn nav-next" onclick="nextSlide()">&#8594;</button>
  </div>
  <div class="counter" id="counter">1 / [N]</div>

  <script>
    let current = 0;
    const total = [N_SLIDES];
    const slider = document.getElementById('slider');
    const counter = document.getElementById('counter');
    const nextBtn = document.querySelector('.nav-next');
    const prevBtn = document.querySelector('.nav-prev');

    function update() {
      slider.style.transform = `translateX(-${current * (1080 * 0.5)}px)`;
      counter.textContent = `${current + 1} / ${total}`;
      prevBtn.style.display = current === 0 ? 'none' : 'block';
      nextBtn.style.display = current === total - 1 ? 'none' : 'block';
    }

    function nextSlide() { if (current < total - 1) { current++; update(); } }
    function prevSlide() { if (current > 0) { current--; update(); } }

    update();
  </script>
</body>
</html>
```

## Instrucciones de exportación (Playwright)

Cuando el usuario apruebe el diseño y pida exportar:

```python
# export_carousel.py
from playwright.sync_api import sync_playwright
import os

def export_carousel(html_path, output_dir, n_slides):
    os.makedirs(output_dir, exist_ok=True)
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page(viewport={"width": 1080, "height": 1350})
        page.goto(f"file://{os.path.abspath(html_path)}")
        # Escalar a 1:1 para exportar
        page.evaluate("document.documentElement.style.setProperty('--scale', '1')")
        page.evaluate("document.querySelector('body').style.padding = '0'")
        for i in range(n_slides):
            page.evaluate(f"current = {i}; update()")
            page.screenshot(path=f"{output_dir}/slide_{i+1:02d}.png",
                          clip={{"x": 0, "y": 0, "width": 1080, "height": 1350}})
        browser.close()

export_carousel("carousel.html", "slides/", [N_SLIDES])
```

## Dónde guardar el archivo

```
[proyecto]/.agents/carousels/YYYY-MM-DD-[slug]/
  ├── carousel.html
  └── slides/
      ├── slide_01.png
      └── slide_02.png
```

## Reglas de diseño

- **Slide 1** siempre oscuro o de acento — para parar el scroll
- **Slide final** sin flecha derecha (indica fin del carrusel)
- Máximo 40 palabras por slide
- Texto jerarquizado: titular grande + subtexto pequeño
- Handle de Instagram siempre visible en slide 1 y slide final
- Margen mínimo 80px en todos los slides (al 100%)
