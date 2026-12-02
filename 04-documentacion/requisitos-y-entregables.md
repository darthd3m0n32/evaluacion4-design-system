# Requisitos y entregables — DS-SaludTec (Evaluación 04)

> **Fuente de verdad:** `Evaluacion-04-2026-12-1.docx` (brief del docente).
> **Archivo Figma:** `DS-Rojas-Eval03` (páginas Cover, Fundamentos, Componentes, Pantalla de prueba).
> **Repositorio:** `evaluacion03-design-system`.
> **Regla:** no se declara "Completado" nada que dependa de Figma, WebAIM o GitHub sin evidencia real.

## 1. Resumen del brief

La clínica SaludTec tiene un prototipo de app de reserva de citas hecho por varios diseñadores sin sistema. Se debe construir el sistema de diseño **DS-SaludTec** en Figma y documentarlo en un repositorio GitHub. Consta de 4 preguntas (P1–P4) y una sustentación en vivo.

Criterios de evaluación (rúbrica del DOCX): **Excelente 4 · Bueno 3 · Regular 2 · Requiere mejora 1 · No aceptable 0**, aplicados a P1, P2, P3, P4 y Presentación.

## 2. Requisitos por pregunta

### P1 — Fundamentos visuales y design tokens
1. Tabla de inventario `Categoría | Valores encontrados | N.º de variantes | Valor propuesto` (azules de marca, grises de texto, bordes, tamaños, radios) + conclusión en dos líneas sobre la dispersión a eliminar.
2. Tabla de contraste medida en **WebAIM** `Combinación | Contraste | Umbral | ¿Cumple?`, con 4.5:1 para texto (WCAG 1.4.3) y 3:1 para bordes/no textual (WCAG 1.4.11). Señalar cuáles fallan y cuál "parece correcta" pero no llega.
3. Colecciones `Primitives` y `Tokens` en Local variables; ≥9 tokens semánticos (incluye `color/bg/primary`, `color/text/muted`, `color/border/focus`, `color/feedback/error`). **Cada token semántico debe ser alias de un primitivo, nunca un hexadecimal.**
4. Reemplazar los colores que fallan por valores que cumplan y registrar el contraste nuevo.
5. Justificación escrita: por qué usar `color/bg/primary` y no `blue/700` ni un hexadecimal; qué pasa si cambia la marca o se agrega modo Dark.
6. Prueba de escalabilidad: cambiar el primitivo de marca, documentar con capturas, verificar 4.5:1 con `color/text/on-primary`, corregir y restaurar.
7. Pedir a una IA una paleta accesible y verificar cada ratio en WebAIM (aceptó / corrigió / rechazó y por qué).

**Entregable:** tabla de inventario, tabla de contrastes antes/después con capturas WebAIM, captura de `Primitives`/`Tokens` con alias, página Fundamentos documentada, justificación escrita y capturas de escalabilidad.

### P2 — Tipografía, espaciado y Button
1. Escala modular `16 × 1.25ⁿ` (n=1…4) y explicación del ajuste a 20/24/32/40 px, interlineado múltiplo de 4. Tabla `Tamaño actual | Estilo asignado | Justificación` para los **8 tamaños** (13, 14, 15, 17, 18, 22, 26, 30).
2. Registrar 8 Text Styles (Heading/Display → Caption), colección `Spacing` (space/4…space/48), colección `Radius` (sm/md/lg) y Effect Style `Elevation/1`. Specimen tipográfico y escala de espaciado en Fundamentos.
3. Diagnóstico del botón heredado (`btn azul copia 3`): tabla `Problema | Consecuencia | Corrección` con **≥6 problemas**.
4. Reconstruir Button: auto layout (Shift+A), Hug contents, padding space/12 / space/24, gap space/8, alto 44 px, radius/md, variables vinculadas; propiedades `Label` (text), `Show icon` (boolean), `Icon` (instance swap); variantes `Type` (Primary/Secondary/Ghost) × `State` (Default/Hover/Focus/Disabled) = **12 en un solo component set**; Focus con anillo de 2 px `color/border/focus` (WCAG 2.4.7).
5. Prueba auto layout: texto `Confirmar reserva de cita médica` en botón heredado vs instancia nueva; capturar antes/después y explicar Fixed vs Hug contents; indicar si el alto cumple el mínimo de objetivo 24×24 px (WCAG 2.5.8).
6. Pedir a una IA los pasos de Figma y verificar cada paso/atajo en Figma y help.figma.com; registrar errores y correcciones.

**Entregable:** cálculo y tabla de mapeo, capturas de text styles y colecciones Spacing/Radius, tabla de diagnóstico, captura del component set Button (12 variantes + panel de propiedades) y capturas de la prueba de auto layout.

