# DS-SaludTec — Fundamentos del sistema de diseño

> **Alcance:** consolidación del inventario visual inicial para una aplicación de reserva de citas médicas.  
> **Criterio:** los valores originales se conservan como evidencia; las propuestas se presentan por separado y no sustituyen automáticamente los originales.

---

## 1. Inventario original y diagnóstico de dispersión

La columna **Valores encontrados** contiene exclusivamente los valores recibidos. La columna **Valor propuesto** contiene una decisión de normalización sugerida.

| Categoría | Valores encontrados (originales) | N.º de variantes | Valor propuesto para el sistema |
|---|---|---:|---|
| Color — acción primaria | Botón Reservar: `#2B7BD6`; botón Confirmar: `#1A73E8` | 2 | Unificar en `brand-600: #1A73E8`. Mantener Reservar y Confirmar como variantes semánticas del mismo botón primario, no como colores distintos. |
| Color — acción destructiva | Botón Cancelar: `#E53935` | 1 | `danger-700: #B3261E` para texto blanco; revisar el color original antes de retirarlo. |
| Color — estado disponible | Badge Disponible: `#43A047` | 1 | `success-800: #1B5E20` para texto blanco. El estado debe comunicarse también con texto o icono, no solo con color. |
| Color — títulos | `#222222`, `#1A1A1A`, `#333333` | 3 | `text-primary: #333333` como token principal. Conservar los otros dos como valores históricos del inventario. |
| Color — ayuda | `#9E9E9E` sobre `#FFFFFF` | 1 combinación | `text-secondary: #595959` sobre blanco. No usar el gris original para texto pequeño sin modificarlo. |
| Color — enlaces | `#3D8BFD` sobre `#FFFFFF` | 1 combinación | `link: #1558B0` sobre blanco; añadir subrayado o una señal adicional que no dependa solo del color. |
| Color — bordes | `#D9D9D9`, `#CCCCCC` sobre `#FFFFFF` | 2 | `border-subtle: #D9D9D9` para separadores no esenciales. `border-strong: #767676` para límites de controles cuando el borde sea necesario para identificar el componente. |
| Tipografía — tamaños | 13, 14, 15, 17, 18, 22, 26 y 30 px | 8 | Escala propuesta: 12, 14, 16, 18, 20, 24, 28 y 32 px. Mapear cada uso existente al escalón más cercano y validar en pantalla. |
| Forma — radios | Botón Reservar: 6 px; Confirmar: 8 px; Cancelar: 4 px; Badge Disponible: 12 px | 4 | Escala propuesta: 4, 8, 12 y 16 px. Usar 8 px para botones y 12 px para badges. |

**Total de valores originales conservados:** 3 colores de botones, 1 color de badge, 3 colores de títulos, 1 color de ayuda, 2 colores de borde, 1 color de enlace, 8 tamaños tipográficos y 4 radios. No se ha borrado ninguno del registro.

## 2. Agrupación por función visual

| Función visual | Elementos originales agrupados | Regla de unificación propuesta |
|---|---|---|
| Acción primaria | Reservar `#2B7BD6`; Confirmar `#1A73E8` | Un solo token de color primario. La etiqueta y el contexto distinguen la acción. |
| Acción destructiva | Cancelar `#E53935` | Token semántico de peligro. Reservarlo para cancelar, eliminar o acciones irreversibles. |
| Estado positivo | Disponible `#43A047` | Token semántico de éxito/disponibilidad. Acompañar con texto “Disponible”. |
| Texto principal | `#222222`, `#1A1A1A`, `#333333` | Un token principal para títulos y contenido de alta prioridad. |
| Texto secundario | Ayuda `#9E9E9E` | Un token secundario con contraste suficiente; evitar usar color demasiado claro para instrucciones importantes. |
| Navegación/enlace | `#3D8BFD` | Un token de enlace consistente, distinguible también por subrayado o estilo. |
| Límites y separación | `#D9D9D9`, `#CCCCCC` | Dos niveles funcionales: borde sutil y borde fuerte. No usar el borde sutil como única señal de un control. |
| Jerarquía tipográfica | 13, 14, 15, 17, 18, 22, 26, 30 px | Escala tipográfica común; evitar tamaños únicos sin una función definida. |
| Redondeo | 4, 6, 8, 12 px | Escala de radios común; eliminar radios aislados de componentes equivalentes. |

