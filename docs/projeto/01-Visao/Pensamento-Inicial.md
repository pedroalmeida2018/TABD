---
title: Pensamento Inicial
type: visao
---

# Pensamento inicial

## Ponto de partida 

- **LangChain** para orquestração de prompts e ferramentas.
- **Modelos locais** (e.g. Ollama com Llama/Mistral/Qwen) e **APIs** (OpenAI, Anthropic).

Esse capital vai ser reutilizado, mas com uma evolução importante: **LangChain por si só faz pipelines lineares**; o que esta UC pede — bases de dados heterogéneas, decisões dinâmicas — encaixa melhor num **grafo de raciocínio**, ou seja, [[../04-Stack-Tecnologica/LangChain-vs-LangGraph|LangGraph]].

## Por que não basta um RAG comum?

Um RAG textual responde a "o que é X?" recuperando passagens de um corpus. Aqui, a pergunta canónica não é textual — é **espacial e contextual**:

> *"Sugere-me algo sossegado para ler **perto de mim**, sabendo que **gosto de jardins**."*

Recuperar texto não chega: precisamos de
1. **Filtrar geograficamente** — descartar tudo o que não está num raio razoável.
2. **Compreender o pedido** — "sossegado" é um vetor semântico, não uma palavra-chave.
3. **Personalizar** — recordar a sessão anterior.
4. **Decidir dinamicamente** — se o raio inicial não devolveu nada, alargar; se devolveu de mais, apertar.

Estas quatro coisas são, respetivamente, geo-index, vector-index, document store, e *control flow* — exatamente o que justifica a stack escolhida.

## Decisões guiadas por trade-offs

| Decisão             | Alternativas                                 | Escolha                             | Porquê                                                                                                                    |
| ------------------- | -------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Camada de "verdade" | MongoDB,  Postgres                           | **Postgres + PostGIS**              | A UC investe em PostGIS precisão geométrica e tipos espaciais nativos. ACID na escrita de POIs.                           |
| Camada rápida       | Memcached, Elasticsearch, Mongo+Atlas Vector | **Redis Stack**                     | Cumpre **3 papéis num módulo** (vector, geo, docs/JSON) — exemplo perfeito de polyglot persistence dentro do mesmo motor. |
| Backend web         | FastAPI, Flask, Express                      | **Django**                          | Pede-se auth + lógica de negócio; Django dá-nos `auth`, ORM, sessões, CSRF "out of the box" sem reinventar.               |
| Orquestração IA     | LangChain                                    | **LangGraph**                       | Estado persistente entre turnos, nós condicionais, ciclos.                                                                |
| LLM                 | API vs local                                 | **Ambos, configurável**             | API (latência baixa, qualidade) para dev/demo; local (Ollama) para reprodutibilidade na entrega e privacidade.            |
| Embeddings          | OpenAI, BGE                                  | **multilingual-e5 ou bge-m3** local | Descrições de POIs em PT; modelo open-source corre em CPU/GPU pequeno e evita custo recorrente.                           |

## A "ideia académica" em uma frase

> Mostrar que a **filtragem geoespacial** *antes* da **pesquisa vetorial** (Hybrid Search) reduz drasticamente o espaço de busca, sendo simultaneamente mais rápida e mais relevante do que cada uma das técnicas isoladamente — e que um **agente com estado** consegue tomar essa decisão sem o utilizador a explicitar.

Esta é a tese a defender. Tudo o que se segue (modelo de dados, fases, MoSCoW) é instrumental a este fim.

Ver [[../03-Arquitetura/Visao-Geral|Visão geral da arquitetura]] e [[../02-Conceitos-Base/Busca-Hibrida|Busca Híbrida]].
