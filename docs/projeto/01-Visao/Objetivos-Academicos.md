---
title: Objetivos Académicos
type: visao
---

# Objetivos académicos — mapeamento à UC

A UC TABD cobre, em 2025/2026, três grandes blocos: **NoSQL e arquiteturas distribuídas**, **bases de dados geoespaciais (PostGIS, OSM, pgrouting)** e **bases de dados em grafos**.

## Mapeamento aulas → componentes do projeto

| Tema (PDF)                                                             | Onde aparece no Geo-Librarian                                                                                                           |                       |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| NoSQL, ACID vs BASE, CAP, sharding                                     | Justificar **polyglot persistence**; classificar Postgres (CP/ACID) vs Redis (AP/BASE) — ver [[../02-Conceitos-Base/NoSQL-vs-Relacional | NoSQL vs Relacional]] |
| Chave-valor, Redis, S3, Memcached                                      | Redis como **vector / geo / docs** ([[../04-Stack-Tecnologica/Redis-Stack                                                               | Redis Stack]])        |
| Conceitos espaciais                                                    | Modelagem de POIs como `POINT`, zonas de interesse como `POLYGON`                                                                       |                       |
| OpenStreetMap                                                          | **Fonte de dados** principal para popular POIs (Aveiro, Águeda, distrito)                                                               |                       |
| (Conceitos relacionados)                                               | Suporte ao desenho do esquema                                                                                                           |                       |
| Routing                                                                | **Could-have**: rotas pedonais entre POIs sugeridos ([[../07-Requisitos/Could-Have                                                      | Could]])              |
| Funções PostGIS (`ST_GeomFromText`, `ST_MakePoint`, `ST_AsGeoJSON`...) | Inserção e exportação de POIs                                                                                                           |                       |
| `ST_Intersects`, `ST_Within`, `ST_DWithin`, `ST_Contains`              | **Núcleo do Hybrid Search** — o `ST_DWithin` é literalmente a primeira fase da busca                                                    |                       |
| Bases de dados em grafos, RDF                                          | **Could-have**: relação POI ↔ evento ↔ utilizador como grafo (Neo4j, opcional)                                                          |                       |

## Competências que o projeto demonstra

1. **Modelar** dados geoespaciais com tipos próprios (`geometry(Point, 4326)`, `geometry(Polygon, 4326)`).
2. **Escolher** entre paradigmas de persistência justificando com CAP/BASE.
3. **Implementar** índices vetoriais e geoespaciais e medir o seu impacto.
4. **Combinar** SQL espacial com pesquisa não-estruturada (Hybrid Search).
5. **Integrar** uma camada de IA generativa com bases de dados sem cair em "RAG genérico".
6. **Justificar** as decisões com dados — incluir benchmarks simples (latência com/sem geo-filter).

## Critérios próprios de qualidade (auto-avaliação)

- [ ] Funciona ponta-a-ponta com **dados reais** (extraídos de OSM para uma área concreta).
- [ ] Tem **pelo menos uma consulta** que demonstra ganho mensurável de Hybrid Search vs vetorial puro.
- [ ] Apresenta **um diagrama de arquitetura** legível em <30s.
- [ ] O agente recorda **explicitamente** o utilizador entre sessões (não apenas dentro do turno).
- [ ] O `README` permite a um avaliador clonar e correr em <10 min com `docker compose up`.
