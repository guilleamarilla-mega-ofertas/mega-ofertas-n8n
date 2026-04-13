# Mega Ofertas — N8n Service

Servicio de automatización N8n para Mega Ofertas.

## Stack

- **N8n**: Motor de automatización
- **PostgreSQL**: Base de datos
- **Docker**: Containerización

## Desarrollo Local

```bash
docker compose up -d
```

Accede a N8n en: http://localhost:5678

## Producción (Railway)

Conectado a Railway con PostgreSQL managed.

## Variables de Entorno
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=<railway-db-host>
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=postgres
DB_POSTGRESDB_PASSWORD=<password>
N8N_HOST=0.0.0.0
N8N_PORT=5678
