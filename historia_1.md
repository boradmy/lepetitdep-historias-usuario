# Historia de Usuario 1: Registro de usuario

**Como** nuevo usuario de LePetitDep,
**quiero** crear una cuenta usando mi correo electrónico y una contraseña,
**para** poder acceder a la aplicación y realizar pedidos personalizados.

## Criterios de aceptación

1. **Dado que** el usuario está en la pantalla de registro,
   **cuando** ingresa un correo electrónico válido y una contraseña que cumple los requisitos mínimos (8 caracteres, al menos un número),
   **entonces** el sistema crea la cuenta y muestra un mensaje de confirmación.

2. **Dado que** el usuario ingresa un correo ya registrado,
   **cuando** intenta completar el registro,
   **entonces** el sistema muestra un mensaje de error indicando que el correo ya está en uso.

3. **Dado que** el usuario deja campos obligatorios vacíos,
   **cuando** intenta enviar el formulario,
   **entonces** el sistema muestra mensajes de validación indicando los campos faltantes.