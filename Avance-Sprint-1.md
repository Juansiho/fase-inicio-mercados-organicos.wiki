# Avance Sprint 1

**Equipo 1: Juan Ramírez, Thomas Mendoza y Miguel Oviedo** · Sprint 1 · 20 oct – 9 nov · Corte al 3 de noviembre

Scrum Master: **Juan** · Product Owner: **Miguel**

**Avance:** 11 de 32 puntos terminados (34%).

## Sprint backlog

| HU | Historia | Rol | Responsable | Revisa | Puntos | Estado |
|---|---|---|---|---|---|---|
| HU01 | Registrarme con una identificación | Usuario | Thomas | Juan | 5 | Hecho |
| HU02 | Iniciar sesión | Usuario | Thomas | Juan | 3 | En revisión |
| HU03 | Crear un torneo | Administrador | Juan | Miguel | 3 | Hecho |
| HU04 | Registrar un evento con fecha y opciones de pronóstico | Administrador | Juan | Miguel | 5 | En progreso |
| HU05 | Consultar torneos disponibles | Usuario | Miguel | Thomas | 3 | Hecho |
| HU06 | Ver eventos, fechas y estado de cada uno | Usuario | Miguel | Thomas | 3 | En progreso |
| HU07 | Asignar créditos iniciales a un usuario | Administrador | Juan | Miguel | 3 | Por hacer |
| HU08 | Consultar mi saldo de créditos | Usuario | Miguel | Thomas | 2 | Por hacer |
| HU09 | Restringir acciones según el rol y los permisos | Sistema | Thomas | Juan | 5 | Por hacer |
| | **Total** | | | | **32** | 11 pts hechos |

## Burndown

| Fecha | Puntos pendientes |
|---|---|
| 20 oct | 32 |
| 26 oct | 27 |
| 2 nov | 21 |
| 3 nov | 21 |

## Reporte de sesiones

### Sesión 1 · Planeación del Sprint 1 (Lunes 19 de octubre, 6:00 PM)

Asistentes: Juan, Thomas y Miguel

- Se revisó el product backlog y se eligieron 9 historias del Release 1 (Must).
- Se estimó cada historia en puntos y se acordó el objetivo: que el usuario pueda registrarse, ver torneos y eventos, y consultar su saldo.
- Se asignó un responsable por historia y se armó el tablero en Trello.

**Acuerdos:** Sprint de 32 puntos. Cada responsable detalla sus historias con paso a paso y criterios de aceptación.

**Scrum Master (Juan):** Verificó que cada integrante quedara con una carga similar y que ninguno revisara su propia historia.

**Product Owner (Miguel):** Priorizó las historias de acceso y de torneos antes que las de consulta de saldo.

### Sesión 2 · Seguimiento semanal (Lunes 26 de octubre, 6:00 PM)

Asistentes: Juan, Thomas y Miguel

- Se cerró HU01 (registro de usuario).
- HU03 y HU05 quedaron en progreso; HU04 se identificó como la más compleja.
- Se revisaron los criterios de aceptación de las historias ya detalladas.

**Acuerdos:** Thomas deja HU02 en revisión esta semana. Juan adelanta HU04 con el modelo de eventos.

**Scrum Master (Juan):** Preguntó a cada uno por impedimentos. Se registró que HU04 depende de definir las modalidades de pronóstico.

**Product Owner (Miguel):** Aclaró que el cierre de pronósticos debe ser anterior al inicio del evento y lo agregó a los criterios de HU04.

### Sesión 3 · Seguimiento semanal (Lunes 2 de noviembre, 6:00 PM)

Asistentes: Juan, Thomas y Miguel

- Se cerraron HU03 y HU05; HU02 pasó a revisión.
- HU04 y HU06 siguen en progreso.
- HU07, HU08 y HU09 aún no inician.

**Acuerdos:** Se inicia HU09 una vez cerrada HU02. Se prepara este reporte de avance para la entrega.

**Scrum Master (Juan):** Actualizó el tablero y el burndown; alertó que quedan 21 puntos para el cierre del sprint.

**Product Owner (Miguel):** Revisó las historias terminadas contra sus criterios de aceptación y las aprobó.

## Detalle de las historias

### HU01 - Registrarme con una identificación

Como Usuario quiero registrarme con una identificación única para poder participar en los torneos de MatchPoint.

**Responsable:** Thomas · **Estimación:** 5 puntos · **Estado:** Hecho

