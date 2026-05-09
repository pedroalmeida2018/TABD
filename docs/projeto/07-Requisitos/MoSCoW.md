---
title: Requisitos — MoSCoW (overview)
type: requisitos
---

# Requisitos — MoSCoW

Convenções:
- **ID**: `M-NN`, `S-NN`, `C-NN`, `W-NN`.
- **Aula** indica a aula da UC que justifica o requisito (ver `docs/tabd/`).
- Requisitos detalhados em ficheiros separados.

## Resumo executivo

| ID | Categoria | Resumo | Aula |
|---|---|---|---|
| **M-01** | Must | Modelo PostGIS de POIs com `geometry(Point,4326)` e índice GiST | 6, 7 |
| **M-02** | Must | Ingestão inicial de POIs via OSM para área-piloto | 3 |
| **M-03** | Must | Redis Stack com Vector Index sobre descrições | 1, 2 |
| **M-04** | Must | Redis Geo-Set sincronizado com Postgres | 1, 2 |
| **M-05** | Must | Auth Django + sessões | — |
| **M-06** | Must | Hybrid Search end-to-end (geo→vector) com `ST_DWithin` ou `GEOSEARCH` | 7 |
| **M-07** | Must | Agente LangGraph com ≥3 nós e estado tipado | — |
| **M-08** | Must | Chat funcional com streaming SSE | — |
| **M-09** | Must | Memória curta em Redis (sessão JSON) | 1, 2 |
| **M-10** | Must | Memória longa em Postgres (`user_profile.preferences`) | 1 |
| **M-11** | Must | Recordar preferências entre sessões (demo) | — |
| **M-12** | Must | `docker compose up` levanta tudo | — |
| **M-13** | Must | Relatório com diagrama + decisões + benchmark | — |
| **S-01** | Should | Ciclo `widen_radius` quando há poucos resultados | — |
| **S-02** | Should | Eventos com `tstzrange` e `EXCLUDE GIST` | 4 |
| **S-03** | Should | Mapa Leaflet com pinos + zonas | 6 |
| **S-04** | Should | Suporte a >1 LLM (Ollama + API) | — |
| **S-05** | Should | Benchmark Hybrid vs vetorial puro | 1 (escalabilidade) |
| **S-06** | Should | Re-rank por preferências do utilizador | — |
| **S-07** | Should | Geocoding via Nominatim com cache em Redis | 3 |
| **C-01** | Could | Rotas pedonais com `pgrouting` | 5 |
| **C-02** | Could | Grafo de relações POI↔Evento↔Utilizador (Neo4j ou PostGraph) | 7 (grafos) |
| **C-03** | Could | Página de explicabilidade ("porque te sugeri X") | — |
| **C-04** | Could | Importação contínua via Overpass API agendada | 3 |
| **C-05** | Could | Suporte multilingue (PT/EN) | — |
| **C-06** | Could | Comparação `pgvector` vs Redis HNSW | 1 |
| **W-01** | Won't | App mobile nativa | — |
| **W-02** | Won't | Sistema de pagamentos | — |
| **W-03** | Won't | Multi-tenant em produção | — |
| **W-04** | Won't | Otimização ML do re-rank com training | — |

## Como ler isto

- **Must**: define o "produto mínimo viável" que **tem de** ser entregue.
- **Should**: melhora claramente a entrega, mas o projeto vive sem.
- **Could**: bónus visíveis para o avaliador, especialmente as ligações às Aulas 5 e 7 (grafos).
- **Won't**: declarado para gerir expectativas, não voltam nesta entrega.

Detalhe em [[Must-Have]] · [[Should-Have]] · [[Could-Have]] · [[Wont-Have]] · [[Nao-Funcionais]].
