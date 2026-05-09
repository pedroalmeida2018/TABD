---
title: Redis — Vector Index
type: dados
---

# Redis — Vector Index

## Esquema

```
FT.CREATE poi_idx
  ON HASH PREFIX 1 poi:
  SCHEMA
    name        TEXT WEIGHT 1.0 PHONETIC pt
    category    TAG SEPARATOR ','
    tags        TAG SEPARATOR ','
    zone_name   TEXT
    embedding   VECTOR HNSW 6
                TYPE FLOAT32
                DIM 1024
                DISTANCE_METRIC COSINE
                M 16
                EF_CONSTRUCTION 200
```

> Para começar (poucos POIs) usar `VECTOR FLAT` em vez de `HNSW` — exato e sem afinação. Trocar para HNSW quando passarmos os ~5k POIs.

## Hash por POI

```
HSET poi:42
  name "Biblioteca Municipal de Aveiro"
  category "biblioteca"
  tags "leitura,sossego,wifi"
  zone_name "Glória e Vera Cruz"
  embedding <bytes float32 dim=1024>
```

## Pesquisa KNN com filtro

```python
from redis.commands.search.query import Query

q_emb = embed("locais sossegados para ler").astype("float32").tobytes()

# Filtro por categoria + KNN-5 sobre o subconjunto
q = (Query("(@category:{biblioteca|cafe|jardim})=>[KNN 5 @embedding $vec AS score]")
       .sort_by("score", asc=True)
       .return_fields("name", "category", "score")
       .dialect(2))

results = r.ft("poi_idx").search(q, query_params={"vec": q_emb})
```

## Pre-filter por IDs (caso Hybrid Search)

Quando o PostGIS já devolveu uma lista de IDs candidatos, o filtro fica:

```python
ids_str = "|".join(map(str, candidate_ids))
q = (Query(f"(@id:{{{ids_str}}})=>[KNN 5 @embedding $vec AS score]")
       .dialect(2))
```

Para isto funcionar é preciso ter **`id` como TAG** no schema; alternativa é usar **prefixo** distinto e fazer `MGET` ao subconjunto.

## Sincronização com Postgres

Pseudo-código do signal:

```python
# apps/catalog/signals.py
@receiver(post_save, sender=POI)
def sync_poi_to_redis(sender, instance, **kwargs):
    text = build_text(instance)            # nome+categoria+desc+tags+zona
    vec  = embedder.embed(text)            # local
    r.hset(f"poi:{instance.id}", mapping={
        "name": instance.name,
        "category": instance.category,
        "tags": ",".join(instance.tags),
        "embedding": vec.astype("float32").tobytes(),
    })
    r.geoadd("poi:geo", (instance.geom.x, instance.geom.y, str(instance.id)))
```

Em produção, mandar para uma fila (rq/django-q) para não bloquear a request.

## Operações administrativas

| Comando | Para quê |
|---|---|
| `FT.INFO poi_idx` | Saúde do índice, tamanho |
| `FT._LIST` | Listar índices |
| `FT.DROPINDEX poi_idx KEEPDOCS` | Recriar schema sem perder hashes |
| `BGSAVE` | Snapshot manual antes de mexidas |
