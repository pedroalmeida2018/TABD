---
title: Requisitos — Must Have
type: requisitos
---

# Must Have (M-01 … M-13)

> Cada requisito tem **critério de aceitação** mensurável.

### M-01 · Modelo PostGIS de POIs
**Descrição**: Tabela `poi` com `geometry(Point, 4326)`, índice GiST, restrições NOT NULL nos campos críticos.
**Aceitação**: `EXPLAIN ANALYZE` numa query `ST_DWithin` mostra uso do índice GiST. Ver [[../05-Modelo-de-Dados/PostGIS-Schema|esquema]].

### M-02 · Ingestão inicial de POIs (OSM)
**Descrição**: Script de ingestão da Overpass API para a região-piloto (Aveiro/Águeda); ≥1.000 POIs.
**Aceitação**: `SELECT count(*) FROM poi >= 1000;` e ≥5 categorias representadas.

### M-03 · Vector Index no Redis
**Descrição**: `FT.CREATE poi_idx` com `VECTOR FLAT/HNSW DIM 1024 COSINE`.
**Aceitação**: `FT.INFO poi_idx` reporta `num_docs == count(poi)`.

### M-04 · Geo-Set no Redis
**Descrição**: `GEOADD poi:geo` para todos os POIs, sincronizado por signal `post_save`.
**Aceitação**: `ZCARD poi:geo == count(poi)`.

### M-05 · Auth Django + sessões
**Descrição**: Registo, login, logout, sessões persistentes.
**Aceitação**: Utilizador logado consegue ver o seu histórico; outro utilizador não.

### M-06 · Hybrid Search end-to-end
**Descrição**: Endpoint que recebe `(query, lon, lat, radius)` e devolve top-K POIs após geo-filter + KNN.
**Aceitação**: query "locais sossegados para ler" perto da ESTGA devolve ≥3 resultados relevantes em <500 ms (P95).

### M-07 · Agente LangGraph
**Descrição**: Grafo com ≥3 nós (`classify_intent`, `hybrid_search`, `generate`), estado tipado, checkpointing Redis.
**Aceitação**: `graph.get_graph().draw_mermaid()` produz diagrama legível.

### M-08 · Chat funcional com streaming
**Descrição**: View `/chat` com SSE; resposta surge token-a-token.
**Aceitação**: Tempo até primeiro token < 1 s; resposta completa < 6 s (com Ollama 7B em GPU).

### M-09 · Memória curta em Redis
**Descrição**: `JSON.SET sess:{user_id}` com últimos 20 turnos e scratch; TTL 24h.
**Aceitação**: Reload do chat na mesma sessão mostra histórico; após 24h sem uso, sessão expira.

### M-10 · Memória longa em Postgres
**Descrição**: `user_profile.preferences` JSONB; `chat_history` mantém auditoria.
**Aceitação**: Após 5 turnos com sinais explícitos, `preferences.likes` reflete o que o utilizador disse.

### M-11 · Recordar preferências entre sessões
**Descrição**: Re-rank usa `user_profile.preferences` em qualquer sessão futura.
**Aceitação**: **Demo guionada**: numa sessão, declarar gosto por X; numa segunda sessão (logout/login), perguntar genericamente — X aparece com prioridade.

### M-12 · `docker compose up`
**Descrição**: `infra/docker-compose.yml` levanta `web`, `postgres`, `redis`, `ollama` (opcional).
**Aceitação**: Avaliador clona o repo e em <10 min tem o sistema a correr.

### M-13 · Relatório
**Descrição**: PDF com (i) diagrama de arquitetura, (ii) justificação polyglot, (iii) detalhes de Hybrid Search, (iv) métricas de benchmark.
**Aceitação**: ≤15 páginas; usa frases concretas de "ACID vs BASE", "CAP", "polyglot persistence".

Ver [[Should-Have]] e [[Could-Have]] para o que vai além disto.
