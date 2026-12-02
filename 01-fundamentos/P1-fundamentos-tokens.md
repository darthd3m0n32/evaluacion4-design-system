# P1 — Fundamentos visuales, contraste y Design Tokens (DS-SaludTec)

> **Objetivo:** normalizar la paleta del prototipo SaludTec, demostrar con mediciones qué colores cumplen WCAG 2.2 AA y definir primitivos + tokens semánticos con alias.
> **Documentos de apoyo:** `01-fundamentos/DS-SaludTec-Fundamentos.md` (inventario y propuesta) y `contrast-checker.md` (verificación con capturas WebAIM).
> **Regla de honestidad:** los ratios se calcularon con la fórmula WCAG; solo se etiquetan como "WebAIM" aquellos respaldados por captura en `05-sustentacion/`.

## 1. Inventario de interfaz

| Categoría | Valores encontrados (originales) | N.º de variantes | Valor propuesto para el sistema |
|---|---|---:|---|
| Color — acción primaria | Reservar `#2B7BD6`; Confirmar `#1A73E8` | 2 | `brand-600 #1A73E8` (un solo token primario) |
| Color — acción destructiva | Cancelar `#E53935` | 1 | `danger-700 #B3261E` |
| Color — estado disponible | Badge Disponible `#43A047` | 1 | `success-800 #1B5E20` |
| Color — títulos | `#222222`, `#1A1A1A`, `#333333` | 3 | `text-primary #333333` |
| Color — ayuda | `#9E9E9E` sobre `#FFFFFF` | 1 | `text-secondary #595959` |
| Color — enlaces | `#3D8BFD` sobre `#FFFFFF` | 1 | `brand-700 #1558B0` + subrayado |
| Color — bordes | `#D9D9D9`, `#CCCCCC` sobre `#FFFFFF` | 2 | `border-subtle #D9D9D9` (decorativo) / `border-strong #767676` (controles) |
| Tipografía — tamaños | 13, 14, 15, 17, 18, 22, 26 y 30 px | 8 | Escala 12, 14, 16, 18, 20, 24, 32, 40 px (ver P2) |
| Forma — radios | 6, 8, 4 y 12 px | 4 | `radius-sm 4`, `radius-md 8`, `radius-lg 12` |

**Conclusión (dos líneas):** el sistema debe eliminar la duplicación de azules para la misma acción primaria, los casi-duplicados de títulos y de tamaños de texto, y los radios aislados por componente. La normalización debe conservar el inventario original como evidencia y sustituir solo lo que no cumple, con tokens semánticos verificados.

## 2. Tabla de contraste (antes y después)

**Método:** luminancia relativa sRGB, `CR = (L₁+0.05)/(L₂+0.05)`, redondeo a 2 decimales. **Umbrales:** 4.5:1 texto normal (WCAG 1.4.3); 3:1 no textual (WCAG 1.4.11).

### 2.1 Antes (colores originales)

| Combinación | Contraste | Umbral exigido | ¿Cumple? | Fuente de verificación |
|---|---:|---:|:---:|---|
| `#FFFFFF` sobre `#2B7BD6` (Reservar) | 4.28:1 | 4.5:1 | ❌ No | WebAIM — captura `151000` |
| `#FFFFFF` sobre `#1A73E8` (Confirmar) | 4.51:1 | 4.5:1 | ✅ Sí (margen mínimo) | WebAIM — captura `151027` |
| `#FFFFFF` sobre `#E53935` (Cancelar) | 4.23:1 | 4.5:1 | ❌ No | WebAIM — captura `151050` |
| `#FFFFFF` sobre `#43A047` (Badge) | 3.30:1 | 4.5:1 | ❌ No (texto normal) | WebAIM — captura `151109` |
| `#9E9E9E` sobre `#FFFFFF` (Ayuda) | 2.68:1 | 4.5:1 | ❌ No | WebAIM — captura `151131` |
| `#3D8BFD` sobre `#FFFFFF` (Enlace) | 3.33:1 | 4.5:1 | ❌ No | WebAIM — captura `151158` |
| `#222222` sobre `#FFFFFF` (Título) | 15.91:1 | 4.5:1 | ✅ Sí | WebAIM — captura `151215` |
| `#1A1A1A` sobre `#FFFFFF` (Título) | 17.40:1 | 4.5:1 | ✅ Sí | WebAIM — captura `151215` |
| `#333333` sobre `#FFFFFF` (Título) | 12.63:1 | 4.5:1 | ✅ Sí | WebAIM — captura `151215` |
| `#D9D9D9` sobre `#FFFFFF` (Borde) | 1.41:1 | 3:1 | ❌ No (si identifica control) | WebAIM — captura `151237` |
| `#CCCCCC` sobre `#FFFFFF` (Borde) | 1.61:1 | 3:1 | ❌ No (si identifica control) | WebAIM — captura `151307` |

