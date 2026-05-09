---
title: Memórias do agente
type: agente
---

# Memórias — curta e longa

## Curta — viva enquanto a sessão dura

- **Onde**: Redis JSON (`sess:{user_id}`) + checkpoint LangGraph (`langgraph_ckpt:{thread_id}`).
- **Conteúdo**: últimos N=20 turnos, scratch (intenção atual, raio atual, categorias).
- **TTL**: 24h.

## Longa — atravessa sessões

- **Onde**: Postgres (`user_profile.preferences` JSONB; `chat_history` para auditoria).
- **Conteúdo**: padrões consolidados — "gosta de jardins, evita centros comerciais, costuma andar a pé".

## Atualização da memória longa

Não atualizamos preferências em **todo** o turno (ruído). Política:

1. **Sinais explícitos** — se o utilizador disser "adoro/odeio X", capturamos diretamente.
2. **Sinais implícitos** — se clicar num POI sugerido, +1 ao contador da categoria.
3. **Job nightly** — varre `chat_history` das últimas 24h, agrega contadores e atualiza `preferences`.

## Estrutura típica de `preferences`

```json
{
  "likes":   {"jardim": 5, "biblioteca": 3, "café_com_wifi": 4},
  "avoid":   {"centro_comercial": 3, "fast_food": 2},
  "habits":  {"prefer_walking": true, "max_radius_km": 3},
  "language": "pt-PT"
}
```

## Como o agente *usa* esta memória

No nó `re_rank`:
```python
def re_rank(state):
    prefs = state["user_prefs"]
    out = []
    for c in state["candidates_after_knn"]:
        bonus = sum(prefs["likes"].get(t, 0) for t in c["tags"]) * 0.05
        penalty = sum(prefs["avoid"].get(t, 0) for t in c["tags"]) * 0.10
        c["final"] = c["score"] - bonus + penalty
        out.append(c)
    return {"candidates_after_knn": sorted(out, key=lambda x: x["final"])}
```

## Mostrar a continuidade na demo

Mensagem 1 (sessão A): *"Sugere-me um café para trabalhar"* → utilizador escolhe um café com Wi-Fi.
Mensagem 2 (sessão B, dias depois): *"Onde almoçar perto?"* → o agente lembra-se que valoriza "Wi-Fi" e prioriza restaurantes com essa tag, **sem o utilizador pedir**.

Esta é a frase do enunciado: *"capaz de recordar que o utilizador preferiu museus de arte na sessão anterior"*. O mecanismo concreto é a memória longa.
