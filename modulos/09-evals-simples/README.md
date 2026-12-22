# Módulo 09 — Evals Simples (~45 min)

> **Regra 1-1-1:** 1 vídeo curto · 1 aula principal · 1 projeto prático (escolha **1 das 3 opções**).
> **Zero código!** Fazer evals no começo é só comparar **Prompt A vs. Prompt B** em uma tabela com 10 perguntas reais.

- **Vídeo curto:** 🇺🇸 [Explaining AI Evals (Answer Key, Grader, Report Card)](https://www.youtube.com/shorts/H6oR3tVYDdM)
- **Principal:** 🟡 [AI Evaluations Clearly Explained in 50 Minutes — Hamel Husain](https://www.youtube.com/watch?v=uiza7wp1KrE) *(ative legenda traduzida PT-BR no YouTube)*

## 🛠️ Projeto Prático — Escolha 1 das 3 opções

- **Opção A — Eval do seu RAG (Módulo 8):** 10 perguntas sobre os 3 docs (**7 dentro + 3 fora da base**). `PASS` = respondeu certo, citou o arquivo e recusou nas 3 fora da base. Compare Prompt A (simples) vs. Prompt B (com regras claras).
- **Opção B — Eval de Resumos / E-mails de Trabalho:** 10 mensagens ou textos reais da sua rotina. `PASS` = respeitou limite de tamanho, tom certo e trouxe próxima ação clara. Compare Prompt A (1 linha) vs. Prompt B (estruturado com 1 exemplo).
- **Opção C — Eval de Classificação / Extração:** 10 notas, leads ou chamados para classificar em **3 categorias fixas**. `PASS` = categoria correta sem texto extra. Compare Prompt A vs. Prompt B e meça a evolução (`X/10` → `Y/10`).

### Passo a passo objetivo
1. Escolha a opção e defina **1 critério binário** (`PASS` / `FAIL`).
2. Liste as **10 entradas reais** em [`planilha-evals.md`](./planilha-evals.md) (ou importe [`evals.example.csv`](./evals.example.csv) no Google Sheets/Excel).
3. Rode o **Prompt A** e o **Prompt B** nas mesmas 10 entradas.
4. Calcule o placar final (`A: X/10` vs. `B: Y/10`) e registre qual venceu e por quê.

## ✅ Concluído quando:
- [ ] 10 casos reais avaliados para Prompt A e Prompt B.
- [ ] Placar final registrado comparando os dois prompts.

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇺🇸 Short: [What Are AI Evals? LLM Evals Explained (Part 1/7)](https://www.youtube.com/shorts/csfGtLtg3-o)
- 🇺🇸 FAQ de referência: [AI Evals: Everything You Need to Know — Hamel Husain](https://hamel.dev/blog/posts/evals-faq/)
- 🇺🇸 Série grátis por e-mail: [AI Evals Email Course](https://ai.hamel.dev/eval-course)
- 🇺🇸 Claude Academy: [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals)
- 🇺🇸 Repos (out–dez/2026): [benchflow-ai/awesome-evals](https://github.com/benchflow-ai/awesome-evals) · [ai-evals-course/evals-skills](https://github.com/ai-evals-course/evals-skills)

</details>
