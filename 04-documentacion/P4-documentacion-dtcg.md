# P4 — Documentación, tokens en JSON (DTCG) y bitácora (DS-SaludTec)

> **Especificación fuente:** Design Tokens Format Module 2025.10 — <https://www.designtokens.org/tr/2025.10/format/> (consultada directamente).
> **Archivo de tokens:** `tokens/tokens.json` (validado).
> **Regla:** JSON válido ≠ DTCG válido. Aquí se documenta qué se comprobó y qué queda pendiente.

## 1. Tabla de conceptos DTCG 2025.10

| Concepto | Cómo lo define la especificación | Ejemplo del archivo (`tokens/tokens.json`) |
|---|---|---|
| **Grupo** | Objeto JSON **sin** `$value` que organiza tokens jerárquicamente; puede contener tokens hijos, grupos anidados y propiedades de grupo (`$description`, `$type`…). Las herramientas no deben inferir tipo/propósito por el grupo. | `"primitive"`, `"semantic"`, `"spacing"`, `"radius"` (objetos sin `$value`) |
| **`$value`** | Propiedad **obligatoria**; "un objeto con `$value` es un token". Su valor puede ser una referencia (alias). | `"600": { "$type": "color", "$value": { "colorSpace": "srgb", "components": [0.10196, 0.45098, 0.9098], "hex": "#1A73E8" } }` |
| **`$type`** | String opcional con uno de los tipos definidos (`color`, `dimension`, …); puede definirse a nivel de grupo (se hereda) o de token; es **case-sensitive**. | `"color": { "$type": "color", ... }`; `"spacing": { "$type": "dimension", ... }` |
| **`$description`** | String JSON plano opcional que explica el propósito del token. | `"$description": "Accion primaria, boton primario."` |
| **Alias / referencia** | El valor de un token puede ser referencia a otro token; el mismo valor puede tener varios nombres (alias). Sintaxis `{grupo.token}`. | `"primary": { "$value": "{primitive.color.brand.600}" }` |

> Tipo `color`: `{ "colorSpace": "srgb", "components": [r,g,b], "hex": "#..." }` (con `alpha` opcional). Tipo `dimension`: `{ "value": 4, "unit": "px" }`.

## 2. Estructura de `tokens/tokens.json`

El archivo reúne las cuatro colecciones exigidas:

```text
tokens/tokens.json
├── primitive      → color (brand, neutral, status)
├── semantic       → color (bg, text, border, feedback, link)  [TODOS alias]
├── spacing        → space/4 … space/48 (dimension, px)
└── radius         → sm (4), md (8), lg (12) (dimension, px)
```

- **14 tokens semánticos de color**, todos con `$value` de alias (`"{primitive...}"`), incluidos los 4 obligatorios: `bg.primary`, `text.muted`, `border.focus`, `feedback.error`.
- **43 tokens** en total (primitivos + semánticos + spacing + radius).
- Estructura de color del tipo DTCG: `colorSpace`, `components`, `hex`.
- Estructura de dimensión DTCG: `value`, `unit`.

## 3. Validación ejecutada

Script de validación (`build_tokens.py`, ejecutado con Python 3.13):

| Comprobación | Resultado |
|---|---|
| Sintaxis JSON (parser `json.load`) | ✅ Válido |
| Claves raíz | `primitive`, `semantic`, `spacing`, `radius` |
| Tokens semánticos de color | 14, **0 no-alias** |
| Tokens obligatorios presentes (`bg.primary`, `text.muted`, `border.focus`, `feedback.error`) | ✅ Los 4 |
| Alias rotos | ✅ Ninguno |
| Total de tokens | 43 |
| Estructura DTCG 2025.10 (grupo vs token, `$type`, `$value`, color/dimension) | ✅ Comprobada manualmente contra la especificación |

> **No se afirma** validación DTCG "oficial" con un validador externo: solo se comprobó sintaxis JSON y coherencia estructural con la especificación 2025.10. Si se utiliza un validador DTCG, adjuntar el resultado.

## 4. README (requisitos)

El `README.md` de la raíz cumple:

1. Título.
2. Descripción breve.
3. Enlace Figma con permiso `can view` → **PENDIENTE** (placeholder; no se inventa).
4. ≥3 badges shields.io (Figma, WCAG 2.2 AA, estado del proyecto).
5. Tabla de contenidos.
6. Una sección por pregunta (P1–P4 + Sustentación).
7. Capturas en `img/`.
8. Diagrama Mermaid `flowchart LR`.
9. Bitácora de IA.
10. Checklist de los 8 criterios (provisional).
11. Conclusión ≥150 palabras.

## 5. Diagrama Mermaid

```mermaid
flowchart LR
    P[Primitives] --> T[Tokens semánticos]
    T --> B[Button]
    T --> I[Input]
    T --> C[Card]
    C --> B
    B --> S[Pantalla Reservar cita]
    I --> S
    C --> S
```

Incluye explícitamente **`Card → Button`**. Verificar render en GitHub o en el editor Mermaid.

## 6. Bitácora de IA

Ver `04-documentacion/bitacora-ia.md` (plantilla de 6 entradas, 2 por P1–P3). El estudiante debe registrar el **uso real** (IA usada, propuesta, decisión, verificación). No se inventan conversaciones.

## 7. Checklist de 8 criterios

Ver `04-documentacion/checklist-entrega.md`. El DOCX no enumera los 8 criterios; se entrega una **lista provisional** claramente marcada como propuesta pendiente de confirmación.

## 8. Git — commits progresivos (≥6)

Secuencia recomendada (ejecutar solo cuando cada cambio exista):

```text
docs: preparar estructura y requisitos
design: documentar fundamentos y tokens DTCG
design: especificar tipografia y Button
design: especificar Input, Card y pantalla
docs: agregar README, bitacora y checklist
build: validar exportacion tokens.json
```

Antes de cada commit: `git status` → revisar `git diff` → verificar que no haya secretos/temporales → agrupar cambios → mensaje claro.

**Estado:** Pendiente (`git init` + identidad). Ver `04-documentacion/estado-ejecucion.md`.

## 9. Checklist de P4

- [x] DTCG 2025.10 consultada (tabla de conceptos).
- [x] `tokens/tokens.json` con sintaxis válida.
- [x] Estructura DTCG comprobada (grupo/token, color, dimension).
- [x] Alias conservados (14 semánticos, 0 hex copiados).
- [x] README completo (con placeholders de enlace).
- [ ] Enlace Figma real `can view`.
- [x] ≥3 badges.
- [x] Tabla de contenidos.
- [ ] Imágenes reales en `img/` (ver `img/registro-capturas.md`).
- [x] Mermaid (falta verificar render).
- [ ] 6 entradas reales de bitácora.
- [x] Checklist (provisional).
- [x] Conclusión ≥150 palabras.
- [ ] ≥6 commits reales.
