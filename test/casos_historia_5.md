# Casos de Prueba: Historia de Usuario 5 - Realizar pedido

## TC-009: Confirmación exitosa de pedido con número de orden

**Objetivo:** Validar que al confirmar el pago simulado con productos en el carrito, el sistema genera un número de orden único y muestra un mensaje de éxito.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente.
- El carrito contiene al menos 1 producto (ejemplo: 1 Café Americano, 1 Croissant).

**Datos de prueba:**
- Productos en carrito: 1 Café Americano, 1 Croissant
- Método de pago simulado: Tarjeta de crédito

**Pasos:**
1. Con productos en el carrito, presionar el botón "Realizar pedido".
2. Verificar que el sistema muestra un resumen del pedido con el total a pagar.
3. Seleccionar el método de pago simulado "Tarjeta de crédito".
4. Presionar el botón "Confirmar pago".

**Resultado esperado:** El sistema genera un número de orden único y muestra un mensaje de éxito confirmando el pedido.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_

---

## TC-010: Intento de realizar pedido con el carrito vacío

**Objetivo:** Validar que el sistema impide continuar con el pedido cuando el carrito está vacío.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente.
- El carrito de compras no contiene productos.

**Datos de prueba:**
- No aplica (carrito vacío).

**Pasos:**
1. Verificar que el carrito está vacío.
2. Intentar presionar el botón "Realizar pedido".

**Resultado esperado:** El sistema impide continuar con el pedido y muestra un mensaje indicando que el usuario debe agregar productos antes de continuar. No se genera número de orden.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_
