---
title: Geo-Librarian — Índice
type: index
---

# Geo-Librarian — O Agente de Conhecimento Geoespacial

> Projeto da UC **Tópicos Avançados de Bases de Dados** (TABD), ESTGA / Universidade de Aveiro — ano letivo 2025/2026.

Este vault está organizado para ser consumido como um cofre Obsidian: as ligações `[[...]]` resolvem-se entre ficheiros do diretório `docs/projeto/`. As referências às aulas em `docs/tabd/` são feitas por caminho relativo.

## 0. Visão
- [[01-Visao/Tema|Tema do projeto]]
- [[01-Visao/Pensamento-Inicial|Pensamento inicial e racional]]
- [[01-Visao/Objetivos-Academicos|Objetivos académicos (mapeamento à UC)]]

## 1. Conceitos-base
- [[02-Conceitos-Base/Glossario|Glossário]]
- [[02-Conceitos-Base/NoSQL-vs-Relacional|NoSQL vs Relacional (polyglot persistence)]]
- [[02-Conceitos-Base/Busca-Hibrida|Busca Híbrida (Hybrid Search)]]
- [[02-Conceitos-Base/RAG-vs-Agente|RAG linear vs Agente com estado]]
- [[02-Conceitos-Base/Embeddings|Embeddings e pesquisa vetorial]]

## 2. Arquitetura
- [[03-Arquitetura/Visao-Geral|Visão geral por camadas]]
- [[03-Arquitetura/Componentes|Componentes e responsabilidades]]
- [[03-Arquitetura/Fluxo-de-Dados|Fluxo de dados — pergunta → resposta]]

## 3. Stack tecnológica
- [[04-Stack-Tecnologica/Django|Django (motor central, auth)]]
- [[04-Stack-Tecnologica/PostgreSQL-PostGIS|PostgreSQL + PostGIS (fonte da verdade)]]
- [[04-Stack-Tecnologica/Redis-Stack|Redis Stack (vector + geo + docs)]]
- [[04-Stack-Tecnologica/LangChain-vs-LangGraph|LangChain vs LangGraph]]
- [[04-Stack-Tecnologica/LLM-Local-vs-API|LLM local vs API (Ollama, OpenAI, Anthropic)]]

## 4. Modelo de dados
- [[05-Modelo-de-Dados/PostGIS-Schema|Esquema relacional + geoespacial (PostGIS)]]
- [[05-Modelo-de-Dados/Redis-Vector-Index|Índice vetorial no Redis]]
- [[05-Modelo-de-Dados/Redis-Geo-Index|Índice geoespacial no Redis]]
- [[05-Modelo-de-Dados/Redis-Sessao|Documentos de sessão (memória curta)]]

## 5. Agente
- [[06-Agente-LangGraph/Estado|Estado do agente]]
- [[06-Agente-LangGraph/Ferramentas|Ferramentas (tools) do agente]]
- [[06-Agente-LangGraph/Ciclo-de-Raciocinio|Ciclo de raciocínio + Hybrid Search]]
- [[06-Agente-LangGraph/Memorias|Memória curta e longa]]

## 6. Requisitos
- [[07-Requisitos/MoSCoW|Requisitos MoSCoW (overview)]]
- [[07-Requisitos/Must-Have|Must]]
- [[07-Requisitos/Should-Have|Should]]
- [[07-Requisitos/Could-Have|Could]]
- [[07-Requisitos/Wont-Have|Won't (desta entrega)]]
- [[07-Requisitos/Nao-Funcionais|Requisitos não funcionais]]

## 7. Fases (ordenadas)
- [[08-Fases/Fase-1-Setup|Fase 1 — Setup e infraestrutura]]
- [[08-Fases/Fase-2-Modelo-Geoespacial|Fase 2 — Modelo geoespacial em PostGIS]]
- [[08-Fases/Fase-3-Ingestao|Fase 3 — Ingestão e enriquecimento de POIs]]
- [[08-Fases/Fase-4-Busca-Hibrida|Fase 4 — Busca híbrida (Redis + PostGIS)]]
- [[08-Fases/Fase-5-Agente|Fase 5 — Agente conversacional com LangGraph]]
- [[08-Fases/Fase-6-Auth-Personalizacao|Fase 6 — Auth Django + personalização]]
- [[08-Fases/Fase-7-Avaliacao|Fase 7 — Avaliação, demo e relatório]]

## 8. Operações
- [[09-Operacoes/Riscos-Mitigacoes|Riscos e mitigações]]
- [[09-Operacoes/Setup-Local|Setup local (docker compose)]]

## 9. Referências
- [[10-Referencias/Aulas-TABD|Mapeamento aulas → componentes]]
- [[10-Referencias/Bibliografia|Bibliografia]]
