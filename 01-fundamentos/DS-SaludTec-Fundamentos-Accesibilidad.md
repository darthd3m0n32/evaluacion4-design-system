# DS-SaludTec --- Fundamentos de color y accesibilidad visual

## 1. Objetivo

Normalizar la paleta de colores del sistema de diseño DS-SaludTec para
una aplicación de reserva de citas médicas, manteniendo una identidad
visual médica, profesional y confiable.

La propuesta busca:

-   Texto normal con contraste mínimo de **4.5:1**.
-   Bordes y elementos gráficos relevantes con contraste mínimo de
    **3:1** respecto a los colores adyacentes, cuando corresponda según
    WCAG.
-   Una paleta coherente, semántica y reutilizable.
-   Conservar los colores originales que ya cumplen, evitando cambios
    innecesarios.
-   Mantener un registro de los valores originales y de las decisiones
    de sustitución.

> **Principio fundamental:** un color no es accesible por sí solo. El
> contraste se evalúa entre una combinación de primer plano y fondo.

## 2. Criterios de contraste

Los criterios de referencia son WCAG 2.2 nivel AA:

  Elemento                                        Contraste mínimo
  --------------------------------------------- ------------------
  Texto normal                                               4.5:1
  Texto grande                                                 3:1
  Componentes e información gráfica necesaria                  3:1

Se considera texto grande, en general, texto de al menos 24 CSS px en
peso normal o aproximadamente 18.66 CSS px en negrita.

El contraste no textual de 3:1 se aplica a componentes e información
gráfica necesaria para comprender o utilizar la interfaz. No todos los
separadores decorativos necesitan cumplir ese umbral.

### 2.1 Fórmula

La relación de contraste se calcula mediante la luminancia relativa:

\[ CR =
`\frac{L_{\text{más clara}} + 0.05}{L_{\text{más oscura}} + 0.05}`{=tex}
\]

Donde `L` representa la luminancia relativa de cada color.

Los valores de contraste de este documento son cálculos matemáticos para
los pares hexadecimales indicados. No son resultados copiados ni
certificados por WebAIM.

## 3. Paleta primitiva propuesta

Los tokens se organizan por función visual y no por componente. De esta
manera, diferentes componentes pueden reutilizar los mismos colores.

### 3.1 Marca

  -----------------------------------------------------------------------
  Token                   Hexadecimal             Uso
  ----------------------- ----------------------- -----------------------
  `brand-100`             `#E8F1FD`               Fondos suaves de marca,
                                                  selección e información

  `brand-600`             `#1A73E8`               Acción primaria:
                                                  Reservar y Confirmar

  `brand-700`             `#1558B0`               Enlaces y acciones que
                                                  necesitan mayor
                                                  contraste
  -----------------------------------------------------------------------

### 3.2 Textos

  -----------------------------------------------------------------------
  Token                   Hexadecimal             Uso
  ----------------------- ----------------------- -----------------------
  `text-primary`          `#333333`               Títulos y contenido
                                                  principal

  `text-secondary`        `#595959`               Ayudas, descripciones y
                                                  contenido secundario
  -----------------------------------------------------------------------

### 3.3 Bordes

  -----------------------------------------------------------------------
  Token                   Hexadecimal             Uso
  ----------------------- ----------------------- -----------------------
  `border-subtle`         `#D9D9D9`               Separadores decorativos
                                                  y divisiones no
                                                  esenciales

  `border-strong`         `#767676`               Contornos funcionales
                                                  de campos y controles
  -----------------------------------------------------------------------

### 3.4 Estados semánticos

  -----------------------------------------------------------------------
  Token                   Hexadecimal             Uso
  ----------------------- ----------------------- -----------------------
  `success-800`           `#1B5E20`               Disponible, confirmado
                                                  y completado

  `danger-700`            `#B3261E`               Error, cancelación y
                                                  acciones destructivas

  `warning-800`           `#8A4B08`               Advertencias y estados
                                                  pendientes

  `info-700`              `#1558B0`               Información y avisos
                                                  informativos
  -----------------------------------------------------------------------

Los colores de estado deben acompañarse de texto, iconos u otra señal
visual. No se debe comunicar disponibilidad, error o selección
únicamente mediante color.

### 3.5 Superficies

  Token           Hexadecimal   Uso
  --------------- ------------- -------------------------------
  `neutral-0`     `#FFFFFF`     Superficie base
  `neutral-50`    `#F7F8FA`     Fondo secundario
  `neutral-100`   `#E9ECEF`     Superficie o separación suave

## 4. Combinaciones y contraste calculado

Los resultados siguientes corresponden exclusivamente a las
combinaciones indicadas. No garantizan el contraste de otros fondos,
estados, transparencias o composiciones.

