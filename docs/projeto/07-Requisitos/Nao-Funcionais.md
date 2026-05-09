---
title: Requisitos não funcionais
type: requisitos
---

# Requisitos não funcionais

| ID | Categoria | Requisito | Métrica |
|---|---|---|---|
| NF-01 | Desempenho | Hybrid Search end-to-end | P95 < 800 ms (sem LLM) |
| NF-02 | Desempenho | Turno completo do agente | P95 < 6 s (Ollama 7B GPU) |
| NF-03 | Escalabilidade | Suportar 50k POIs | RAM Redis < 1 GB |
| NF-04 | Disponibilidade | Reinicio limpo | `docker compose up` recupera dados |
| NF-05 | Persistência | Postgres ACID | Sem corrupção após `kill -9` durante write |
| NF-06 | Persistência | Redis durabilidade | AOF ligado; recovery < 30 s |
| NF-07 | Privacidade | Sem PII no embedder remoto | Embedder local por defeito |
| NF-08 | Segurança | Auth Django padrão | bcrypt, CSRF, sessões assinadas |
| NF-09 | Reprodutibilidade | Versão fixada | `requirements.txt` ou `uv.lock` com pins |
| NF-10 | Documentação | README operacional | <10 min de zero a "primeira pergunta" |
| NF-11 | Internacionalização | PT-PT em todos os textos UI | revisão final |
| NF-12 | Acessibilidade | Templates seguem padrão WCAG AA básico | `<label>`s, contraste ok |
| NF-13 | Auditoria | `chat_history` permite reconstruir uma sessão | retenção mínima 30 dias |
| NF-14 | Tolerância a falhas | Redis off ⇒ degradação graciosa | Postgres-only path funciona |

## Não-objetivos NF (alinhados com [[Wont-Have]])

- Multi-region failover
- HA com sentinel/cluster Redis
- WCAG AAA
- GDPR completo (data subject rights flows)
