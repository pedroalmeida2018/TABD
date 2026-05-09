---
title: Setup local (docker compose)
type: operacoes
---

# Setup local — `docker compose`

Esboço do ficheiro a criar na Fase 1.

```yaml
# infra/docker-compose.yml
services:
  postgres:
    image: postgis/postgis:16-3.4
    environment:
      POSTGRES_DB: geolibrarian
      POSTGRES_USER: gluser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?required}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./postgres/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U gluser -d geolibrarian"]

  redis:
    image: redis/redis-stack-server:latest
    command: ["redis-server", "/config/redis.conf"]
    volumes:
      - redisdata:/data
      - ./redis/redis.conf:/config/redis.conf:ro

  ollama:
    image: ollama/ollama:latest
    volumes: [ollama:/root/.ollama]
    profiles: [local-llm]      # apenas com `--profile local-llm`

  web:
    build: ../
    command: gunicorn geo_librarian.asgi:application -k uvicorn.workers.UvicornWorker -b 0.0.0.0:8000
    environment:
      DATABASE_URL: postgres://gluser:${POSTGRES_PASSWORD}@postgres:5432/geolibrarian
      REDIS_URL: redis://redis:6379
      LLM_PROVIDER: ${LLM_PROVIDER:-ollama}
    depends_on: [postgres, redis]
    ports: ["8000:8000"]

volumes:
  pgdata:
  redisdata:
  ollama:
```

## `init.sql`

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
-- CREATE EXTENSION IF NOT EXISTS pgrouting;  -- só se Could C-01
```

## `redis.conf` (essencial)

```
appendonly yes
appendfsync everysec
save 900 1
save 300 10
maxmemory-policy allkeys-lru
```

## Comandos típicos

```
make up                # docker compose up -d --build
make migrate           # python manage.py migrate
make seed              # popular zonas + ingest_osm script
make ollama-pull       # ollama pull qwen2.5:7b-instruct
make bench             # corre bateria do Hybrid Search
make demo              # script de demo guionada
```

Ver [[../08-Fases/Fase-1-Setup|Fase 1]].
