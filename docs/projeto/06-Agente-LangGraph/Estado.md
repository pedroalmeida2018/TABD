---
title: Estado do Agente
type: agente
---

# Estado do agente

O estado é um `TypedDict` que viaja entre nós. Mantém-se **plano** (sem aninhamento profundo) para facilitar serialização do checkpoint.

```python
from typing import TypedDict, Literal, NotRequired

class AgentState(TypedDict, total=False):
    # Identidade
    user_id: int
    session_id: str
    thread_id: str

    # Input cru
    message: str
    location: NotRequired[tuple[float, float]]   # (lon, lat)

    # Inferido pelo agente
    intent: Literal["recommend_poi", "recommend_event",
                    "ask_metadata", "smalltalk", "unknown"]
    needs_geo: bool
    radius_km: float                              # default 2.0
    categories: list[str]                         # filtros de tag/categoria
    time_window: NotRequired[tuple[str, str]]     # ISO; eventos

    # Recolhido
    user_prefs: dict
    candidates: list[dict]                        # [{id, name, category, distance, score}]
    candidates_geo_only: list[int]                # ids do filtro geo
    candidates_after_knn: list[dict]
    knn_attempts: int                             # nº de tentativas widen

    # Saída
    answer: str
    citations: list[int]                          # ids dos POIs referenciados
```

## Política de mutação

Cada nó devolve um **dicionário parcial** que é *merged* no estado anterior — não muta no lugar. LangGraph faz a fusão.

```python
def classify_intent(state: AgentState) -> AgentState:
    out = llm_with_tools.invoke(state["message"])
    return {"intent": out.intent, "needs_geo": out.needs_geo,
            "categories": out.categories, "radius_km": 2.0}
```

## Defaults & validação

- `radius_km` começa em **2.0**; pode crescer 2 → 5 → 10 → 20 (3 tentativas) antes de desistir.
- `categories` vazio = não filtra por categoria.
- Se `location` não vier, o nó `resolve_geo` tenta:
  1. `home_location` em `user_profile`.
  2. Geocoding do que vier no texto ("perto da Reitoria").
  3. Fallback: centro da cidade declarada (Aveiro).

## Persistência do estado

| Onde | O quê | Quando |
|---|---|---|
| LangGraph `RedisSaver` (DB 2) | Snapshot binário do grafo | Automático após cada nó |
| `JSON.SET sess:{user_id}` (DB 0) | Vista legível para a app | Após `persist_turn` |
| `chat_history` (Postgres) | Auditoria permanente | Após `persist_turn` |
