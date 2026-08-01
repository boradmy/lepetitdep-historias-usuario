# LePetitDep

## Descripción breve
LePetitDep es una aplicación web ficticia que permite a los usuarios pedir café y productos de panadería para recoger en su local. La app ofrece un flujo guiado desde el registro del usuario hasta la consulta de su historial de pedidos.

## Funcionalidades principales
- Registro de usuario
- Inicio de sesión
- Exploración del menú
- Agregar productos al carrito
- Realizar pedido
- Historial de pedidos

## Estructura del repositorio
```
historias_usuario/
├── historia_1.md  → Registro de usuario
├── historia_2.md  → Inicio de sesión
├── historia_3.md  → Exploración del menú
├── historia_4.md  → Agregar productos al carrito
├── historia_5.md  → Realizar pedido
├── historia_6.md  → Historial de pedidos
test/
├── casos_historia_1.md  → Casos de prueba: Registro de usuario (TC-001, TC-002)
├── casos_historia_2.md  → Casos de prueba: Inicio de sesión (TC-003, TC-004)
├── casos_historia_3.md  → Casos de prueba: Exploración del menú (TC-005, TC-006)
├── casos_historia_4.md  → Casos de prueba: Agregar productos al carrito (TC-007, TC-008)
├── casos_historia_5.md  → Casos de prueba: Realizar pedido (TC-009, TC-010)
├── casos_historia_6.md  → Casos de prueba: Historial de pedidos (TC-011, TC-012)
README.md
```

## Casos de prueba (Tarea 3)
Cada historia de usuario cuenta con dos casos de prueba en la carpeta `test/`:
- Un caso positivo (flujo normal), que valida la funcionalidad con datos válidos.
- Un caso negativo (flujo alterno), que valida la respuesta del sistema ante errores, datos inválidos o condiciones no permitidas.

Cada caso de prueba documenta: ID, título, objetivo, precondiciones, datos de prueba, pasos, resultado esperado, resultado obtenido, estado (Pass/Fail/Pendiente) y notas o evidencias.
