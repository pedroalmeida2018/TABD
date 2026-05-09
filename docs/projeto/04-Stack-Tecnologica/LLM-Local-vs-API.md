---
title: LLM local vs API
type: stack
---

# LLM local vs API — quando usar qual

## Decisão de design — *dual mode*

O agente é configurado por uma variável `LLM_PROVIDER` (`ollama` | `openai` | `anthropic`). A interface é a mesma — só muda a fábrica:

```python
def get_llm():
    p = settings.LLM_PROVIDER
    if p == "ollama":
        return ChatOllama(model="qwen2.5:7b", temperature=0.2)
    if p == "openai":
        return ChatOpenAI(model="gpt-4o-mini", temperature=0.2)
    if p == "anthropic":
        return ChatAnthropic(model="claude-haiku-4-5-20251001", temperature=0.2)
```

## Comparação para este projeto

| Critério | Ollama local | API (OpenAI/Anthropic) |
|---|---|---|
| **Latência** | 2-10 s/turno (CPU) ou <1 s (GPU) | 0.5-2 s |
| **Custo** | Hardware + electricidade | $0.0001-0.001/turno |
| **Privacidade** | 100% local — bom para PII | Sai para terceiros |
| **Function calling** | Suportado (Qwen2.5, Llama 3.1, Mistral) | Excelente |
| **Reprodutibilidade** | Versão fixa ⇒ output estável | Modelo pode mudar |
| **Demo na faculdade** | Funciona offline | Depende da rede |

## Recomendação operacional

- **Desenvolvimento**: API (rápido, foca-se em iterar a lógica do grafo).
- **Demo final**: **Ollama local** — garante que funciona offline e mostra controlo total da stack.
- **Benchmark de qualidade**: rodar a mesma bateria de queries nos dois e comparar (vai para o relatório).

## Modelos sugeridos para Ollama (PT)

| Modelo | Tamanho | Notas |
|---|---|---|
| `qwen2.5:7b-instruct` | 4.4 GB | Bom em PT, function-calling. **Default**. |
| `llama3.1:8b-instruct` | 4.7 GB | Sólido, mais "americano". |
| `mistral-nemo:12b` | 7 GB | Multilingual forte. |
| `phi3.5:mini` | 2.2 GB | Para máquinas fracas; qualidade limitada. |

## Embeddings

Independentemente do provedor de chat, o **embedder** preferencial é local (`multilingual-e5-large`) — ver [[../02-Conceitos-Base/Embeddings|embeddings]]. Isto evita tráfego API por POI.
