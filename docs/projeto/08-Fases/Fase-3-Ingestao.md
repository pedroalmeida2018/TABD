---
title: Fase 3 — Ingestão e enriquecimento de POIs
type: fase
fase: 3
---

# Fase 3 — Ingestão e enriquecimento

**Duração estimada**: 1 semana
**Requisitos cobertos**: M-02, M-03, M-04, S-07

## Objetivo

Encher a BD com POIs reais (Aveiro/Águeda), gerar embeddings e popular Redis (vector + geo).

## Tarefas

1. **Script `ingest_osm.py`** que consulta a [Overpass API] para tags como `amenity`, `tourism`, `leisure`, `shop` numa bounding-box.
2. **Mapeamento** OSM → modelo `POI` (categoria simplificada: bar/cafe → "café"; library → "biblioteca"; etc.).
3. **Backfill de descrições** — para POIs sem descrição, gerar uma frase curta com o LLM com base nas tags ("Café no centro de Aveiro com terraço."). Cuidado com volume.
4. **Embedder local** (`multilingual-e5-large`) instanciado no worker.
5. **Sync para Redis** (signal `post_save`):
   - `HSET poi:{id} ... embedding ...` — ver [[../05-Modelo-de-Dados/Redis-Vector-Index|esquema vector]].
   - `GEOADD poi:geo lon lat id` — ver [[../05-Modelo-de-Dados/Redis-Geo-Index|geo]].
6. Geocoding inverso (Nominatim) com cache em `geo:cache:{texto}` — ver S-07.

## Métricas a registar

- Total de POIs ingeridos.
- Distribuição por categoria.
- Tempo médio de embedding por POI.
- RAM consumida no Redis (`INFO memory`).

## Definition of done

- ≥1.000 POIs em Postgres.
- `FT.INFO poi_idx` reporta `num_docs == count(poi)`.
- `ZCARD poi:geo == count(poi)`.
- Em sample manual de 10 queries, top-3 do KNN é "razoável" (avaliação subjetiva).