**Paso a paso**

1. El usuario abre el formulario de registro.
2. Diligencia nombre, identificación, correo y contraseña.
3. El sistema valida los campos y que la identificación no exista.
4. El sistema crea el usuario con el rol Usuario.
5. Se muestra la confirmación y se redirige al inicio de sesión.

**Criterios de aceptación**

- La identificación debe ser única; si ya existe se informa sin crear un segundo registro.
- Todos los campos son obligatorios y cada error se muestra junto a su campo.
- La contraseña se almacena cifrada, nunca en texto plano.
- Si la solicitud se envía dos veces (doble clic o reintento), se crea un solo usuario.
- Al registrarse con éxito se muestra un mensaje de confirmación.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle es completo. Falta aclarar si el saldo inicial se asigna automáticamente al registrarse o lo asigna el administrador (HU07). | Juan |
| Consistente | Es consistente con la condición de que cada usuario cuente con una identificación dentro de la plataforma. | Juan |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de registrarme con una identificación. | Juan |
| Valiosa | Es la puerta de entrada: sin registro no hay pronósticos ni créditos. | Juan |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 5 puntos. | Juan |
| Pequeña | Es posible desarrollarla en aproximadamente 3 días. | Juan |
| Comprobable | Los 5 criterios de aceptación se pueden verificar con casos de prueba concretos. | Juan |

### HU02 - Iniciar sesión

Como Usuario quiero iniciar sesión con mis credenciales para acceder a mis participaciones y a mi saldo.

**Responsable:** Thomas · **Estimación:** 3 puntos · **Estado:** En revisión

**Paso a paso**

1. El usuario abre la pantalla de inicio de sesión.
2. Ingresa identificación y contraseña.
3. El sistema valida las credenciales.
4. Si son válidas, abre la sesión y muestra el inicio según su rol.
5. Si no lo son, muestra un mensaje de error.

**Criterios de aceptación**

- Con credenciales válidas se accede al inicio correspondiente al rol (Usuario o Administrador).
- Con credenciales inválidas se muestra un mensaje genérico, sin indicar cuál dato falló.
- Un usuario sin sesión no puede abrir pantallas internas; se redirige al inicio de sesión.
- La sesión expira tras un tiempo de inactividad.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Está completo. Conviene definir cuántos minutos dura la sesión inactiva. | Juan |
| Consistente | Es consistente con HU01 y con HU09 (permisos por rol). | Juan |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de iniciar sesión. | Juan |
| Valiosa | Garantiza que cada usuario solo vea y gestione sus propios datos. | Juan |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 3 puntos. | Juan |
| Pequeña | Es posible desarrollarla en aproximadamente 1 día. | Juan |
| Comprobable | Los 4 criterios de aceptación se pueden verificar con casos de prueba concretos. | Juan |

### HU03 - Crear un torneo

Como Administrador quiero crear un torneo para organizar los eventos deportivos en los que los usuarios harán pronósticos.

**Responsable:** Juan · **Estimación:** 3 puntos · **Estado:** Hecho

**Paso a paso**

1. El administrador abre la opción Crear torneo.
2. Diligencia nombre, deporte, fecha de inicio y fecha de fin.
3. El sistema valida los datos.
4. Guarda el torneo con estado Activo.
5. Muestra el torneo en el listado.

**Criterios de aceptación**

- Solo un usuario con rol Administrador puede crear torneos.
- Nombre, deporte y fechas son obligatorios; la fecha de fin no puede ser anterior a la de inicio.
- No se permiten dos torneos con el mismo nombre y las mismas fechas.
- Al guardar con éxito, el torneo aparece en el listado con estado Activo.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Es completo. Falta decir si un torneo puede crearse sin eventos y quedar en borrador. | Miguel |
| Consistente | Es consistente con la condición de que solo usuarios autorizados administren torneos. | Miguel |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de crear un torneo. | Miguel |
| Valiosa | Sin torneos no hay eventos ni pronósticos; es la base de la operación. | Miguel |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 3 puntos. | Miguel |
| Pequeña | Es posible desarrollarla en aproximadamente 1 día. | Miguel |
| Comprobable | Los 4 criterios de aceptación se pueden verificar con casos de prueba concretos. | Miguel |

### HU04 - Registrar un evento con fecha y opciones de pronóstico

Como Administrador quiero registrar un evento dentro de un torneo, con su fecha y sus opciones de pronóstico, para que los usuarios puedan participar antes de su cierre.

