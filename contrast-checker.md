# Verificación de Contraste WCAG — DS-SaludTec

> **Objetivo:** Validar el cumplimiento de los criterios de contraste WCAG 2.2 nivel AA para los colores del sistema de diseño DS-SaludTec, contrastando los resultados de la herramienta WebAIM Contrast Checker (capturas en `05-sustentacion/`) con los requisitos documentados en `01-fundamentos/DS-SaludTec-Fundamentos.md`.

---

## Criterios de referencia (WCAG 2.2 AA)

| Tipo de contenido | Ratio mínimo | Notas |
|---|---:|---|
| Texto normal (< 24 px peso normal, < 18.66 px negrita) | **4.5:1** | Criterio 1.4.3 |
| Texto grande (≥ 24 px peso normal, ≥ 18.66 px negrita) | **3:1** | Criterio 1.4.3 |
| Componentes de UI / Gráficos esenciales (bordes de controles, iconos) | **3:1** | Criterio 1.4.11 |

---

## Tabla de verificación consolidada

| # | Contraste (captura WebAIM) | Exigencia (DS-SaludTec-Fundamentos.md) | Resultado | Evidencia (captura) |
|---:|---|---|---:|---|
| 1 | **Blanco `#FFFFFF` sobre `#2B7BD6`** (Botón Reservar original) — Ratio **4.28:1** | Texto normal en botón primario → mínimo **4.5:1** (Tabla 4.2) | ❌ **Falla** | `Captura de pantalla 2026-12-01 151000.png` |
| 2 | **Blanco `#FFFFFF` sobre `#1A73E8`** (Botón Confirmar original / `brand-600` propuesto) — Ratio **4.51:1** | Texto normal en botón primario → mínimo **4.5:1** (Tabla 4.2 y 4.3) | ✅ **Pasa** | `Captura de pantalla 2026-12-01 151027.png` |
| 3 | **Blanco `#FFFFFF` sobre `#E53935`** (Botón Cancelar original) — Ratio **4.23:1** | Texto normal en botón destructivo → mínimo **4.5:1** (Tabla 4.2) | ❌ **Falla** | `Captura de pantalla 2026-12-01 151050.png` |
| 4 | **Blanco `#FFFFFF` sobre `#43A047`** (Badge Disponible original) — Ratio **3.30:1** | Texto normal en badge → mínimo **4.5:1**; podría pasar solo si el texto es **grande** (≥ 24 px / 18.66 px negrita) (Tabla 4.2) | ❌ **Falla** (texto normal) | `Captura de pantalla 2026-12-01 151109.png` |
| 5 | **`#9E9E9E` sobre `#FFFFFF`** (Texto de ayuda original) — Ratio **2.68:1** | Texto secundario/ayuda → mínimo **4.5:1** (Tabla 4.2); documento indica “No usar el gris original para texto pequeño sin modificarlo” | ❌ **Falla** | `Captura de pantalla 2026-12-01 151131.png` |
| 6 | **`#3D8BFD` sobre `#FFFFFF`** (Enlace original) — Ratio **3.33:1** | Texto normal de enlace → mínimo **4.5:1**; documento propone `#1558B0` y subrayado (Tabla 4.2) | ❌ **Falla** | `Captura de pantalla 2026-12-01 151158.png` |
| 7 | **`#222222` / `#1A1A1A` / `#333333` sobre `#FFFFFF`** (Títulos originales) — Ratios **15.91:1**, **17.40:1**, **12.63:1** | Texto principal/títulos → mínimo **4.5:1** (Tabla 4.2) | ✅ **Pasa** | `Captura de pantalla 2026-12-01 151215.png` |
| 8 | **`#D9D9D9` sobre `#FFFFFF`** (Borde sutil original) — Ratio **1.41:1** | Borde no textual de componente → mínimo **3:1** si identifica control; documento reserva este color para “separación decorativa” (Tabla 4.2 y 4.3) | ❌ **Falla** (para controles) | `Captura de pantalla 2026-12-01 151237.png` |
| 9 | **`#CCCCCC` sobre `#FFFFFF`** (Borde original alternativo) — Ratio **1.61:1** | Idem anterior → mínimo **3:1** para identificación de componente (Tabla 4.2) | ❌ **Falla** (para controles) | `Captura de pantalla 2026-12-01 151307.png` |
| 10 | **Blanco `#FFFFFF` sobre `brand-700 #1558B0`** (Enlace/estado propuesto) — Ratio **6.87:1** | Token propuesto para enlaces e interacción → mínimo **4.5:1** (Tabla 4.3) | ✅ **Pasa** | `Captura de pantalla 2026-12-01 151328.png` |
| 11 | **Blanco `#FFFFFF` sobre `success-800 #1B5E20`** (Estado éxito propuesto) — Ratio **7.87:1** | Token semántico éxito/disponibilidad → mínimo **4.5:1** (Tabla 4.3) | ✅ **Pasa** | *(validado en Tabla 4.3; sin captura dedicada)* |
| 12 | **Blanco `#FFFFFF` sobre `warning-800 #8A4B08`** (Estado advertencia propuesto) — Ratio **6.79:1** | Token semántico advertencia → mínimo **4.5:1** (Tabla 4.3) | ✅ **Pasa** | *(validado en Tabla 4.3; sin captura dedicada)* |
| 13 | **Blanco `#FFFFFF` sobre `danger-700 #B3261E`** (Estado peligro propuesto) — Ratio **6.54:1** | Token semántico peligro/cancelación → mínimo **4.5:1** (Tabla 4.3) | ✅ **Pasa** | *(validado en Tabla 4.3; sin captura dedicada)* |
| 14 | **`text-primary #333333` sobre `#FFFFFF`** — Ratio **12.63:1** | Texto principal propuesto → mínimo **4.5:1** (Tabla 4.3) | ✅ **Pasa** | *(validado en Tabla 4.3; sin captura dedicada)* |
| 15 | **`text-secondary #595959` sobre `#FFFFFF`** — Ratio **7.00:1** | Texto secundario propuesto → mínimo **4.5:1** (Tabla 4.3) | ✅ **Pasa** | *(validado en Tabla 4.3; sin captura dedicada)* |
| 16 | **`border-strong #767676` sobre `#FFFFFF`** — Ratio **4.54:1** | Borde fuerte de control → mínimo **3:1** (Tabla 4.3) | ✅ **Pasa** | *(validado en Tabla 4.3; sin captura dedicada)* |
| 17 | **`border-subtle #D9D9D9` sobre `#FFFFFF`** — Ratio **1.41:1** | Borde sutil decorativo → **no requiere 3:1** si es puramente decorativo; documento lo reserva para “separación decorativa” (Tabla 4.3) | ✅ **Pasa** (uso decorativo) | *(validado en Tabla 4.3; sin captura dedicada)* |

