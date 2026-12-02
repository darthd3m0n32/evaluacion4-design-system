# P3 — Input, Card y pantalla "Reservar cita" (DS-SaludTec)

> **Objetivo:** especificar los componentes Input y Card, montar la pantalla 390×844 con instancias del sistema y justificar decisiones de variante/boolean y de anidamiento.
> **Regla de honestidad:** aquí se documenta la **especificación y los pasos**. No se declara "completado" hasta existir captura real de Figma.

## 1. Componente Input

### 1.1 Partes
- **Label** (etiqueta del campo).
- **Field** (caja de entrada con placeholder/valor).
- **Helper text** (texto de ayuda o error).

### 1.2 Estados (5)
| Estado | Apariencia | Tokens |
|---|---|---|
| Default | Field con borde normal | borde `color/border/strong`, fondo `color/bg/surface` |
| Focus | Borde/anillo de foco visible | `color/border/focus` (2 px) |
| Filled | Igual que Default con valor ingresado | texto `color/text/primary` |
| Error | Borde de error + **ícono** + mensaje | `color/feedback/error` (no solo color, WCAG 1.4.1) |
| Disabled | Atenuado, no editable | texto `color/text/muted`, fondo `color/bg/subtle` |

### 1.3 Propiedades (component properties)
| Propiedad | Tipo | Uso |
|---|---|---|
| `Label` | Text | Texto de la etiqueta |
| `Placeholder` | Text | Texto guía del campo |
| `Helper` | Text | Texto de ayuda/error |
| `Show helper` | Boolean | Mostrar/ocultar helper |
| `Show icon` | Boolean | Mostrar/ocultar ícono (p. ej. calendario o error) |

### 1.4 Error sin depender del color (WCAG 1.4.1)
- Añadir **ícono** de error en el `Field` **y** un mensaje textual.
- Mensaje obligatorio en el campo DNI: **"Ingrese un DNI de 8 dígitos"**.
- El color (`color/feedback/error`) es refuerzo, no la única señal.

### 1.5 Pasos de construcción
1. Crear frame base con Auto Layout vertical (Label / Field / Helper).
2. Añadir `Label` (Text), `Field` (frame con fill `bg/surface`, radio `radius/md`, borde `border/strong`) y `Helper` (Text).
3. Vincular colores a variables (no hex).
4. Crear variantes `State`: Default, Focus, Filled, Error, Disabled.
5. Añadir propiedades `Label`, `Placeholder`, `Helper`, `Show helper`, `Show icon`.
6. En `Error`, agregar ícono + mensaje. Capturar el component set con los 5 estados.

## 2. Componente Card

### 2.1 Variantes de Layout
- **Vertical** (imagen arriba, contenido abajo).
- **Horizontal** (imagen/texto a la izquierda, acciones a la derecha) — usado en la pantalla.

### 2.2 Propiedades
| Propiedad | Tipo | Uso |
|---|---|---|
| `Show image` | Boolean | Mostrar/ocultar imagen |
| `Show actions` | Boolean | Mostrar/ocultar bloque de acciones |

### 2.3 Reglas
- Fondo `color/bg/surface`.
- Radio `radius/lg` (12 px).
- Efecto `Elevation/1`.
- Las acciones usan **instancias de Button** (Primary y Ghost), nunca botones dibujados a mano.

### 2.4 Pasos de construcción
1. Crear variante **Vertical**: Auto Layout vertical, imagen + título + descripción.
2. Crear variante **Horizontal**: Auto Layout horizontal, contenido + bloque de acciones.
3. Vincular fondo/radio/efecto a tokens.
4. Colocar instancias de `Button` en el bloque de acciones.
5. Añadir propiedades `Show image` y `Show actions`.
6. Capturar el component set con ambos layouts y el panel de propiedades.

## 3. Pantalla "Reservar cita"

**Frame:** 390 × 844 px · nombre `Reservar cita` · Auto Layout **vertical** · padding `space/24` · gap `space/16`.

**Estructura obligatoria (no cambiar los nombres de capa):**

```
Reservar cita
├─ Heading/H1        "Reserva tu cita"
├─ Input             Label "Paciente" · Placeholder "Nombres y apellidos"
├─ Input             Label "DNI" · Helper "8 dígitos" · State Error
├─ Input             Label "Fecha" · Show icon (calendario)
├─ Card / Horizontal "Dra. Rojas – Cardiología"
│    acciones: Button Primary "Elegir" · Button Ghost "Ver perfil"
├─ Card / Horizontal "Dr. Quispe – Pediatría"
└─ Button / Primary  "Confirmar reserva de cita médica" (ancho Fill)
```

**Pasos:**
1. Crear el frame 390×844 y aplicar Auto Layout vertical con padding `space/24` y gap `space/16`.
2. Insertar el Text Style `Heading/H1` con "Reserva tu cita".
3. Insertar **instancias** de `Input` (Paciente, DNI en Error, Fecha con icono calendario).
4. Insertar **instancias** de `Card / Horizontal` para las dos tarjetas; dentro, instancias de `Button` (Elegir / Ver perfil).
5. Insertar `Button / Primary` "Confirmar reserva de cita médica" con ancho **Fill**.
6. No escribir textos/colores a mano: usar estilos de texto y variables.

> Se pueden agregar elementos, pero **no** renombrar las capas indicadas.

