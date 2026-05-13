# Pruebas

## Resumen

| Métrica | Valor |
|---|---|
| Total pruebas | 83 |
| Pruebas pasando | 83 |
| Cobertura total | 90% |
| Framework | pytest + pytest-cov |

## Cobertura por módulo

| Módulo | Cobertura |
|---|---|
| laboratorio_service.py | 100% |
| horario_repository.py | 100% |
| laboratorio_repository.py | 100% |
| reserva_service.py | 98% |
| horario_schema.py | 94% |
| horario_service.py | 79% |

## Casos de prueba — Gestión de Horarios

| ID | Descripción | Tipo | Estado |
|---|---|---|---|
| TC-H01 | Crear horario con laboratorio activo | Positivo | ✅ |
| TC-H02 | Crear horario con laboratorio inexistente | Negativo | ✅ |
| TC-H03 | Crear horario con laboratorio inactivo | Negativo | ✅ |
| TC-H04 | Crear horario duplicado mismo día | Negativo | ✅ |
| TC-H05 | Bloquear fecha especial exitosamente | Positivo | ✅ |
| TC-H06 | Bloquear fecha ya bloqueada | Negativo | ✅ |
| TC-H07 | Desbloquear horario bloqueado | Positivo | ✅ |
| TC-H08 | Desbloquear horario ya disponible | Negativo | ✅ |
| TC-H09 | Listar horarios de laboratorio activo | Positivo | ✅ |
| TC-H10 | Listar horarios de laboratorio inexistente | Negativo | ✅ |

## Casos de prueba — Gestión de Laboratorios

| ID | Descripción | Tipo | Estado |
|---|---|---|---|
| TC-L01 | Obtener todos los laboratorios | Positivo | ✅ |
| TC-L02 | Obtener laboratorio por ID existente | Positivo | ✅ |
| TC-L03 | Obtener laboratorio por ID inexistente | Negativo | ✅ |
| TC-L04 | Crear laboratorio con datos válidos | Positivo | ✅ |
| TC-L05 | Crear laboratorio sin recursos | Positivo | ✅ |
| TC-L06 | Actualizar nombre de laboratorio | Positivo | ✅ |
| TC-L07 | Actualizar laboratorio inexistente | Negativo | ✅ |
| TC-L08 | Desactivar laboratorio existente | Positivo | ✅ |

## Ejecutar pruebas

```bash
cd backend
pytest tests/ -v --cov=app --cov-report=term-missing
```

## Generar reporte HTML de cobertura

```bash
pytest tests/ --cov=app --cov-report=html
# El reporte queda en backend/htmlcov/index.html
```