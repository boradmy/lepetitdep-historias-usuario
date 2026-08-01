# Casos de Prueba: Historia de Usuario 1 - Registro de usuario

## TC-001: Registro exitoso de usuario

**Objetivo:** Validar que el sistema crea la cuenta correctamente cuando el usuario ingresa un correo válido y una contraseña que cumple los requisitos mínimos (8 caracteres, al menos un número).

**Precondiciones:**
- El correo "nuevo.usuario@gmail.com" no está registrado previamente en el sistema.
- El usuario se encuentra en la pantalla de registro.

**Datos de prueba:**
- Correo: nuevo.usuario@gmail.com
- Contraseña: Pan1234
- Confirmación de contraseña: Pan1234

**Pasos:**
1. Ingresar a la pantalla de registro.
2. Completar el campo correo con "nuevo.usuario@gmail.com".
3. Completar el campo contraseña con "Pan1234" (8 caracteres, incluye número).
4. Completar el campo confirmación de contraseña con "Pan1234".
5. Presionar el botón "Registrarse".

**Resultado esperado:** El sistema crea la cuenta exitosamente y muestra un mensaje de confirmación.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_

---

## TC-002: Registro fallido por correo ya registrado

**Objetivo:** Validar que el sistema impide crear una cuenta cuando el correo ingresado ya está en uso.

**Precondiciones:**
- Ya existe una cuenta registrada con el correo "usuario.existente@gmail.com".
- El usuario se encuentra en la pantalla de registro.

**Datos de prueba:**
- Correo: usuario.existente@gmail.com (correo ya registrado)
- Contraseña: Clave123
- Confirmación de contraseña: Clave123

**Pasos:**
1. Ingresar a la pantalla de registro.
2. Completar el campo correo con "usuario.existente@gmail.com".
3. Completar el campo contraseña con "Clave123".
4. Completar el campo confirmación de contraseña con "Clave123".
5. Presionar el botón "Registrarse".

**Resultado esperado:** El sistema muestra un mensaje de error indicando que el correo ya está en uso y no crea la cuenta.

**Resultado obtenido:** _(pendiente de ejecución)_

**Estado:** Pendiente

**Notas/Evidencias:** _(pendiente de ejecución)_
