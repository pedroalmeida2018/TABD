---
title: Riscos e mitigações
type: operacoes
---

# Riscos e mitigações

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|
| R-1 | Dataset OSM tem POIs com descrição vazia | Alta | Médio (KNN fica fraco) | Backfill leve com LLM a partir das tags; manter flag `desc_synth=true` |
| R-2 | Embedder local lento em CPU | Média | Médio | Pré-computar offline; usar `batch_size` razoável; documentar GPU opcional |
| R-3 | Redis OOM com >100k POIs | Baixa (escala-piloto) | Alto | Limitar área-piloto; vetores `float16` em vez de `float32` (dobra capacidade) |
| R-4 | LLM local não suporta function-calling estável | Média | Médio | Fallback para JSON parsing manual; teste em 2-3 modelos antes da demo |
| R-5 | Latência da API de embeddings (se OpenAI) faz UI travar | Média | Alto | Manter embedder local como **default**; API só na ingestão batch |
| R-6 | `ST_DWithin` lento sem índice | Baixa (sempre criamos) | Crítico | CI verifica `pg_stat` indica uso de GiST |
| R-7 | Sessões Redis perdem-se em crash | Média | Baixo | AOF `appendfsync everysec`; `chat_history` é a verdade definitiva |
| R-8 | Drift de modelo (resposta muda entre demos) | Média | Médio | Pinning explícito da versão; em Ollama: `model:tag@digest` |
| R-9 | Privacidade — coords do utilizador no Redis | Média | Médio | TTL agressivo na `last_location`; nunca enviar à API LLM |
| R-10 | Internet falha no dia da demo | Média | Alto | Demo final corre **100% local** (Ollama + dados pré-carregados) |
| R-11 | Eventos com janelas que cruzam meia-noite (fuso) | Média | Baixo | Sempre `tstzrange` com TZ; testes com Lisboa/UTC |
| R-12 | OSM Overpass rate-limits | Alta | Baixo | Cache local em ficheiro; respeitar `Accept-Encoding`; correr fora de horas |

## Pontos de atenção do enunciado

O enunciado fala de **"manter ciclos de raciocínio"** — risco implícito é o agente entrar em loop. Mitigação: contador `knn_attempts` no estado, hard-limit em 3 tentativas (ver [[../06-Agente-LangGraph/Ciclo-de-Raciocinio|ciclo]]).
