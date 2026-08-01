# Casos de Prueba: Historia de Usuario 6 - Historial de pedidos

## TC-011: Ver detalle completo de un pedido del historial

**Objetivo:** Validar que el usuario puede consultar el historial de pedidos y ver el detalle completo de una orden específica al seleccionarla.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente.
- El usuario tiene al menos 1 pedido previo registrado (con fecha, productos, total pagado y número de orden).

**Datos de prueba:**
- No aplica (consulta de datos existentes).

**Pasos:**
1. Navegar a la sección "Historial de pedidos".
2. Verificar que se muestra una lista con fecha, productos, total pagado y número de orden de cada pedido.
3. Seleccionar (clic) sobre un pedido específico de la lista.

**Resultado esperado:** El sistema muestra el detalle completo de la orden seleccionada, coincidiendo con la información registrada al momento de realizar el pedido.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_

---

## TC-012: Historial vacío para usuario sin pedidos previos

**Objetivo:** Validar que el sistema muestra un mensaje adecuado cuando el usuario no tiene pedidos registrados en su historial.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente con una cuenta que no ha realizado ningún pedido.

**Datos de prueba:**
- No aplica (cuenta sin pedidos previos).

**Pasos:**
1. Iniciar sesión con una cuenta nueva sin pedidos previos.
2. Navegar a la sección "Historial de pedidos".

**Resultado esperado:** El sistema muestra un mensaje indicando que aún no hay pedidos registrados, sin mostrar errores ni datos de otras cuentas.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_
