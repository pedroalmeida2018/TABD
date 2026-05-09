---
title: RAG linear vs Agente com estado
type: conceito
---

# RAG linear vs Agente com estado

## RAG linear (LangChain "vanilla")

```
pergunta ─▶ embed ─▶ retrieve top-K ─▶ prompt ─▶ LLM ─▶ resposta
```

Limitações para o nosso caso:
- **Sem decisões condicionais** — não decide alargar o raio se não houver candidatos.
- **Sem memória entre turnos** — não recorda que o utilizador prefere museus.
- **Sem múltiplas ferramentas** — só sabe ir buscar texto.
- **Sem ciclos** — não pode tentar duas estratégias.

## Agente LangGraph

```
                          ┌──────────────────────┐
                          │   START (nó inicial) │
                          └──────────┬───────────┘
                                     ▼
                            ┌──────────────────┐
            ┌──────────────▶│  classify_intent │
            │               └────────┬─────────┘
            │                        │
            │            ┌───────────┴────────────┐
            │            ▼                        ▼
            │   ┌──────────────┐         ┌──────────────────┐
            │   │ resolve_geo  │         │  retrieve_user   │
            │   └──────┬───────┘         │   preferences    │
            │          │                 └─────────┬────────┘
            │          ▼                           │
            │  ┌─────────────────┐                 │
            │  │ hybrid_search   │◀────────────────┘
            │  └────────┬────────┘
            │           │
            │   poucos  │   suficientes
            └───sim─────┤────────┐
                        │        ▼
                        │  ┌────────────────┐
                        │  │   re_rank +    │
                        │  │   personalize  │
                        │  └────────┬───────┘
                        │           ▼
                        │   ┌──────────────┐
                        │   │  generate    │
                        │   └──────┬───────┘
                        │          ▼
                        │   ┌──────────────┐
                        │   │ persist_turn │ (Redis sessão + Postgres)
                        │   └──────┬───────┘
                        │          ▼
                        │        END
                        ▼
                ┌──────────────┐
                │ widen_radius │ ── volta para hybrid_search
                └──────────────┘
```

O grafo permite:
- **Ciclos** (`hybrid_search → widen_radius → hybrid_search`) — algo que LangChain "linear" não suporta.
- **Estado partilhado** — `state["candidates"]`, `state["user_id"]`, `state["radius"]` viajam entre nós.
- **Checkpointing** — o `MemorySaver` (in-process) ou `RedisSaver` guarda o estado entre turnos.

## Quando ainda usamos LangChain

LangGraph **assenta** em LangChain (mesmas abstrações de `Runnable`, `Tool`, prompts). Continuamos a usar:
- Os **componentes** (`ChatOpenAI`, `Ollama`, `HuggingFaceEmbeddings`).
- Os **prompt templates**.
- Os **tools** decorados com `@tool`.

LangGraph é o "sistema nervoso" — LangChain os "músculos". Ver [[../04-Stack-Tecnologica/LangChain-vs-LangGraph|comparação detalhada]].