## 3. Escalas propuestas de diseño

> Los siguientes valores son **propuestas nuevas de tokens**, no valores que estuvieran todos presentes en el inventario original.

### 3.1 Colores de marca

| Token | Valor propuesto | Uso |
|---|---|---|
| `brand-700` | `#1558B0` | Enlaces y estados de interacción con texto blanco; alternativa de mayor contraste. |
| `brand-600` | `#1A73E8` | Acción primaria: Reservar y Confirmar. |
| `brand-100` | `#E8F1FD` | Fondos suaves de selección o información de marca; verificar el color del texto que se coloque encima. |

### 3.2 Colores neutros y grises de texto

| Token | Valor propuesto | Uso |
|---|---|---|
| `neutral-0` | `#FFFFFF` | Superficie base. |
| `neutral-50` | `#F7F8FA` | Fondo secundario. |
| `neutral-100` | `#E9ECEF` | Superficie o separación suave. |
| `neutral-300` | `#D9D9D9` | Borde sutil y separadores decorativos. |
| `neutral-500` | `#767676` | Borde fuerte de controles cuando sea necesario distinguirlos. |
| `neutral-700` | `#595959` | Texto secundario. |
| `neutral-900` | `#333333` | Texto principal y títulos. |

### 3.3 Colores de estado

| Token | Valor propuesto | Uso |
|---|---|---|
| `success-800` | `#1B5E20` | Disponible, confirmado o completado. |
| `warning-800` | `#8A4B08` | Pendiente o requiere atención. |
| `danger-700` | `#B3261E` | Cancelación, error o acción destructiva. |
| `info-700` | `#1558B0` | Información y avisos informativos. |

Usar los colores de estado junto con una etiqueta, icono o mensaje. Por ejemplo, no representar una cita disponible únicamente mediante un punto verde.

### 3.4 Escala tipográfica

| Token | Tamaño propuesto | Uso orientativo |
|---|---:|---|
| `font-xs` | 12 px | Metadatos y etiquetas auxiliares no esenciales. |
| `font-sm` | 14 px | Texto secundario y controles compactos. |
| `font-md` | 16 px | Texto de lectura y controles estándar. |
| `font-lg` | 18 px | Texto destacado o subtítulos. |
| `font-xl` | 20 px | Encabezado pequeño. |
| `font-2xl` | 24 px | Encabezado de sección. |
| `font-3xl` | 28 px | Encabezado de página. |
| `font-4xl` | 32 px | Título principal destacado. |

La escala no significa que todo texto deba medir al menos 12 px: el tamaño debe responder a la función y legibilidad. En Figma, documentar también peso, altura de línea y uso de cada estilo.

### 3.5 Escala de radios

| Token | Radio propuesto | Uso |
|---|---:|---|
| `radius-sm` | 4 px | Elementos compactos y pequeños detalles. |
| `radius-md` | 8 px | Botones, campos y controles estándar. |
| `radius-lg` | 12 px | Badges, chips y tarjetas pequeñas. |
| `radius-xl` | 16 px | Tarjetas o contenedores destacados. |

## 4. Verificación de contraste WCAG

### 4.1 Método y criterios

Se calculó la relación de contraste con la fórmula de luminancia relativa de WCAG:

\[
CR = \frac{L_{\text{más clara}} + 0.05}{L_{\text{más oscura}} + 0.05}
\]

