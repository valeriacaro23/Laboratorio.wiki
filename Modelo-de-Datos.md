# Modelo de Datos

## Diagrama Entidad-Relación

Ver diagrama completo: [docs/diagramas/er.md](https://github.com/valeriacaro23/Laboratorio/blob/main/docs/diagramas/er.md)

## Entidades principales

### USUARIO
Representa todos los actores del sistema. El campo `rol` controla los permisos.

| Campo | Tipo | Descripción |
|---|---|---|
| usuario_id | INT PK | Clave primaria autoincremental |
| nombre, apellido | NVARCHAR | Nombre completo |
| email | NVARCHAR UNIQUE | Email para login |
| password_hash | NVARCHAR | Contraseña encriptada con bcrypt |
| rol | NVARCHAR | ADMINISTRADOR, COORDINADOR, DOCENTE, CONSULTA |
| activo | BIT | Soft delete |

### LABORATORIO
Espacios físicos disponibles para reservar.

| Campo | Tipo | Descripción |
|---|---|---|
| laboratorio_id | INT PK | Clave primaria |
| nombre | NVARCHAR | Nombre del laboratorio |
| ubicacion | NVARCHAR | Edificio, piso, aula |
| capacidad_maxima | INT | Número máximo de estudiantes |
| tipo_laboratorio | NVARCHAR | INFORMATICA, ELECTRONICA, QUIMICA, MULTIMEDIA |
| estado | BIT | 1=activo, 0=inactivo |

### HORARIO_LABORATORIO
Define los días y horas disponibles de cada laboratorio.

| Campo | Tipo | Descripción |
|---|---|---|
| horario_id | INT PK | Clave primaria |
| laboratorio_id | INT FK | Laboratorio al que pertenece |
| dia_semana | TINYINT | 1=Lunes … 7=Domingo |
| hora_inicio, hora_fin | TIME | Rango horario disponible |
| disponible | BIT | 0=bloqueado |
| fecha_bloqueo | DATE | Fecha específica de bloqueo |
| motivo_bloqueo | NVARCHAR | Razón del bloqueo |

### RESERVA
Núcleo del sistema — registra cada reserva de laboratorio.

| Campo | Tipo | Descripción |
|---|---|---|
| reserva_id | INT PK | Clave primaria |
| usuario_id | INT FK | Docente que reserva |
| laboratorio_id | INT FK | Laboratorio reservado |
| nombre_curso | NVARCHAR | Asignatura o curso |
| fecha_reserva | DATE | Fecha de uso |
| hora_inicio, hora_fin | TIME | Rango de la reserva |
| num_estudiantes | INT | Cantidad de estudiantes |
| estado | NVARCHAR | PENDIENTE, CONFIRMADA, CANCELADA, REPROGRAMADA |

### AUDITORIA_RESERVA
Trazabilidad completa de todas las acciones sobre reservas.

| Campo | Tipo | Descripción |
|---|---|---|
| auditoria_id | INT PK | Clave primaria |
| reserva_id | INT FK | Reserva afectada |
| usuario_id | INT FK | Usuario que ejecutó la acción |
| accion | NVARCHAR | CREATE, CANCEL, UPDATE, RESCHEDULE |
| fecha_accion | DATETIME | Timestamp de la acción |
| ip_origen | NVARCHAR | IP del cliente |

## Relaciones clave

- USUARIO realiza muchas RESERVAS (1:N)
- LABORATORIO tiene muchos HORARIOS (1:N)
- LABORATORIO es reservado en muchas RESERVAS (1:N)
- RESERVA registra muchas AUDITORIAS (1:N)