---
title: Glossário
type: conceito
---

# Glossário

| Termo | Definição operacional no projeto |
|---|---|
| **POI** | Point of Interest. Entidade com coordenadas, nome, descrição, categoria, tags. Granularidade: edifício/serviço/atividade. |
| **Evento cultural** | POI com janela temporal (`tstzrange`) — concerto, exposição, feira. |
| **SRID 4326** | WGS84, lat/lon — sistema usado para input/output. Ver `ST_SetSRID(..., 4326)` em [[../../tabd/Aula 06 (postgis).pdf|Aula 6]]. |
| **SRID 3857** | Pseudo-Mercator, usado para tiling/visualização (Leaflet). Conversão por `ST_Transform`. |
| **Embedding** | Vetor denso (e.g. 768 ou 1024 dim) que representa o significado de uma descrição. Usado para [[../05-Modelo-de-Dados/Redis-Vector-Index|pesquisa vetorial]]. |
| **HNSW / FLAT** | Algoritmos de índice ANN no Redis Stack — HNSW para escala, FLAT para precisão exata em datasets pequenos. |
| **Hybrid Search** | Combinação de filtro estruturado (geográfico, categoria) + pesquisa vetorial. Ver [[Busca-Hibrida]]. |
| **Agente** | Componente LangGraph que recebe pergunta, decide ferramentas, mantém estado, devolve resposta. |
| **Estado** | Dicionário tipado que viaja entre nós do grafo: `{user_id, location, intent, candidates, answer, ...}`. |
| **RAG** | Retrieval-Augmented Generation. Aqui usamos uma variante com agência ([[RAG-vs-Agente]]). |
| **Polyglot persistence** | Usar múltiplos motores de BD, cada um na sua zona de conforto. Termo da Aula 1. |
| **CAP** | Consistency / Availability / Partition tolerance. Postgres ≈ CP, Redis ≈ AP. Aula 1. |
| **BASE** | Basically Available, Soft state, Eventual consistency. Filosofia NoSQL. Aula 1. |
| **ST_DWithin** | Função PostGIS que devolve `TRUE` se duas geometrias estão a ≤ distância dada — primeira porta da Hybrid Search. Ver `docs/tabd/Aula 07 (postgis, associações espaciais).pdf`. |
| **GEOSEARCH** | Comando Redis que devolve membros de um geo-set dentro de um raio. Substituto rápido (RAM) para `ST_DWithin`. |
