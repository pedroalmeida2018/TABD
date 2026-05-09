---
title: Fase 6 — Auth Django + personalização
type: fase
fase: 6
---

# Fase 6 — Auth e personalização

**Duração estimada**: 1 semana
**Requisitos cobertos**: M-05, M-10, M-11

## Objetivo

Memória **longa** a funcionar — o agente lembra-se entre sessões.

## Tarefas

1. Modelo `UserProfile` com `preferences JSONB` e `home_location`.
2. Middleware que, no `request.user`, garante existência de `UserProfile`.
3. Pipeline de atualização de preferências:
   - Sinais explícitos no chat ("adoro X") → captura via LLM tool `update_preferences`.
   - Cliques em sugestões → +1 ao contador.
4. Job `daily_aggregate.py` que percorre `chat_history` da última semana e ajusta `preferences`.
5. No `re_rank`, ler `user_profile.preferences` do Postgres e cachear em Redis (`user:{id}:prefs`, TTL 1h).
6. Página `/me` com edição manual das preferências (transparência).

## Demo de continuidade

> Sessão 1: *"Sou vegetariano, gosto de jardins."* → a frase é capturada.
> Sessão 2 (logout/login): *"Onde almoçar perto?"* → restaurantes vegetarianos sobem; jardins não interessam para almoço, ficam.

## Definition of done

- Logout/login mantém preferências.
- Página `/me` mostra `likes`/`avoid` e permite editar.
- Job nightly corre sem falhar.
