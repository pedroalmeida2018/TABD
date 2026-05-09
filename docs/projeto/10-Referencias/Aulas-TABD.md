---
title: Mapeamento — aulas TABD → componentes
type: referencias
---

# Mapeamento — aulas TABD → componentes

PDFs em `docs/tabd/` (relativo à raiz do repo).

| Ficheiro | Tópico | Onde aplicamos |
|---|---|---|
| `Tópicos Avançados de Bases de Dados - Aula 1.pdf` | NoSQL, ACID/BASE, CAP, sharding, polyglot | [[../02-Conceitos-Base/NoSQL-vs-Relacional\|NoSQL vs Relacional]] · [[../03-Arquitetura/Visao-Geral\|Arquitetura]] |
| `Tópicos Avançados de Bases de Dados - Aula 2.pdf` | Chave-valor, Redis, S3, memcached | [[../04-Stack-Tecnologica/Redis-Stack\|Redis Stack]] |
| `Aula 02 (Concepts).pdf` | Conceitos espaciais | [[../05-Modelo-de-Dados/PostGIS-Schema\|esquema POI/Zone]] |
| `Aula 03 (OSM).pdf` | OpenStreetMap | [[../08-Fases/Fase-3-Ingestao\|Fase 3 — ingestão]] |
| `Tópicos Avançados de Bases de Dados - Aula 4.pdf` + `Aula 04.pdf` | (Conceitos) | Reforço modelo de dados |
| `Aula 05 (pgrouting).pdf` + `Ficha pratica - pgrouting.pdf` | Routing | [[../07-Requisitos/Could-Have\|Could-Have C-01]] |
| `Aula 06 (postgis).pdf` + `Ficha2-Introdução ao Postgis.pdf` | Funções PostGIS | [[../04-Stack-Tecnologica/PostgreSQL-PostGIS\|PostGIS]] |
| `Aula 07 (postgis, associações espaciais).pdf` | `ST_DWithin`, `ST_Within`, ... | [[../02-Conceitos-Base/Busca-Hibrida\|Hybrid Search]] (núcleo!) |
| `Tópicos Avançados de Bases de Dados - Aula 7.pdf` | Bases de dados em grafos, RDF | [[../07-Requisitos/Could-Have\|Could-Have C-02]] |

## Frases das aulas que usamos no relatório

- *"Polyglot persistence"* — Aula 1, slide "Camadas".
- *"Consistência eventual"* — Aula 1, BASE.
- *"O teorema CAP só se aplica nos casos em que há uma ligação quebrada entre partições"* — Aula 1.
- *"Esta função providencia um teste (true/false) utilizando um índice espacial. É importante para questões como 'quantos restaurantes existem a menos de 100 metros da EN109?'"* — Aula 7 (associações), `ST_DWithin`.
- *"As bases de dados de grafos são úteis para qualquer problema de negócio que tenha relações complexas entre objetos"* — Aula 7 (slides), justifica C-02.