### 4.1 Marca, enlaces y botones

  Primer plano   Fondo         Contraste calculado   Umbral Resultado
  -------------- ----------- --------------------- -------- -----------------------------
  `#FFFFFF`      `#1A73E8`                  4.51:1    4.5:1 Cumple para texto normal AA
  `#FFFFFF`      `#1558B0`                  6.87:1    4.5:1 Cumple para texto normal AA
  `#1558B0`      `#FFFFFF`                  6.87:1    4.5:1 Cumple para texto normal AA
  `#1558B0`      `#E8F1FD`                  6.03:1    4.5:1 Cumple para texto normal AA

**Decisión:** conservar `brand-600` para botones primarios porque supera
el mínimo por un margen reducido. Utilizar `brand-700` para enlaces, ya
que ofrece mayor margen de contraste.

Los enlaces también deben distinguirse mediante subrayado u otra señal
que no dependa únicamente del color.

### 4.2 Textos sobre fondos principales

  Primer plano   Fondo         Contraste calculado   Umbral Resultado
  -------------- ----------- --------------------- -------- -----------
  `#333333`      `#FFFFFF`                 12.63:1    4.5:1 Cumple
  `#595959`      `#FFFFFF`                  7.00:1    4.5:1 Cumple
  `#333333`      `#F7F8FA`                 11.89:1    4.5:1 Cumple
  `#333333`      `#E9ECEF`                 10.65:1    4.5:1 Cumple
  `#333333`      `#E8F1FD`                 11.09:1    4.5:1 Cumple

**Decisión:** mantener `text-primary` y `text-secondary`. Ambos
funcionan sobre blanco según las combinaciones calculadas.
`text-primary` también cumple sobre los fondos secundarios y de marca
indicados.

### 4.3 Estados semánticos

Se recomienda texto blanco sobre los fondos oscuros de estado.

  Primer plano   Fondo         Contraste calculado   Umbral Resultado
  -------------- ----------- --------------------- -------- -----------
  `#FFFFFF`      `#1B5E20`                  7.87:1    4.5:1 Cumple
  `#FFFFFF`      `#B3261E`                  6.54:1    4.5:1 Cumple
  `#FFFFFF`      `#8A4B08`                  6.79:1    4.5:1 Cumple
  `#FFFFFF`      `#1558B0`                  6.87:1    4.5:1 Cumple

Usos recomendados:

-   Verde: cita disponible, confirmación exitosa o tarea completada.
-   Rojo: error, cancelación o acción destructiva.
-   Ámbar oscuro: advertencia o cita pendiente.
-   Azul: información y notificaciones.

Estos resultados solo justifican texto blanco sobre los fondos
indicados. No demuestran que esos colores funcionen sobre cualquier otro
fondo.

### 4.4 Bordes y elementos gráficos

  ------------------------------------------------------------------------
  Borde /      Fondo               Contraste           Umbral Resultado
  primer plano adyacente           calculado                  
  ------------ ------------ ---------------- ---------------- ------------
  `#767676`    `#FFFFFF`              4.54:1              3:1 Cumple

  `#767676`    `#F7F8FA`              4.27:1              3:1 Cumple

  `#767676`    `#E8F1FD`              3.99:1              3:1 Cumple

  `#D9D9D9`    `#FFFFFF`              1.41:1              3:1 No cumple
  ------------------------------------------------------------------------

**Decisión:**

-   `border-strong` debe utilizarse en campos, controles y límites que
    necesiten identificarse visualmente.
-   `border-subtle` debe reservarse para separadores decorativos o
    divisiones que no sean imprescindibles para comprender la interfaz.
-   No se deben oscurecer todos los bordes indiscriminadamente. Primero
    se debe determinar su función.

## 5. Auditoría de los colores originales

La siguiente tabla conserva la trazabilidad del inventario inicial y
registra las decisiones propuestas.

  ------------------------------------------------------------------------
  Valor original   Combinación         Contraste original Decisión
                   evaluada                               
  ---------------- ---------------- --------------------- ----------------
  `#2B7BD6`        Blanco sobre el                 4.28:1 Sustituir por
                   color                                  `#1A73E8` en la
                                                          acción primaria

  `#1A73E8`        Blanco sobre el                 4.51:1 Conservar como
                   color                                  `brand-600`

  `#E53935`        Blanco sobre el                 4.23:1 Sustituir por
                   color                                  `#B3261E`

  `#43A047`        Blanco sobre el                 3.30:1 Sustituir por
                   color                                  `#1B5E20` para
                                                          texto normal

  `#222222`        Color sobre                    15.91:1 Conservar en el
                   blanco                                 inventario
                                                          histórico

  `#1A1A1A`        Color sobre                    17.40:1 Conservar en el
                   blanco                                 inventario
                                                          histórico

  `#333333`        Color sobre                    12.63:1 Conservar como
                   blanco                                 `text-primary`

  `#9E9E9E`        Color sobre                     2.68:1 Sustituir por
                   blanco                                 `#595959` para
                                                          texto

  `#D9D9D9`        Color sobre                     1.41:1 Conservar para
                   blanco                                 bordes
                                                          decorativos

  `#CCCCCC`        Color sobre                     1.61:1 Conservar en
                   blanco                                 inventario y
                                                          revisar su
                                                          función

  `#3D8BFD`        Color sobre                     3.33:1 Sustituir por
                   blanco                                 `#1558B0` para
                                                          enlaces
  ------------------------------------------------------------------------

