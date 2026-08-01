# Historia de Usuario 5: Realizar pedido

**Como** usuario de LePetitDep,
**quiero** confirmar mi pedido y pagar de forma simulada,
**para** recibir un número de orden y recoger mis productos en el local.

## Criterios de aceptación

1. **Dado que** el usuario tiene productos en el carrito,
   **cuando** presiona "Realizar pedido",
   **entonces** el sistema muestra un resumen del pedido con el total a pagar.

2. **Dado que** el usuario confirma el método de pago simulado,
   **cuando** presiona "Confirmar pago",
   **entonces** el sistema genera un número de orden único y muestra un mensaje de éxito.

3. **Dado que** el carrito está vacío,
   **cuando** el usuario intenta realizar un pedido,
   **entonces** el sistema impide continuar y muestra un mensaje indicando que debe agregar productos primero.