**Responsable:** Juan · **Estimación:** 5 puntos · **Estado:** En progreso

**Paso a paso**

1. El administrador elige un torneo y pulsa Registrar evento.
2. Ingresa nombre, fecha y hora de inicio y fecha y hora de cierre de pronósticos.
3. Elige la modalidad: resultado (local, empate, visitante) o ganador.
4. Define las opciones según la modalidad.
5. El sistema valida y guarda el evento con estado Programado.

**Criterios de aceptación**

- El evento pertenece a un torneo existente.
- El cierre de pronósticos debe ser anterior o igual al inicio del evento.
- La modalidad define las opciones: resultado tiene 3 opciones fijas; ganador tiene 2 o más participantes.
- El evento se crea en estado Programado y aparece en el torneo.
- Si falta algún dato se muestra el error y no se guarda nada.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Es completo, pero es la HU más grande del sprint. Hace falta precisar qué pasa si se modifica la fecha con pronósticos ya registrados (queda para el Release 2). | Miguel |
| Consistente | Es consistente con el enunciado: modalidades de pronóstico y periodo habilitado por evento. | Miguel |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de registrar un evento con fecha y opciones de pronóstico. | Miguel |
| Valiosa | Define el periodo y las opciones que luego validan los pronósticos. | Miguel |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 5 puntos. | Miguel |
| Pequeña | Es posible desarrollarla en aproximadamente 3 días. | Miguel |
| Comprobable | Los 5 criterios de aceptación se pueden verificar con casos de prueba concretos. | Miguel |

### HU05 - Consultar torneos disponibles

Como Usuario quiero consultar los torneos disponibles para elegir en cuál quiero participar.

**Responsable:** Miguel · **Estimación:** 3 puntos · **Estado:** Hecho

**Paso a paso**

1. El usuario inicia sesión.
2. Abre la sección Torneos.
3. El sistema lista los torneos activos con nombre, deporte y fechas.
4. El usuario selecciona un torneo para ver su detalle.

**Criterios de aceptación**

- Se listan solo los torneos con estado Activo.
- Cada torneo muestra nombre, deporte, fecha de inicio y de fin.
- Si no hay torneos se muestra el mensaje «No hay torneos disponibles».
- Se puede abrir el detalle de un torneo desde el listado.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Está completo. Falta indicar el orden del listado (por fecha de inicio). | Thomas |
| Consistente | Es consistente con la necesidad de consultar torneos disponibles y sus fechas. | Thomas |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de consultar torneos disponibles. | Thomas |
| Valiosa | Es el punto de partida del usuario para participar. | Thomas |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 3 puntos. | Thomas |
| Pequeña | Es posible desarrollarla en aproximadamente 1 día. | Thomas |
| Comprobable | Los 4 criterios de aceptación se pueden verificar con casos de prueba concretos. | Thomas |

### HU06 - Ver eventos, fechas y estado de cada uno

Como Usuario quiero ver los eventos de un torneo con sus fechas y su estado para saber en cuáles puedo registrar un pronóstico.

**Responsable:** Miguel · **Estimación:** 3 puntos · **Estado:** En progreso

**Paso a paso**

1. El usuario abre un torneo.
2. El sistema lista sus eventos con fecha, hora, opciones y estado.
3. El usuario identifica los eventos abiertos a pronósticos.

**Criterios de aceptación**

- Cada evento muestra fecha, hora de cierre y estado (Programado, Cerrado, Finalizado).
- Los eventos cerrados se distinguen visualmente y no ofrecen registrar pronóstico.
- Se muestran las opciones de pronóstico de cada evento.
- Si el torneo no tiene eventos se muestra un mensaje informativo.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Es completo. Falta definir los colores o etiquetas de cada estado; esto se resuelve en el prototipo. | Thomas |
| Consistente | Es consistente con HU04, porque usa el mismo estado y las mismas fechas. | Thomas |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de ver eventos, fechas y estado de cada uno. | Thomas |
| Valiosa | Evita que el usuario intente participar en eventos ya cerrados. | Thomas |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 3 puntos. | Thomas |
| Pequeña | Es posible desarrollarla en aproximadamente 1 día. | Thomas |
| Comprobable | Los 4 criterios de aceptación se pueden verificar con casos de prueba concretos. | Thomas |

### HU07 - Asignar créditos iniciales a un usuario