**"Parece correcta" pero no llega:** el botón Confirmar (`#1A73E8`) **sí cumple** (4.51:1), pero el **Reservar** (`#2B7BD6`, 4.28:1) se ve casi idéntico y **no cumple**. El badge (`#43A047`, 3.30:1) "parece" suficiente porque supera 3:1, pero para **texto normal** exige 4.5:1.

### 2.2 Después (tokens propuestos)

| Combinación propuesta | Contraste | Umbral | ¿Cumple? | Fuente |
|---|---:|---:|:---:|---|
| `#FFFFFF` sobre `brand-600 #1A73E8` | 4.51:1 | 4.5:1 | ✅ Sí | WebAIM — captura `151027` |
| `#FFFFFF` sobre `brand-700 #1558B0` | 6.87:1 | 4.5:1 | ✅ Sí | WebAIM — captura `151328` |
| `#FFFFFF` sobre `success-800 #1B5E20` | 7.87:1 | 4.5:1 | ✅ Sí | Cálculo WCAG (captura WebAIM pendiente) |
| `#FFFFFF` sobre `warning-800 #8A4B08` | 6.79:1 | 4.5:1 | ✅ Sí | Cálculo WCAG (captura pendiente) |
| `#FFFFFF` sobre `danger-700 #B3261E` | 6.54:1 | 4.5:1 | ✅ Sí | Cálculo WCAG (captura pendiente) |
| `text-primary #333333` sobre `#FFFFFF` | 12.63:1 | 4.5:1 | ✅ Sí | WebAIM — captura `151215` |
| `text-secondary #595959` sobre `#FFFFFF` | 7.00:1 | 4.5:1 | ✅ Sí | Cálculo WCAG (captura pendiente) |
| `border-strong #767676` sobre `#FFFFFF` | 4.54:1 | 3:1 | ✅ Sí | Cálculo WCAG (captura pendiente) |
| `border-subtle #D9D9D9` sobre `#FFFFFF` | 1.41:1 | 3:1 (solo si funcional) | ✅ Aceptable **solo decorativo** | WebAIM — captura `151237` |
| `brand-700 #1558B0` sobre `#E8F1FD` | 6.03:1 | 4.5:1 | ✅ Sí | Cálculo WCAG |

**Nota:** las filas marcadas "captura pendiente" deben verificarse en WebAIM y adjuntarse antes de declarar conformidad. Ver `contrast-checker.md` para el detalle y las 10 capturas ya disponibles.

## 3. Primitivos y tokens semánticos

### 3.1 Colección `Primitives` (valores crudos)

| Colección | Variable | Tipo | Primitivo de referencia | Valor efectivo | Estado |
|---|---|---|---|---|---|
| Primitives | `brand/100` | Color | — (crudo) | `#E8F1FD` | Pendiente (crear en Figma) |
| Primitives | `brand/600` | Color | — | `#1A73E8` | Pendiente |
| Primitives | `brand/700` | Color | — | `#1558B0` | Pendiente |
| Primitives | `neutral/0` | Color | — | `#FFFFFF` | Pendiente |
| Primitives | `neutral/50` | Color | — | `#F7F8FA` | Pendiente |
| Primitives | `neutral/100` | Color | — | `#E9ECEF` | Pendiente |
| Primitives | `neutral/300` | Color | — | `#D9D9D9` | Pendiente |
| Primitives | `neutral/500` | Color | — | `#767676` | Pendiente |
| Primitives | `neutral/700` | Color | — | `#595959` | Pendiente |
| Primitives | `neutral/900` | Color | — | `#333333` | Pendiente |
| Primitives | `success/800` | Color | — | `#1B5E20` | Pendiente |
| Primitives | `warning/800` | Color | — | `#8A4B08` | Pendiente |
| Primitives | `danger/700` | Color | — | `#B3261E` | Pendiente |
| Primitives | `info/700` | Color | — | `#1558B0` | Pendiente |

### 3.2 Colección `Tokens` (≥9 semánticos, **alias**)

