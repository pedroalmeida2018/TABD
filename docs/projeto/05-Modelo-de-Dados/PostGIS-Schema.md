---
title: Esquema PostGIS
type: dados
---

# Esquema PostGIS — fonte da verdade

## Diagrama lógico

```
auth_user (Django)
    │
    │ 1..N
    ▼
user_profile  ─── preferences (JSONB)
    │
    │ 1..N
    ▼
chat_history ─── turn (JSONB)        zone (Polygon, 4326)
                                          ▲
                                          │ ST_Contains
poi (Point, 4326) ─── tags TEXT[]   ─────┘
   │
   │ 1..N
   ▼
event ─── window (tstzrange) ─── poi_id (FK)
```

## DDL — núcleo

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

-- Zonas administrativas / áreas de interesse
CREATE TABLE zone (
    id        SERIAL PRIMARY KEY,
    name      TEXT NOT NULL,
    kind      TEXT NOT NULL,                    -- "freguesia", "parque", "centro_historico"
    geom      geometry(Polygon, 4326) NOT NULL
);
CREATE INDEX zone_geom_gix ON zone USING GIST (geom);

-- Pontos de Interesse
CREATE TABLE poi (
    id          SERIAL PRIMARY KEY,
    osm_id      BIGINT UNIQUE,
    name        TEXT NOT NULL,
    category    TEXT NOT NULL,                  -- "biblioteca","museu","cafe",...
    tags        TEXT[] DEFAULT '{}',
    description TEXT,
    geom        geometry(Point, 4326) NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT now(),
    updated_at  TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX poi_geom_gix ON poi USING GIST (geom);
CREATE INDEX poi_category_idx ON poi (category);
CREATE INDEX poi_tags_gin ON poi USING GIN (tags);

-- Eventos culturais (POI + janela temporal)
CREATE TABLE event (
    id        SERIAL PRIMARY KEY,
    poi_id    INT REFERENCES poi(id) ON DELETE CASCADE,
    title     TEXT NOT NULL,
    description TEXT,
    window    tstzrange NOT NULL,
    EXCLUDE USING GIST (poi_id WITH =, window WITH &&)
);
CREATE INDEX event_window_gix ON event USING GIST (window);

-- Perfil + preferências (memória longa)
CREATE TABLE user_profile (
    user_id        INT PRIMARY KEY REFERENCES auth_user(id),
    preferences    JSONB DEFAULT '{}',  -- {"likes":["museums"], "avoid":["malls"]}
    home_location  geometry(Point, 4326),
    updated_at     TIMESTAMPTZ DEFAULT now()
);

-- Histórico de chat (auditoria + analytics)
CREATE TABLE chat_history (
    id         BIGSERIAL PRIMARY KEY,
    user_id    INT REFERENCES auth_user(id),
    session_id TEXT NOT NULL,
    turn       JSONB NOT NULL,         -- {"role","content","candidates":[ids]}
    created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX chat_history_user_idx ON chat_history (user_id, created_at DESC);
```

## Decisões de modelagem

| Decisão | Porquê |
|---|---|
| `geom Point 4326` | WGS84 — input do mapa e do GPS móvel; cast a `geography` quando precisamos de metros. |
| `tags TEXT[]` + GIN | Filtro flexível ("vegetariano", "wifi") sem tabela de N-N. |
| `event.window tstzrange` + `EXCLUDE GIST` | Impede sobreposição de eventos no mesmo POI; tipo nativo do Postgres. |
| `preferences JSONB` | Esquema fluido; o agente atualiza por turnos. |
| `chat_history.turn JSONB` | Auditoria do que o agente decidiu (candidatos, tools). |

## Triggers (sincronização com Redis)

A sincronização **não** vive no SQL — vive nos **signals do Django** (`post_save` em `POI`). Razão: precisamos do embedder Python. SQL trigger só ficaria a *flagar* a fila.

Ver [[Redis-Vector-Index|Vector Index]] e [[Redis-Geo-Index|Geo Index]] para o lado Redis.

## Exemplos de queries que o agente usa

```sql
-- 1) Candidatos num raio (input do KNN)
SELECT id FROM poi
WHERE ST_DWithin(geom::geography,
                 ST_SetSRID(ST_MakePoint($1,$2),4326)::geography, $3)
  AND ($4 = '{}' OR category = ANY($4));

-- 2) Em que freguesia está este POI?
SELECT z.name FROM zone z, poi p
WHERE p.id = $1 AND z.kind = 'freguesia' AND ST_Contains(z.geom, p.geom);

-- 3) Eventos ativos num POI agora
SELECT id, title FROM event
WHERE poi_id = $1 AND window @> now();
```
