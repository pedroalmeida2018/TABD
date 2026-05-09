---
title: Arquitetura — Visão Geral
type: arquitetura
---

# Arquitetura — visão geral

A arquitetura segue o **modelo de 3 camadas** apresentado na Aula 1, **estendido** com uma camada de IA explícita e uma camada de dados *poliglota*.

```
┌──────────────────────────────────────────────────────────────────┐
│  APRESENTAÇÃO  (Browser)                                         │
│  ┌──────────────────────┐    ┌────────────────────────────┐     │
│  │  Templates Django    │    │  Mapa Leaflet (lat/lon)    │     │
│  │  + HTMX (chat)       │    │  Tiles OSM, GeoJSON layers │     │
│  └──────────────────────┘    └────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
                              │ HTTP / SSE
┌──────────────────────────────────────────────────────────────────┐
│  APLICAÇÃO  (Django)                                             │
│  ┌────────────┐  ┌────────────┐  ┌──────────────┐  ┌───────────┐│
│  │  Auth/     │  │  POI CRUD  │  │  Chat view   │  │  Signals  ││
│  │  Sessions  │  │   (admin)  │  │  (SSE/HTMX)  │  │  (re-emb) ││
│  └────────────┘  └─────┬──────┘  └──────┬───────┘  └─────┬─────┘│
│                        │                 │                 │     │
│                        │           ┌─────▼──────────────┐  │     │
│                        │           │  Agente LangGraph  │  │     │
│                        │           │  (state, tools)    │  │     │
│                        │           └─────┬──────┬───────┘  │     │
│                        │                 │      │          │     │
└────────────────────────┼─────────────────┼──────┼──────────┼─────┘
                         │                 │      │          │
              ┌──────────▼──────────┐ ┌────▼──┐ ┌─▼──────────▼───┐
              │  PostgreSQL+PostGIS │ │  LLM  │ │   Redis Stack  │
              │  - poi (geom)       │ │  Ollama│ │  - vector idx │
              │  - zone (polygon)   │ │  /API  │ │  - geo idx    │
              │  - event (tstzrange)│ └───────┘ │  - JSON docs   │
              │  - user, history    │           │  - sessões     │
              └─────────────────────┘           └────────────────┘
              "fonte da verdade" (ACID)         "rápido" (BASE)
```

## Responsabilidades por camada

### Apresentação
- Renderiza **templates Django** com chat e mapa.
- Mapa usa **OSM tiles + GeoJSON** das zonas (output direto de `ST_AsGeoJSON`, Aula 6).
- Streaming da resposta do LLM via **SSE** (Server-Sent Events) ou **HTMX `hx-sse`**.

### Aplicação (Django)
- **Auth + sessões**: Django gere `User`, `session_id` é a chave da memória curta no Redis.
- **POI CRUD** (admin): formulário com mapa para inserir POIs. Aproveita `ST_GeomFromText` / `ST_MakePoint`.
- **View do chat**: recebe a pergunta, instancia o agente, devolve stream.
- **Signals**: `post_save` em POI → re-embed → atualiza Redis.

### Agente LangGraph
- Vive **dentro** do processo Django (síncrono ou async). Não é um microsserviço separado nesta entrega — pode ser depois ([[Componentes|ver componentes]]).
- Estado por sessão; checkpoint em `RedisSaver`.

### Dados
- Postgres: tudo o que tem que ser **certo**.
- Redis: tudo o que tem que ser **rápido** ou **derivado**.

Ligações: [[Componentes|Componentes detalhados]] · [[Fluxo-de-Dados|Fluxo de uma pergunta]] · [[../02-Conceitos-Base/NoSQL-vs-Relacional|NoSQL vs Relacional]]
