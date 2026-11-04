# Mapa de historias de usuario

Las columnas son los grandes pasos del producto (de izquierda a derecha) y las filas son los releases. El Release 1 es el MVP.

![Mapa de historias de usuario de MatchPoint](https://github.com/Juansiho/fase-inicio-mercados-organicos/blob/main/mapa-historias.png?raw=true)

> Si la imagen no carga, ábrela directo: [mapa-historias.svg](https://github.com/Juansiho/fase-inicio-mercados-organicos/blob/main/mapa-historias.svg).

Roles: **Administrador**, **Usuario**, **Sistema**.


## Release 1 · MVP (Must)

**Cuenta y acceso**

- Registrarme con una identificación en la plataforma _(Usuario)_
- Iniciar sesión _(Usuario)_
- Restringir acciones según el rol y los permisos _(Sistema)_

**Torneos y eventos**

- Crear un torneo _(Administrador)_
- Registrar un evento con fecha y opciones de pronóstico _(Administrador)_
- Definir la modalidad de pronóstico del evento _(Administrador)_
- Consultar torneos disponibles _(Usuario)_
- Ver eventos, fechas y estado de cada uno _(Usuario)_

**Pronósticos**

- Registrar un pronóstico en un evento habilitado _(Usuario)_
- Validar que la opción elegida sea válida _(Sistema)_
- Rechazar pronósticos fuera del periodo habilitado _(Sistema)_
- Cerrar un evento a nuevas participaciones _(Administrador)_

**Créditos virtuales**

- Asignar créditos iniciales a un usuario _(Administrador)_
- Consultar mi saldo de créditos _(Usuario)_
- Verificar saldo suficiente antes de participar _(Sistema)_
- Impedir que una operación deje saldo negativo _(Sistema)_

**Transacciones y trazabilidad**

- Registrar un movimiento por cada operación confirmada _(Sistema)_
- Evitar descuentos duplicados por solicitudes repetidas _(Sistema)_
- Controlar operaciones simultáneas sobre el mismo saldo _(Sistema)_

**Resultados y liquidación**

- Registrar el resultado oficial de un evento _(Administrador)_
- Determinar qué pronósticos fueron acertados _(Sistema)_
- Liquidar y acreditar los premios _(Sistema)_
- Evitar premios duplicados si la liquidación se repite _(Sistema)_

**Consulta y seguimiento**

- Ver los resultados de los eventos en que participé _(Usuario)_


## Release 2 (Should)

**Cuenta y acceso**

- Consultar mi información de participación _(Usuario)_
- Asignar el rol de usuario autorizado _(Administrador)_

**Torneos y eventos**

- Administrar participantes del torneo _(Administrador)_
- Modificar la programación de un evento _(Administrador)_

**Pronósticos**

- Consultar mis pronósticos anteriores y su estado _(Usuario)_
- Impedir modificaciones sobre la participación original _(Sistema)_

**Créditos virtuales**

- Definir condiciones de uso de créditos por dinámica _(Administrador)_
- Ajustar créditos con justificación _(Administrador)_
- Verificar el saldo contra los movimientos registrados _(Administrador)_

**Transacciones y trazabilidad**

- Consultar mis movimientos de créditos _(Usuario)_
- Registrar las operaciones fallidas _(Sistema)_
- Revertir una operación con justificación _(Administrador)_

**Resultados y liquidación**

- Confirmar el resultado publicado _(Administrador)_
- Corregir un resultado publicado de forma controlada _(Administrador)_

**Consulta y seguimiento**

- Reporte consolidado de torneos y eventos _(Administrador)_
- Reporte de participación por usuario _(Administrador)_
- Reporte de movimientos de créditos _(Administrador)_
- Reporte de liquidaciones realizadas _(Administrador)_


## Release 3 (Could)

**Cuenta y acceso**

- Actualizar mi perfil _(Usuario)_

**Torneos y eventos**

- Configurar nuevas modalidades de torneo _(Administrador)_

**Pronósticos**

- Incorporar nuevos tipos de pronóstico _(Administrador)_

**Transacciones y trazabilidad**

- Consultar el historial de ajustes y reversiones _(Administrador)_

**Resultados y liquidación**

- Reliquidar tras una corrección conservando la trazabilidad _(Sistema)_

**Consulta y seguimiento**

- Detectar inconsistencias entre saldos, movimientos y liquidaciones _(Administrador)_
- Consultar la traza completa de un usuario para atender reclamaciones _(Administrador)_

