# User Stories del MVP

## Resumen del producto

* **Producto:** FlowSync — aplicación web de gestión de tareas personales que mantiene las tareas del usuario sincronizadas con su Google Calendar.
* **Usuarios principales:** Profesional del conocimiento (knowledge worker) de 25 a 45 años, que usa Google Calendar a diario y gestiona sus pendientes en una herramienta separada. Uso estrictamente individual (sin equipos ni tareas compartidas).
* **Problema que resuelve:** Las personas gestionan sus pendientes en una herramienta y su tiempo en otra (calendario); alinearlas a mano es tedioso y propenso a errores. FlowSync elimina la doble gestión tarea/calendario.
* **Alcance del MVP:** Registro y autenticación, CRUD completo de tareas con estados, filtrado y organización básica, exportación a CSV, y sincronización con Google Calendar (lectura y escritura, con dirección primaria FlowSync → Google Calendar).

---

## Épica / Módulo: Autenticación y gestión de cuenta

### Story 1

**User story:**
Como visitante, quiero crear una cuenta con email y contraseña, para poder acceder a FlowSync y gestionar mis propias tareas.

**Criterios de aceptación:**

1. Given que estoy en la pantalla de registro, When ingreso un email válido y una contraseña de al menos 8 caracteres y confirmo, Then el sistema crea la cuenta y me autentica.
2. Given que ingreso una contraseña de menos de 8 caracteres, When intento registrarme, Then el sistema rechaza el registro y muestra un mensaje comprensible indicando el requisito mínimo.
3. Given que el email ya está registrado, When intento registrarme con él, Then el sistema me lo indica y ofrece ir al inicio de sesión.
4. Given que ingreso un email con formato inválido, When intento registrarme, Then el sistema muestra un error de validación claro y no crea la cuenta.

### Story 2

**User story:**
Como usuario recién registrado, quiero ver una pantalla de bienvenida que explique qué hace FlowSync, para entender su valor y crear mi primera tarea.

**Criterios de aceptación:**

1. Given que completé el registro con éxito, When accedo por primera vez, Then el sistema muestra una pantalla de bienvenida (onboarding mínimo) con una frase que explica qué hace FlowSync.
2. Given que estoy en la pantalla de bienvenida, When la visualizo, Then incluye una invitación/acción para crear mi primera tarea.
3. Given que uso la acción de crear mi primera tarea desde la bienvenida, When la selecciono, Then el sistema me lleva al flujo de creación de tarea.

### Story 3

**User story:**
Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder a mis tareas guardadas.

**Criterios de aceptación:**

1. Given que tengo una cuenta, When ingreso mi email y contraseña correctos, Then el sistema me autentica mediante un token de acceso y me da acceso a mis tareas.
2. Given que ingreso credenciales incorrectas, When intento iniciar sesión, Then el sistema rechaza el acceso y muestra un mensaje comprensible sin revelar cuál campo falló (asumido).
3. Given que un usuario está autenticado, When accede a sus tareas, Then solo ve sus propios datos y nunca los de otro usuario.

### Story 4

**User story:**
Como usuario autenticado, quiero cerrar sesión, para proteger mi cuenta cuando termino de usar FlowSync.

**Criterios de aceptación:**

1. Given que estoy autenticado, When selecciono cerrar sesión, Then el sistema invalida el token de acceso actual y me lleva a la pantalla de inicio de sesión.
2. Given que cerré sesión, When intento acceder a una pantalla protegida (por ejemplo, el listado de tareas), Then el sistema me impide el acceso y me redirige a inicio de sesión.
3. Given que cerré sesión, When vuelvo a iniciar sesión con mis credenciales, Then recupero acceso a las mismas tareas que tenía antes.

---

## Épica / Módulo: Gestión de tareas (CRUD)

### Story 5

**User story:**
Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar un pendiente en FlowSync.

**Criterios de aceptación:**

1. Given que estoy autenticado, When creo una tarea con un título (y opcionalmente descripción y fecha límite), Then el sistema la guarda asociada a mi cuenta y la muestra en mi listado.
2. Given que intento crear una tarea sin título, When confirmo la creación, Then el sistema rechaza la operación y muestra un mensaje indicando que el título es obligatorio.
3. Given que creo una tarea sin especificar estado, When se guarda, Then nace con estado `pending`.
4. Given que creo una tarea sin descripción ni fecha límite, When confirmo, Then el sistema la guarda igualmente porque ambos campos son opcionales.

