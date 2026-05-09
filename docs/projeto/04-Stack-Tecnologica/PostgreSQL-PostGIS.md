---
title: PostgreSQL + PostGIS
type: stack
---

# PostgreSQL + PostGIS — fonte da verdade

A UC investe explicitamente em PostGIS (Aulas 5–7). É a casa dos POIs e das geometrias.

## Funções que usamos directamente

Aulas 6 e 7 cobrem-nas. Aqui ficam as **chave** com o exemplo aplicado ao Geo-Librarian:

### Construção
```sql
-- Inserir um POI usando coordenadas WGS84
INSERT INTO poi (name, category, description, geom)
VALUES ('Biblioteca Municipal de Aveiro', 'biblioteca',
        'Espaço sossegado com salas de leitura...',
        ST_SetSRID(ST_MakePoint(-8.6538, 40.6405), 4326));
```

### Conversão de SRID
```sql
-- Visualizar em Leaflet (web mercator)
SELECT id, name, ST_AsGeoJSON(ST_Transform(geom, 3857)) AS geojson FROM poi;
```

### Associações espaciais (núcleo do Hybrid Search)

| Função | Exemplo no projeto |
|---|---|
| `ST_DWithin` | "POIs num raio de 2 km do utilizador" — **primeira fase do Hybrid Search**. |
| `ST_Within` | "POIs dentro do polígono da freguesia X". |
| `ST_Intersects` | "Eventos que tocam a Ria de Aveiro". |
| `ST_Contains` | "Que freguesia contém este POI?". |
| `ST_Distance` | Ordenar candidatos por distância real após filtro. |

```sql
-- Query híbrida-clássica antes de ir ao Redis
SELECT p.id, p.name, p.category,
       ST_Distance(p.geom::geography,
                   ST_SetSRID(ST_MakePoint($1,$2),4326)::geography) AS dist_m
FROM poi p
WHERE ST_DWithin(p.geom::geography,
                 ST_SetSRID(ST_MakePoint($1,$2),4326)::geography, $3)
  AND p.category = ANY($4)
ORDER BY dist_m
LIMIT 200;
```

## Índice espacial

```sql
CREATE INDEX poi_geom_gix ON poi USING GIST (geom);
```

Sem isto, `ST_DWithin` faz seq-scan e o argumento "rápido" cai por terra.

## Geography vs Geometry

- **Geometry** (planar) — rápido, bom para áreas pequenas.
- **Geography** (esférico) — preciso em distâncias absolutas (metros).

No projeto usamos **geometry** com SRID 4326 e fazemos cast para `geography` *só* nas funções de distância (`ST_DWithin`, `ST_Distance`). É a recomendação prática.

## Extensões opcionais

| Extensão | Uso | Decisão |
|---|---|---|
| `postgis` | obrigatório | sim |
| `postgis_topology` | topologia | não (não justifica) |
| `pgrouting` | rotas (pé/carro) | **could-have** (Aula 5) — se o tempo permitir, "rota pedonal entre POIs sugeridos". |
| `pgvector` | KNN dentro do Postgres | não no MVP (Redis cobre). Útil se quisermos comparar. |

## Init script

```sql
-- infra/postgres/init.sql
CREATE EXTENSION IF NOT EXISTS postgis;
-- CREATE EXTENSION IF NOT EXISTS pgrouting;  -- se ativarmos Could
```

Ver [[../05-Modelo-de-Dados/PostGIS-Schema|esquema completo]].
