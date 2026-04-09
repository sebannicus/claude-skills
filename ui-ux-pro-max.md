# UI UX Pro Max — Inteligencia de Diseño

Sistema de inteligencia de diseño para construir interfaces profesionales. Proporciona recomendaciones de estilos UI, paletas de color por industria, tipografías y principios UX.

## Cómo usar este skill

Cuando el usuario invoque `/ui-ux-pro-max`, solicitar:
1. **Tipo de negocio/producto** (automotora, clínica, restaurante, consultoría, etc.)
2. **Mood o personalidad de marca** (profesional/serio, moderno/tech, cálido/amigable, lujoso, minimalista)
3. **Stack tecnológico** (astro, react, nextjs, html-tailwind, etc.)
4. **Si ya tiene colores de marca** o necesita recomendación

Con esa info, generar un sistema de diseño completo.

---

## Base de conocimiento: 67 Estilos UI

### Estilos dark/tech (para negocios tech, automotoras, industria)
- **Glassmorphism** — fondos traslúcidos con blur, bordes semitransparentes. Colores: azul-púrpura oscuro + blanco translúcido
- **Neumorphism** — sombras suaves extruidas del fondo. Monocromático, muy sutil
- **Cyberpunk** — neón brillante sobre negro. Verdes/magentas intensos, tipografía futurista
- **Dark Minimal** — espacios en negro, texto blanco, un solo acento de color vivo
- **Carbon** — textura de fibra de carbono, gris oscuro, toques dorados/rojos

### Estilos light/profesional (para servicios profesionales, salud, finanzas)
- **Corporate Clean** — blanco dominante, azul corporativo, tipografía sans-serif gruesa
- **Soft UI** — pasteles suaves, bordes redondeados, sombras muy sutiles
- **Swiss/International** — grid estricto, tipografía grande, mucho espacio en blanco
- **Editorial** — fotografías grandes, tipografía serif, layout asimétrico

### Estilos cálidos (para restaurantes, tiendas, bienestar)
- **Claymorphism** — formas redondeadas 3D tipo clay, colores saturados, sombras de color
- **Organic** — formas onduladas, texturas naturales, paleta tierra
- **Retro/Vintage** — tipografías de época, texturas grainy, colores desaturados

### Estilos modernos/creativos
- **Bento Grid** — cards de diferentes tamaños en grid, inspirado en Apple, muy en tendencia 2024-2025
- **Brutalist** — sin decoración, bordes negros gruesos, tipografía oversized
- **Gradient Mesh** — fondos con gradientes complejos tipo Aurora

---

## Base de conocimiento: 161 Paletas por Industria

### Automotriz / Mecánica
- **Opción A (Premium):** `#0D0D0D` fondo + `#E30613` acento + `#FFFFFF` texto — agresivo, energético
- **Opción B (Tecnológico):** `#0A0F1E` fondo + `#00D4FF` acento + `#CCCCCC` texto — deportivo, moderno
- **Opción C (Lujo):** `#111111` fondo + `#C9A84C` acento + `#F0EBE0` texto — premium, sofisticado

### Salud / Clínica / Estética
- **Opción A (Clínico):** `#FFFFFF` fondo + `#0068B4` acento + `#333333` texto — confianza, profesionalismo
- **Opción B (Premium):** `#F7F3EF` fondo + `#C9A84C` acento + `#2C2420` texto — lujo, exclusividad
- **Opción C (Moderno):** `#F0F8FC` fondo + `#04C4D9` acento + `#59343E` texto — fresco, innovador

### Servicios Digitales / Consultoría Tech
- **Opción A (Cinematic):** `#06060F` fondo + `#C9A84C` acento + `#F0EBE0` texto — aspiracional
- **Opción B (Azul Profesional):** `#F0F8FC` fondo + `#0477BF` acento + `#59343E` texto — confianza
- **Opción C (Dark Tech):** `#0A0A1A` fondo + `#7B6FFF` acento + `#E8E8F0` texto — innovación

### Restaurante / Food
- **Opción A (Elegante):** `#1A0A0A` fondo + `#C9A84C` acento + `#F0EBE0` texto — lujo gastronómico
- **Opción B (Fresco):** `#FAFAF5` fondo + `#4CAF50` acento + `#2D2D2D` texto — natural, saludable
- **Opción C (Urbano):** `#F5F0E8` fondo + `#E74C3C` acento + `#1A1A1A` texto — energético, casual

