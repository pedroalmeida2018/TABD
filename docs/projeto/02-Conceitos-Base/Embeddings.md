---
title: Embeddings e pesquisa vetorial
type: conceito
---

# Embeddings e pesquisa vetorial

## O que vai dentro do vetor

Para cada POI geramos um *texto fonte* concatenado:

```
{nome}. {categoria}. {descrição}. Tags: {tags}. Local: {freguesia}, {concelho}.
```

Esse texto é passado por um **modelo de embeddings** que devolve um vetor (e.g. 1024 dim, float32).

## Modelos candidatos (PT)

| Modelo | Dim | Onde corre | Notas |
|---|---|---|---|
| `intfloat/multilingual-e5-large` | 1024 | local (CPU/GPU) | Bom em PT, padrão de-facto multilingual. |
| `BAAI/bge-m3` | 1024 | local | Multifuncional (dense + sparse), mais pesado. |
| `text-embedding-3-small` (OpenAI) | 1536 | API | Custo baixo (~$0.02/M tokens), excelente. |
| `text-embedding-3-large` (OpenAI) | 3072 | API | Pode forçar `dim=1024` por compressão. |

Decisão por defeito: **`multilingual-e5-large` local**, com flag para alternar para OpenAI quando a internet permitir e a demo justificar (ver [[../04-Stack-Tecnologica/LLM-Local-vs-API|local vs API]]).

## Distância e índice

- **Cosseno** é a métrica natural para texto (independente da magnitude).
- **HNSW** (Hierarchical Navigable Small World) no Redis Stack — escala a milhões de pontos com latência ms.
- **FLAT** para datasets pequenos (<10k POIs) — exato e mais simples para benchmark.

```
FT.CREATE poi_idx ON HASH PREFIX 1 poi:
  SCHEMA
    name      TEXT WEIGHT 1.0
    category  TAG
    geo       GEO
    embedding VECTOR HNSW 6
              TYPE FLOAT32 DIM 1024
              DISTANCE_METRIC COSINE
              M 16 EF_CONSTRUCTION 200
```

## Atualização

Quando um POI é editado em Postgres, dispara um sinal Django (`post_save`) que:
1. Re-gera o embedding.
2. Re-escreve a hash `poi:{id}` no Redis.

Isto é a tal **eventual consistency** da Aula 1: o Redis pode ficar 1-2s desfasado, e está tudo bem.

Ligações: [[../05-Modelo-de-Dados/Redis-Vector-Index|esquema do índice]] · [[Busca-Hibrida|Busca Híbrida]].
