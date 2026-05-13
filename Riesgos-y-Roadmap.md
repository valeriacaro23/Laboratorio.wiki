# Riesgos y Roadmap

## Riesgos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Solapamiento de reservas por concurrencia | Media | Alto | Transacciones atómicas en BD + validación en service |
| Pérdida de datos | Baja | Alto | Backups automáticos + volúmenes Docker persistentes |
| Acceso no autorizado | Media | Alto | JWT + control de roles + HTTPS en producción |
| Baja adopción por docentes | Alta | Medio | UX simple + capacitación + guías de usuario |
| Caída del servidor en producción | Baja | Alto | Docker restart policy + monitoreo con alertas |
| Cambios en requerimientos | Media | Medio | Arquitectura por capas + roadmap definido |
| Conflictos al integrar ramas | Alta | Medio | Pull Requests obligatorios + revisión de código |

## Roadmap

### Versión 1.0 — Actual ✅
- CRUD laboratorios, horarios y reservas
- Control de roles con JWT
- Auditoría completa de cambios
- API REST documentada con Swagger
- 83 pruebas unitarias — 90% cobertura
- Dockerización completa
- CI/CD con GitHub Actions
- SonarQube configurado

### Versión 1.1 — Próxima
- Notificaciones por email al crear o cancelar reserva
- Reportes exportables en PDF y CSV
- Dashboard con estadísticas de uso por periodo

### Versión 1.2
- Integración con calendario institucional
- App móvil con React Native
- Reservas recurrentes (mismo laboratorio cada semana)

### Versión 2.0
- Integración con sistema académico (SIA)
- IA para sugerir horarios óptimos
- Multi-tenancy (varias universidades en una instancia)