> **Leyenda:** ✅ Pasa = cumple el criterio WCAG 2.2 AA para el uso indicado; ❌ Falla = no cumple y requiere ajuste de color o tamaño de fuente.

---

## Resumen de hallazgos

| Categoría | Combinaciones probadas | Pasa | Falla | Acciones requeridas |
|---|---:|---:|---:|---|
| **Colores originales (inventario)** | 11 | 1 (títulos) | 10 | Reemplazar por tokens propuestos o ajustar tamaños a “texto grande” donde aplique |
| **Tokens propuestos (nuevo sistema)** | 7 | 7 | 0 | Validar en componentes reales (hover, focus, disabled, superficies distintas) |

**Prioridades de corrección (según documento §4.2):**
1. Texto de ayuda (`#9E9E9E`) → usar `text-secondary #595959`
2. Enlace (`#3D8BFD`) → usar `brand-700 #1558B0` + subrayado
3. Botón Reservar (`#2B7BD6`) → unificar a `brand-600 #1A73E8` (pasa 4.51:1)
4. Botón Cancelar (`#E53935`) → migrar a `danger-700 #B3261E` (pasa 6.54:1)
5. Badge Disponible (`#43A047`) → migrar a `success-800 #1B5E20` (pasa 7.87:1)
6. Bordes de controles (`#D9D9D9`, `#CCCCCC`) → usar `border-strong #767676` para controles; reservar sutil solo para decoración

---

## Referencia de capturas de pantalla (WebAIM Contrast Checker)

