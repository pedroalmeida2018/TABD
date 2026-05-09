---
title: Requisitos — Could Have
type: requisitos
---

# Could Have (C-01 … C-06)

### C-01 · Rotas pedonais (pgrouting)
**Descrição**: A partir das sugestões, gerar uma rota a pé que visite os top-3 POIs.
**Aula**: Aula 5 + `Ficha pratica - pgrouting.pdf`.
**Aceitação**: GeoJSON da rota renderizado no mapa; tempo estimado.

### C-02 · Grafo de relações (Neo4j ou similar)
**Descrição**: Modelar `(:User)-[:VISITED]->(:POI)`, `(:POI)-[:HOSTS]->(:Event)`, `(:POI)-[:NEAR]->(:POI)`. Usar para recomendações tipo "amigos de amigos".
**Aula**: Aula 7 (slides) — bases de dados em grafos.
**Aceitação**: Pelo menos uma sugestão derivada de "POIs visitados por utilizadores semelhantes a ti".

### C-03 · Explicabilidade
**Descrição**: Cada sugestão acompanhada de tags-justificação: `["proximidade","tag:wifi","preferência"]`.
**Aceitação**: Botão "porquê?" exibe estas tags + score numérico.

### C-04 · Importação contínua
**Descrição**: Job agendado que sincroniza Overpass diariamente.
**Aceitação**: Métrica de POIs novos/dia visível em admin.

### C-05 · Suporte multilingue
**Descrição**: Embedder multilingual (já é) + prompts em PT-PT/EN com auto-deteção.
**Aceitação**: Mesma demo a correr em PT e EN.

### C-06 · Comparação `pgvector` vs Redis HNSW
**Descrição**: Refazer o Vector Index também em Postgres (`pgvector`) e medir trade-offs.
**Aceitação**: Tabela no relatório com latência, RAM e simplicidade operacional.
