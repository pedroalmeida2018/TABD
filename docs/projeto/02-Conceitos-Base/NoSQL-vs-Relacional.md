---
title: NoSQL vs Relacional
type: conceito
---

# NoSQL vs Relacional — porquê os dois

## A divisão de trabalho

```
┌─────────────────────────┐        ┌─────────────────────────┐
│   PostgreSQL + PostGIS  │        │      Redis Stack        │
│  (ACID, "fonte da       │  ←→    │  (BASE, alto desempenho)│
│   verdade")             │        │                         │
├─────────────────────────┤        ├─────────────────────────┤
│ • POIs (catálogo)       │        │ • Cache de POIs quentes │
│ • Polígonos de zonas    │        │ • Vector index          │
│ • Eventos culturais     │        │ • Geo index             │
│ • Utilizadores Django   │        │ • Sessão / chat history │
│ • Histórico permanente  │        │ • Top-N recomendações   │
└─────────────────────────┘        └─────────────────────────┘
```

## Mapeamento ACID vs BASE no projeto

| Camada | Garantias | Quando |
|---|---|---|
| **Postgres/PostGIS** | ACID — transação, consistência forte | Inserção/edição de POIs, criação de utilizador, registo permanente do feedback do utilizador. |
| **Redis** | BASE — eventual consistency, RAM-first | Recomendações por turno, índice vetorial recalculado em background, cache do perfil do utilizador. |

Justificação: a *"verdade"* sobre um POI ("o museu existe e está aqui") é ACID — não pode haver fantasmas. Já o índice vetorial é uma **derivada** da descrição: pode ser recalculado, é tolerável a estar 1s desatualizado depois de uma escrita. Isso é exatamente a definição de *eventual consistency* da Aula 1.

## Teorema CAP no nosso desenho

- **Postgres** privilegia **C** sobre **A**: se a rede falhar entre o app e a BD, a aplicação espera (ou erra) — não inventa POIs.
- **Redis** privilegia **A** sobre **C**: serve uma cópia "boa o suficiente" e reconcilia depois. Para sugestões em tempo real isto é a escolha certa.

> *"Quanto mais fiável for a sua rede, menor será a probabilidade de pensar em CAP"* — Aula 1, slide do CAP. Em desenvolvimento local não vamos sentir isto; em produção pode ser determinante.

## Polyglot persistence 

Nas aulas de NoSQL é falado explicitamente de **camadas com múltiplos modelos de dados** ("polyglot persistence"). É essa a tese da arquitetura: não substituir o relacional, **complementá-lo**.

Ligações: [[../03-Arquitetura/Visao-Geral|Visão geral]] · [[../04-Stack-Tecnologica/PostgreSQL-PostGIS|PostgreSQL+PostGIS]] · [[../04-Stack-Tecnologica/Redis-Stack|Redis Stack]]
