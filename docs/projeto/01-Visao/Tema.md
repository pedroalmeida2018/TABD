---
title: Geo-Librarian — Tema
type: visao
---

# Tema — Geo-Librarian: O Agente de Conhecimento Geoespacial

O **Geo-Librarian** é uma "biblioteca inteligente" não de documentos, mas de **Pontos de Interesse (POIs)** e **eventos culturais**. O objetivo é construir um *consultor proativo* que recomende lugares e eventos a partir de:

1. A **localização** do utilizador (e raio/zona de interesse).
2. O **significado semântico** do que pede em linguagem natural ("locais sossegados para ler", "miradouros românticos", "cafés com Wi-Fi e mesa para portátil").
3. O seu **histórico** de preferências (e.g. afinidade por museus de arte, restaurantes vegetarianos, eventos de jazz).

A diferença em relação a um chatbot RAG comum é a fusão de **três paradigmas de bases de dados** orquestrados por um **agente com estado** (LangGraph):

- **Relacional + geoespacial** (PostgreSQL/[[../04-Stack-Tecnologica/PostgreSQL-PostGIS|PostGIS]]) como fonte da verdade.
- **NoSQL vetorial + geo + documento** ([[../04-Stack-Tecnologica/Redis-Stack|Redis Stack]]) para velocidade, busca semântica e memória.
- **Modelo generativo** que decide *quando* usar geometria, *quando* usar embeddings, *quando* recordar o utilizador.

## Cenário canónico

> *"Estou perto de Aveiro e tenho 1h livre. Sugere-me algo sossegado para ler."*

O agente:
1. Resolve a localização (`POINT(-8.6538 40.6405)`, SRID 4326).
2. Limita um **raio inicial** (e.g. 2 km) via `ST_DWithin` em PostGIS **ou** comando `GEOSEARCH` em Redis ([[../05-Modelo-de-Dados/Redis-Geo-Index|índice geo]]).
3. Sobre esse subconjunto, faz **pesquisa vetorial** pela semântica de "sossegado para ler" usando embeddings das descrições dos POIs ([[../05-Modelo-de-Dados/Redis-Vector-Index|índice vetorial Redis]]).
4. Cruza com o **perfil do utilizador** (memória de longa duração: gosta de bibliotecas, jardins, evita centros comerciais).
5. Devolve 3-5 sugestões com justificação contextual.

Este encadeamento — filtragem geográfica antes da pesquisa vetorial — é a [[../02-Conceitos-Base/Busca-Hibrida|Busca Híbrida]], o diferencial académico do projeto.

## Posicionamento

| Eixo               | Onde se situa                                                                            |
| ------------------ | ---------------------------------------------------------------------------------------- |
| Tema da UC         | NoSQL + geoespacial + arquiteturas distribuídas                                          |
| Enquadramento      | Conjuga as Aulas (NoSQL/CAP),  (chave-valor/Redis),  (PostGIS) e  (grafos)               |
| Inovação           | Hybrid Search (geo → vetorial), agente com estado persistente, polyglot persistence real |
| Avaliação esperada | Demonstrar domínio de >1 paradigma de BD e justificar a escolha                          |

Ver [[Pensamento-Inicial|pensamento inicial]] para o racional de design e [[Objetivos-Academicos|objetivos académicos]] para o mapeamento explícito ao programa da UC.