### Legal / Finanzas / Contabilidad
- **Opción A (Clásico):** `#FFFFFF` fondo + `#1B3A5C` acento + `#2C2C2C` texto — seriedad, confianza
- **Opción B (Moderno):** `#F8F9FA` fondo + `#2563EB` acento + `#1F2937` texto — profesional moderno

### Construcción / Inmobiliaria
- **Opción A (Sólido):** `#1A1A1A` fondo + `#F59E0B` acento + `#F5F5F5` texto — fuerza, calidad
- **Opción B (Premium):** `#FAFAF8` fondo + `#8B6914` acento + `#1F1F1F` texto — lujo, solidez

---

## Base de conocimiento: 57 Combinaciones Tipográficas

### Para negocios tech/automotriz (impacto + modernidad)
- Lato 900 para headlines + Lato 400 para cuerpo (stack actual Gautama — probado)
- Inter 800 + Inter 400
- Bebas Neue para headlines + Inter para cuerpo (extremo impacto)

### Para servicios profesionales (confianza + legibilidad)
- Lato 700 + Lato 400
- Montserrat 700 + Open Sans 400
- Raleway 600 + Lato 400

### Para negocios de lujo/premium (elegancia)
- Playfair Display 700 (serif) + Lato 400
- Cormorant Garamond + Raleway
- DM Serif Display + DM Sans

### Para negocios locales/amigables (cercanía)
- Nunito 700 + Nunito 400
- Poppins 600 + Poppins 400
- Quicksand 600 + Open Sans 400

---

## Base de conocimiento: 99 Principios UX

### Principios de conversión para landing pages

**Jerarquía visual:**
1. El usuario escanea en patrón F o Z — el CTA principal debe estar en el punto de atención
2. Un solo CTA primario por sección — no competir con dos botones del mismo peso
3. Los colores cálidos (rojo, naranja, amarillo) convierten mejor en CTAs que los fríos

**Prueba social:**
4. Las reseñas con foto de perfil y nombre real convierten 34% más que las anónimas
5. Los números específicos ("523 clientes") convierten más que los redondos ("500+ clientes")
6. Las métricas en el hero generan confianza inmediata antes de que el usuario lea el copy

**Reducción de fricción:**
7. El formulario de contacto más efectivo para negocios locales es WhatsApp — zero fricción
8. Mostrar precios aumenta la calidad del lead (filtra los que no pueden pagar)
9. El mensaje de WhatsApp precompletado aumenta el click-through al contacto
10. La sección de proceso ("cómo trabajamos") reduce la ansiedad de compra

**Copy:**
11. H1 debe responder: ¿qué haces? ¿para quién? ¿qué resultado obtendrán?
12. El subtítulo debe incluir los 3 diferenciadores más importantes
13. Evitar el pronombre "nosotros" — hablar de "tu" (el cliente) antes que de "nosotros"
14. Los FAQs deben cerrar las 4 objeciones principales: precio, tiempo, garantía, contrato

**Mobile first:**
15. 60-70% del tráfico local viene de mobile — diseñar mobile primero
16. Los botones en mobile deben tener mínimo 48px de altura (thumb-friendly)
17. El número de teléfono debe ser clickeable en mobile (`tel:`)

---

## Salida del skill

Al procesar la solicitud del usuario, entregar:

### Sistema de diseño recomendado para [tipo de negocio]

**Estilo UI recomendado:** [nombre + descripción de por qué aplica]

**Paleta primaria:**
```css
--color-bg:            [hex] — [descripción]
--color-bg-surface:    [hex] — [descripción]
--color-gold:          [hex] — [acento principal]
--color-gold-light:    [hex] — [hover]
--color-text-primary:  [hex] — [descripción]
--color-text-secondary:[hex] — [descripción]
```

**Tipografía recomendada:** [fuente] — [por qué aplica al rubro]
```html
<link href="https://fonts.googleapis.com/css2?family=[Fuente]:wght@300;400;700;900&display=swap" rel="stylesheet">
```

**Estructura de secciones recomendada:**
[lista de secciones con justificación según el rubro]

**Principios UX clave para este rubro:**
[lista de 3-5 principios específicos del negocio]