### P3 — Input, Card y pantalla de prueba
1. Input (label, field, helper) con estados `Default, Focus, Filled, Error, Disabled` y propiedades `Label, Placeholder, Helper, Show helper, Show icon`; en Error **no** comunicar solo con color (WCAG 1.4.1): ícono + mensaje `Ingrese un DNI de 8 dígitos`.
2. Card con variantes `Layout` (Vertical/Horizontal) y propiedades `Show image`, `Show actions`; acciones con **instancias de Button**; fondo `color/bg/surface`, `radius/lg`, `Elevation/1`.
3. Pantalla `Reservar cita` 390×844, auto layout vertical, padding space/24, gap space/16, con la estructura exacta indicada (nombres de capa sin cambiar).
4. Revisar `Selection colors`: sin ningún color sin token. Tabla `Elemento | Componente/variante | Tokens aplicados`.
5. Prueba de anidamiento: Detach en una sola Card, cambiar radio del Button maestro md→lg, comparar normal vs desacoplada, explicar y restaurar.
6. Decidir icono como variante vs boolean; calcular variantes (3×4=12 vs 3×4×2=24) y justificar; explicar por qué Layout de Card sí es variante.
7. Auditoría de IA de una captura: verificar cada observación contra WCAG y mediciones; registrar aciertos, falsos positivos y problemas no detectados.

**Entregable:** capturas de Input (5 estados) y Card (2 layouts) con paneles, pantalla terminada, captura de Selection colors, tabla de elementos/tokens, capturas de anidamiento y justificación variante vs boolean.

### P4 — Documentación, tokens JSON y bitácora IA
1. Leer la especificación **Design Tokens Format Module 2025.10** en designtokens.org (no una IA) y completar tabla `Concepto | Cómo lo define la especificación | Ejemplo` para grupo, `$value`, `$type`, `$description` y alias.
2. Exportar `Primitives`, `Tokens`, `Spacing`, `Radius` a `tokens/tokens.json` siguiendo la especificación; tokens semánticos como **alias**, no valores copiados.
3. `README.md` (GitHub Flavored Markdown): título, descripción, enlace Figma `can view`, ≥3 badges shields.io, tabla de contenidos, una sección por pregunta con capturas en `img/`.
4. Diagrama Mermaid `flowchart LR`: Primitivos → Tokens semánticos → Componentes (Button, Input, Card) → Pantalla Reservar cita, incluyendo `Card → Button`.
5. Bitácora IA con **≥6 entradas** (2 por P1–P3) en la tabla `# | Pregunta | IA usada | ¿Qué propuso? | Decisión | ¿Por qué?` (Decisión: Aceptó/Corrigió/Rechazó).
6. Checklist con los **8 criterios** del laboratorio.
7. Commits progresivos (**≥6**, mensajes descriptivos).
8. Conclusión ≥150 palabras.

**Entregable:** enlaces a Figma y repositorio con README renderizado (badges, TOC, capturas, Mermaid, bitácora, checklist, conclusión) y `tokens/tokens.json` válido.

### Presentación — sustentación
Demo en vivo del Figma y defensa de decisiones (primitivo vs token, Fixed vs Hug, variante vs boolean, detach, error sin color, DTCG). Si no se puede explicar/modificar una parte, ese criterio obtiene como máximo 2 puntos.

## 3. Restricciones clave
- No cambiar los nombres de capa indicados en P3.
- Los tokens semánticos deben ser alias (no hex) en Figma y en JSON.
- Los estados de error no deben depender solo del color.
- Las mediciones de contraste deben basarse en capturas WebAIM reales; no se aceptan tablas sin respaldo.
- No inventar enlaces de Figma/GitHub ni resultados.

## 4. Ambigüedades (conservar, no "resolver" por cuenta propia)
1. La actividad es **Evaluación 04**, pero el DOCX pide el archivo `DS-Apellido-Eval03` y el repo `evaluacion03-design-system`. Se mantienen esos nombres (con apellido **Rojas** → `DS-Rojas-Eval03`).
2. El DOCX exige un **checklist de 8 criterios** pero no los enumera. Se entrega una **lista provisional** marcada como propuesta (ver `checklist-entrega.md`).
3. La sustentación es criterio, pero el DOCX no fija un puntaje separado inequívoco.
4. La escala modular pide aproximar a 20/24/32/40: **25→24** y **31.25→32** por ajuste al múltiplo de 4 más cercano (no redondeo convencional).

## 5. Tareas manuales que requieren intervención humana
| # | Tarea | Responsable | Evidencia esperada |
|---|---|---|---|
| M1 | Crear archivo Figma `DS-Rojas-Eval03` con 4 páginas | Estudiante | captura de páginas |
| M2 | Crear variables `Primitives` y `Tokens` con alias | Estudiante | captura de panel con alias |
| M3 | Verificar en WebAIM los colores nuevos/estados | Estudiante | capturas WebAIM |
| M4 | Crear Text Styles, Spacing, Radius, Elevation/1 | Estudiante | capturas de paneles |
| M5 | Construir Button (12 variantes), Input (5 estados), Card (2 layouts) | Estudiante | capturas de component sets |
| M6 | Montar pantalla y revisar Selection colors | Estudiante | captura |
| M7 | Pruebas de escalabilidad, Fixed/Hug y Detach | Estudiante | capturas antes/después |
| M8 | Crear repo GitHub, publicar README y verificar render | Estudiante | enlace + captura |
| M9 | Hacer ≥6 commits progresivos | Estudiante | `git log` |
| M10 | Completar bitácora de IA con uso real | Estudiante | tabla final |

