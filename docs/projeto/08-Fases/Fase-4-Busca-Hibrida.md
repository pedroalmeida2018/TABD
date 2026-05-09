---
title: Fase 4 — Busca Híbrida (Redis + PostGIS)
type: fase
fase: 4
---

# Fase 4 — Hybrid Search

**Duração estimada**: 1 semana
**Requisitos cobertos**: M-06, S-05

## Objetivo

Implementar e medir a [[../02-Conceitos-Base/Busca-Hibrida|Hybrid Search]] **sem ainda** envolver o LLM. Endpoint puro retrieval.

## Tarefas

1. Função `hybrid_search(query, lon, lat, radius_km=2, k=5, categories=None)`:
   - Geo-filter (Redis ou Postgres).
   - Embed da query.
   - KNN no Redis filtrado pelos IDs candidatos.
   - Ordena por `score` ascendente (distância cosseno).
2. **Endpoint** `GET /api/search/?q=...&lon=...&lat=...&r=2`.
3. **Bateria de queries** para benchmark (CSV com 20 perguntas + lat/lon + ground truth manual).
4. **Script `bench.py`**:
   - Corre as 20 queries de 3 modos: vetorial puro, geo puro (sem semântica, ordenado por distância), híbrido.
   - Mede latência (P50, P95) e Precision@5.
   - Imprime tabela markdown.

## Resultado esperado

```
Modo            P50      P95     Precision@5
vetorial puro   85ms     180ms   0.42
geo puro        4ms      8ms     0.38   (mas ordenado por distância)
HÍBRIDO        12ms      28ms    0.71   ← ganho real
```

## Definition of done

- Endpoint responde em <100 ms.
- Tabela do benchmark guardada em `docs/projeto/relatorio/bench-fase4.md`.
- Resultados discutidos — quando o híbrido **não** é melhor que o vetorial puro? (típico: query muito genérica num raio enorme).
