# Guion de sustentación — DS-SaludTec (Evaluación 04)

> **Objetivo:** preparar la defensa en vivo del archivo Figma y de las decisiones del sistema. No memorizar: **explicar y ejecutar**.
> **Regla:** en la presentación se te pedirá **modificar el Figma sin IA**. Practica cada ejercicio con el archivo abierto.

## 1. Primitivos y tokens semánticos
**Preguntas:**
- ¿Qué diferencia hay entre la colección `Primitives` y `Tokens`?
- ¿Por qué `brand/600` es un primitivo y `color/bg/primary` es un token semántico?
- Da un ejemplo de token que cambia de primitivo sin cambiar de nombre.

**Ejercicio:** en Figma, abre `Local variables`, muestra `brand/600` y el alias de `color/bg/primary`.

## 2. Alias frente a hexadecimales directos
**Preguntas:**
- ¿Qué pasa si un componente usa `#1A73E8` en lugar de `color/bg/primary`?
- ¿Cómo se detecta un color sin token? (pista: Selection colors)

**Ejercicio:** asigna un hex directo a un botón y luego revisa Selection colors para ver el color "suelto".

## 3. Contraste WCAG y medición
**Preguntas:**
- ¿Qué umbral aplica a texto normal y cuál a bordes/controles? (4.5:1 y 3:1)
- ¿Por qué no se puede "medir" contraste mirando una captura?
- ¿Qué combinación del inventario "parecía correcta" pero no llegaba?
- ¿Cómo se calcula el ratio (fórmula de luminancia relativa)?

**Ejercicio:** introduce `#FFFFFF`/`#2B7BD6` en WebAIM y explica por qué 4.28:1 falla.

## 4. Escalabilidad al cambiar un primitivo
**Preguntas:**
- Si SaludTec cambia su azul de marca, ¿qué cambias y qué se actualiza?
- ¿Cómo compruebas que `color/text/on-primary` sigue cumpliendo tras el cambio?
- ¿Qué implica agregar un modo Dark?

**Ejercicio:** cambia `brand/600` a `#2B7BD6`, observa el contraste (4.28:1 con blanco) y **restaura** el valor.

## 5. Auto Layout y Fixed frente a Hug contents
**Preguntas:**
- ¿Qué hace el auto layout en el Button?
- Diferencia entre Fixed y Hug contents con el texto "Confirmar reserva de cita médica".
- ¿El alto 44 px cumple WCAG 2.5.8? ¿Qué más hay que revisar?

**Ejercicio:** cambia el Label a texto largo en un botón Fixed y en uno Hug; explica el resultado.

## 6. Las 12 variantes de Button
**Preguntas:**
- ¿Cómo se obtienen 12 variantes? (Type × State = 3 × 4)
- Nombra los 3 Type y los 4 State.
- ¿Cómo se ve el estado Focus y con qué token?

**Ejercicio:** en el panel de variantes, selecciona `Primary/Focus` y muestra el anillo de 2 px `color/border/focus`.

## 7. Boolean frente a Variant para el icono
**Preguntas:**
- Si el icono fuera variante binaria, ¿cuántas variantes tendrías? (24)
- Con `Show icon` boolean, ¿cuántas? (12)
- ¿Por qué conviene boolean?
- ¿Por qué `Layout` de Card **sí** es variante?

**Ejercicio:** activa/desactiva `Show icon` en una instancia y observa el component set.

## 8. Estados de Input y comunicación del error
**Preguntas:**
- Enumera los 5 estados del Input.
- ¿Cómo se comunica el error sin depender solo del color? (ícono + mensaje)
- ¿Qué dice WCAG 1.4.1?

**Ejercicio:** cambia el Input DNI a `Error` y muestra el mensaje "Ingrese un DNI de 8 dígitos".

## 9. Layout de Card y componentes anidados
**Preguntas:**
- ¿Qué diferencia hay entre `Card / Vertical` y `Card / Horizontal`?
- ¿Por qué las acciones son instancias de Button y no botones dibujados?
- ¿Qué tokens usa la Card? (`bg/surface`, `radius/lg`, `Elevation/1`)

**Ejercicio:** alterna `Show image` y `Show actions` en una Card Horizontal.

## 10. Efectos de Detach instance
**Preguntas:**
- ¿Qué ocurre al desacoplar una Card y luego cambiar el Button maestro de `radius/md` a `radius/lg`?
- ¿Por qué desacoplar rompe el sistema?
- ¿Cómo se restaura?

**Ejercicio:** detach de una Card, cambia el radio del maestro, compara normal vs desacoplada y restaura.

## 11. DTCG y alias en JSON
**Preguntas:**
- ¿Qué es un grupo y en qué se diferencia de un token en DTCG? (grupo = sin `$value`)
- ¿Qué significan `$value`, `$type`, `$description`?
- ¿Cómo se ve un alias en el JSON? (`"{primitive.color.brand.600}"`)
- ¿Por qué `tokens.json` no debe copiar hex en los semánticos?

**Ejercicio:** abre `tokens/tokens.json` y señala un primitivo, un alias y una dimensión.

## 12. Errores de IA y decisiones propias
**Preguntas:**
- Menciona un error de IA que detectaste y cómo lo verificaste (WebAIM, Figma, DTCG).
- ¿En qué tareas la IA fue útil y en cuáles no?
- ¿Qué decisiones fueron tuyas y no de la IA?

**Ejercicio:** explica una fila de tu bitácora y muestra la evidencia de verificación.

---

## Chuleta rápida (solo como apoyo)
- Umbrales: **4.5:1** texto normal · **3:1** texto grande y no textual.
- Escala modular `16 × 1.25ⁿ` = 20, 25, 31.25, 39.06 → **20, 24, 32, 40**.
- Button: **3 Type × 4 State = 12**; icono con **Boolean**.
- Input: **5 estados**; error = ícono + mensaje.
- Detach: **pierde el vínculo** con el maestro.
- DTCG: grupo sin `$value`; alias con `{grupo.token}`.

## Ejercicios de modificación manual (sin IA)
1. Cambiar `brand/600` y restaurarlo comprobando contraste.
2. Pasar el texto del Button a uno largo y explicar Fixed vs Hug.
3. Cambiar `Primary/Hover` y verificar que no rompe contraste.
4. Desacoplar/restaurar una Card.
5. Editar un token semántico para que apunte a otro primitivo y ver el efecto.
6. Corregir un color sin token usando Selection colors.