## 6. Matriz de trazabilidad requisito → resultado → evidencia

| Req | Requisito | Resultado/entregable | Evidencia | Estado |
|---|---|---|---|---|
| P1.1 | Inventario | Tabla de inventario | `01-fundamentos/DS-SaludTec-Fundamentos.md` §1 | Completado |
| P1.2 | Contraste WebAIM | Tabla antes/después | `contrast-checker.md` + 10 capturas `05-sustentacion/` | Requiere revisión (faltan capturas de "después" nuevas) |
| P1.3 | Primitives/Tokens alias | `tokens/tokens.json` + especificación de variables | `tokens/tokens.json`, `01-fundamentos/P1-fundamentos-tokens.md` | Requiere revisión (Figma) |
| P1.4 | Reemplazo de colores | Tabla de sustitución | `01-fundamentos/P1-fundamentos-tokens.md` §4 | Completado (documento) |
| P1.5 | Justificación | Texto justificativo | `01-fundamentos/P1-fundamentos-tokens.md` §5 | Completado |
| P1.6 | Escalabilidad | Procedimiento | `01-fundamentos/P1-fundamentos-tokens.md` §6 | Requiere revisión (capturas) |
| P1.7 | Paleta IA | Evaluación crítica | `01-fundamentos/P1-fundamentos-tokens.md` §7 | Completado (documento) |
| P2.1 | Escala modular | Cálculo + mapeo 8 tamaños | `02-button/P2-tipografia-button.md` §1–2 | Completado |
| P2.2 | Text styles/Spacing/Radius/Elevation | Especificación | `02-button/P2-tipografia-button.md` §3 | Requiere revisión (Figma) |
| P2.3 | Diagnóstico botón | Tabla ≥6 problemas | `02-button/P2-tipografia-button.md` §4 | Completado |
| P2.4 | Button 12 variantes | Especificación + pasos | `02-button/P2-tipografia-button.md` §5 | Requiere revisión (Figma) |
| P2.5 | Fixed vs Hug | Procedimiento de prueba | `02-button/P2-tipografia-button.md` §6 | Requiere revisión (capturas) |
| P2.6 | Verificar Figma IA | Plantilla de verificación | `02-button/P2-tipografia-button.md` §7 | Pendiente (estudiante) |
| P3.1 | Input 5 estados | Especificación | `03-componentes/P3-input-card-pantalla.md` §1 | Requiere revisión (Figma) |
| P3.2 | Card 2 layouts | Especificación | `03-componentes/P3-input-card-pantalla.md` §2 | Requiere revisión (Figma) |
| P3.3 | Pantalla 390×844 | Estructura + pasos | `03-componentes/P3-input-card-pantalla.md` §3 | Requiere revisión (Figma) |
| P3.4 | Selection colors | Tabla elementos/tokens | `03-componentes/P3-input-card-pantalla.md` §4 | Requiere revisión (captura) |
| P3.5 | Anidamiento | Procedimiento | `03-componentes/P3-input-card-pantalla.md` §5 | Requiere revisión (capturas) |
| P3.6 | Variante vs boolean | Análisis | `03-componentes/P3-input-card-pantalla.md` §6 | Completado (documento) |
| P3.7 | Auditoría IA | Prompt + criterios | `03-componentes/P3-input-card-pantalla.md` §7 | Pendiente (estudiante) |
| P4.1 | Tabla DTCG | Tabla de conceptos | `04-documentacion/P4-documentacion-dtcg.md` §1 | Completado |
| P4.2 | tokens.json | Archivo validado | `tokens/tokens.json` | Completado (sintaxis JSON) |
| P4.3 | README | README.md | `README.md` | Requiere revisión (enlace/red) |
| P4.4 | Mermaid | Diagrama | `README.md` | Completado (sintaxis a verificar en GitHub) |
| P4.5 | Bitácora IA | Plantilla 6 entradas | `04-documentacion/bitacora-ia.md` | Pendiente (estudiante) |
| P4.6 | Checklist 8 criterios | Lista provisional | `04-documentacion/checklist-entrega.md` | Requiere revisión |
| P4.7 | Git ≥6 commits | Secuencia guiada | `04-documentacion/estado-ejecucion.md` | Pendiente (git init) |
| P4.8 | Conclusión ≥150 | Conclusión | `README.md` | Completado |
