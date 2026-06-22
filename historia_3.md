# Historia de Usuario 3: Exploración del menú

**Como** usuario de LePetitDep,
**quiero** ver la lista de cafés y productos de panadería con sus precios y descripciones,
**para** decidir qué productos quiero pedir.

## Criterios de aceptación

1. **Dado que** el usuario accede a la sección "Menú",
   **cuando** la página carga,
   **entonces** se muestra una lista de productos con nombre, precio, descripción e imagen.

2. **Dado que** un producto no está disponible,
   **cuando** el usuario visualiza el menú,
   **entonces** el producto se muestra marcado como "agotado" y no se puede agregar al carrito.

3. **Dado que** el usuario quiere filtrar productos,
   **cuando** selecciona una categoría (ej. "Café", "Panadería"),
   **entonces** el sistema muestra solo los productos de esa categoría.