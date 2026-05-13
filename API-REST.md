# API REST

La documentación interactiva está disponible en Swagger UI al levantar el proyecto:

**Local:** http://localhost:8000/docs

## Autenticación

Todos los endpoints protegidos requieren un Bearer Token JWT en el header:

Authorization: Bearer <token>

El token se obtiene en `POST /auth/login` con email y contraseña.

## Endpoints — Horarios

| Método | Endpoint | Descripción | Roles |
|---|---|---|---|
| POST | /horarios/ | Crear horario disponible | Admin, Coordinador |
| GET | /horarios/laboratorio/{id} | Listar horarios de un laboratorio | Todos |
| GET | /horarios/{id} | Obtener horario por ID | Todos |
| PUT | /horarios/{id} | Actualizar horario | Admin, Coordinador |
| PATCH | /horarios/{id}/bloquear | Bloquear fecha especial | Admin, Coordinador |
| PATCH | /horarios/{id}/disponible | Desbloquear horario | Admin, Coordinador |

### Ejemplo — Crear horario

**Request:**
```json
POST /horarios/
{
  "laboratorio_id": 1,
  "dia_semana": 1,
  "hora_inicio": "07:00:00",
  "hora_fin": "10:00:00"
}
```

**Response 201:**
```json
{
  "horario_id": 1,
  "laboratorio_id": 1,
  "dia_semana": 1,
  "hora_inicio": "07:00:00",
  "hora_fin": "10:00:00",
  "disponible": true,
  "fecha_bloqueo": null,
  "motivo_bloqueo": null
}
```

### Ejemplo — Bloquear fecha

**Request:**
```json
PATCH /horarios/1/bloquear
{
  "fecha_bloqueo": "2026-12-25",
  "motivo_bloqueo": "Festivo navidad"
}
```

**Response 200:**
```json
{
  "horario_id": 1,
  "disponible": false,
  "fecha_bloqueo": "2026-12-25",
  "motivo_bloqueo": "Festivo navidad"
}
```

## Endpoints — Laboratorios

| Método | Endpoint | Descripción | Roles |
|---|---|---|---|
| GET | /laboratorios/ | Listar laboratorios | Todos |
| POST | /laboratorios/ | Crear laboratorio | Admin, Coordinador |
| GET | /laboratorios/{id} | Obtener laboratorio | Todos |
| PUT | /laboratorios/{id} | Actualizar laboratorio | Admin, Coordinador |
| DELETE | /laboratorios/{id} | Desactivar laboratorio | Admin |

## Endpoints — Reservas

| Método | Endpoint | Descripción | Roles |
|---|---|---|---|
| POST | /reservas/ | Crear reserva | Docente |
| GET | /reservas/ | Listar reservas | Todos |
| GET | /reservas/{id} | Obtener reserva | Todos |
| PATCH | /reservas/{id}/cancelar | Cancelar reserva | Docente |

## Códigos de respuesta

| Código | Descripción |
|---|---|
| 200 | OK |
| 201 | Creado exitosamente |
| 400 | Error de validación o regla de negocio |
| 401 | No autenticado |
| 403 | Sin permisos suficientes |
| 404 | Recurso no encontrado |
| 409 | Conflicto (solapamiento, duplicado) |
| 500 | Error interno del servidor |