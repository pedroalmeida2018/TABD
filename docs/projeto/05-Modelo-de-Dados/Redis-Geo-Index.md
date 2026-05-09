---
title: Redis — Geo Index
type: dados
---

# Redis — Geo Index (sorted-set geo)

O Redis suporta nativamente um **geo-set** — um sorted-set onde cada membro tem um *geohash* como score. Permite `GEOADD`, `GEOSEARCH`, `GEODIST` em **O(log N)**.

## Estrutura

```
GEOADD poi:geo  -8.6538 40.6405 "42"
GEOADD poi:geo  -8.6602 40.6440 "43"
...
```

Membro = `id` do POI (string). A *fonte da verdade* das coordenadas continua em PostGIS — isto é apenas um índice rápido derivado.

## Operação central

```
GEOSEARCH poi:geo
  FROMLONLAT -8.6538 40.6405
  BYRADIUS 2 km
  ASC
  COUNT 200
  WITHCOORD
```

Devolve até 200 IDs ordenados por proximidade.

## Quando preferir Redis ao PostGIS

| Contexto | PostGIS (`ST_DWithin`) | Redis (`GEOSEARCH`) |
|---|---|---|
| Latência típica | 5-30 ms (com GIST) | <1 ms |
| Índice em RAM | Não (em disco mas cached) | Sim |
| Junções com tabelas | Excelente | N/A |
| Polígonos | Sim | **Não** (só pontos + raio/box) |
| Verdade canónica | **Sim** | Não — é cache |

Estratégia no agente: **Redis primeiro** (rapidez), com *fallback* para PostGIS se Redis tiver falha de cache.

## Sincronização

Mesma altura que o vector index. O signal `post_save` faz:
```python
r.geoadd("poi:geo", (lon, lat, str(poi.id)))
```

E em `post_delete`:
```python
r.zrem("poi:geo", str(poi.id))
```

## Combinação com vetorial — duas opções

**Opção 1 — Pipelined (recomendada para o MVP)**:
```python
ids = r.geosearch("poi:geo", longitude=lon, latitude=lat,
                  unit="km", radius=2, count=200)
# depois pesquisa vetorial restrita a esses IDs
```

**Opção 2 — Tudo numa só `FT.SEARCH`** (geo-filter no índice de busca):
```
FT.CREATE poi_idx ... SCHEMA ... geo GEO ...
FT.SEARCH poi_idx "@geo:[-8.65 40.64 2 km]=>[KNN 5 @embedding $v]"
```
Mais elegante mas o `GEO` no `FT` tem limites; mantém-se o `GEOSEARCH` em paralelo para outras vistas do mapa.

Ligações: [[Redis-Vector-Index|vector index]] · [[../02-Conceitos-Base/Busca-Hibrida|Hybrid Search]]
