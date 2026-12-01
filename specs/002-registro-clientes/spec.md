# Especificación: Registro de clientes de KynWallet

**Feature Branch**: `002-registro-clientes`

**Created**: 2026-12-01

**Status**: Draft

**Input**: Solicitud del usuario: "Crear una nueva funcionalidad independiente para que un
nuevo cliente de KynWallet cree su cuenta mediante un formulario de registro, complete los
campos obligatorios, ingrese un correo electrónico válido y confirme su contraseña. La cuenta
solo se crea si todas las validaciones son satisfactorias; en caso contrario, se muestran
mensajes claros para corregir los errores. La pantalla toma como referencia el frame
`04 · Registro` de Figma. No modificar Login ni avanzar a planificación o implementación."

## Alcance

Esta especificación define únicamente el registro de clientes. El comportamiento, los textos,
las validaciones y la presentación existentes de Inicio de sesión (Login) no forman parte del
cambio y no deben modificarse como consecuencia de esta funcionalidad.

La referencia visual es el frame `04 · Registro` del archivo de diseño de KynWallet. Sus
detalles de composición, textos y campos personales se verificarán durante Plan; esta
especificación no presupone detalles que no están incluidos en los requisitos proporcionados.

Quedan fuera de alcance la recuperación de contraseña, la gestión del perfil, la autenticación
de Inicio de sesión y los métodos de registro de terceros.

## Escenarios de usuario y pruebas

### Historia de usuario 1 - Crear una cuenta con datos válidos (Prioridad: P1)

Como nuevo cliente, quiero completar los campos obligatorios y enviar mis datos válidos para
crear una cuenta de KynWallet y recibir confirmación.

**Por qué esta prioridad**: La creación de cuenta es el objetivo principal de la funcionalidad.

**Prueba independiente**: Completar todos los campos obligatorios con datos válidos, enviar el
formulario y verificar que se crea una sola cuenta y se presenta una confirmación.

**Criterios de aceptación**:

1. **Dado** el formulario de Registro, **cuando** el usuario completa todos los campos
   obligatorios con valores válidos, incluida una contraseña que cumple los requisitos y una
   confirmación idéntica, **entonces** el registro se completa y se muestra una confirmación
   clara.
2. **Dado** un registro con todos los datos válidos, **cuando** se confirma su creación,
   **entonces** no se muestra ningún error de validación.
3. **Dado** un envío en curso, **cuando** el usuario intenta enviar el mismo formulario de
   nuevo, **entonces** no se crean cuentas duplicadas para ese envío.

### Historia de usuario 2 - Corregir datos incompletos o inválidos (Prioridad: P1)

Como nuevo cliente, quiero saber qué datos faltan o no cumplen las reglas para poder corregirlos
antes de crear mi cuenta.

**Por qué esta prioridad**: Sin validación comprensible, el usuario no puede completar el flujo
de forma fiable y podrían aceptarse registros inválidos.

**Prueba independiente**: Enviar el formulario vacío y después probar un correo con formato
inválido; verificar los mensajes correspondientes y que no se crea una cuenta.

**Criterios de aceptación**:

1. **Dado** que uno o más campos obligatorios están vacíos, **cuando** el usuario envía el
   formulario, **entonces** no se crea la cuenta y se indica claramente cada campo que debe
   completarse.
2. **Dado** un correo vacío o con formato inválido, **cuando** el usuario envía el formulario,
   **entonces** no se crea la cuenta y se muestra un mensaje junto al campo de correo que indica
   cómo corregirlo.
3. **Dado** que la contraseña no cumple los requisitos definidos en esta especificación,
   **cuando** el usuario envía el formulario, **entonces** no se crea la cuenta y se informa
   qué requisito debe corregir.
4. **Dado** un campo que muestra un error, **cuando** el usuario corrige su valor, **entonces**
   el error correspondiente desaparece o se actualiza para reflejar el estado actual.
5. **Dado** que hay uno o más errores, **cuando** el usuario envía el formulario, **entonces**
   ningún registro parcial se considera una cuenta creada.

### Historia de usuario 3 - Confirmar que las contraseñas coinciden (Prioridad: P1)

Como nuevo cliente, quiero confirmar la contraseña que ingresé y recibir aviso si no coincide,
para evitar crear mi cuenta con una contraseña distinta a la que pretendía.

**Por qué esta prioridad**: La coincidencia es una condición explícita para crear la cuenta y
evita errores de acceso posteriores.

**Prueba independiente**: Completar todos los campos y enviar dos contraseñas distintas;
verificar que el registro no se completa y que se indica el campo de confirmación.

**Criterios de aceptación**:

1. **Dado** que la contraseña y su confirmación son distintas, **cuando** el usuario envía el
   formulario, **entonces** no se crea la cuenta y se muestra un mensaje claro junto a la
   confirmación.
2. **Dado** que las contraseñas coinciden exactamente, **cuando** los demás campos también son
   válidos, **entonces** la validación de coincidencia se satisface.
3. **Dado** que el usuario modifica la contraseña después de ingresarla en ambos campos,
   **cuando** vuelve a enviar el formulario, **entonces** la coincidencia se valida de nuevo
   contra el valor actualizado.

### Casos borde

- Todos los campos están vacíos al enviar.
- Solo algunos campos obligatorios están vacíos.
- El correo está vacío, incompleto o tiene formato inválido (por ejemplo, `usuario@` o
  `usuario.com`).
- La contraseña está vacía o fuera del rango de longitud permitido.
- La confirmación está vacía o difiere de la contraseña por mayúsculas, espacios o un carácter.
- El usuario corrige un campo inválido y vuelve a enviarlo.
- Se intenta enviar repetidamente mientras se está procesando el registro.
- El correo ya está asociado a una cuenta: no se debe crear otra cuenta y se debe informar al
  usuario sin exponer información personal de terceros.
