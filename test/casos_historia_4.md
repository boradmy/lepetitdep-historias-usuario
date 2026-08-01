# Casos de Prueba: Historia de Usuario 4 - Agregar productos al carrito

## TC-007: Agregar producto al carrito y actualizar subtotal

**Objetivo:** Validar que al agregar un producto con una cantidad válida, este se añade al carrito y el subtotal se calcula correctamente.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente.
- El producto "Café Americano" (precio $2.50) está disponible en el menú.

**Datos de prueba:**
- Producto: Café Americano
- Cantidad: 2

**Pasos:**
1. Navegar a la sección "Menú".
2. Seleccionar el producto "Café Americano".
3. Indicar la cantidad "2".
4. Presionar el botón "Agregar al carrito".
5. Acceder a la vista del carrito.

**Resultado esperado:** El producto se añade al carrito con la cantidad indicada, mostrando el listado con producto, cantidad, precio unitario y un subtotal de $5.00 calculado correctamente.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_

---

## TC-008: Eliminar producto del carrito actualiza el subtotal automáticamente

**Objetivo:** Validar que al eliminar un producto previamente agregado, el sistema actualiza el subtotal del carrito de forma automática y no deja residuos del producto eliminado.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente.
- El carrito contiene 2 productos: 1 "Café Americano" ($2.50) y 1 "Croissant" ($1.80), con subtotal $4.30.

**Datos de prueba:**
- Producto a eliminar: Croissant

**Pasos:**
1. Acceder a la vista del carrito.
2. Verificar que el subtotal mostrado es $4.30.
3. Presionar la opción de eliminar sobre el producto "Croissant".

**Resultado esperado:** El producto "Croissant" desaparece del listado del carrito y el subtotal se actualiza automáticamente a $2.50, sin requerir recargar la página ni intervención manual adicional.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_
