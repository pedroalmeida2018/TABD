---
title: Componentes
type: arquitetura
---

# Componentes — responsabilidades

## Tabela-resumo

| Componente | Tecnologia | Responsabilidade | Estado |
|---|---|---|---|
| `web` | Django + Gunicorn | Auth, views, admin POI, chat endpoint | stateless |
| `agent` | LangGraph (in-proc) | Decisões IA, hybrid search, geração | stateful via Redis |
| `postgres` | PostgreSQL 16 + PostGIS 3 | Catálogo de POIs, utilizadores, histórico | persistente |
| `redis` | Redis Stack | Vector + Geo + JSON + Sessões + Checkpoints | RAM + AOF opcional |
| `llm` | Ollama (local) ou API | Geração e function-calling | stateless |
| `embedder` | sentence-transformers ou API | Vetorização de descrições e queries | stateless |
| `worker` | Django-Q ou rq | Reembedding em background, ingest OSM | stateful (queue) |

## Estrutura de pastas (Django)

```
geo_librarian/
├── geo_librarian/        # settings, urls, asgi
├── apps/
│   ├── catalog/          # POI, Event, Zone (PostGIS models)
│   ├── chat/             # views do chat + SSE
│   ├── accounts/         # extensões ao User
│   └── agent/            # grafo LangGraph, tools, prompts
├── infra/
│   ├── docker-compose.yml
│   ├── postgres/init.sql # CREATE EXTENSION postgis;
│   └── redis/redis.conf
└── manage.py
```

## Pontos de integração críticos

1. **Django ↔ PostGIS** — usar `django.contrib.gis` (`PointField`, `PolygonField`). Ver [[../05-Modelo-de-Dados/PostGIS-Schema|esquema]].
2. **Django ↔ Redis** — `redis-py` cliente partilhado num `app_config`.
3. **Agente ↔ Postgres** — leitura via ORM (com `gis` lookups: `geom__dwithin=(point, D(km=2))`).
4. **Agente ↔ Redis** — `redis.commands.search` para FT.SEARCH; `redis.json` para sessão.
5. **Signals** — `post_save` em `POI` chama `embedder.embed(text)` e faz `HSET poi:{id}`.

## Onde mora o estado conversacional

- **Por turno**: dentro do estado tipado do LangGraph (`TypedDict`).
- **Entre turnos da mesma sessão**: `RedisSaver` (checkpoint do LangGraph) + cópia em `JSON.SET sess:{user_id}`.
- **Entre sessões**: tabela `chat_history` em Postgres + agregado de preferências (`user_profile.preferences JSONB`).

Ver [[../06-Agente-LangGraph/Memorias|memórias do agente]].