## 4. Selection colors (tabla Elemento → Componente → Tokens)

> Seleccionar el frame completo y abrir **Selection colors**. No debe existir ningún color sin token.

| Elemento | Componente / variante usada | Tokens aplicados |
|---|---|---|
| Frame de pantalla | `Reservar cita` | `bg/surface` |
| Título | Text Style `Heading/H1` | `text/primary` |
| Input "Paciente" | `Input` / Default | `bg/surface`, `border/strong`, `text/primary` |
| Input "DNI" | `Input` / Error | `bg/surface`, `border/strong`, `feedback/error`, `text/primary` |
| Input "Fecha" | `Input` / Default + Show icon | `bg/surface`, `border/strong`, `text/primary` |
| Card "Dra. Rojas" | `Card` / Horizontal + Show actions | `bg/surface`, `radius/lg`, `Elevation/1` |
| Botón "Elegir" | `Button` / Primary / Default | `bg/primary`, `text/on-primary` |
| Botón "Ver perfil" | `Button` / Ghost / Default | `text/primary` |
| Card "Dr. Quispe" | `Card` / Horizontal | `bg/surface`, `radius/lg`, `Elevation/1` |
| Botón "Confirmar reserva…" | `Button` / Primary / Default (Fill) | `bg/primary`, `text/on-primary` |

**Estado: Requiere revisión** — la captura de Selection colors sin colores sin token debe adjuntarse.

## 5. Prueba de anidamiento

**Objetivo:** demostrar que desacoplar (Detach) rompe la propagación de cambios del sistema.

1. Tener la pantalla con **dos Cards**, cada una con **instancias de Button**.
2. Seleccionar **una sola** Card y aplicar **Detach instance**.
3. Cambiar temporalmente el radio del **Button maestro** de `radius/md` (8) a `radius/lg` (12).
4. Comparar: la Card **normal** (sigue vinculada) debe actualizar sus botones; la Card **desacoplada** **no** cambia.
5. Explicar: al desacoplar, la Card deja de heredar el componente maestro y sus hijos quedan con valores propios → se pierde el vínculo con el sistema.
6. Restaurar el radio del maestro a `radius/md` y verificar que la Card normal vuelve a 8 px.
7. Capturas: (a) normal vs desacoplada antes del cambio, (b) después del cambio de radio, (c) restaurado.

**Estado: Requiere revisión** (pendiente de capturas reales).

## 6. Variante vs Boolean

**Button — icono con/sin icono:**

| Enfoque | Cálculo | Total variantes | Comentario |
|---|---|---:|---|
| Icono como dimensión de variante (binaria) | Type × State × Icon = 3 × 4 × 2 | **24** | Duplica el component set y el mantenimiento |
| `Show icon` como propiedad **Boolean** | Type × State = 3 × 4 | **12** | Se conservan 12 variantes; el icono se muestra/oculta |

**Recomendación:** usar **Boolean** (`Show icon`) para mostrar/ocultar y **Instance swap** para elegir el icono. Mantiene el component set en 12 variantes y evita una explosión combinatoria. (Sujeto a la implementación real en Figma.)

**Card — Layout Vertical/Horizontal:** **sí conviene como variante** porque cambia la **disposición estructural** del componente (dirección del Auto Layout y orden de elementos), no solo la visibilidad de una parte. Una propiedad boolean no puede expresar un cambio de estructura.

## 7. Auditoría de accesibilidad con IA

**Prompt sugerido (para entregar una captura real, nunca una inventada):**
> "Analiza esta captura de la pantalla 'Reservar cita'. Indica: (1) problemas de contraste visibles; (2) problemas que requieren medición con herramienta; (3) posibles falsos positivos; (4) problemas que podrías no estar detectando. No estimes ratios de contraste a partir de la imagen; solo señala dónde habría que medir con WebAIM."

**Clasificación de la respuesta (a completar por el estudiante):**

| Categoría | Qué registrar | Ejemplo |
|---|---|---|
| Observaciones visibles | Elementos claramente problemáticos en la imagen | texto pequeño, falta de ícono de error |
| Requieren medición | Combinaciones a verificar con WebAIM | textos/fondos, bordes |
| Falsos positivos | Lo que la IA afirmó sin poder medir | "contraste 3.2:1" deducido de píxeles |
| No detectados | Problemas reales que la IA omitió | foco de teclado, orden de lectura |

**Regla:** **no deducir ratios desde una captura comprimida**; medir en WebAIM con los hex exactos. Contrastar siempre con WCAG, Figma y WebAIM.

**Estado: Pendiente** (el estudiante debe ejecutar la auditoría sobre su captura real).

## 8. Checklist de P3

- [x] Input con 5 estados y propiedades (especificado).
- [x] Error comunicado sin depender solo del color (ícono + mensaje).
- [x] Card con 2 layouts y propiedades (especificado).
- [x] Acciones con instancias de Button.
- [x] Estructura de pantalla 390×844 con nombres de capa.
- [x] Tabla de elementos y tokens (Selection colors).
- [ ] Pantalla montada en Figma (captura).
- [ ] Captura real de Selection colors.
- [ ] Prueba de anidamiento con capturas.
- [x] Justificación variante vs boolean.
- [ ] Auditoría IA ejecutada y contrastada.
