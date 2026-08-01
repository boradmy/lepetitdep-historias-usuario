# Casos de Prueba: Historia de Usuario 2 - Inicio de sesión

## TC-003: Inicio de sesión exitoso

**Objetivo:** Validar que el usuario puede iniciar sesión y acceder a la pantalla principal cuando ingresa credenciales correctas.

**Precondiciones:**
- Existe una cuenta registrada con correo "cliente@gmail.com" y contraseña "Pan1234".
- El usuario se encuentra en la pantalla de inicio de sesión.

**Datos de prueba:**
- Correo: cliente@gmail.com
- Contraseña: Pan1234

**Pasos:**
1. Ingresar a la pantalla de inicio de sesión.
2. Completar el campo correo con "cliente@gmail.com".
3. Completar el campo contraseña con "Pan1234".
4. Presionar el botón "Iniciar sesión".

**Resultado esperado:** El sistema valida las credenciales y redirige al usuario a la pantalla principal de la app.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_

---

## TC-004: Bloqueo temporal tras 5 intentos fallidos consecutivos

**Objetivo:** Validar que el sistema bloquea temporalmente el acceso y sugiere recuperar la contraseña cuando el usuario falla 5 intentos consecutivos de inicio de sesión.

**Precondiciones:**
- Existe una cuenta registrada con correo "cliente@gmail.com".
- El usuario se encuentra en la pantalla de inicio de sesión.

**Datos de prueba:**
- Correo: cliente@gmail.com
- Contraseña (incorrecta, usada en los 5 intentos): ClaveIncorrecta1

**Pasos:**
1. Ingresar a la pantalla de inicio de sesión.
2. Completar el campo correo con "cliente@gmail.com" y el campo contraseña con "ClaveIncorrecta1".
3. Presionar "Iniciar sesión" y repetir el paso 2 hasta completar 5 intentos fallidos consecutivos.
4. Intentar un sexto inicio de sesión con las mismas credenciales incorrectas.

**Resultado esperado:** En cada uno de los 5 primeros intentos el sistema muestra un mensaje de error genérico sin especificar si el correo o la contraseña son incorrectos. Al sexto intento, el sistema bloquea temporalmente el acceso a la cuenta y muestra una sugerencia para recuperar la contraseña.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_