| Archivo | Timestamp | Contenido verificado |
|---|---|---|
| `Captura de pantalla 2026-12-01 151000.png` | 15:10:00 | Blanco sobre `#2B7BD6` (Botón Reservar) — 4.28:1 |
| `Captura de pantalla 2026-12-01 151027.png` | 15:10:27 | Blanco sobre `#1A73E8` (Botón Confirmar / brand-600) — 4.51:1 |
| `Captura de pantalla 2026-12-01 151050.png` | 15:10:50 | Blanco sobre `#E53935` (Botón Cancelar) — 4.23:1 |
| `Captura de pantalla 2026-12-01 151109.png` | 15:11:09 | Blanco sobre `#43A047` (Badge Disponible) — 3.30:1 |
| `Captura de pantalla 2026-12-01 151131.png` | 15:11:31 | `#9E9E9E` sobre blanco (Texto ayuda) — 2.68:1 |
| `Captura de pantalla 2026-12-01 151158.png` | 15:11:58 | `#3D8BFD` sobre blanco (Enlace original) — 3.33:1 |
| `Captura de pantalla 2026-12-01 151215.png` | 15:12:15 | Títulos oscuros (`#222222`, `#1A1A1A`, `#333333`) sobre blanco — >12:1 |
| `Captura de pantalla 2026-12-01 151237.png` | 15:12:37 | `#D9D9D9` sobre blanco (Borde sutil) — 1.41:1 |
| `Captura de pantalla 2026-12-01 151307.png` | 15:13:07 | `#CCCCCC` sobre blanco (Borde alternativo) — 1.61:1 |
| `Captura de pantalla 2026-12-01 151328.png` | 15:13:28 | Blanco sobre `brand-700 #1558B0` (Token propuesto) — 6.87:1 |

> **Ubicación:** `05-sustentacion/` (mismo nivel que este archivo).

---

## Capturas de pantalla embebidas (WebAIM Contrast Checker)

### 1. Botón Reservar original — `#FFFFFF` sobre `#2B7BD6` (4.28:1)
![Botón Reservar](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151000.png)

### 2. Botón Confirmar / brand-600 — `#FFFFFF` sobre `#1A73E8` (4.51:1)
![Botón Confirmar](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151027.png)

### 3. Botón Cancelar original — `#FFFFFF` sobre `#E53935` (4.23:1)
![Botón Cancelar](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151050.png)

### 4. Badge Disponible original — `#FFFFFF` sobre `#43A047` (3.30:1)
![Badge Disponible](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151109.png)

### 5. Texto de ayuda original — `#9E9E9E` sobre `#FFFFFF` (2.68:1)
![Texto ayuda](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151131.png)

### 6. Enlace original — `#3D8BFD` sobre `#FFFFFF` (3.33:1)
![Enlace original](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151158.png)

### 7. Títulos originales — `#222222`/`#1A1A1A`/`#333333` sobre `#FFFFFF` (>12:1)
![Títulos](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151215.png)

### 8. Borde sutil original — `#D9D9D9` sobre `#FFFFFF` (1.41:1)
![Borde sutil](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151237.png)

### 9. Borde alternativo original — `#CCCCCC` sobre `#FFFFFF` (1.61:1)
![Borde alternativo](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151307.png)

### 10. Token propuesto brand-700 — `#FFFFFF` sobre `#1558B0` (6.87:1)
![brand-700](05-sustentacion/Captura%20de%20pantalla%202026-12-01%20151328.png)

---

## Conclusión y pasos siguientes

1. **El inventario original no cumple WCAG 2.2 AA** en 10 de 11 combinaciones probadas (solo títulos pasan).
2. **La propuesta de tokens normalizados (Sección 3 del documento base) sí cumple** en todas las combinaciones de texto normal y bordes de control.
3. **Plan de migración:** sustituir colores originales por tokens propuestos en Figma y código, validando cada componente en sus estados reales (hover, focus, pressed, disabled) y sobre cada superficie de fondo.
4. **Pruebas pendientes:** contraste en estados interactivos, modo alto contraste, y verificación con tipografías reales (peso y tamaño exactos) antes de certificar conformidad.

---

**Nota metodológica:** Los ratios provienen del cálculo de luminancia relativa WCAG (fórmula en §4.1 del documento base) y fueron verificados con la herramienta **WebAIM Contrast Checker** (capturas adjuntas). Este informe no sustituye una auditoría completa de interfaz.