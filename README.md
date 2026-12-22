# 🚀 Curso de IA — Guia Leve e Prático (Project-Based Learning)

> **Sem sobrecarga e 100% tool-agnostic.**
> - **Fase 1 (Módulos 1–2):** só fundamentos — **1 vídeo curto + 1 leitura/curso**, sem projeto.
> - **Fases 2 e 3 (Módulos 3–9):** **1 vídeo curto + 1 recurso principal + 3 opções objetivas de projeto** (escolha apenas **1**, de 40–60 min).
> - Todo aprofundamento fica recolhido em *Quero ir além (Opcional)* — você só abre se precisar.

📖 **Termos de apoio (API, Webhook, JSON/`.env`, VPS simples, Docker, Tokens):** consulte o [**`GLOSSARIO.md`**](./GLOSSARIO.md) sempre que quiser uma explicação em 1 minuto.

Legenda de idiomas: `🇧🇷 PT-BR` · `🟡 EN c/ legenda PT` · `🇺🇸 EN`

---

## 🗺️ Visão Geral da Trilha (3 Fases · 9 Módulos)

```mermaid
flowchart TD
    subgraph F1["Fase 1 · Fundamentos (Conceitual · sem projeto)"]
        M1["1. Capacidades & Limites"] --> M2["2. Fluência & 4D Framework"]
    end

    subgraph F2["Fase 2 · Trabalhar com Agentes (3 opções de projeto/módulo)"]
        M3["3. Agentic Coding 101"] --> M4["4. Folder Structure"] --> M5["5. Gestão de Contexto"]
    end

    subgraph F3["Fase 3 · Conectar, Automatizar & Avaliar (3 opções/módulo)"]
        M6["6. MCP na Prática"] --> M7["7. n8n (Automações)"] --> M8["8. RAG Simples"] --> M9["9. Evals Simples"]
    end

    G["📖 GLOSSARIO.md<br/>(API · Webhook · VPS · Docker)"] -.-> F3
    F1 --> F2 --> F3
```

### 📂 Índice Rápido dos 9 Módulos (~6h30–7h30 no total)

| Fase | Módulo | Tempo | Projeto Prático |
| :--- | :--- | :--- | :--- |
| **Fase 1** | [`01-ai-capabilities-limitations`](./modulos/01-ai-capabilities-limitations/) | ~20–30 min | *Sem projeto (fixação rápida)* |
| **Fase 1** | [`02-ai-fluency-4d-framework`](./modulos/02-ai-fluency-4d-framework/) | ~20–30 min | *Sem projeto (resumo dos 4Ds)* |
| **Fase 2** | [`03-agentic-coding-101`](./modulos/03-agentic-coding-101/) | ~60 min | 3 opções (A/B/C) + `comparativo-agentes.md` |
| **Fase 2** | [`04-folder-structure`](./modulos/04-folder-structure/) | ~40 min | 3 opções (A/B/C) com `AGENTS.md` |
| **Fase 2** | [`05-gestao-de-contexto`](./modulos/05-gestao-de-contexto/) | ~40 min | 3 opções (A/B/C) com `handoff-template.md` |
| **Fase 3** | [`06-mcp-na-pratica`](./modulos/06-mcp-na-pratica/) | ~45 min | 3 opções (A/B/C) + `diario-mcp.md` |
| **Fase 3** | [`07-n8n-automacoes`](./modulos/07-n8n-automacoes/) | ~60 min | 3 opções (A/B/C) de 3 blocos (`.json`) |
| **Fase 3** | [`08-rag-simples`](./modulos/08-rag-simples/) | ~45 min | 3 opções (A/B/C) + `teste-rag.md` |
| **Fase 3** | [`09-evals-simples`](./modulos/09-evals-simples/) | ~45 min | 3 opções (A/B/C) em planilha `PASS`/`FAIL` |

> **Dica de ritmo:** 1 módulo por semana leva ~2 meses (30–60 min/semana). Num ritmo mais puxado, você conclui tudo em 2–3 semanas.