Los valores originales deben mantenerse registrados como evidencia,
aunque dejen de utilizarse como tokens activos.

## 6. Verificación manual en WebAIM

**Estado: pendiente de validación externa.**

No se han ejecutado estas pruebas en WebAIM. Por tanto, los valores de
contraste anteriores son cálculos matemáticos y no deben presentarse
como resultados obtenidos de esa herramienta.

Herramienta: [WebAIM Contrast
Checker](https://webaim.org/resources/contrastchecker/).

### 6.1 Combinaciones prioritarias para verificar

  Caso                         Primer plano   Fondo         Umbral
  ---------------------------- -------------- ----------- --------
  Botón primario               `#FFFFFF`      `#1A73E8`      4.5:1
  Enlaces                      `#1558B0`      `#FFFFFF`      4.5:1
  Texto principal              `#333333`      `#FFFFFF`      4.5:1
  Texto secundario             `#595959`      `#FFFFFF`      4.5:1
  Estado de éxito              `#FFFFFF`      `#1B5E20`      4.5:1
  Estado de error              `#FFFFFF`      `#B3261E`      4.5:1
  Estado de advertencia        `#FFFFFF`      `#8A4B08`      4.5:1
  Borde funcional              `#767676`      `#FFFFFF`        3:1
  Texto sobre fondo de marca   `#333333`      `#E8F1FD`      4.5:1

### 6.2 Procedimiento

1.  Abrir el [Contrast Checker de
    WebAIM](https://webaim.org/resources/contrastchecker/).
2.  Introducir el color de primer plano en **Foreground**.
3.  Introducir el color de fondo en **Background**.
4.  Revisar la relación de contraste y los indicadores WCAG.
5.  Comparar el resultado con el cálculo registrado en este documento.
6.  Registrar el resultado real de WebAIM y la fecha de verificación.

### 6.3 Combinaciones adicionales pendientes

También se deben revisar:

-   Texto blanco sobre fondos de marca en estados hover y pressed.
-   Texto de estado sobre fondos suaves de éxito, error y advertencia.
-   Bordes contra cada superficie donde se utilizarán.
-   Contornos de foco y estados de selección.
-   Contraste de iconos funcionales.
-   Estados disabled, teniendo en cuenta los criterios WCAG aplicables.

No se debe marcar una combinación como verificada en WebAIM hasta
realizar la comprobación manual.

## 7. Implementación en Figma

Crear variables de color agrupadas por función:

``` text
DS-SaludTec
│
├── Brand
│   ├── brand-100  #E8F1FD
│   ├── brand-600  #1A73E8
│   └── brand-700  #1558B0
│
├── Text
│   ├── text-primary    #333333
│   └── text-secondary  #595959
│
├── Border
│   ├── border-subtle  #D9D9D9
│   └── border-strong  #767676
│
├── Status
│   ├── success-800  #1B5E20
│   ├── danger-700   #B3261E
│   ├── warning-800  #8A4B08
│   └── info-700     #1558B0
│
└── Surface
    ├── neutral-0    #FFFFFF
    ├── neutral-50   #F7F8FA
    └── neutral-100  #E9ECEF
```

Reglas de implementación:

1.  Crear variables por función visual (`brand`, `text`, `border`,
    `success`, `warning`, `danger`, `info`).
2.  Reutilizar los tokens en botones, campos, enlaces, badges y
    tarjetas.
3.  No crear un color diferente para cada componente cuando cumplen la
    misma función.
4.  Documentar los colores originales en una sección de auditoría o
    tabla de migración.
5.  Verificar contraste en estados normal, hover, focus, pressed y
    disabled.
6.  No comunicar estados únicamente mediante color.
7.  Comprobar el foco visible y la identificación de los controles.

## 8. Decisión final

La paleta propuesta conserva `#1A73E8` como color primario y `#333333`
como texto principal. Corrige los colores que no alcanzaban los umbrales
establecidos para sus usos previstos y diferencia los bordes funcionales
de los decorativos.

La implementación debe avanzar en este orden:

1.  Validar manualmente las combinaciones prioritarias en WebAIM.
2.  Registrar los resultados reales de la herramienta.
3.  Crear las variables primitivas en Figma.
4.  Aplicar los tokens a los componentes.
5.  Revisar los estados y las superficies reales de la interfaz.

**Criterio de aceptación:** ningún color debe declararse accesible de
forma aislada. Cada combinación debe tener un primer plano, un fondo, un
umbral aplicable y un resultado comprobable.
