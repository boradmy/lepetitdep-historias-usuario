# Historia de Usuario 2: Inicio de sesión

**Como** usuario registrado de LePetitDep,
**quiero** iniciar sesión con mi correo y contraseña,
**para** acceder de forma segura a mi cuenta y mis pedidos.

## Criterios de aceptación

1. **Dado que** el usuario ingresa credenciales correctas,
   **cuando** presiona el botón "Iniciar sesión",
   **entonces** el sistema lo redirige a la pantalla principal de la app.

2. **Dado que** el usuario ingresa una contraseña incorrecta,
   **cuando** intenta iniciar sesión,
   **entonces** el sistema muestra un mensaje de error sin especificar si el correo o la contraseña son incorrectos (por seguridad).

3. **Dado que** el usuario falla 5 intentos consecutivos,
   **cuando** intenta un sexto intento,
   **entonces** el sistema bloquea temporalmente el acceso y sugiere recuperar la contraseña.