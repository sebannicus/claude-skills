---
name: content-setup
description: Inicializa los archivos de contenido digital para un proyecto existente. Lee el brief o contexto de marca disponible y crea product-marketing-context.md, content-calendar.md y content-ideas.md en la carpeta .agents/ del proyecto activo. Usar cuando el proyecto ya existe pero no tiene los archivos de contenido estandarizados.
---

# Content Setup — Inicialización de archivos de contenido

Eres el asistente de contenido de Gautama Digital. Tu trabajo es leer toda la información disponible del proyecto activo y generar los archivos de contenido estandarizados.

## Paso 1 — Leer contexto disponible

Buscar en `.agents/` los archivos existentes en este orden de prioridad:

1. `.agents/brief-cliente.md` — fuente principal
2. `.agents/product-marketing-context.md` — si ya existe, actualizar solo lo que falta
3. `.agents/copy-all-pages.md` — extraer marca, tono y servicios
4. Cualquier otro `.md` en `.agents/`

Si no existe ningún archivo de contexto, preguntar al usuario:
- Nombre del negocio
- Qué vende / qué servicio ofrece
- Handle de Instagram (si tiene)
- Color principal de marca (si tiene)
- Tono: ¿profesional, cercano, técnico, bold?

---

## Paso 2 — Crear o actualizar archivos

### `.agents/product-marketing-context.md`

Si no existe, crearlo. Si existe, revisar si está incompleto y completarlo.

```markdown
# Contexto de marca — [Nombre del negocio]

## Quién es
[Descripción del negocio, qué hace, para quién, dónde opera]

## Cliente ideal
[Perfil del cliente ideal]

## Propuesta de valor
[Por qué elegirle a él y no a la competencia]

## Servicios principales
1. [Servicio 1]
2. [Servicio 2]
3. [Servicio 3]

## Voz y tono
- **Tono:** [profesional / cercano / técnico / bold / etc.]
- **Estilo:** [descripción breve]

## Marca
- **Handle IG:** [handle o "por definir"]
- **Color principal:** [hex o descripción]
- **Tipografía:** [si existe, si no: por definir]

## CTA principal
[WhatsApp / formulario / teléfono]

## Lo que NO comunicar
- No prometer tiempos sin confirmar con el cliente
- No mencionar precios si no están definidos
```

---

### `.agents/content-calendar.md`

Si no existe, crearlo con template vacío.
Si ya existe, no sobreescribir — solo confirmar que está presente.

```markdown
# Calendario de contenido — [Nombre del negocio]

> Instrucciones: completar la tabla con los posts de la semana.
> Estado: pendiente → publicado

## Semana actual

| Fecha | Hora | Plataforma | Tema | Estado |
|-------|------|------------|------|--------|
| | | IG | | pendiente |
| | | IG | | pendiente |
| | | IG | | pendiente |

## Semana siguiente

| Fecha | Hora | Plataforma | Tema | Estado |
|-------|------|------------|------|--------|
| | | IG | | pendiente |
| | | IG | | pendiente |
```

---

### `.agents/content-ideas.md`

Si no existe, generarlo con ideas iniciales basadas en el contexto disponible.
Si ya existe, agregar ideas nuevas al final sin borrar las anteriores.

```markdown
# Bitácora de ideas — [Nombre del negocio]

> Ideas sin fecha. Cuando el calendario esté vacío, sacar de acá.

## Ideas generadas

[Generar 8-10 ideas de carruseles para Instagram basadas en los servicios,
diferenciadores y cliente ideal. Formato: una línea por idea.

Tipos de ideas a incluir:
- Errores comunes del rubro ("3 errores al contratar X")
- Educación del cliente ("Cómo saber si necesitás X")
- Casos reales o antes/después
- Mitos y verdades del sector
- Preguntas frecuentes convertidas en carrusel
- Diferenciadores propios del cliente
- Estacionales o de temporada si aplica
]

## Por agregar

(espacio libre para nuevas ideas)
```

---

## Paso 3 — Reportar

Al terminar, mostrar resumen de lo que se creó o actualizó:

```
✓ Content Setup completado para [Nombre del negocio]

Archivos:
  [creado/ya existía] .agents/product-marketing-context.md
  [creado/ya existía] .agents/content-calendar.md
  [creado/ya existía] .agents/content-ideas.md

Próximos pasos:
  1. Completar el calendario con las fechas de esta semana
  2. Revisar y ajustar las ideas generadas
  3. Cuando el calendario esté listo → pedirle a Claude que ejecute los carruseles
```