### Story 6

**User story:**
Como usuario autenticado, quiero ver el listado de mis tareas, para saber qué pendientes tengo.

**Criterios de aceptación:**

1. Given que tengo tareas creadas, When accedo al listado, Then el sistema muestra únicamente mis tareas con su título, estado y fecha límite cuando la tengan.
2. Given que tengo hasta 200 tareas, When abro el listado, Then carga en menos de 1 segundo.
3. Given que existen tareas de otros usuarios, When consulto mi listado, Then no aparece ninguna tarea que no sea mía.

### Story 7

**User story:**
Como usuario autenticado, quiero editar cualquier campo de una tarea existente, para mantener su información actualizada.

**Criterios de aceptación:**

1. Given que tengo una tarea creada, When edito su título, descripción o fecha límite y guardo, Then el sistema persiste los cambios y los refleja en el listado.
2. Given que edito el título dejándolo vacío, When intento guardar, Then el sistema rechaza el cambio y muestra un error de validación.
3. Given que intento editar una tarea que no me pertenece, When envío la operación, Then el sistema la deniega.

### Story 8

**User story:**
Como usuario autenticado, quiero cambiar el estado de una tarea, para reflejar su avance (por ejemplo, marcarla como completada).

**Criterios de aceptación:**

1. Given que tengo una tarea en `pending`, When la marco como completada, Then su estado pasa a `completed` y se refleja en el listado.
2. Given que tengo una tarea, When cambio su estado a `archived`, Then queda archivada y deja de aparecer en la vista por defecto (asumido).
3. Given que intento asignar un estado distinto de `pending`, `completed` o `archived`, When envío el cambio, Then el sistema lo rechaza.

### Story 9

**User story:**
Como usuario autenticado, quiero borrar una tarea, para eliminar pendientes que ya no necesito.

**Criterios de aceptación:**

1. Given que tengo una tarea creada, When la borro, Then el sistema la elimina y deja de aparecer en mi listado.
2. Given que borro una tarea, When vuelvo a consultar el listado, Then la tarea eliminada no reaparece.
3. Given que intento borrar una tarea que no me pertenece, When envío la operación, Then el sistema la deniega.

---

## Épica / Módulo: Organización y filtrado

### Story 10

**User story:**
Como usuario autenticado, quiero filtrar mis tareas por estado, para enfocarme solo en las que me interesan en cada momento.

**Criterios de aceptación:**

1. Given que tengo tareas en distintos estados, When aplico el filtro `pending`, Then el listado muestra solo las tareas pendientes.
2. Given que aplico el filtro `completed`, When se aplica, Then el listado muestra solo las tareas completadas.
3. Given que aplico el filtro `archived`, When se aplica, Then el listado muestra solo las tareas archivadas.
4. Given que quito los filtros, When vuelvo a la vista por defecto, Then el listado se muestra ordenado priorizando las tareas más relevantes para "hoy" (criterio exacto de ordenación a definir en refinamiento).

### Story 11

**User story:**
Como usuario autenticado sin tareas, quiero ver un estado vacío con una invitación a crear la primera tarea, para saber cómo empezar.

**Criterios de aceptación:**

1. Given que mi cuenta es nueva y no tengo tareas, When accedo al listado, Then el sistema muestra un estado vacío con una invitación a crear la primera tarea.
2. Given que todas mis tareas están archivadas y la vista por defecto no muestra ninguna, When accedo al listado, Then el sistema muestra el estado vacío (asumido).
3. Given que estoy en el estado vacío, When uso la invitación, Then el sistema me lleva al flujo de creación de tarea.

---

## Épica / Módulo: Exportación

### Story 12

**User story:**
Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para poder llevarme mis datos.

**Criterios de aceptación:**

1. Given que tengo tareas creadas, When solicito la exportación, Then el sistema genera un archivo CSV descargable con mis tareas.
2. Given que se genera el CSV, When lo abro, Then cada tarea incluye como mínimo título, descripción, estado y fecha límite.
3. Given que existen tareas de otros usuarios, When exporto, Then el CSV contiene únicamente mis propias tareas.
4. Given que no tengo ninguna tarea, When solicito la exportación, Then el sistema genera un CSV con solo la fila de cabeceras y sin filas de datos (asumido).

