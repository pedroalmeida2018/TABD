---
title: Ciclo de raciocínio
type: agente
---

# Ciclo de raciocínio

Sequência canónica do grafo, com decisões condicionais. Cada caixa é um nó; cada `?` é uma `add_conditional_edges`.

```
                 [START]
                    │
                    ▼
          ┌─────────────────────┐
          │  classify_intent    │
          └──────────┬──────────┘
                     │
       intent.needs_geo?
       ┌─────yes─────┴────no─────┐
       ▼                          ▼
┌──────────────┐         ┌──────────────────┐
│ resolve_geo  │         │ small_talk_or_qa │ ──▶ generate ──▶ END
└──────┬───────┘         └──────────────────┘
       ▼
┌──────────────┐
│  geo_filter  │  (Redis primeiro, Postgres fallback)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│vector_search │
└──────┬───────┘
       │
   < 3 hits?  ──yes──▶  knn_attempts ≥ 3? ──yes──▶  generate (graceful)
       │ no                       │
       ▼                          no
┌──────────────┐                  │
│ re_rank      │ ◀────────────────┘ (loop após widen)
└──────┬───────┘                  ▲
       ▼                          │
┌──────────────┐                  │
│ fetch_events │                  │
└──────┬───────┘                  │
       ▼                          │
┌──────────────┐                  │
│  generate    │                  │
└──────┬───────┘                  │
       ▼                          │
┌──────────────┐                  │
│ persist_turn │                  │
└──────┬───────┘                  │
       ▼                          │
     [END]                        │
                                  │
   ┌─────────────────────┐        │
   │   widen_radius      │ ───────┘
   │   (×2.5, +1 attempt)│
   └─────────────────────┘
```

## Justificação das decisões condicionais

**`needs_geo`**: Se a pergunta é "quem foi o arquiteto do Teatro Aveirense?" é metadata, não geo. O agente deteta e curto-circuita.

**`< 3 hits` ⇒ `widen_radius`**: 3 é o tamanho mínimo aceitável de uma recomendação. Em vez de devolver "não encontrei", tenta alargar.

**`knn_attempts ≥ 3` ⇒ desistir**: Após 2→5→12.5km, se ainda não há resultados, a área é mesmo pobre. Resposta graciosa em vez de loop infinito.

## Implementação resumida

```python
def should_widen(state):
    if len(state["candidates_after_knn"]) >= 3:
        return "answer"
    if state.get("knn_attempts", 0) >= 3:
        return "graceful"
    return "widen"

g.add_conditional_edges("vector_search", should_widen, {
    "widen": "widen_radius",
    "answer": "re_rank",
    "graceful": "generate",
})
g.add_edge("widen_radius", "geo_filter")  # cycle
```

## Custo cognitivo (LLM calls por turno)

| Turno típico | Calls | Notas |
|---|---|---|
| `classify_intent` | 1 | Pequeno, structured output |
| `generate` | 1 | A grande |
| **Total** | **2** | + N retrievals (O(ms)) |

Pré-computar embeddings dos POIs (offline) é o que torna o turno barato. Ver [[../02-Conceitos-Base/Embeddings|embeddings]].
