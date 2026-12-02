# P2 — Tipografía, espaciado y componente Button (DS-SaludTec)

> **Objetivo:** definir la escala tipográfica y de espaciado, diagnosticar el botón heredado y especificar un componente Button con 12 variantes usando auto layout y tokens de P1.
> **Regla de honestidad:** las secciones de implementación son **especificación + pasos**. No se declaran "completadas" hasta existir captura real de Figma.

## 1. Escala modular

Base `16 px`, razón `1.25`: `16 × 1.25ⁿ` para n = 1…4.

| n | Cálculo | Valor | Ajuste a múltiplo de 4 |
|---|---:|---:|---:|
| 1 | 16 × 1.25 | 20.00 | **20** |
| 2 | 20 × 1.25 | 25.00 | **24** |
| 3 | 25 × 1.25 | 31.25 | **32** |
| 4 | 31.25 × 1.25 | 39.0625 | **40** |

**Por qué 20/24/32/40:** se **aproxima cada valor al múltiplo de 4 más cercano** para mantener una retícula consistente (no es redondeo convencional):
- 25 → 24 (múltiplo de 4 más cercano; 28 quedaría 3 px arriba).
- 31.25 → 32 (0.75 px de diferencia).
- 39.0625 → 40 (0.94 px de diferencia).
El **interlineado** también se fija en múltiplos de 4 (16, 20, 24, 28, 32, 40, 48) para alinear líneas a la retícula.

Escala resultante: **16 (base), 20, 24, 32, 40** px.

## 2. Mapeo de los 8 tamaños del prototipo

| Tamaño actual del prototipo | Estilo asignado | Justificación |
|---:|---|---|
| 13 px | `Caption` (12) | 13 equidista de 12/14; se baja a 12 por ser metadato/etiqueta auxiliar y evitar un tamaño único. |
| 14 px | `Body/Small` (14) | Coincidencia exacta con el escalón 14. |
| 15 px | `Body/Regular` (16) | 15 está entre 14 y 16; se sube a 16 para lectura y controles estándar. |
| 17 px | `Body/Large` (18) | 17 está entre 16 y 18; se sube a 18 por ser texto destacado. |
| 18 px | `Body/Large` (18) | Coincidencia exacta con el escalón 18. |
| 22 px | `Heading/H2` (24) | 22 está entre 20 y 24; se lleva a 24 para encabezado de sección. |
| 26 px | `Heading/H2` (24) | 26 está entre 24 y 28; converge a 24 (elimina el casi-duplicado con 22). |
| 30 px | `Heading/H1` (32) | 30 está entre 28 y 32; se lleva a 32 por encabezado de página. |

**Resultado:** 8 tamaños originales → 6 escalones reales (12, 14, 16, 18, 24, 32), eliminando 15/17/22/26/30 como valores aislados.

## 3. Text Styles, Spacing, Radius y Elevation

### 3.1 Ocho Text Styles (Heading/Display → Caption)

| # | Text Style | Tamaño | Peso | Interlineado | Uso orientativo |
|---:|---|---:|---|---:|---|
| 1 | `Heading/Display` | 40 | Bold 700 | 48 | Título principal destacado |
| 2 | `Heading/H1` | 32 | Bold 700 | 40 | Encabezado de página |
| 3 | `Heading/H2` | 24 | SemiBold 600 | 32 | Encabezado de sección |
| 4 | `Heading/H3` | 20 | SemiBold 600 | 28 | Encabezado pequeño |
| 5 | `Body/Large` | 18 | Regular 400 | 28 | Texto destacado |
| 6 | `Body/Regular` | 16 | Regular 400 | 24 | Texto estándar |
| 7 | `Body/Small` | 14 | Regular 400 | 20 | Texto secundario |
| 8 | `Caption` | 12 | Medium 500 | 16 | Metadatos y etiquetas auxiliares |

> Propuesta: usar la familia **Inter** (ya presente en el prototipo: "Inter Medium 15"). Peso y line-height son decisiones de implementación; documentar en Figma.

### 3.2 Colección `Spacing` (space/4 … space/48)

