# Casos de Prueba: Historia de Usuario 3 - Exploración del menú

## TC-005: Filtrar productos por categoría

**Objetivo:** Validar que el sistema muestra únicamente los productos correspondientes a la categoría seleccionada por el usuario.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente.
- Existen productos activos en las categorías "Café" y "Panadería".
- El usuario se encuentra en la sección "Menú".

**Datos de prueba:**
- Categoría seleccionada: Café

**Pasos:**
1. Navegar a la sección "Menú".
2. Verificar que se muestra la lista completa de productos con nombre, precio, descripción e imagen.
3. Seleccionar la categoría "Café" en el filtro.

**Resultado esperado:** El sistema muestra únicamente los productos pertenecientes a la categoría "Café", ocultando los productos de otras categorías.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_

---

## TC-006: Producto agotado no puede agregarse al carrito

**Objetivo:** Validar que un producto marcado como "agotado" se muestra correctamente en el menú y no puede ser agregado al carrito.

**Precondiciones:**
- El usuario ha iniciado sesión correctamente.
- El producto "Croissant de mantequilla" está marcado como sin stock disponible ("agotado").
- El usuario se encuentra en la sección "Menú".

**Datos de prueba:**
- Producto: Croissant de mantequilla (agotado)

**Pasos:**
1. Navegar a la sección "Menú".
2. Ubicar el producto "Croissant de mantequilla".
3. Verificar que el producto se muestra marcado como "agotado".
4. Intentar presionar el botón "Agregar al carrito" sobre dicho producto.

**Resultado esperado:** El producto se visualiza claramente marcado como "agotado" y la opción de agregarlo al carrito está deshabilitada o el sistema impide la acción.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_