- Ocurre un fallo inesperado al completar el registro: no se debe mostrar una confirmación de
  éxito y el mensaje debe permitir reintentar sin revelar detalles internos.

## Requisitos

### Requisitos funcionales

- **FR-001**: La funcionalidad DEBE ofrecer una pantalla de Registro independiente, cuya
  referencia visual sea el frame `04 · Registro` de Figma. La verificación de sus detalles
  visuales se realizará durante Plan.
- **FR-002**: El formulario DEBE permitir ingresar los datos personales obligatorios definidos
  para Registro, un correo electrónico, una contraseña y su confirmación.
- **FR-003**: Los campos obligatorios DEBEN identificarse claramente para el usuario.
- **FR-004**: El correo DEBE ser obligatorio y tener formato válido. No DEBE exceder 254
  caracteres, en coherencia con el límite documentado para direcciones de correo en Login.
- **FR-005**: La contraseña DEBE ser obligatoria y tener entre 8 y 128 caracteres, en
  coherencia con el rango documentado para credenciales de KynWallet. No se establece una regla
  adicional de complejidad en los requisitos recibidos.
- **FR-006**: La confirmación de contraseña DEBE ser obligatoria y coincidir exactamente con la
  contraseña.
- **FR-007**: El sistema DEBE validar todos los campos obligatorios, el formato y longitud del
  correo, los requisitos de contraseña y la coincidencia de contraseñas antes de crear la
  cuenta.
- **FR-008**: Si cualquier validación falla, el sistema NO DEBE crear la cuenta y DEBE presentar
  mensajes claros, específicos y asociados al campo que requiere corrección.
- **FR-009**: Al corregirse un valor, el mensaje de error del campo DEBE desaparecer o
  actualizarse según su estado de validación.
- **FR-010**: La cuenta DEBE crearse únicamente cuando todos los campos obligatorios estén
  completos y todas las validaciones sean satisfactorias.
- **FR-011**: Ante un registro exitoso, el usuario DEBE recibir una confirmación inequívoca.
- **FR-012**: Ante un fallo inesperado, el sistema NO DEBE presentar el registro como exitoso;
  DEBE mostrar un mensaje comprensible y no revelar detalles internos.
- **FR-013**: El sistema NO DEBE crear cuentas duplicadas para un mismo correo. Si el correo ya
  está asociado a una cuenta, DEBE informar que no se puede completar el registro con ese correo
  sin revelar información personal de la cuenta existente.
- **FR-014**: La contraseña y su confirmación NO DEBEN aparecer en mensajes, direcciones,
  registros de diagnóstico ni información expuesta al usuario.
- **FR-015**: La pantalla DEBE ser operable mediante teclado, mostrar foco visible, asociar
  etiquetas y errores a sus campos y cumplir WCAG 2.1 nivel AA, conforme a la Constitución.
- **FR-016**: Esta funcionalidad NO DEBE cambiar el comportamiento, contenido, validaciones ni
  presentación existentes de Login. La incorporación de Registro no amplía el alcance de Login.

### Entidades clave

- **Registro de cliente**: conjunto de datos personales obligatorios y datos de acceso
  introducidos para solicitar una cuenta.
- **Cuenta de cliente**: cuenta creada solo tras validar satisfactoriamente todos los campos y
  confirmar el resultado al usuario.

## Criterios de éxito

### Resultados medibles

- **SC-001**: El 100 % de los envíos con campos obligatorios vacíos, correo inválido,
  contraseña no conforme o contraseñas distintas se rechaza sin crear una cuenta.
- **SC-002**: El 100 % de los casos de prueba con todos los campos válidos produce una sola
  cuenta y una confirmación de éxito.
- **SC-003**: Al menos el 90 % de participantes de una prueba de usabilidad completa el
  registro en menos de 2 minutos sin asistencia.
- **SC-004**: Al menos el 90 % de participantes identifica y corrige su primer error usando el
  mensaje mostrado, sin asistencia.
- **SC-005**: El 100 % de los escenarios de aceptación de las historias P1 se verifica con
  resultados aprobados antes de considerar completa la funcionalidad.
- **SC-006**: La regresión de Login es cero: los escenarios previamente definidos para Login
  conservan sus resultados y la funcionalidad existente no presenta cambios atribuibles a
  Registro.
- **SC-007**: La revisión de accesibilidad no detecta incumplimientos de WCAG 2.1 AA y permite
  completar el flujo solo con teclado.

## Supuestos y decisiones pendientes

- El idioma de la pantalla y de los mensajes es español, en coherencia con la solicitud y la
  especificación existente de KynWallet.
- Los nombres y tipos exactos de los campos personales obligatorios se determinarán al revisar
  el frame `04 · Registro` durante Plan; no se infieren en esta especificación.
- Se aplica el rango de contraseña de 8 a 128 caracteres ya documentado para KynWallet. No se
  requiere complejidad adicional salvo que una política de negocio aprobada indique lo
  contrario.
- La forma de acceso o navegación hacia la pantalla de Registro no está definida aquí para
  evitar modificar Login; deberá aclararse en Plan sin alterar el comportamiento existente de
  Login.
- No se han proporcionado BRD ni ARD para esta funcionalidad. Si existen al iniciar Plan, la
  especificación deberá contrastarse con ellos conforme al Principio VI de la Constitución.
- Esta especificación aplica la Constitución del proyecto, en particular: Seguridad por Diseño
  (V.1, V.4 y V.5), accesibilidad (8.4), sistema de diseño corporativo (8.6), tratamiento
  explícito de errores (V.5) y trazabilidad (9.2).