| Token | Valor | Uso típico |
|---|---:|---|
| `space/4` | 4 px | Separación mínima, icono-texto |
| `space/8` | 8 px | Gap interno de botones |
| `space/12` | 12 px | Padding vertical de controles |
| `space/16` | 16 px | Gap entre bloques |
| `space/20` | 20 px | Separación de grupos |
| `space/24` | 24 px | Padding de pantalla / horizontal de botón |
| `space/28` | 28 px | Separación de secciones |
| `space/32` | 32 px | Márgenes amplios |
| `space/36` | 36 px | Separación destacada |
| `space/40` | 40 px | Bloques de página |
| `space/44` | 44 px | Casos especiales |
| `space/48` | 48 px | Separación máxima |

### 3.3 Colección `Radius`

| Token | Valor | Uso |
|---|---:|---|
| `radius/sm` | 4 px | Elementos compactos y detalles |
| `radius/md` | 8 px | Botones, campos y controles estándar |
| `radius/lg` | 12 px | Badges, chips y tarjetas pequeñas |

> `radius/xl = 16 px` queda como token opcional para contenedores destacados (según Fundamentos).

### 3.4 Effect Style `Elevation/1`

- **Propuesta:** `0 1px 3px rgba(0, 0, 0, 0.12), 0 1px 2px rgba(0, 0, 0, 0.24)` (sombra suave de elevación 1).
- Uso: Card y superficies elevadas. Documentar como `Elevation/1` en Figma.

## 4. Diagnóstico del botón heredado

Datos: capa `btn azul copia 3`; Frame **sin Auto Layout**; W 120 **Fixed**, H 32 **Fixed**; Fill `#2B7BD6`; Corner radius 6; texto `Reservar`, Inter Medium 15, `#FFFFFF`; posición manual X 22, Y 8; sin estados. Otras capas: `btn azul`, `btn azul hover`, `btn azul copia`, `btn azul copia 2`, `btn gris`.

| # | Problema | Consecuencia para el usuario o el equipo | Corrección en el sistema |
|---:|---|---|---|
| 1 | Sin Auto Layout | El texto no se adapta; cualquier cambio de copy rompe la composición | Aplicar Auto Layout (Shift+A) y Hug contents |
| 2 | W 120 / H 32 fijos | Textos largos se recortan o desbordan; no escala | Dimensionar por Hug contents con padding |
| 3 | Alto 32 px | Área táctil pequeña; por debajo del mínimo de 24×24 (WCAG 2.5.8) y del recomendado 44 | Fijar alto 44 px |
| 4 | Fill `#2B7BD6` sin token y contraste 4.28:1 | Falla AA (4.5:1) y "no se sabe cuál es el azul" | Usar `color/bg/primary` (alias verificado) |
| 5 | Texto Inter Medium 15 fuera de escala | Inconsistencia tipográfica entre pantallas | Usar `Body/Regular` (16) |
| 6 | Sin estados Hover/Focus/Disabled | Sin feedback ni foco visible; no operable por teclado (WCAG 2.4.7) | Crear variante `State` con foco anillado |
| 7 | Nombres `btn azul copia 3`, `copia 2`, `copia`… | Duplicados y ambigüedad; difícil mantener | Un único componente `Button` con variantes/propiedades |
| 8 | Radio 6 fuera de la escala (4/8/12) | Redondeo inconsistente entre botones | Usar `radius/md` (8) |

(8 problemas; el mínimo requerido es 6.)

## 5. Componente Button (especificación)

### 5.1 Estructura y auto layout
- **Auto Layout horizontal** (Shift + A), **Hug contents**.
- Padding: vertical `space/12` (12 px), horizontal `space/24` (24 px).
- Gap: `space/8` (8 px).
- Alto: **44 px** (mínimo). Ancho: Hug (o Fill en la pantalla cuando se requiera).
- Radio: `radius/md` (8 px).
- Tipografía: `Body/Regular` (16) + `color/text/on-primary` (texto).
- Todo vinculado a **variables** (colores, spacing, radius).

### 5.2 Propiedades
| Propiedad | Tipo | Uso |
|---|---|---|
| `Label` | Text | Texto del botón |
| `Show icon` | Boolean | Mostrar/ocultar icono |
| `Icon` | Instance swap | Icono intercambiable |

### 5.3 Variantes (un solo component set)
`Type` (Primary, Secondary, Ghost) × `State` (Default, Hover, Focus, Disabled) = **3 × 4 = 12 variantes**.