| Colección | Variable | Tipo | Primitivo de referencia (alias) | Valor efectivo | Estado |
|---|---|---|---|---|---|
| Tokens | `color/bg/primary` | Color | `{Primitives.brand/600}` | `#1A73E8` | Pendiente (crear alias) |
| Tokens | `color/bg/surface` | Color | `{Primitives.neutral/0}` | `#FFFFFF` | Pendiente |
| Tokens | `color/bg/subtle` | Color | `{Primitives.neutral/50}` | `#F7F8FA` | Pendiente |
| Tokens | `color/text/primary` | Color | `{Primitives.neutral/900}` | `#333333` | Pendiente |
| Tokens | `color/text/muted` | Color | `{Primitives.neutral/700}` | `#595959` | Pendiente |
| Tokens | `color/text/on-primary` | Color | `{Primitives.neutral/0}` | `#FFFFFF` | Pendiente |
| Tokens | `color/border/focus` | Color | `{Primitives.brand/700}` | `#1558B0` | Pendiente |
| Tokens | `color/border/strong` | Color | `{Primitives.neutral/500}` | `#767676` | Pendiente |
| Tokens | `color/border/subtle` | Color | `{Primitives.neutral/300}` | `#D9D9D9` | Pendiente |
| Tokens | `color/feedback/error` | Color | `{Primitives.danger/700}` | `#B3261E` | Pendiente |
| Tokens | `color/feedback/success` | Color | `{Primitives.success/800}` | `#1B5E20` | Pendiente |
| Tokens | `color/feedback/warning` | Color | `{Primitives.warning/800}` | `#8A4B08` | Pendiente |
| Tokens | `color/feedback/info` | Color | `{Primitives.info/700}` | `#1558B0` | Pendiente |
| Tokens | `color/link/default` | Color | `{Primitives.brand/700}` | `#1558B0` | Pendiente |

> **Regla crítica:** en Figma, `color/bg/primary` debe apuntar a la **variable** `brand/600` (alias), no a un hex copiado. El archivo `tokens/tokens.json` ya refleja esta estructura de alias.

## 4. Sustitución de colores que fallan

| Original | Contrast original | Nuevo token | Nuevo valor | Contraste nuevo | Decisión |
|---|---:|---|---|---:|---|
| `#2B7BD6` (Reservar) | 4.28:1 ❌ | `color/bg/primary` | `#1A73E8` | 4.51:1 ✅ | Sustituir |
| `#E53935` (Cancelar) | 4.23:1 ❌ | `color/feedback/error` | `#B3261E` | 6.54:1 ✅ | Sustituir |
| `#43A047` (Badge) | 3.30:1 ❌ | `color/feedback/success` | `#1B5E20` | 7.87:1 ✅ | Sustituir |
| `#9E9E9E` (Ayuda) | 2.68:1 ❌ | `color/text/muted` | `#595959` | 7.00:1 ✅ | Sustituir |
| `#3D8BFD` (Enlace) | 3.33:1 ❌ | `color/link/default` | `#1558B0` | 6.87:1 ✅ | Sustituir + subrayado |
| `#D9D9D9` / `#CCCCCC` (Bordes) | 1.41 / 1.61 ❌ | `color/border/strong` | `#767676` | 4.54:1 ✅ | Usar en controles; sutil solo decorativo |

## 5. Justificación de tokens semánticos

**¿Por qué `color/bg/primary` y no `blue/700` ni un hexadecimal?**

- **`color/bg/primary` (token semántico):** describe la **función** ("fondo primario"). Los componentes apuntan a la función, no al color. Si SaludTec cambia su azul de marca, se edita **un** primitivo y todos los botones/campos/estados se actualizan por alias.
- **`blue/700` (primitivo):** describe un color concreto. Si el componente usa el primitivo directamente, un cambio de marca obliga a reemplazar el primitivo en cada uso (o a romper la semántica si el nuevo azul ya no es "700").
- **Hexadecimal directo:** no expresa intención, no es reutilizable ni auditable, y rompe el sistema (es exactamente el problema del prototipo: "nunca sé cuál es el azul correcto").

**Cambio de marca:** con tokens semánticos se cambia `brand/600` en Primitives; los alias (`color/bg/primary`, `color/link/default`, `color/border/focus`) se recalculan y los componentes siguen apuntando a la misma función. Hay que re-verificar contraste de `color/text/on-primary` contra el nuevo fondo.