---

## Épica / Módulo: Sincronización con Google Calendar

### Story 13

**User story:**
Como usuario autenticado, quiero conectar mi cuenta de Google a FlowSync mediante OAuth, para autorizar la sincronización de mis tareas con mi calendario.

**Criterios de aceptación:**

1. Given que estoy autenticado y no he conectado Google, When inicio la conexión, Then el sistema me lleva al flujo de autorización OAuth de Google.
2. Given que completo la autorización con éxito, When vuelvo a FlowSync, Then el sistema registra la conexión y almacena los tokens de Google de forma segura.
3. Given que cancelo o deniego la autorización en Google, When regreso a FlowSync, Then el sistema no queda conectado y me lo indica con un mensaje comprensible.
4. Given que un usuario conectó su Google, When otro usuario accede al sistema, Then no puede ver ni usar los tokens de Google del primero.

### Story 14

**User story:**
Como usuario con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en mi Google Calendar, para no tener que copiarlas a mano.

**Criterios de aceptación:**

1. Given que tengo Google conectado, When creo o guardo una tarea con fecha límite, Then el sistema crea el evento correspondiente en mi Google Calendar.
2. Given que creo una tarea sin fecha límite, When se guarda, Then el sistema no crea ningún evento en el calendario.
3. Given que la operación de creación del evento se realiza, When se registra, Then queda un log de la operación de sincronización para diagnóstico.

### Story 15

**User story:**
Como usuario con Google conectado, quiero que al cambiar la fecha de una tarea se actualice su evento en Google Calendar, para mantener calendario y tareas alineados.

**Criterios de aceptación:**

1. Given que una tarea con fecha límite ya tiene un evento en el calendario, When cambio su fecha en FlowSync, Then el sistema actualiza la fecha del evento correspondiente en Google Calendar.
2. Given que una tarea sin fecha límite (sin evento) recibe una fecha, When guardo el cambio, Then el sistema crea el evento correspondiente.
3. Given que a una tarea con evento le quito la fecha límite, When guardo, Then el sistema elimina o desvincula el evento correspondiente (asumido).

### Story 16

**User story:**
Como usuario con Google conectado, quiero que al completar o borrar una tarea su evento se elimine o marque en Google Calendar, para que el calendario refleje el estado real.

**Criterios de aceptación:**

1. Given que una tarea con fecha límite tiene un evento asociado, When borro la tarea en FlowSync, Then el sistema elimina el evento correspondiente en Google Calendar.
2. Given que una tarea con fecha límite tiene un evento asociado, When la marco como completada, Then el sistema elimina o marca el evento correspondiente según corresponda.
3. Given que se ejecuta la eliminación o marcado del evento, When se procesa, Then queda registrado en los logs de sincronización.

### Story 17

**User story:**
Como usuario, quiero desconectar mi cuenta de Google en cualquier momento, para dejar de sincronizar sin perder mis tareas.

**Criterios de aceptación:**

1. Given que tengo Google conectado, When solicito desconectar, Then el sistema corta la conexión y deja de sincronizar tareas con el calendario.
2. Given que desconecto Google, When reviso mis tareas, Then todas las tareas ya creadas siguen existiendo en FlowSync.
3. Given que desconecto Google, When creo o edito una tarea con fecha límite, Then el sistema no intenta crear ni actualizar eventos en el calendario.

### Story 18

**User story:**
Como usuario con Google conectado, quiero que mis tareas se guarden aunque la sincronización falle y se reintente después, para no perder datos cuando la API de Google no esté disponible.

**Criterios de aceptación:**

1. Given que la API de Google no está disponible o devuelve un error, When creo o modifico una tarea con fecha límite, Then el sistema guarda la tarea en FlowSync aunque la sincronización falle.
2. Given que una operación de sincronización falló, When el sistema reintenta más tarde, Then intenta reflejar el cambio pendiente en Google Calendar.
3. Given que ocurre un fallo de sincronización, When se produce, Then queda registrado en los logs para poder diagnosticarlo.
4. Given que una operación de sincronización falla, When ocurre el error, Then no se muestra al usuario como un error técnico crudo, sino de forma comprensible o de forma transparente en segundo plano (asumido).
