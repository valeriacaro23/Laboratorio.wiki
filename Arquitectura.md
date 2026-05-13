# Arquitectura del Sistema

## Patrón utilizado: Arquitectura por Capas

El sistema implementa una arquitectura por capas estricta donde las dependencias solo fluyen hacia abajo:
Controller → Service → Repository → Model

## Capas

| Capa | Responsabilidad | Archivos |
|---|---|---|
| **Capa 1 — Controller** | Recibe HTTP, valida con schema, llama al service, retorna respuesta | horario_controller, laboratorio_controller, reserva_controller |
| **Capa 2 — Service** | Toda la lógica de negocio, validaciones, reglas | horario_service, laboratorio_service, reserva_service |
| **Capa 3 — Repository** | Único punto de acceso a la BD, queries SQL/ORM | horario_repository, laboratorio_repository, reserva_repository |
| **Capa 4 — Models/Schemas** | Modelos SQLAlchemy y contratos Pydantic | models/, schemas/ |
| **Capa 5 — Infraestructura** | Conexión BD, JWT, settings, CORS | config/, security/ |

## Reglas de la arquitectura

- Un Controller **nunca** habla directo con un Repository
- Un Repository **nunca** llama a un Service
- La lógica de negocio **solo** vive en el Service

## Comunicación entre componentes

- **Frontend → Backend:** HTTP REST + JSON
- **Autenticación:** Bearer Token JWT en cada request
- **Backend → BD:** SQLAlchemy ORM sobre pyodbc
- **Contenedores:** Docker Compose orquesta backend + SQL Server

## Diagrama de componentes

Ver: [docs/diagramas/componentes.md](https://github.com/valeriacaro23/Laboratorio/blob/main/docs/diagramas/componentes.md)