| Type | Default | Hover | Focus | Disabled |
|---|---|---|---|---|
| **Primary** | bg `color/bg/primary`, texto `on-primary` | bg oscurecido (verificar) | anillo 2 px `color/border/focus` | bg atenuado, texto atenuado |
| **Secondary** | bg `color/bg/surface`, texto `text/primary`, borde `border/strong` | surface + borde | anillo de foco | atenuado |
| **Ghost** | bg transparente, texto `text/primary` | fondo sutil (`bg/subtle`) | anillo de foco | texto atenuado |

> **Focus (WCAG 2.4.7):** anillo de **2 px** con `color/border/focus` (`#1558B0`). Verificar que el anillo sea visible sobre cada superficie.

### 5.4 Matriz de construcción en Figma
1. Crear el frame base y aplicar **Auto Layout** (Shift + A).
2. Configurar padding (`space/12`/`space/24`), gap (`space/8`), alto 44, radio `radius/md`.
3. Vincular fill/text/border a las variables de P1 (no hex).
4. Añadir `Label` (Text), `Show icon` (Boolean) e `Icon` (Instance swap) como component properties.
5. Crear las 3 variantes `Type` y las 4 `State`; unirlas con **Combine as variants** en **un** component set.
6. Verificar que el panel muestra **12 variantes** y las 3 propiedades.
7. Capturar el component set y el panel de propiedades (evidencia obligatoria).

## 6. Prueba Fixed vs Hug contents

**Objetivo:** comparar el botón heredado (Fixed 120×32) con una instancia del Button nuevo (Hug).

| Caso | Texto | Comportamiento esperado | Resultado a capturar |
|---|---|---|---|
| Heredado (Fixed) | `Confirmar reserva de cita médica` | El texto se desborda o se recorta (ancho fijo 120) | Captura "antes" |
| Nuevo Button (Hug) | `Confirmar reserva de cita médica` | El botón crece con el texto manteniendo padding | Captura "después" |

**Explicación:** *Fixed* fija el ancho/alto y no respeta el contenido; *Hug contents* ajusta el tamaño al contenido, por lo que el texto nunca se recorta. **Alto 44 px > 24 px**, por lo que supera la dimensión mínima de objetivo de WCAG 2.5.8; sin embargo, **no se declara cumplimiento total** hasta revisar el espaciado/área real del objetivo (la norma considera excepciones y separación entre objetivos).

## 7. Verificación de pasos de IA contra Figma (plantilla)

> El DOCX pide pedir a una IA los pasos para crear un component set y **verificar cada paso/atajo** en Figma y `help.figma.com`. Completar la tabla con lo observado; **no inventar**.

| Paso propuesto (IA) | ¿Correcto en Figma? | Corrección / observación | Fuente |
|---|---|---|---|
| "Shift + A crea Auto Layout" | *(verificar)* | | help.figma.com Auto Layout |
| "Hug contents ajusta al contenido" | *(verificar)* | | help.figma.com Auto Layout |
| "Combine as variants crea el component set" | *(verificar)* | | help.figma.com Variants |
| "Component properties: text/boolean/instance swap" | *(verificar)* | | help.figma.com Component properties |
| "El foco se hace con un efecto de sombra" | *(verificar)* | alternativa: stroke/borde de 2 px | — |

**Referencias oficiales:** <https://help.figma.com/> y <https://help.figma.com/hc/en-us/articles/360040451373-Create-dynamic-designs-with-auto-layout>. **Estado: Pendiente (verificación del estudiante).**

## 8. Checklist de P2

- [x] Cálculo modular (n=1…4) y ajuste a múltiplos de 4.
- [x] 8 tamaños mapeados (sin omitir ninguno).
- [x] 8 Text Styles definidos.
- [x] `Spacing` (4…48), `Radius` (sm/md/lg) y `Elevation/1` definidos.
- [x] Diagnóstico con 8 problemas (≥6).
- [x] Button: 12 variantes + propiedades + foco 2 px (especificado).
- [ ] Button construido en Figma (captura del component set).
- [ ] Prueba Fixed vs Hug con capturas.
- [ ] Verificación de pasos IA en Figma.
