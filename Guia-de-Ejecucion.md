# Guía de Ejecución

## Prerrequisitos

- Docker Desktop instalado y corriendo
- Git
- Python 3.11 (para desarrollo local)

## Variables de entorno necesarias

Copia `.env.example` como `.env`:

```bash
cp .env.example .env
```

Edita `.env` con tus valores:

```env
DB_SERVER=localhost
DB_PORT=1433
DB_NAME=reservas
DB_USER=sa
DB_PASSWORD=YourStrong!Password123
JWT_SECRET_KEY=clave_super_secreta_larga
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=60
```

## Levantar con Docker (recomendado)

```bash
git clone https://github.com/valeriacaro23/Laboratorio.git
cd Laboratorio
cp .env.example .env
docker-compose up --build
```

Accede a la API: http://localhost:8000/docs

## Levantar localmente (desarrollo)

```bash
cd backend
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Ejecutar pruebas

```bash
cd backend
pytest tests/ -v --cov=app --cov-report=term-missing
```

## Ejecutar con Docker solo la BD

```bash
docker-compose up db -d
```

## Ver logs

```bash
docker logs reservas_backend
docker logs reservas_db
```