---
title: Busca Híbrida (Hybrid Search)
type: conceito
---

# Busca Híbrida (Hybrid Search)

## Definição

Hybrid Search = **filtro estruturado** (geo + atributos) **antes** (pre-filter) ou **a par** (re-rank) da **pesquisa vetorial** (semântica).

No Geo-Librarian a estratégia é **pre-filter geográfico → ANN vetorial**:

```
┌──────────────┐   raio (km)   ┌────────────────┐   top-K   ┌──────────────┐
│  Localização │──────────────▶│  Filtro geo    │──────────▶│  Pesquisa    │
│  + intenção  │               │  (PostGIS ou   │           │  vetorial    │
│              │               │   Redis GEO)   │           │  (Redis HNSW)│
└──────────────┘               └────────────────┘           └──────┬───────┘
                                                                    │
                                                            re-rank por
                                                            preferências
                                                                    ▼
                                                            ┌──────────────┐
                                                            │  Resultado   │
                                                            └──────────────┘
```

## Porquê pre-filter e não re-rank?

| Estratégia | Custo | Quando faz sentido |
|---|---|---|
| Pre-filter (geo→vector) | O(N_geo × dim) — N_geo pequeno | **O nosso caso**: o raio reduz milhões de POIs a dezenas/centenas. |
| Vector → re-rank geo | O(N × dim) + filtro | Útil se o conjunto vetorial for pequeno por natureza (só 1k descrições). |

**Escalabilidade linear** e de **descartar dados irrelevantes cedo**. O pre-filter espacial é exatamente isso aplicado a vetores.

## Implementação concreta — duas vias

### Via A — PostGIS faz o filtro, Redis faz o vetor

```sql
-- 1) PostGIS: candidatos num raio de 2 km
SELECT id FROM poi
WHERE ST_DWithin(
  geom::geography,
  ST_SetSRID(ST_MakePoint(:lon, :lat), 4326)::geography,
  2000
);
```
```python
# 2) Redis: pesquisa vetorial APENAS sobre os candidatos
results = r.ft("poi_idx").search(
    Query(f"(@id:{{{ '|'.join(ids) }}}) =>[KNN 5 @vec $q AS score]")
        .sort_by("score").paging(0, 5),
    {"q": embed(query).tobytes()}
)
```

A função `ST_DWithin` é a referência da [[../../tabd/Aula 07 (postgis, associações espaciais).pdf|Aula 7]]: *"Esta função providencia um teste (true/false) utilizando um índice espacial. É importante para questões como 'quantos restaurantes existem a menos de 100 metros da EN109?'"*. É **literalmente** o nosso caso de uso.

### Via B — Redis faz tudo (mais rápida em RAM)

```python
# 1) GEOSEARCH para reduzir o conjunto
nearby_ids = r.geosearch("poi:geo", longitude=lon, latitude=lat,
                        unit="km", radius=2)

# 2) FT.SEARCH com filtro de tag
q = (Query(f"(@id:{{{ '|'.join(nearby_ids) }}}) =>[KNN 5 @vec $q]")
        .return_field("name").return_field("score").dialect(2))
```

Diferença: a Via B é mais rápida (tudo em RAM) mas o **PostGIS continua a ser fonte da verdade** — se o Redis cair, recuperamos tudo. Redis é **eventual consistency**, o Postgres é **strong consistency**.

## Métricas a apresentar na demo

1. **Latência** vs vetorial puro — esperado: **5-50× mais rápido** com pre-filter.
2. **Precisão@5** comparada — esperado: igual ou melhor (porque resultados a 50km são lixo).
3. **Cobertura geográfica** — % de queries que devolvem ≥3 resultados sem alargar raio.

Ligações: [[../06-Agente-LangGraph/Ciclo-de-Raciocinio|Ciclo de raciocínio do agente]] · [[../05-Modelo-de-Dados/Redis-Vector-Index|Redis Vector]] · [[../05-Modelo-de-Dados/Redis-Geo-Index|Redis Geo]]