Criterios de referencia WCAG 2.2:
- **Texto normal:** mínimo 4.5:1 para nivel AA.
- **Texto grande:** mínimo 3:1 para nivel AA. Se considera grande, en general, texto de al menos 24 CSS px en peso normal o aproximadamente 18.66 CSS px en negrita.
- **Componentes e información gráfica necesaria:** mínimo 3:1 respecto a los colores adyacentes para nivel AA, cuando el criterio de contraste no textual aplica.

El cálculo se refiere a los pares de colores indicados. No certifica por sí solo una pantalla completa ni cubre estados hover/focus/disabled, transparencias, imágenes, tipografía real o todos los fondos posibles.

### 4.2 Contraste de combinaciones originales

| Elemento original | Primer plano | Fondo | Contraste calculado | Resultado para texto normal AA |
|---|---|---|---:|---|
| Botón Reservar | `#FFFFFF` | `#2B7BD6` | 4.28:1 | No alcanza 4.5:1. |
| Botón Confirmar | `#FFFFFF` | `#1A73E8` | 4.51:1 | Alcanza por un margen pequeño. |
| Botón Cancelar | `#FFFFFF` | `#E53935` | 4.23:1 | No alcanza 4.5:1. |
| Badge Disponible | `#FFFFFF` | `#43A047` | 3.30:1 | No alcanza para texto normal; podría alcanzar el umbral de texto grande, sujeto al tamaño y peso reales. |
| Texto de ayuda | `#9E9E9E` | `#FFFFFF` | 2.68:1 | No alcanza 4.5:1 ni 3:1. |
| Enlace | `#3D8BFD` | `#FFFFFF` | 3.33:1 | No alcanza para texto normal; podría alcanzar el umbral de texto grande. |
| Título | `#222222` | `#FFFFFF` | 15.91:1 | Alcanza. |
| Título | `#1A1A1A` | `#FFFFFF` | 17.40:1 | Alcanza. |
| Título | `#333333` | `#FFFFFF` | 12.63:1 | Alcanza. |
| Borde | `#D9D9D9` | `#FFFFFF` | 1.41:1 | No alcanza 3:1 si se necesita para identificar un componente o estado. |
| Borde | `#CCCCCC` | `#FFFFFF` | 1.61:1 | No alcanza 3:1 si se necesita para identificar un componente o estado. |

**Prioridad de revisión:** texto de ayuda, enlace, botón Reservar, botón Cancelar y badge Disponible. Los bordes deben revisarse según su función: un separador puramente decorativo no tiene el mismo papel que el contorno necesario para reconocer un campo de entrada.

### 4.3 Contraste de algunos tokens propuestos

| Combinación propuesta | Contraste calculado | Observación |
|---|---:|---|
| Texto blanco `#FFFFFF` sobre `brand-600 #1A73E8` | 4.51:1 | Alcanza AA para texto normal, con margen reducido. |
| Texto blanco `#FFFFFF` sobre `brand-700 #1558B0` | 6.87:1 | Alcanza AA para texto normal. |
| Texto blanco `#FFFFFF` sobre `success-800 #1B5E20` | 7.87:1 | Alcanza AA para texto normal. |
| Texto blanco `#FFFFFF` sobre `warning-800 #8A4B08` | 6.79:1 | Alcanza AA para texto normal. |
| Texto blanco `#FFFFFF` sobre `danger-700 #B3261E` | 6.54:1 | Alcanza AA para texto normal. |
| `text-primary #333333` sobre blanco | 12.63:1 | Alcanza AA para texto normal. |
| `text-secondary #595959` sobre blanco | 7.00:1 | Alcanza AA para texto normal. |
| Borde `#767676` contra blanco | 4.54:1 | Supera 3:1 para contraste no textual en esta combinación. |
| Borde sutil `#D9D9D9` contra blanco | 1.41:1 | No alcanza 3:1; reservar para separación decorativa. |

## 5. Registro de valores originales que deben mantenerse trazables

Esta tabla evita que la normalización borre información útil para auditar el trabajo.

