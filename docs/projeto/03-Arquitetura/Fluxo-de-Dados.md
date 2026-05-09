---
title: Fluxo de dados — pergunta → resposta
type: arquitetura
---

# Fluxo de dados — pergunta → resposta

Diagrama de sequência para o caso canónico *"locais sossegados para ler perto de mim"*.

```
Browser     Django/Chat     LangGraph        Redis           PostGIS         LLM
  │             │               │              │                │             │
  │ POST /chat  │               │              │                │             │
  ├────────────▶│               │              │                │             │
  │             │ run(state)    │              │                │             │
  │             ├──────────────▶│              │                │             │
  │             │               │ load_session │                │             │
  │             │               ├─────────────▶│                │             │
  │             │               │ ◀─state─────│                 │             │
  │             │               │ load_user_prefs              │             │
  │             │               ├─────────────────────────────▶│             │
  │             │               │ ◀────────────────────prefs───│             │
  │             │               │ classify_intent (LLM tool)   │             │
  │             │               ├──────────────────────────────────────────▶│
  │             │               │ ◀─ intent={"need_geo":true}──────────────│
  │             │               │ resolve_geo (lat/lon, raio)  │             │
  │             │               │              │                │             │
  │             │               │ HYBRID:                       │             │
  │             │               │ 1. ST_DWithin                 │             │
  │             │               ├─────────────────────────────▶│             │
  │             │               │ ◀───── ids[]─────────────────│             │
  │             │               │ 2. KNN vetorial (filtro ids) │             │
  │             │               ├─────────────▶│                │             │
  │             │               │ ◀── top-K ──│                 │             │
  │             │               │ re_rank (preferências)        │             │
  │             │               │ generate (LLM)                │             │
  │             │               ├──────────────────────────────────────────▶│
  │             │               │ ◀──────────── stream ────────────────────│
  │             │               │ persist_turn                  │             │
  │             │               ├─────────────▶│ (Redis JSON)   │             │
  │             │               ├─────────────────────────────▶│ (history)   │
  │ ◀── SSE ───│ ◀── stream ──│              │                │             │
```

## Decisões em cada nó

| Nó | Pode falhar? | Política |
|---|---|---|
| `load_session` | Sim (Redis off) | Cair para *cold start* (sem histórico). |
| `load_user_prefs` | Sim | Default: utilizador "neutro". |
| `classify_intent` | Sim (LLM off) | Heurística: se a query contém adjetivos espaciais (perto, próximo) → geo. |
| `resolve_geo` | Sim (sem GPS) | Default: centro de Aveiro / pedido explícito. |
| `hybrid_search` | Sim (poucos resultados) | Cicla `widen_radius` até 3 vezes. |
| `re_rank` | Não | Trivial. |
| `generate` | Sim | Fallback: lista cruz das sugestões sem prosa. |
| `persist_turn` | Sim | Best-effort; o utilizador não espera. |

## Quando dispensar a Redis

Se o conjunto total de POIs ≤ 5k, podemos correr o KNN dentro do próprio Postgres com `pgvector` (extensão complementar) — uma alternativa documentada em [[../09-Operacoes/Riscos-Mitigacoes|riscos]]. Para a UC, usar Redis é didático: ilustra o paradigma chave-valor da Aula 2.
