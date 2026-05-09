---
title: Redis — Sessões e memória curta
type: dados
---

# Redis — Sessões (RedisJSON)

A **memória de curto prazo** do agente vive em Redis como documentos JSON, indexados por `session_id` (que vem da sessão Django) e `user_id`.

## Esquema do documento

```json
{
  "user_id": 7,
  "session_id": "abc123...",
  "started_at": "2026-05-09T14:00:00Z",
  "last_location": [-8.6538, 40.6405],
  "last_radius_km": 2,
  "messages": [
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "...",
     "candidates": [42, 91, 113]}
  ],
  "scratch": {
    "last_intent": "reading_quiet_spot",
    "last_categories": ["biblioteca","cafe","jardim"]
  }
}
```

## Comandos

```
JSON.SET sess:abc123 $ '{"messages":[], ...}'
JSON.ARRAPPEND sess:abc123 $.messages '{"role":"user","content":"..."}'
JSON.GET sess:abc123 $.messages[-5:]
EXPIRE sess:abc123 86400          # TTL 24h
```

TTL alivia memória — sessões antigas caducam e quem precisar de histórico longo lê do Postgres (`chat_history`).

## Memória longa vs curta

| | Curta (Redis JSON) | Longa (Postgres `chat_history` + `user_profile.preferences`) |
|---|---|---|
| O quê | Últimos N turnos, scratch | Resumos, padrões, preferências consolidadas |
| Latência | <1 ms | 10-50 ms |
| Vida útil | TTL 24h | Permanente |
| Atualização | Cada turno | Job nightly: agregar `chat_history` → `preferences` |

Ver [[../06-Agente-LangGraph/Memorias|memórias do agente]].

## Checkpointing do LangGraph

LangGraph oferece `RedisSaver` (no `langgraph.checkpoint.redis`). Isto guarda o **estado do grafo** entre invocações com o mesmo `thread_id`. Mantemos *além disto* o JSON acima — porque o JSON é **legível pela aplicação** (admin, debug), enquanto o checkpoint é binário interno do LangGraph.

```python
graph = builder.compile(checkpointer=RedisSaver.from_url("redis://redis:6379/2"))
graph.invoke(input_state,
             config={"configurable": {"thread_id": session_id}})
```