Como Administrador quiero asignar créditos virtuales iniciales a un usuario para que pueda participar en las dinámicas de pronóstico.

**Responsable:** Juan · **Estimación:** 3 puntos · **Estado:** Por hacer

**Paso a paso**

1. El administrador busca un usuario.
2. Pulsa Asignar créditos e ingresa la cantidad.
3. El sistema valida que la cantidad sea mayor que cero.
4. Registra un movimiento de tipo asignación y actualiza el saldo.
5. Muestra la confirmación con el nuevo saldo.

**Criterios de aceptación**

- Solo un Administrador puede asignar créditos.
- La cantidad debe ser un entero mayor que cero.
- Cada asignación genera un movimiento con usuario, tipo, cantidad, fecha y responsable.
- Si la solicitud se repite por error de conexión, el movimiento no se duplica.
- Los créditos son virtuales; la pantalla indica que no tienen valor monetario.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Es completo. Falta definir un tope máximo por asignación. | Miguel |
| Consistente | Es consistente con la asignación inicial y con la trazabilidad de movimientos del enunciado. | Miguel |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de asignar créditos iniciales a un usuario. | Miguel |
| Valiosa | Sin créditos el usuario no puede participar; además inicia el historial de movimientos. | Miguel |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 3 puntos. | Miguel |
| Pequeña | Es posible desarrollarla en aproximadamente 1 día. | Miguel |
| Comprobable | Los 5 criterios de aceptación se pueden verificar con casos de prueba concretos. | Miguel |

### HU08 - Consultar mi saldo de créditos

Como Usuario quiero consultar mi saldo de créditos para saber cuántos puedo usar en mis pronósticos.

**Responsable:** Miguel · **Estimación:** 2 puntos · **Estado:** Por hacer

**Paso a paso**

1. El usuario inicia sesión.
2. Abre Mi saldo o lo ve en el encabezado.
3. El sistema calcula el saldo a partir de los movimientos registrados.
4. Se muestra el saldo disponible.

**Criterios de aceptación**

- El usuario solo ve su propio saldo.
- El saldo coincide con la suma de sus movimientos registrados.
- Se muestra la leyenda «Créditos virtuales: sin valor monetario ni posibilidad de retiro».
- Si no tiene movimientos, el saldo es 0.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Está completo. Falta definir si el saldo se actualiza solo o al recargar la pantalla. | Thomas |
| Consistente | Es consistente con el requisito de que el saldo pueda verificarse con los movimientos. | Thomas |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de consultar mi saldo de créditos. | Thomas |
| Valiosa | Da confianza al usuario sobre lo que puede usar. | Thomas |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 2 puntos. | Thomas |
| Pequeña | Es posible desarrollarla en aproximadamente 1 día. | Thomas |
| Comprobable | Los 4 criterios de aceptación se pueden verificar con casos de prueba concretos. | Thomas |

### HU09 - Restringir acciones según el rol y los permisos

Como Sistema quiero restringir cada acción según el rol del usuario para que solo los autorizados administren torneos, eventos y créditos.

**Responsable:** Thomas · **Estimación:** 5 puntos · **Estado:** Por hacer

**Paso a paso**

1. Se definen los roles Administrador y Usuario.
2. Cada operación declara qué roles puede ejecutarla.
3. El sistema verifica el rol en cada solicitud.
4. Si no tiene permiso, rechaza la operación y registra el intento.

**Criterios de aceptación**

- Un Usuario no puede crear torneos, registrar eventos ni asignar créditos.
- Un Usuario solo accede a sus propias participaciones y movimientos.
- Una acción no permitida devuelve un mensaje de acceso denegado.
- La verificación se hace en el servidor, no solo ocultando botones en pantalla.

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | Es completo. Falta listar la matriz de permisos por operación; se propone anexarla a la wiki. | Juan |
| Consistente | Es consistente con las condiciones de operación de Nexo Digital Labs. | Juan |
| Negociable | La historia describe lo que se necesita sin imponer cómo se implementa; el equipo puede ajustar el detalle de restringir acciones según el rol y los permisos. | Juan |
| Valiosa | Protege los datos y los saldos de los usuarios. | Juan |
| Estimable | Con la descripción y los criterios de aceptación es posible estimarla; se estimó en 5 puntos. | Juan |
| Pequeña | Es posible desarrollarla en aproximadamente 2 días. | Juan |
| Comprobable | Los 4 criterios de aceptación se pueden verificar con casos de prueba concretos. | Juan |