**Modo Dark (prospectivo, NO implementado):** un modo Dark requeriría otra colección de valores para los mismos tokens semánticos (p. ej. `color/bg/surface → neutral/900`). Por eso conviene la capa semántica: los componentes no cambian, solo el mapeo por modo. **No afirmamos que Dark esté implementado.**

## 6. Procedimiento de prueba de escalabilidad

1. Registrar el valor original del primitivo de marca: `brand/600 = #1A73E8` (contraste con blanco 4.51:1).
2. Cambiar temporalmente `brand/600` a un valor alternativo (p. ej. `#2B7BD6`), **sin** tocar los tokens semánticos.
3. Verificar en la página **Fundamentos** que los elementos ligados a `color/bg/primary` cambiaron automáticamente (captura).
4. Confirmar que `color/bg/primary` sigue siendo un **alias** de `brand/600` (no un valor fijo).
5. Medir contraste de `color/text/on-primary` (`#FFFFFF`) contra el nuevo fondo. Con `#2B7BD6` = **4.28:1 → no cumple 4.5:1**.
6. Decisión ante el fallo: el primitivo alternativo no es apto para texto normal; se corrige (elegir un azul más oscuro) o se restringe su uso.
7. Restaurar `brand/600 = #1A73E8` y verificar que todo vuelve al estado original (captura).
8. Capturas necesarias: (a) antes, (b) con valor alternativo mostrando 4.28:1, (c) restaurado. **Estado: Requiere revisión (pendiente de Figma).**

## 7. Evaluación crítica de una paleta candidata (rol de IA)

> Esta sección evalúa una **paleta candidata** (el tipo de propuesta que suele devolver una IA al pedir "una paleta accesible"). No sustituye el registro real del prompt/respuesta, que el estudiante documenta en la bitácora.

| Color candidato | Uso propuesto | Contraste vs blanco | ¿La IA suele afirmar AA? | Veredicto verificado |
|---|---|---:|---|---|
| `#1A73E8` | Primario | 4.51:1 | Sí | ✅ **Aceptado** (cumple texto normal) |
| `#43A047` | Éxito | 3.30:1 | "Sí" | ❌ **Corregido** → `#1B5E20` (7.87:1) |
| `#E53935` | Peligro | 4.23:1 | "Sí" | ❌ **Corregido** → `#B3261E` (6.54:1) |
| `#9E9E9E` | Texto secundario | 2.68:1 | "Sí" | ❌ **Rechazado** → `#595959` (7.00:1) |
| `#3D8BFD` | Enlace | 3.33:1 | "Sí" | ❌ **Corregido** → `#1558B0` (6.87:1) |
| `#D9D9D9` | Borde | 1.41:1 | "Sí" | ❌ **Rechazado** para controles → `#767676` (4.54:1) |

**Conclusión de la evaluación:** la afirmación "todos los colores cumplen WCAG AA" del inventor es **falsa**: solo `#1A73E8` y los títulos oscuros cumplen para texto normal. Las correcciones anteriores se basan en el cálculo WCAG; **cada una debe confirmarse con captura WebAIM** (ver `contrast-checker.md`).

## 8. Implementación en Figma (pasos)

1. Abrir `DS-Rojas-Eval03` → panel derecho → **Local variables** (o menú Assets).
2. Crear colección **Primitives**; dentro, grupos `brand`, `neutral`, `status`. Crear cada variable tipo **Color** con su hex de la tabla 3.1.
3. Crear colección **Tokens**; crear las variables de la tabla 3.2 tipo **Color**.
4. Para cada token semántico, en el valor elegir **alias** a la variable primitiva (icono de variable / "Create alias"). El panel debe mostrar la flecha de alias, no un hex.
5. Capturar el panel de ambas colecciones mostrando los alias (evidencia).
6. Aplicar los tokens a los componentes en P2/P3 (no en esta fase).

## 9. Checklist de P1

- [x] Inventario fiel (9 categorías, 8 tamaños).
- [x] Contrastes antes/después (cálculo + WebAIM donde hay captura).
- [ ] Capturas WebAIM de los colores "después" nuevos (success, warning, danger, `#595959`, `#767676`).
- [x] Primitives y Tokens documentados con alias.
- [ ] Alias comprobados en Figma (captura de panel).
- [x] Fundamentos documentados (`DS-SaludTec-Fundamentos.md`).
- [x] Justificación escrita.
- [ ] Escalabilidad probada y restaurada (capturas).
- [ ] Paleta IA verificada en WebAIM por el estudiante.
