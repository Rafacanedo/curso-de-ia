# 🚀 Curso de IA — Guia Leve e Prático (Project-Based Learning)

> **Sem sobrecarga e 100% tool-agnostic.** Cada módulo segue a **Regra 1-1-1**:
> **1 vídeo curto (1–2 min)** + **1 leitura/curso principal** + **1 micro-projeto (40–60 min)**.
> Todo conteúdo avançado fica escondido em *Quero ir além (Opcional)* — você só abre se precisar.

📖 **Termos de apoio (API, Webhook, JSON/`.env`, VPS simples, Docker, Tokens):** consulte o [**`GLOSSARIO.md`**](./GLOSSARIO.md) sempre que quiser uma explicação em 1 minuto.

Legenda de idiomas: `🇧🇷 PT-BR` · `🟡 EN c/ legenda PT` · `🇺🇸 EN`

---

## 🗺️ Visão Geral da Trilha (3 Fases · 9 Módulos)

```mermaid
flowchart TD
    subgraph F1["Fase 1 · Fundamentos (2 módulos)"]
        M1["1. Capacidades & Limites"] --> M2["2. Fluência & 4D Framework"]
    end

    subgraph F2["Fase 2 · Trabalhar com Agentes (3 módulos)"]
        M3["3. Agentic Coding 101"] --> M4["4. Folder Structure"] --> M5["5. Gestão de Contexto"]
    end

    subgraph F3["Fase 3 · Conectar, Automatizar & Avaliar (4 módulos)"]
        M6["6. MCP na Prática"] --> M7["7. n8n (Automações)"] --> M8["8. RAG Simples"] --> M9["9. Evals Simples"]
    end

    G["📖 GLOSSARIO.md<br/>(API · Webhook · VPS · Docker)"] -.-> F3
    F1 --> F2 --> F3
```

### 📂 Índice Rápido dos 9 Módulos (~7h–8h no total)

| Fase | Módulo | Tempo | Entregável Simples |
| :--- | :--- | :--- | :--- |
| **Fase 1** | [`01-ai-capabilities-limitations`](./modulos/01-ai-capabilities-limitations/) | ~45 min | `mapa-de-limites.md` |
| **Fase 1** | [`02-ai-fluency-4d-framework`](./modulos/02-ai-fluency-4d-framework/) | ~45 min | `playbook-4d.md` |
| **Fase 2** | [`03-agentic-coding-101`](./modulos/03-agentic-coding-101/) | ~60 min | Micro-app simples + `comparativo-agentes.md` |
| **Fase 2** | [`04-folder-structure`](./modulos/04-folder-structure/) | ~40 min | `AGENTS.md` adaptado a 1 projeto |
| **Fase 2** | [`05-gestao-de-contexto`](./modulos/05-gestao-de-contexto/) | ~40 min | 1 handoff limpo (`handoff-template.md`) |
| **Fase 3** | [`06-mcp-na-pratica`](./modulos/06-mcp-na-pratica/) | ~45 min | 1 MCP pronto plugado + `diario-mcp.md` |
| **Fase 3** | [`07-n8n-automacoes`](./modulos/07-n8n-automacoes/) | ~60 min | Fluxo de 3 blocos exportado em `.json` |
| **Fase 3** | [`08-rag-simples`](./modulos/08-rag-simples/) | ~45 min | 3 docs testados + `teste-rag.md` |
| **Fase 3** | [`09-evals-simples`](./modulos/09-evals-simples/) | ~45 min | Planilha `PASS`/`FAIL` (`Prompt A vs. B`) |

> **Dica de ritmo:** 1 módulo por semana leva ~2 meses (45–60 min/semana). Num ritmo mais puxado, você conclui tudo em 2–3 semanas.

---

# FASE 1 — Fundamentos

## 1. AI Capabilities & Limitations
📁 [`modulos/01-ai-capabilities-limitations`](./modulos/01-ai-capabilities-limitations/) · **~45 min**

