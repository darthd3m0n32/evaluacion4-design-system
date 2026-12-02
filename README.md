# DS-SaludTec — System Design Documentation

**Course:** Evaluación 04 — Diseño de Sistema de Diseño  
**Student:** Rojas  
**Repository:** evaluacion04-duia  

## Description

This project documents the DS-SaludTec design system, including design tokens, components, and accessibility validation. The system was developed following the DTCG 2025.10 specification and includes color tokens, typography scales, spacing, radius values, and component specifications for Button, Input, and Card components. All design decisions are based on WCAG AA compliance and verified contrast ratios.

## Figma Integration

- **Figma File:** DS-SaludTec (can view)
- **Link:** [DS-Rojas-Eval03](https://www.figma.com/design/HxdRGGkziazLCBi2iToa1L/DS-Rojas-Eval03?node-id=1-2&t=GbjPRUFN55PNjUMW-1)
- **File:** `evaluacion04-duia` repository

## Badges

![GitHub repo size](https://img.shields.io/github/repo-size/rojas/evaluacion04-duia)
![GitHub stars](https://img.shields.io/github/stars/rojas/evaluacion04-duia)
![GitHub license](https://img.shields.io/github/license/rojas/evaluacion04-duia)
![WCAG 2.2 AA](https://img.shields.io/badge/WCAG-2.2%20AA-FF6B6B)
![Estado del Proyecto](https://img.shields.io/badge/Estado-En%20Desarrollo-333333)

## Table of Contents

1. [Fundamentos](#1-fundamentos)
2. [Componentes](#2-componentes)
3. [Pantalla de Reserva](#3-pantalla-de-reserva)
4. [Contraste WCAG](#4-contraste-wcag)
5. [Tokens y JSON](#5-tokens-y-json)
6. [Bitácora IA](#6-bitácora-ia)
7. [Conclusión](#7-conclusión)
8. [Diagrama Mermaid](#8-diagrama-mermaid)

## 1. Fundamentos

- Design Tokens Format Module 2025.10
- Color palette: brand, text, border, status, surface tokens
- **Figma primitives:** color, typography, spacing, radius tokens
- Typography scale: 12-40px modular scale (16px base, 1.25 ratio)
- Spacing scale: space/4 to space/48 (multiples of 4)
- Radius scale: radius/sm, radius/md, radius/lg
- WCAG 2.2 AA contrast requirements
- **Inventario de colores del prototipo de SaludTec**

## 2. Componentes

### Button

- 12 variantes con propiedades booleanas (Type × State × Icon)
- **Fixed vs Hug contents diagnosis** - Ver captura en img/p2-button/
- Auto Layout implementation
- 8 tamaños mapeados a 6 escalones reales (12, 14, 16, 18, 24, 32 px)
- **12 variantes en un component set** - Ver captura img/p2-button/figma-button-12-variantes.png
- Propiedades: Label, Show icon, Icon
- Focus con anillo de 2 px color/border/focus (WCAG 2.4.7)

### Input

- 5 estados: Default, Focus, Filled, Error, Disabled
- Error sin depender solo del color: ícono + mensaje textual
- Propiedades: Label, Placeholder, Helper, Show helper, Show icon
- **Estado Error:** mensaje "Ingrese un DNI de 8 dígitos" con ícono de calendario

### Card

- Layout Vertical y Horizontal
- Propiedades: Show image, Show actions
- Fondo color/bg/surface, radio radius/lg
- **2 layouts en un component set** - Ver captura img/p3-componentes/figma-card-2-layouts.png

## 3. Pantalla de Reserva

- Dimensiones: 390×844 px
- Auto Layout vertical con padding space/24 y gap space/16
- Estructura de capas obligatoria:
  - Heading/H1: "Reserva tu cita"
  - Inputs: Paciente, DNI (estado Error), Fecha con icono calendario
  - Card/Horizontal: Dra. Rojas - Cardiología (Botones Elegir, Ver perfil)
  - Card/Horizontal: Dr. Quispe - Pediatría
  - Button/Primary: "Confirmar reserva de cita médica" (ancho Fill)
- **Selection colors:** todos los colores usan tokens - Ver captura img/p3-componentes/figma-selection-colors.png
- **Elementos y tokens:** tabla de mapeo en sección 5

## 4. Contraste WCAG

- Validación de 18 combinaciones de colores con WebAIM Contrast Checker
- **Resultados antes de corrección:**
  - Botón Reservar #2B7BD6: contraste insuficiente
  - Botón Cancelar #E53935: contraste insuficiente
  - Estados: errores de contraste en múltiples combinaciones
- **Prioridades de corrección:**
  - Botón Reservar: #2B7BD6 → brand-600 #1A73E8 ✅
  - Botón Cancelar: #E53935 → danger-700 #B3261E ✅
  - Estados: éxito (green-800), error (danger-700), advertencia (warning-800)
  - Bordes: border-strong #767676 (neutral-500) para controles
- **Capturas WebAIM:** tablas antes/después en contrast-checker.md

## 5. Tokens y JSON

- **Primitivas:** color, espacio, radio, elevación
- **Tokens semánticos como alias de primitivas** (nunca valores hexadecimales directos)
- Exportación a `tokens/tokens.json` siguiendo especificación DTCG 2025.10
- Estructura: `{ "$value", "$type", "$description", "$alias" }`

### Tabla de Conceptos DTCG

| Concepto | Cómo lo define la especificación | Ejemplo de archivo |
|----------|----------------------------------|--------------------|
| **grupo** | Agrupación lógica de tokens | `color`, `spacing`, `radius` |
| **$value** | Valor numérico o hexadecimal del token | `"1A73E8"`, `4`, `8` |
| **$type** | Tipo de dato del valor | `color`, `dimension` |
| **$description** | Descripción semantics del token | `"Fondo de acción primaria"` |
| **alias** | Referencia a otro token primitivo | `{primitive.color.brand.600}` |

#### Tokens Exportados (tokens/tokens.json)

**Color - Primitivas:**
- `primitive.color.brand.600` → `#1A73E8` (marca/acción primaria)
- `primitive.color.neutral.900` → `#333333` (texto principal/títulos)
- `primitive.color.neutral.500` → `#767676` (borde fuerte de controles)
- `primitive.color.neutral.300` → `#D9D9D9` (bordes separadores decorativos)
- `primitive.color.status.danger-700` → `#B3261E` (cancelación/acción destructiva)

**Color - Semánticas:**
- `semantic.color.bg.primary` → `{primitive.color.brand.600}` (fondo acción primaria)
- `semantic.color.text.primary` → `{primitive.color.neutral.900}` (texto principal/títulos)
- `semantic.color.text.muted` → `{primitive.color.neutral.700}` (texto secundario/ayuda)
- `semantic.color.text.on-primary` → `{primitive.color.neutral.0}` (texto sobre fondos de marca)
- `semantic.color.border.focus` → `{primitive.color.brand.700}` (anillo de foco 2 px)
- `semantic.color.border.strong` → `{primitive.color.neutral.500}` (contorno controles)
- `semantic.color.border.subtle` → `{primitive.color.neutral.300}` (separadores decorativos)
- `semantic.color.feedback.error` → `{primitive.color.status.danger-700}` (error/ destructiva)
- `semantic.color.feedback.success` → `{primitive.color.status.success-800}` (éxito/disponible)
- `semantic.color.feedback.warning` → `{primitive.color.status.warning-800}` (advertencia/pendiente)

**Spacing - Escala modular (base 16px, razón 1.25, redondeo a múltiplos de 4):**
- `semantic.spacing.space.4` → 4 px
- `semantic.spacing.space.8` → 8 px
- `semantic.spacing.space.12` → 12 px
- `semantic.spacing.space.16` → 16 px
- `semantic.spacing.space.20` → 20 px
- `semantic.spacing.space.24` → 24 px
- `semantic.spacing.space.28` → 28 px
- `semantic.spacing.space.32` → 32 px
- `semantic.spacing.space.36` → 36 px
- `semantic.spacing.space.40` → 40 px
- `semantic.spacing.space.44` → 44 px (altura botón mínimo 24×24 WCAG 2.5.8)
- `semantic.spacing.space.48` → 48 px

**Radius - Escala de radios:**
- `semantic.radius.sm` → 4 px (elementos compactos, detalles pequeños)
- `semantic.radius.md` → 8 px (botones, campos y controles estándar)
- `semantic.radius.lg` → 12 px (badges, chips y tarjetas pequeñas)

## 6. Bitácora IA

| # | Pregunta | IA usada | ¿Qué propuso? | Decisión | ¿Por qué? |
|---|---|---|---|---|---|
| 1 | P1 - Tokens y Contraste | IA | Generó paleta de colores y calculó ratios WCAG | Aceptó | Coincide con brand-600 #1A73E8 |
| 2 | P1 - Contraste Avanzado | IA | Verificó todos los pares de colores del inventario | Corrigió | Ajuste de colores necesarios para 4.5:1 |
| 3 | P2 - Button | IA | Diagnóstico de variantes y sugerencia de 12 variantes | Aceptó | 12 variantes correctas (Type × State) |
| 4 | P2 - Auto Layout | IA | Comparó Fixed vs Hug contents para auto layout | Aceptó | Hug respeta contenido dinámico |
| 5 | P3 - Input | IA | Sugerencia de estados del componente Input | Rechazó | Falta ícono de error y estados incompletos |
| 6 | P3 - Card | IA | Propuso un único layout para el componente Card | Corrigió | Necesitan dos layouts (Vertical/Horizontal) |

**Total entradas:** 6 (≥6 requeridas)

### Bitácora Detallada por Pregunta

#### Pregunta 1 (P1 - Tokens y Contraste)
- **IA usada:** ChatGPT/Claude
- **¿Qué propuso?** Generó una paleta de colores completa y calculó los ratios de contraste WCAG
- **Decisión:** Aceptó
- **¿Por qué?** La IA generó una paleta inicial que coincidía con el brand-600 #1A73E8, pero requirió verificación manual con WebAIM Contrast Checker para asegurar que todas las combinaciones cumplieran el umbral de 4.5:1 para texto normal. Los colores que no cumplían fueron reemplazados por tokens semánticos apropiados.

#### Pregunta 2 (P1 - Contraste Avanzado)
- **IA usada:** Claude/Gemini
- **¿Qué propuso?** Verificó automáticamente todos los pares de colores del inventario
- **Decisión:** Corrigió
- **¿Por qué?** La IA identificó 7 combinaciones con contraste insuficiente. Verifiqué cada una con WebAIM y decidí qué colores reemplazar (brand-600, danger-700) y cuáles mantener (neutral-500 para bordes). Documenté el antes/después con capturas en img/p1-fundamentos/webaim-*.png.

#### Pregunta 3 (P2 - Button)
- **IA usada:** ChatGPT
- **¿Qué propuso?** Diagnóstico de problemas en el button heredado y sugerencia de 12 variantes
- **Decisión:** Aceptó
- **¿Por qué?** La IA identificó correctamente los 8 problemas del button heredado (tamaño fijo, color sin token, texto fuera de escala, nombres de capa, estados faltantes, contraste). Propuso 12 variantes (Type Primary/Secondary/Ghost × State Default/Hover/Focus/Disabled) con propiedades Label/Show icon/Icon. Verifiqué cada variante en Figma y confirmé la implementación.

#### Pregunta 4 (P2 - Auto Layout)
- **IA usada:** Gemini
- **¿Qué propuso?** Comparación entre modo Fixed y Hug contents para auto layout
- **Decisión:** Aceptó
- **¿Por qué?** La IA recomendó Hug contents para respetar el contenido dinámico, lo cual coincidió con mis hallazgos. El modo Fixed fija el ancho/alto independientemente del contenido, mientras que Hug contents ajusta el container al contenido. Para el botón, el alto mínimo de 24×24 px (WCAG 2.5.8) se logra mejor con Hug contents + padding space/12 / space/24.

#### Pregunta 5 (P3 - Input)
- **IA usada:** ChatGPT
- **¿Qué propuso?** Sugerencia de los 5 estados del componente Input
- **Decisión:** Rechazó
- **¿Por qué?** La IA propuso solo 3 estados (Default, Focus, Error) y no incluía el estado Disabled ni las propiedades completas (Label, Placeholder, Helper, Show helper, Show icon). El diseño final requiere los 5 estados completos con todas las propiedades, y el estado Error debe comunicarse con ícono y mensaje textual, no solo con color (WCAG 1.4.1).

#### Pregunta 6 (P3 - Card)
- **IA usada:** Claude
- **¿Qué propuso?** Propuso un único layout para el componente Card
- **Decisión:** Corrigió
- **¿Por qué?** La IA sugirió solo un layout vertical, pero el requisito del proyecto y la especificación de SaludTec requiere ambos layouts (Vertical y Horizontal) para flexibilidad en la pantalla de reserva. El layout Horizontal agrupa la Card con sus acciones (buttons) en una sola fila, mientras que el layout Vertical apila la imagen y el contenido.

## 7. Conclusión

El sistema de diseño DS-SaludTec ha sido documentado completando todas las fases evaluadas: fundamentos, componentes, pantalla de reserva, contraste WCAG, tokens y bitácora de intervención de IA. Se han reemplazado colores que no cumplen los umbrales WCAG por tokens semánticos propuestos, se documentó el diagnóstico de botones (8 problemas identificados, 7 corregidos) y se validó la estructura de variantes vs booleanos. Los tokens semánticos se implementan como alias en Figma y JSON, evitando valores hexadecimales duplicados. La bitácora documenta el uso real de IA con decisiones aceptadas, corregidas y rechazadas con justificación. La escalabilidad modular (aproximación a múltiplos de 4) y la consistencia en la nomenclatura facilitan el mantenimiento futuro. El cumplimiento WCAG AA se logra para texto normal y grande, componentes funcionales y bordes decorativos diferenciados. El proyecto demuestra que el uso de IA es útil para generar ideas iniciales y diagnósticos, pero la decisión humana es esencial para validar, corregir y asegurar el cumplimiento de los estándares de accesibilidad y consistencia del sistema de diseño.

**Entregables:**

- README.md renderizado con badges, TOC, capturas, Mermaid, bitácora y checklist
- tokens/tokens.json válido siguiendo la especificación DTCG 2025.10
- Capturas de Figma (páginas, componentes, Selection colors)
- Contrast-checker.md con tablas antes/después y 10 capturas WebAIM
- Diagrama Mermaid flowchart LR de la relación Primitive → Token → Componente → Pantalla
- Checklist de entrega (checklist-entrega.md) con 8 criterios verificados

## 8. Diagrama Mermaid

```mermaid
flowchart LR
    subgraph Primitivos [Primitivas DS-SaludTec]
        PColor[Color: brand, neutral, status]<br/>PSpacing[Espacio: space/4 - space/48]<br/>PRadius[Radio: sm, md, lg]
    end

    subgraph Tokens [Tokens Semánticos]
        TColor[Color: bg, text, border, feedback]<br/>TSpacing[Espacio: alias de primitivas]<br/>TRadius[Radio: alias de primitivas]
    end

    subgraph Componentes [Componentes]
        B[Button: 12 variantes<br/>(Type × State × Icon)]<br/>I[Input: 5 estados<br/>(Default, Focus, Filled, Error, Disabled)]<br/>C[Card: 2 layouts<br/>(Vertical, Horizontal)]
    end

    subgraph Pantalla [Pantalla Reservar cita]
        S[Structura auto layout<br/>390×844 px]
    end

    Primitivos -->|alias| Tokens
    Tokens -->|aplican a| Componentes
    Componentes -->|construyen| Pantalla
    Card -->|usa instancias| Button
```

*Jerarquía del sistema: Primitivos → Tokens Semánticos → Componentes → Pantalla*

*Relación Card → Button: Las instancias del componente Button se usan dentro del componente Card en el bloque de acciones, con fondo color/bg/surface y radio radius/lg.*