---
title: Requisitos — Should Have
type: requisitos
---

# Should Have (S-01 … S-07)

### S-01 · Ciclo `widen_radius`
**Descrição**: Se `len(candidatos) < 3`, alargar raio (×2.5) até 3 tentativas.
**Aceitação**: Query num sítio remoto demonstra que o agente alarga em vez de "não tenho resposta".

### S-02 · Eventos com `tstzrange`
**Descrição**: Tabela `event` com janela temporal e exclusão de sobreposição (`EXCLUDE GIST`).
**Aceitação**: Inserir dois eventos sobrepostos no mesmo POI falha com erro de constraint.

### S-03 · Mapa Leaflet
**Descrição**: Página com mapa OSM, pinos dos POIs sugeridos, polígonos das zonas (`ST_AsGeoJSON`).
**Aceitação**: Carregar o mapa centra automaticamente nos resultados.

### S-04 · Suporte a >1 LLM
**Descrição**: Variável `LLM_PROVIDER` faz switch sem alterar código de aplicação.
**Aceitação**: Mesma query corre em `ollama` e `openai`; relatório compara.

### S-05 · Benchmark Hybrid vs Vetorial puro
**Descrição**: Bateria de 20 queries; mede latência e Precision@5 com e sem geo-filter.
**Aceitação**: Tabela no relatório com **redução de latência ≥5×** e Precision@5 igual ou superior. Justificado pela Aula 1 (escalabilidade linear).

### S-06 · Re-rank por preferências
**Descrição**: Score final combina similaridade vetorial + bónus/penalização por categorias.
**Aceitação**: Mesma query produz ordens diferentes para utilizadores com perfis diferentes.

### S-07 · Geocoding com cache
**Descrição**: Resolução de "perto da Reitoria da UA" via Nominatim; cache em `geo:cache:{texto}` com TTL 7d.
**Aceitação**: Hit-rate ≥80% em queries repetidas durante a demo.
