---
title: Fase 7 — Avaliação, demo e relatório
type: fase
fase: 7
---

# Fase 7 — Avaliação, demo e relatório

**Duração estimada**: 1 semana
**Requisitos cobertos**: M-13, NF-09, NF-10

## Objetivo

Empacotar tudo num formato que um avaliador absorva em <30 minutos.

## Entregáveis

1. **Relatório PDF (≤15 páginas)**:
   - Capa + autores.
   - Tese (1 parágrafo).
   - Diagrama de arquitetura.
   - Justificação ACID/BASE/CAP/polyglot (Aulas 1, 2).
   - Esquema PostGIS + funções usadas (Aulas 6, 7).
   - Esquema Redis + papéis (Aulas 1, 2).
   - Hybrid Search — desenho + resultados de benchmark (Fase 4).
   - Agente — diagrama mermaid + walkthrough.
   - Limitações conhecidas e trabalho futuro.
2. **Vídeo demo (5-7 min)**: guião pré-escrito; Ollama local; 2 utilizadores demonstrando memória longa.
3. **README** do repo: setup em 10 min.
4. **Bateria de queries** + `bench.py` reproduzível.
5. **Posters opcionais** para o open-day.

## Checklist final

- [ ] `docker compose up` num portátil limpo levanta tudo.
- [ ] Todas as queries do `bench.py` passam.
- [ ] Demo completa-se sem internet.
- [ ] Logs sem `ERROR`/`CRITICAL` durante a demo.
- [ ] Relatório referenciar pelo menos: Aula 1, 2, 6, 7 — com números das slides.

## Critério de "pronto"

Um colega que **nunca** viu o projeto consegue, lendo apenas o README + relatório:
1. Levantar a stack.
2. Repetir o benchmark.
3. Repetir a demo.
