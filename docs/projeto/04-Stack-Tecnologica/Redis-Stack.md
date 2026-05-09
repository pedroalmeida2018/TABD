---
title: Redis Stack
type: stack
---

# Redis Stack — três papéis num só motor

O **Redis Stack** acrescenta ao Redis as capacidades de:
- `RediSearch` — full-text + **vector index** (HNSW/FLAT).
- `RedisJSON` — documentos JSON.
- `Redis Geo` (já no core) — geo-sets com `GEOADD`/`GEOSEARCH`.

Isto deixa-nos ilustrar **três tipos de uso NoSQL** num só componente — exatamente o que a Aula 1 chama de *polyglot persistence dentro de uma camada*.

## Os três papéis no Geo-Librarian

### 1) Vector database — pesquisa semântica
```
FT.CREATE poi_idx ON HASH PREFIX 1 poi:
  SCHEMA
    name      TEXT
    category  TAG
    embedding VECTOR HNSW 6
              TYPE FLOAT32 DIM 1024
              DISTANCE_METRIC COSINE
```
Ver [[../05-Modelo-de-Dados/Redis-Vector-Index|esquema]].

### 2) Geospatial index — proximidade em tempo real
```
GEOADD poi:geo  -8.6538 40.6405 "poi:42"
GEOSEARCH poi:geo FROMLONLAT -8.65 40.64 BYRADIUS 2 km ASC
```
Ver [[../05-Modelo-de-Dados/Redis-Geo-Index|geo-index]].

### 3) Document store — sessões e memória curta
```
JSON.SET sess:{user_id} $ '{"messages":[], "last_location":[lat,lon],
                            "last_intent":"reading_quiet_spot"}'
```
Ver [[../05-Modelo-de-Dados/Redis-Sessao|sessões]].

## Coexistência das três visões da mesma entidade

Para um POI com id 42:
| Chave | Tipo | Conteúdo |
|---|---|---|
| `poi:42` | HASH | nome, categoria, descrição, **embedding** (vetor binário), tags |
| `poi:geo` (geo-set) | GEO | membro `"42"` com lon/lat |
| `poi:42:meta` | JSON | dados muito derivados (preço médio, popularidade) |

Cada paradigma tem o seu uso. A **chave do POI é a mesma** em todas as estruturas — isto é a base para a **junção** lógica entre paradigmas.

## Persistência

- **AOF** (`appendonly yes`) — durabilidade em disco. Custo: I/O.
- **RDB snapshots** — backup periódico.
- Para o nosso projeto: **AOF** ligado, snapshots a cada 15 min. Mesmo se perdermos o Redis, recuperamos do Postgres.

## Cliente Python

```python
import redis
from redis.commands.search.field import VectorField, TagField, TextField
from redis.commands.search.indexDefinition import IndexDefinition, IndexType
from redis.commands.search.query import Query

r = redis.Redis(host="redis", port=6379, decode_responses=False)
```

`decode_responses=False` é importante porque os embeddings são bytes binários.

## Limites a ter em conta

- Redis é **RAM-bound**. 100k POIs × 1024 dim × 4 bytes ≈ **400 MB** apenas para vetores. Plano: começar com OSM de Aveiro/Águeda (~5-20k POIs).
- O HNSW tem custo de construção; em vez disso podemos começar com FLAT para o MVP.

Ver também [[../09-Operacoes/Riscos-Mitigacoes|riscos]].
