# Contexto y Negocio

## Contexto del problema

Una universidad con múltiples programas académicos presenta conflictos frecuentes en la asignación de laboratorios especializados (informática, electrónica, química y multimedia). Las reservas se gestionan mediante correos electrónicos y hojas de cálculo, generando:

- Solapamientos de horarios
- Baja trazabilidad de uso
- Dificultad para medir la utilización real de recursos
- Imposibilidad de generar reportes estadísticos para planeación

## Usuario final

| Rol | Descripción |
|---|---|
| **Administrador** | Gestiona todo el sistema, usuarios y configuración general |
| **Coordinador Académico** | Gestiona laboratorios, horarios y genera reportes |
| **Docente** | Crea, cancela y reprograma sus propias reservas |
| **Consulta** | Solo puede consultar disponibilidad y horarios |

## Caso de uso principal

**Reservar un laboratorio:**

1. El docente inicia sesión con sus credenciales
2. Consulta la disponibilidad de laboratorios por fecha y hora
3. Selecciona el laboratorio y el horario disponible
4. Crea la reserva indicando curso y número de estudiantes
5. El sistema valida que no haya solapamiento ni supere la capacidad
6. La reserva queda confirmada y se registra en auditoría
7. El docente puede cancelar o reprogramar indicando el motivo

## Alcance

### Incluye
- CRUD completo de laboratorios
- Configuración de horarios disponibles por laboratorio
- Bloqueo de fechas especiales (mantenimiento, festivos)
- Gestión de reservas con validaciones de negocio
- Control de acceso por roles con JWT
- Historial y auditoría de cambios
- Reportes de uso por laboratorio, docente y periodo
- API REST documentada con Swagger
- Pruebas unitarias con cobertura ≥ 60%
- Dockerización completa
- CI/CD con GitHub Actions

### No incluye
- Aplicación móvil nativa
- Integración con sistema académico externo
- Notificaciones por email o SMS
- Pagos o facturación

### Supuestos técnicos
- Los laboratorios ya existen físicamente en la universidad
- Un docente solo puede tener una reserva activa por horario
- La capacidad máxima del laboratorio es un límite estricto