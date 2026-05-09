---
title: LangChain vs LangGraph
type: stack
---

# LangChain vs LangGraph — o que reaproveitamos

A turma já trabalhou com **LangChain** com modelos locais (Ollama) e API. Este projeto **estende** esse conhecimento — não o substitui.

## A relação

```
            ┌────────────────────────────────────────┐
            │              LangGraph                 │
            │   (grafo de execução com estado)       │
            ├────────────────────────────────────────┤
            │  StateGraph │ MemorySaver │ CompiledGraph │
            └────────┬───────────────────────────────┘
                     │  usa
            ┌────────▼─────────────────────────────────┐
            │              LangChain                   │
            │  Runnables · Tools · ChatModels · Prompts│
            │  ChatOpenAI · ChatOllama · Embeddings    │
            └──────────────────────────────────────────┘
```

LangGraph **assenta em** LangChain. Tudo o que aprendemos antes (`PromptTemplate`, `@tool`, `ChatOllama`) continua a ser usado — só o "controlo de fluxo" muda.

## O que LangChain por si só não dá ao projeto

| Necessidade do Geo-Librarian | Tem em LangChain? | Tem em LangGraph? |
|---|---|---|
| Estado tipado entre passos | Limitado (memory classes) | **Sim** (TypedDict) |
| Ciclos (alargar raio e tentar de novo) | Não (chains são DAG) | **Sim** (edges condicionais) |
| Checkpointing por `thread_id` | Não nativo | **Sim** (`MemorySaver`, `RedisSaver`) |
| Streaming intermédio nó-a-nó | Parcial | **Sim** (`graph.stream`) |
| Visualizar o grafo | Não | **Sim** (`graph.get_graph().draw_*`) |

## Esqueleto típico do agente

```python
from typing import TypedDict
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.redis import RedisSaver
from langchain_core.tools import tool

class AgentState(TypedDict, total=False):
    user_id: int
    message: str
    location: tuple[float, float] | None
    radius_km: float
    intent: dict
    candidates: list[dict]
    answer: str

@tool
def hybrid_search(state: AgentState) -> AgentState: ...
@tool
def widen_radius(state: AgentState) -> AgentState: ...

g = StateGraph(AgentState)
g.add_node("classify_intent", classify_intent_node)
g.add_node("hybrid_search", hybrid_search)
g.add_node("widen_radius", widen_radius)
g.add_node("generate", generate_node)

g.set_entry_point("classify_intent")
g.add_edge("classify_intent", "hybrid_search")
g.add_conditional_edges("hybrid_search",
    lambda s: "widen" if len(s["candidates"]) < 3 else "answer",
    {"widen": "widen_radius", "answer": "generate"})
g.add_edge("widen_radius", "hybrid_search")
g.add_edge("generate", END)

graph = g.compile(checkpointer=RedisSaver.from_url("redis://redis:6379/2"))
```

## Reaproveitamento concreto da experiência prévia

| Trabalho anterior | Reuso aqui |
|---|---|
| Prompt templates testados em PT | Idem para o `generate` |
| Wrapper Ollama local | Modo "demo offline" do agente |
| Wrapper API (OpenAI/Anthropic) | Modo "demo online" |
| Tools com `@tool` | Continuam — apenas registamos no grafo em vez de no `AgentExecutor` |

Ver [[LLM-Local-vs-API|LLM local vs API]] para a estratégia de switching.
