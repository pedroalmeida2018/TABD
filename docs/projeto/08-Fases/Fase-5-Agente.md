---
title: Fase 5 — Agente conversacional com LangGraph
type: fase
fase: 5
---

# Fase 5 — Agente conversacional

**Duração estimada**: 2 semanas
**Requisitos cobertos**: M-07, M-08, M-09, S-01, S-04, S-06

## Objetivo

Pôr o agente LangGraph a conversar, com Hybrid Search como ferramenta e memória curta.

## Tarefas

1. Definir `AgentState` (TypedDict) — ver [[../06-Agente-LangGraph/Estado|estado]].
2. Implementar nós:
   - `classify_intent` (LLM com structured output).
   - `resolve_geo`.
   - `geo_filter` → reaproveita Fase 4.
   - `vector_search`.
   - `widen_radius` + ciclo (S-01).
   - `re_rank` (S-06).
   - `generate`.
   - `persist_turn`.
3. Integrar `RedisSaver` para checkpointing.
4. View Django `/chat` com **streaming SSE**.
5. Template HTMX (`hx-sse` ou `EventSource` cru) que mostra tokens à medida que chegam.
6. **Switch LLM** via `LLM_PROVIDER` (S-04).
7. **Memória curta** em Redis JSON sincronizada com o checkpoint LangGraph.

## Validação manual (guião de demo)

1. Login → mapa centrado em Aveiro.
2. *"Sugere-me um café para trabalhar."* → 3 sugestões com Wi-Fi.
3. *"Algo mais sossegado?"* → mesma localização, novo filtro semântico.
4. *"E perto da estação?"* → mudança de localização **sem perder o contexto**.
5. *"Vou ler — algum jardim por perto?"* → o agente considera sentido semântico de "ler".

## Definition of done

- Demo guionada funciona com Ollama local.
- O grafo desenhado em mermaid está no relatório.
- Logs mostram quando o `widen_radius` foi acionado.
