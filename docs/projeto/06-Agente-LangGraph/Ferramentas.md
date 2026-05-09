---
title: Ferramentas (Tools) do agente
type: agente
---

# Ferramentas do agente

Cada nó do grafo pode invocar zero ou mais **tools**. Listadas por ordem de uso típico.

## `classify_intent(message: str) -> Intent`
Classifica a pergunta. Implementação: prompt few-shot + `with_structured_output(IntentSchema)`.
- Output: `{intent, needs_geo, categories, time_window?}`

## `resolve_geo(message, user_profile) -> Location`
Decide a localização.
- Preferência: input explícito > home > geocoding.
- Geocoder: Nominatim (OSM) com cache em Redis (`geo:cache:{texto_norm}`).

## `geo_filter(location, radius_km, categories) -> list[int]`
Faz **uma de duas** consultas:
- Redis primeiro: `GEOSEARCH poi:geo BYRADIUS ...`.
- Postgres: `SELECT id FROM poi WHERE ST_DWithin(...)`.

Retorna até 200 IDs. **Esta é a primeira fase do Hybrid Search.**

## `vector_search(query, candidate_ids, k=5) -> list[POI]`
Embed da query + KNN no `poi_idx` filtrado pelos `candidate_ids`.

## `widen_radius(state) -> state`
Aumenta `radius_km` (× 2.5) e marca `knn_attempts += 1`. Se `knn_attempts ≥ 3`, sinaliza falha.

## `re_rank(candidates, user_prefs) -> list[POI]`
- Boost a categorias preferidas, penalização a categorias evitadas.
- Re-rank simples: `score' = score - λ·dist_norm + μ·pref_bonus`.

## `fetch_events(poi_ids, when=now()) -> list[Event]`
Lê eventos ativos para os POIs candidatos. Postgres com `tstzrange @>`.

## `generate(state) -> str`
LLM com prompt template:
> "Faz 3 sugestões personalizadas, em PT-PT, com 1 linha cada, citando o porquê (preferência do utilizador / proximidade / evento ativo)."

## `persist_turn(state)`
- `JSON.ARRAPPEND` no Redis.
- `INSERT INTO chat_history`.
- Se a resposta gerou um sinal forte (utilizador clicou num POI), atualiza `user_profile.preferences` (best-effort).

## Convenção de erros

Cada tool devolve um campo `tool_error` no estado em vez de levantar exceção. O grafo decide o caminho a partir daí (e.g. `generate` cai num modo *graceful*: "não consegui aceder à BD vetorial, mas aqui vão sugestões por proximidade").

Ver [[Ciclo-de-Raciocinio|ciclo de raciocínio completo]].