---

# FASE 1 — Fundamentos (Sem Projeto)

## 1. AI Capabilities & Limitations
📁 [`modulos/01-ai-capabilities-limitations`](./modulos/01-ai-capabilities-limitations/) · **~20–30 min**

- **Vídeo curto:** 🇧🇷 [O que a IA faz bem e o que ela faz mal (e quando desconfiar)](https://www.youtube.com/shorts/6jdwUSG7jIU)
- **Principal:** 🇧🇷 [Elements of AI — Universidade de Helsinque](https://course.elementsofai.com/pt/) *(gratuito, neutro, PT)*
- **Sem projeto:** foque nos 3 pontos-chave de fixação dentro do [`README.md` do módulo](./modulos/01-ai-capabilities-limitations/README.md).

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇧🇷 Short: [Por que a IA inventa com tanta confiança (alucinação)](https://www.youtube.com/shorts/euVRjBznne8)
- 🇺🇸 Curso grátis (Claude Academy): [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations)
- 🇺🇸 Coursera: [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations)
- 🎵 Busca no TikTok: `alucinacao IA explicado simples`

</details>

---

## 2. AI Fluency & 4D Framework
📁 [`modulos/02-ai-fluency-4d-framework`](./modulos/02-ai-fluency-4d-framework/) · **~20–30 min**

- **Vídeo curto:** 🇺🇸 [AI Fluency: Anthropic's 4Ds](https://www.youtube.com/shorts/H5OcE7uich4) *(Delegation, Description, Discernment, Diligence)*
- **Principal:** 🇺🇸 [AI Fluency Framework (site aberto)](https://aifluencyframework.org/) *(também em curso grátis na [Claude Academy](https://academy.claude.com/courses/ai-fluency-framework-foundations))*
- **Sem projeto:** revise a tabela-resumo dos 4Ds no [`README.md` do módulo](./modulos/02-ai-fluency-4d-framework/README.md).

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇺🇸 Aula oficial curta: [Lesson 2B: The 4D Framework](https://www.youtube.com/watch?v=W4Ua6XFfX9w)
- 🎵 Busca no TikTok: `Anthropic 4D framework AI fluency`

</details>

---

# FASE 2 — Trabalhar com Agentes (3 Opções de Projeto por Módulo)

## 3. Agentic Coding Tools 101
📁 [`modulos/03-agentic-coding-101`](./modulos/03-agentic-coding-101/) · **~60 min**

- **Vídeo curto / comparativo:** 🇧🇷 [Claude Code vs. Codex vs. Antigravity vs. OpenClaw](https://www.youtube.com/watch?v=YucNov-5Mlk)
- **Principal:** 🇧🇷 [Como começar a usar o Google Antigravity — Codelab oficial PT-BR](https://codelabs.developers.google.com/getting-started-google-antigravity?hl=pt-br) *(dez/2026)*
- **Escolha 1 projeto** *(passo a passo completo no [`README.md` do módulo](./modulos/03-agentic-coding-101/README.md))*:
  - **Opção A:** Tracker de Estudos / Hábitos (1 página HTML com `localStorage`).
  - **Opção B:** Calculadora ou gerador útil para seu trabalho (1 página HTML com botão Copiar).
  - **Opção C:** Mesmo prompt de 4 linhas em **2 agentes** e comparativo em [`comparativo-agentes.md`](./modulos/03-agentic-coding-101/comparativo-agentes.md).

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇺🇸 Short: [Claude Code is basically just a While Loop](https://www.youtube.com/shorts/QupE1iaWBRM)
- 🟡 Coursera (legenda PT): [Claude Code in Action](https://www.coursera.org/learn/claude-code-in-action)
- 🇺🇸 freeCodeCamp: [OpenAI Codex Essentials](https://www.freecodecamp.org/news/openai-codex-essentials-ai-assisted-agentic-development-course/)
- 🇺🇸 DataTalks.Club: [AI Dev Tools Zoomcamp](https://datatalks.club/blog/ai-dev-tools-zoomcamp.html)
- 🇺🇸 Repo curadoria (dez/2026): [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)

</details>

---

## 4. Folder Structure (Pastas que Ensinam a IA)
📁 [`modulos/04-folder-structure`](./modulos/04-folder-structure/) · **~40 min**

- **Vídeo curto:** 🇧🇷 [A pasta que liga um time de agentes de IA](https://www.youtube.com/shorts/n2vEra-a9D0)
- **Principal:** 🇺🇸 [The File System Is the Prompt](https://www.iwoszapar.com/p/the-file-system-is-the-prompt)
- **Escolha 1 projeto** *(passo a passo no [`README.md` do módulo](./modulos/04-folder-structure/README.md))*:
  - **Opção A:** Pasta de trabalho/conteúdo com `AGENTS.md` (tom, estrutura e o que evitar).
  - **Opção B:** Pasta de estudos com IA tutora + `docs/plano.md`.
  - **Opção C:** Evoluir o micro-app do Módulo 3 adicionando `AGENTS.md` + `docs/` e pedindo 1 nova feature em chat limpo.

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇺🇸 Short: [Claude Code `.claude` Folder Structure Explained](https://www.youtube.com/shorts/oSHZqnhBVFc)
- 🇺🇸 Short: [How to use `CLAUDE.md` and `AGENTS.md` together](https://www.youtube.com/shorts/wObYsulCPEY)
- 🇺🇸 Docs: [Agent Skills — Google Antigravity](https://antigravity.google/docs/skills/)

</details>

---

## 5. Gestão de Contexto
📁 [`modulos/05-gestao-de-contexto`](./modulos/05-gestao-de-contexto/) · **~40 min**

- **Vídeo curto:** 🇧🇷 [Janela de Contexto: 6 técnicas práticas](https://www.youtube.com/shorts/fVl2PXD-tDw) *(revise o conceito em [`GLOSSARIO.md`](./GLOSSARIO.md))*
- **Principal:** 🇧🇷 [Prompt Engineering Guide (DAIR.AI) em Português](https://www.promptingguide.ai/pt)
- **Escolha 1 projeto** *(passo a passo no [`README.md` do módulo](./modulos/05-gestao-de-contexto/README.md))*:
  - **Opção A:** Handoff de conversa longa usando [`handoff-template.md`](./modulos/05-gestao-de-contexto/handoff-template.md) em chat novo.
  - **Opção B:** Dieta de contexto (mesma pergunta: documento bruto vs. 2–3 trechos relevantes).
  - **Opção C:** Dividir 1 tarefa real em **3 chats curtos** (pesquisar → redigir → revisar).

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇧🇷 Short: [O paradoxo do contexto na IA](https://www.youtube.com/shorts/-6dbb3eUd8M)
- 🇺🇸 Short: [Why LLMs Miss What's in the Middle](https://www.youtube.com/shorts/xiLxNqWkRf0)
- 🇺🇸 Guia Anthropic: [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- 🇺🇸 IBM Technology: [Context Engineering for AI Agents: 4 Failure Modes](https://www.youtube.com/watch?v=BwXremQ-i6I)
- 🇺🇸 Curso: [Context Engineering — DeepLearning.AI](https://www.deeplearning.ai/courses/context-engineering)
- 🇺🇸 Repo (nov/2026): [Agent Skills for Context Engineering](https://github.com/muratcankoylan/agent-skills-for-context-engineering)

</details>

---

# FASE 3 — Conectar, Automatizar & Avaliar (3 Opções de Projeto por Módulo)

## 6. MCP na Prática (Plugar Ferramentas à IA)
📁 [`modulos/06-mcp-na-pratica`](./modulos/06-mcp-na-pratica/) · **~45 min**

- **Vídeo curto:** 🇧🇷 [O que é MCP? Explicado em 90 segundos](https://www.youtube.com/shorts/8Dl6LY0YWJk)
- **Principal:** 🇧🇷 [awesome-mcp-servers — catálogo em PT-BR](https://github.com/punkpeye/awesome-mcp-servers/blob/main/README-pt_BR.md) *(dez/2026)*
- **Escolha 1 projeto** *(sem programar servidor; passo a passo no [`README.md` do módulo](./modulos/06-mcp-na-pratica/README.md))*:
  - **Opção A:** **Google Drive ou Notion MCP** — localizar e comparar 2 documentos seus.
  - **Opção B:** **Filesystem MCP** — indexar/resumir uma pasta local de testes com 5 arquivos.
  - **Opção C:** **GitHub MCP** — ler o `README.md` deste repo e sugerir melhorias/checar progresso.

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇧🇷 Short: [O que é MCP (analogia USB-C)](https://www.youtube.com/shorts/gXjM6Bk9ses)
- 🇧🇷 freeCodeCamp PT: [Fundamentos de RAG e MCP](https://www.freecodecamp.org/portuguese/learn/learn-rag-mcp-fundamentals)
- 🟡 Coursera (legenda PT): [Introduction to Model Context Protocol](https://www.coursera.org/learn/introduction-to-model-context-protocol)
- 🇺🇸 Claude Academy: [Introduction to Model Context Protocol](https://academy.claude.com/courses/introduction-to-model-context-protocol)
- 🇺🇸 Hugging Face (certificado grátis): [MCP Course](https://huggingface.co/learn/mcp-course/en/unit0/introduction)
- 🇺🇸 Oficial (dez/2026): [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

</details>

---

## 7. n8n (Automações Simples com IA)
📁 [`modulos/07-n8n-automacoes`](./modulos/07-n8n-automacoes/) · **~60 min**

- **Vídeo curto:** 🇺🇸 [n8n Explained in 60 Seconds](https://www.youtube.com/shorts/zkDPUjdHP3E) *(opção 🇧🇷: [n8n para Devs](https://www.youtube.com/shorts/8UbNRPmTGjk))*
- **Principal:** 🇺🇸 [n8n Quickstart oficial (grátis)](https://learn.n8n.io/courses/course-v1:n8n+QS101+2026H2/about)
- **Escolha 1 projeto de 3 blocos** *(passo a passo no [`README.md` do módulo](./modulos/07-n8n-automacoes/README.md))*:
  - **Opção A:** Triagem de formulário → IA classifica e resume em 3 bullets → alerta por E-mail/Telegram.
  - **Opção B:** Briefing automático → lê RSS/URL em horário agendado + IA resume em 5 linhas → E-mail/Planilha.
  - **Opção C:** Captura de ideias → Webhook/Telegram → IA extrai título, categoria e ação → Google Sheets/Notion.

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇧🇷 Templates prontos: [awesome-n8n-templates (`README-pt.md`)](https://github.com/enescingoz/awesome-n8n-templates/blob/main/README-pt.md)
- 🇺🇸 Playlist oficial: [Let's Build an AI Agent (n8n 1/7)](https://www.youtube.com/watch?v=O1ZOvWV7spk)
- 🇺🇸 Self-hosted (dez/2026): [n8n-io/self-hosted-ai-starter-kit](https://github.com/n8n-io/self-hosted-ai-starter-kit)

</details>

---

## 8. RAG Simples (IA com os Seus Documentos)
📁 [`modulos/08-rag-simples`](./modulos/08-rag-simples/) · **~45 min**

- **Vídeo curto:** 🇧🇷 [O que é RAG? IA com os documentos da empresa](https://www.youtube.com/shorts/OMkm3UhbcC0)
- **Principal:** 🇧🇷 [Aprenda os fundamentos de RAG e MCP — freeCodeCamp PT](https://www.freecodecamp.org/portuguese/learn/learn-rag-mcp-fundamentals)
- **Escolha 1 projeto com 3 docs** *(5 perguntas dentro + 2 fora; passo a passo no [`README.md` do módulo](./modulos/08-rag-simples/README.md))*:
  - **Opção A:** **NotebookLM** *(mais rápido, zero setup)* — checando citações clicáveis.
  - **Opção B:** **Projeto / Gem / GPT com Arquivos** — instrução fixa de citação + recusa fora da base.
  - **Opção C:** **Chat com Docs no n8n** — template simples aproveitando o Módulo 7.

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇧🇷 Short: [O que é RAG? (e por que sua IA inventa respostas)](https://www.youtube.com/shorts/41BLQEotFPw)
- 🇺🇸 Projeto guiado: [RAG Explained Simply with a Real Project — freeCodeCamp](https://www.freecodecamp.org/news/rag-explained-simply-with-a-real-project/)
- 🇺🇸 Curso open-source (dez/2026): [DataTalksClub/llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp)
- 🇺🇸 Notebooks (nov/2026): [NirDiamant/RAG_Techniques](https://github.com/nirdiamant/RAG_Techniques)
- 🟡 Coursera (legenda PT): [Retrieval Augmented Generation (RAG)](https://www.coursera.org/learn/retrieval-augmented-generation-rag)

</details>

---

## 9. Evals Simples (Testar Prompt A vs. Prompt B)
📁 [`modulos/09-evals-simples`](./modulos/09-evals-simples/) · **~45 min**

- **Vídeo curto:** 🇺🇸 [Explaining AI Evals (Answer Key, Grader, Report Card)](https://www.youtube.com/shorts/H6oR3tVYDdM)
- **Principal:** 🟡 [AI Evaluations Clearly Explained in 50 Minutes — Hamel Husain](https://www.youtube.com/watch?v=uiza7wp1KrE) *(ative legenda traduzida PT-BR no YouTube)*
- **Escolha 1 projeto em planilha** *(zero código; passo a passo no [`README.md` do módulo](./modulos/09-evals-simples/README.md))*:
  - **Opção A:** Eval do seu RAG (Módulo 8) — 7 perguntas dentro + 3 fora da base.
  - **Opção B:** Eval de resumos / e-mails de trabalho — 10 mensagens reais (tamanho, tom e próxima ação).
  - **Opção C:** Eval de classificação / extração — 10 notas em 3 categorias fixas sem texto extra.

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇺🇸 Short: [What Are AI Evals? LLM Evals Explained (Part 1/7)](https://www.youtube.com/shorts/csfGtLtg3-o)
- 🇺🇸 FAQ de referência: [AI Evals: Everything You Need to Know — Hamel Husain](https://hamel.dev/blog/posts/evals-faq/)
- 🇺🇸 Série grátis por e-mail: [AI Evals Email Course](https://ai.hamel.dev/eval-course)
- 🇺🇸 Claude Academy: [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals)
- 🇺🇸 Repos (out–dez/2026): [benchflow-ai/awesome-evals](https://github.com/benchflow-ai/awesome-evals) · [ai-evals-course/evals-skills](https://github.com/ai-evals-course/evals-skills)

</details>

---

## ✅ Checklist Final

- [ ] Consultar [`GLOSSARIO.md`](./GLOSSARIO.md) sempre que aparecer um termo técnico novo
- [ ] **M1** *(conceitual)* — Vídeo + leitura principal concluídos
- [ ] **M2** *(conceitual)* — Vídeo + resumo dos 4Ds entendidos
- [ ] **M3** — 1 opção de projeto concluída (A/B/C) + `comparativo-agentes.md`
- [ ] **M4** — 1 opção de projeto concluída (A/B/C) com `AGENTS.md`
- [ ] **M5** — 1 opção de projeto concluída (A/B/C) com `handoff-template.md`
- [ ] **M6** — 1 opção de projeto concluída (A/B/C) + `diario-mcp.md`
- [ ] **M7** — 1 opção de projeto concluída (A/B/C) exportada em `.json`
- [ ] **M8** — 1 opção de projeto concluída (A/B/C) + `teste-rag.md`
- [ ] **M9** — 1 opção de projeto concluída (A/B/C) em planilha `PASS`/`FAIL`