- **Vídeo curto:** 🇧🇷 [O que a IA faz bem e o que ela faz mal (e quando desconfiar)](https://www.youtube.com/shorts/6jdwUSG7jIU)
- **Principal:** 🇧🇷 [Elements of AI — Universidade de Helsinque](https://course.elementsofai.com/pt/) *(gratuito, neutro, PT)*
- **Micro-projeto:** Teste **6 tarefas reais** da sua rotina sem busca web (2 criativas, 2 estruturadas, 2 factuais) e preencha [`mapa-de-limites.md`](./modulos/01-ai-capabilities-limitations/mapa-de-limites.md).

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇧🇷 Short: [Por que a IA inventa com tanta confiança (alucinação)](https://www.youtube.com/shorts/euVRjBznne8)
- 🇺🇸 Curso grátis (Claude Academy): [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations)
- 🇺🇸 Coursera: [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations)
- 🎵 Busca no TikTok: `alucinacao IA explicado simples`

</details>

---

## 2. AI Fluency & 4D Framework
📁 [`modulos/02-ai-fluency-4d-framework`](./modulos/02-ai-fluency-4d-framework/) · **~45 min**

- **Vídeo curto:** 🇺🇸 [AI Fluency: Anthropic's 4Ds](https://www.youtube.com/shorts/H5OcE7uich4) *(Delegation, Description, Discernment, Diligence)*
- **Principal:** 🇺🇸 [AI Fluency Framework (site aberto)](https://aifluencyframework.org/) *(também em curso grátis na [Claude Academy](https://academy.claude.com/courses/ai-fluency-framework-foundations))*
- **Micro-projeto:** Escolha **1 tarefa semanal** sua e aplique os 4Ds no template [`playbook-4d.md`](./modulos/02-ai-fluency-4d-framework/playbook-4d.md).

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇺🇸 Aula oficial curta: [Lesson 2B: The 4D Framework](https://www.youtube.com/watch?v=W4Ua6XFfX9w)
- 🎵 Busca no TikTok: `Anthropic 4D framework AI fluency`

</details>

---

# FASE 2 — Trabalhar com Agentes

## 3. Agentic Coding Tools 101
📁 [`modulos/03-agentic-coding-101`](./modulos/03-agentic-coding-101/) · **~60 min**

- **Vídeo curto / comparativo:** 🇧🇷 [Claude Code vs. Codex vs. Antigravity vs. OpenClaw](https://www.youtube.com/watch?v=YucNov-5Mlk)
- **Principal:** 🇧🇷 [Como começar a usar o Google Antigravity — Codelab oficial PT-BR](https://codelabs.developers.google.com/getting-started-google-antigravity?hl=pt-br) *(atualizado em dez/2026)*
- **Micro-projeto:** Peça para um agente criar **1 micro-app de 1 página** (ex.: checklist de estudos ou calculadora simples), exigindo um **plano antes de editar arquivos**, e registre sua impressão em [`comparativo-agentes.md`](./modulos/03-agentic-coding-101/comparativo-agentes.md).

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇺🇸 Short: [Claude Code is basically just a While Loop](https://www.youtube.com/shorts/QupE1iaWBRM)
- 🟡 Coursera (legenda PT): [Claude Code in Action](https://www.coursera.org/learn/claude-code-in-action)
- 🇺🇸 freeCodeCamp: [OpenAI Codex Essentials](https://www.freecodecamp.org/news/openai-codex-essentials-ai-assisted-agentic-development-course/)
- 🇺🇸 DataTalks.Club: [AI Dev Tools Zoomcamp](https://datatalks.club/blog/ai-dev-tools-zoomcamp.html)
- 🇺🇸 Repo curadoria (atualizado dez/2026): [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)

</details>

---

## 4. Folder Structure (Pastas que Ensinam a IA)
📁 [`modulos/04-folder-structure`](./modulos/04-folder-structure/) · **~40 min**

- **Vídeo curto:** 🇧🇷 [A pasta que liga um time de agentes de IA](https://www.youtube.com/shorts/n2vEra-a9D0)
- **Principal:** 🇺🇸 [The File System Is the Prompt](https://www.iwoszapar.com/p/the-file-system-is-the-prompt)
- **Micro-projeto:** Adapte o [`template-projeto/AGENTS.md`](./modulos/04-folder-structure/template-projeto/AGENTS.md) (padrão universal/tool-agnostic) para 1 projeto seu e abra uma sessão nova para testar se o agente segue as regras sem você re-explicar.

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
- **Micro-projeto:** Durante uma conversa/tarefa longa, preencha o [`handoff-template.md`](./modulos/05-gestao-de-contexto/handoff-template.md), abra um **chat novo** lendo apenas esse arquivo e continue de onde parou.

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

# FASE 3 — Conectar, Automatizar & Avaliar

## 6. MCP na Prática (Plugar Ferramentas à IA)
📁 [`modulos/06-mcp-na-pratica`](./modulos/06-mcp-na-pratica/) · **~45 min**

- **Vídeo curto:** 🇧🇷 [O que é MCP? Explicado em 90 segundos](https://www.youtube.com/shorts/8Dl6LY0YWJk)
- **Principal:** 🇧🇷 [awesome-mcp-servers — catálogo em PT-BR](https://github.com/punkpeye/awesome-mcp-servers/blob/main/README-pt_BR.md) *(atualizado em dez/2026)*
- **Micro-projeto:** Conecte **1 MCP pronto** no seu cliente de IA (ex.: Google Drive, Notion, GitHub ou arquivos locais — sem programar servidor!), resolva **1 tarefa real** sem copiar/colar e anote o resultado em [`diario-mcp.md`](./modulos/06-mcp-na-pratica/diario-mcp.md).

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
- **Micro-projeto:** No n8n Cloud (trial) ou deploy em 1 clique, monte **1 fluxo de apenas 3 blocos**: **Formulário/Webhook → IA resume/classifica → E-mail/Telegram/Planilha**. Exporte o `.json` (sem senhas!) para a pasta do módulo.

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
- **Micro-projeto:** Coloque **3 documentos reais** em [`documentos/`](./modulos/08-rag-simples/documentos/) (ou suba direto no NotebookLM, em um Projeto com arquivos ou no n8n). Faça **5 perguntas presentes nos docs** (exigindo citação) + **2 perguntas fora da base** (conferindo se a IA recusa sem inventar) e registre em [`teste-rag.md`](./modulos/08-rag-simples/teste-rag.md).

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
- **Micro-projeto:** **Sem código!** Preencha [`planilha-evals.md`](./modulos/09-evals-simples/planilha-evals.md) (ou abra [`evals.example.csv`](./modulos/09-evals-simples/evals.example.csv) no Google Sheets/Excel) com **10 perguntas reais**, rode **Prompt A vs. Prompt B**, marque `PASS`/`FAIL` e meça qual venceu.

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
- [ ] **M1** — `mapa-de-limites.md` preenchido com 6 tarefas reais
- [ ] **M2** — `playbook-4d.md` aplicado a 1 fluxo semanal
- [ ] **M3** — 1 micro-app simples feito com agente + `comparativo-agentes.md`
- [ ] **M4** — `AGENTS.md` adaptado e testado em sessão nova
- [ ] **M5** — 1 troca de sessão limpa usando `handoff-template.md`
- [ ] **M6** — 1 MCP pronto plugado + `diario-mcp.md`
- [ ] **M7** — 1 fluxo n8n de 3 blocos exportado em `.json`
- [ ] **M8** — 3 docs testados em RAG simples + `teste-rag.md`
- [ ] **M9** — Planilha de 10 perguntas `PASS`/`FAIL` (`Prompt A vs. B`)
