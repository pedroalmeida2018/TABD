---
title: Fase 1 — Setup e infraestrutura
type: fase
fase: 1
---

# Fase 1 — Setup e infraestrutura

**Duração estimada**: 1 semana
**Requisitos cobertos**: M-12 (parcial), NF-09, NF-10

## Objetivo

Ter um ambiente reproduzível com `docker compose` que levante:
- `postgres:16` + extensão **PostGIS 3**.
- `redis/redis-stack:latest` (inclui RediSearch, RedisJSON).
- `web` Django em modo dev.
- (opcional) `ollama` com um modelo carregado.

## Tarefas

1. Inicializar repo Django (`django-admin startproject geo_librarian`).
2. Adicionar apps: `catalog`, `chat`, `accounts`, `agent`.
3. Escrever `docker-compose.yml` com networks isoladas.
4. Script de init Postgres: `CREATE EXTENSION postgis;`.
5. `redis.conf` com AOF ligado.
6. `requirements.txt` (Django, psycopg, GIS deps, redis-py, langchain, langgraph, sentence-transformers).
7. `Makefile` com targets: `up`, `down`, `migrate`, `shell`, `seed`.
8. README mínimo: clonar → `make up` → `make seed` → abrir browser.

## Definition of done

- `make up` levanta tudo em <2 min num portátil decente.
- `python manage.py check` passa.
- Conexão a Postgres e Redis testada por *health check* dentro do docker-compose.

## Não fazer ainda

- Nem auth, nem POIs, nem agente. Só infra e "olá mundo Django".