| Tipo | Valor original | Uso original | Tratamiento |
|---|---|---|---|
| Color | `#2B7BD6` | Fondo del botón Reservar | Conservar en inventario; sustituir por token primario solo tras validar el diseño. |
| Color | `#1A73E8` | Fondo del botón Confirmar | Reutilizar como propuesta `brand-600`. |
| Color | `#E53935` | Fondo del botón Cancelar | Conservar en inventario; revisar contraste y evaluar sustitución. |
| Color | `#43A047` | Fondo del badge Disponible | Conservar en inventario; revisar contraste y evaluar sustitución. |
| Color | `#222222` | Títulos | Conservar como valor original; consolidar en token de texto principal. |
| Color | `#1A1A1A` | Títulos | Conservar como valor original; consolidar en token de texto principal. |
| Color | `#333333` | Títulos | Conservar y usar como propuesta `text-primary`. |
| Color | `#9E9E9E` | Texto de ayuda sobre blanco | Conservar en inventario; no usar para texto pequeño sobre blanco. |
| Color | `#D9D9D9` | Bordes sobre blanco | Conservar; proponer para bordes decorativos. |
| Color | `#CCCCCC` | Bordes sobre blanco | Conservar; revisar si realmente requiere un segundo nivel de borde. |
| Color | `#3D8BFD` | Enlaces sobre blanco | Conservar en inventario; proponer un enlace más oscuro. |
| Tipografía | 13 px | Tamaño encontrado | Conservar; mapear al estilo tipográfico más cercano. |
| Tipografía | 14 px | Tamaño encontrado | Conservar; mapear a `font-sm`. |
| Tipografía | 15 px | Tamaño encontrado | Conservar; evaluar migración a 14 o 16 px. |
| Tipografía | 17 px | Tamaño encontrado | Conservar; evaluar migración a 16 o 18 px. |
| Tipografía | 18 px | Tamaño encontrado | Conservar; mapear a `font-lg`. |
| Tipografía | 22 px | Tamaño encontrado | Conservar; evaluar migración a 20 o 24 px. |
| Tipografía | 26 px | Tamaño encontrado | Conservar; evaluar migración a 24 o 28 px. |
| Tipografía | 30 px | Tamaño encontrado | Conservar; evaluar migración a 28 o 32 px. |
| Radio | 6 px | Botón Reservar | Conservar; normalizar a 8 px si el componente comparte estilo con los demás botones. |
| Radio | 8 px | Botón Confirmar | Conservar; usar como `radius-md`. |
| Radio | 4 px | Botón Cancelar | Conservar; usar solo cuando la escala o jerarquía lo justifique. |
| Radio | 12 px | Badge Disponible | Conservar; usar como `radius-lg`. |

## 6. Decisiones de implementación en Figma

1. Crear variables de color por función (`brand`, `text`, `border`, `success`, `warning`, `danger`, `info`), no por nombre de componente.
2. Crear estilos tipográficos con tamaño, peso y altura de línea definidos.
3. Crear variables de radio y aplicarlas a los componentes mediante propiedades compartidas.
4. Documentar los valores originales en una sección de auditoría o tabla de migración, sin mantenerlos como opciones activas si ya fueron reemplazados.
5. Verificar contraste en los estados normal, hover, focus, pressed y disabled, y sobre cada superficie real.
6. No comunicar disponibilidad, error o selección únicamente mediante color. Añadir texto, icono, forma o patrón.
7. Comprobar el contraste de foco visible y que los controles puedan identificarse y operarse con teclado.

## 7. Conclusión

DS-SaludTec debe eliminar la dispersión de colores para una misma función, tamaños tipográficos casi duplicados y radios distintos en componentes equivalentes.  
La normalización debe conservar el inventario original como trazabilidad y aplicar tokens semánticos verificados, sin declarar conformidad WCAG basándose únicamente en la apariencia.

---

**Nota:** Los contrastes se calcularon matemáticamente para los pares hexadecimales indicados y se redondearon a dos decimales. Antes de declarar conformidad, validar los componentes finales y todos sus estados frente a WCAG 2.2 AA.
