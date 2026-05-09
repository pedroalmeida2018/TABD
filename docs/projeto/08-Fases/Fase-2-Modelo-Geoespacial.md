---
title: Fase 2 — Modelo geoespacial em PostGIS
type: fase
fase: 2
---

# Fase 2 — Modelo geoespacial em PostGIS

**Duração estimada**: 1 semana
**Requisitos cobertos**: M-01, M-05, S-02

## Objetivo

Persistência relacional + geoespacial a funcionar, com auth Django, e admin que permite criar POIs num mapa.

## Tarefas

1. Modelos `POI`, `Zone`, `Event`, `UserProfile`, `ChatHistory` (ver [[../05-Modelo-de-Dados/PostGIS-Schema|esquema]]).
2. Migrações `RunSQL` para criar índices GiST e a `EXCLUDE` constraint nos eventos.
3. `django.contrib.gis` admin com `OSMGeoAdmin` (mapa OSM no admin).
4. Carregar 3 zonas de teste (freguesias de Aveiro) em GeoJSON via `LayerMapping`.
5. Inserir 10 POIs manualmente via admin.
6. Testes unitários:
   - `POI.objects.filter(geom__dwithin=(point, D(km=2)))` devolve o esperado.
   - `Zone.objects.filter(geom__contains=poi.geom)` devolve a freguesia certa.

## Validação com queries da UC

Reproduzir, na nossa BD:

```sql
-- Aula 7, página 13: pontos dentro de polígono
SELECT poi.name FROM poi
INNER JOIN zone ON ST_Within(poi.geom, zone.geom)
WHERE zone.name = 'Glória e Vera Cruz';
```

## Definition of done

- Admin funciona com mapa interativo.
- Query `EXPLAIN ANALYZE` em `ST_DWithin` mostra `Index Scan using poi_geom_gix`.
- Criar evento sobreposto a outro **falha** com erro de `EXCLUDE`.
