# 🚀 Curso de IA — Guia de Estudo Prático (Project-Based Learning)

> **Como usar este repositório:** Em vez de assistir a horas de teoria antes de praticar, cada módulo segue o ciclo **Conceito Rápido (vídeo curto de 1–3 min) → Base Estruturada (curso/guia gratuito) → Mini-Projeto Prático (1h a 4h)**. Ao concluir os 11 módulos, cada peça construída se conecta em um **Sistema Pessoal de IA em Produção**.

---

## 🗺️ Visão Geral da Trilha (4 Fases · 11 Módulos)

```mermaid
flowchart TD
    subgraph F1["Fase 1 · Fundamentos & Mentalidade"]
        M1["1. AI Capabilities & Limitations"]
        M2["2. AI Fluency & 4D Framework"]
        M1 --> M2
    end

    subgraph F2["Fase 2 · Ambiente Agentic & Contexto"]
        M3["3. Agentic Coding 101<br/>(Claude Code, Codex, Antigravity)"]
        M4["4. Folder Structure<br/>(CLAUDE.md, AGENTS.md, Skills)"]
        M5["5. Gestão de Contexto<br/>(Context Engineering)"]
        M3 --> M4 --> M5
    end

    subgraph F3["Fase 3 · Conectando IA ao Mundo Real"]
        M6["6. APIs (REST + LLM APIs)"]
        M7["7. MCP (Model Context Protocol)"]
        M8["8. n8n (Automações & Agentes)"]
        M6 --> M7 --> M8
    end

    subgraph F4["Fase 4 · Produção, Dados & Confiabilidade"]
        M9["9. VPS de Forma Simples<br/>(Linux + Docker)"]
        M10["10. RAG de Forma Simples"]
        M11["11. Evals (Qualidade & Testes)"]
        M9 --> M10 --> M11
    end

    F1 --> F2 --> F3 --> F4
```

### 📂 Índice Rápido dos Módulos

| Fase | Módulo | Pasta do Projeto | Entregável Principal |
| :--- | :--- | :--- | :--- |
| **Fase 1** | 1. AI Capabilities & Limitations | [`01-ai-capabilities-limitations`](./modulos/01-ai-capabilities-limitations/) | `mapa-de-limites.md` |
| **Fase 1** | 2. AI Fluency & 4D Framework | [`02-ai-fluency-4d-framework`](./modulos/02-ai-fluency-4d-framework/) | `playbook-4d.md` |
| **Fase 2** | 3. Agentic Coding Tools 101 | [`03-agentic-coding-101`](./modulos/03-agentic-coding-101/) | Micro-app em 2+ agentes + comparativo |
| **Fase 2** | 4. Folder Structure | [`04-folder-structure`](./modulos/04-folder-structure/) | Template auto-explicativo (`AGENTS.md` / `CLAUDE.md`) |
| **Fase 2** | 5. Gestão de Contexto | [`05-gestao-de-contexto`](./modulos/05-gestao-de-contexto/) | Teste de *context rot* + `handoff-template.md` |
| **Fase 3** | 6. APIs (REST + LLM APIs) | [`06-apis-e-llms`](./modulos/06-apis-e-llms/) | Classificador via API com JSON estruturado |
| **Fase 3** | 7. MCP (Model Context Protocol) | [`07-mcp-model-context-protocol`](./modulos/07-mcp-model-context-protocol/) | 2 MCPs plugados + 1 Mini MCP Server |
| **Fase 3** | 8. n8n (Automações & Agentes) | [`08-n8n-automacoes-agentes`](./modulos/08-n8n-automacoes-agentes/) | Agente de triagem exportado em `.json` |
| **Fase 4** | 9. VPS de Forma Simples | [`09-vps-simples-docker`](./modulos/09-vps-simples-docker/) | Servidor 24/7 com Docker + HTTPS |
| **Fase 4** | 10. RAG de Forma Simples | [`10-rag-simples`](./modulos/10-rag-simples/) | Chat com seus documentos + citações |
| **Fase 4** | 11. Evals (Qualidade & Testes) | [`11-evals`](./modulos/11-evals/) | Suite de 20 casos + comparativo `v1 vs. v2` |

### ⏱️ Cronograma Sugerido

| Ritmo | Duração Total | Dedicação | Ideal para |
| :--- | :--- | :--- | :--- |
| **Leve / Consistente** | 10–11 semanas | 4–6h / semana (1 módulo/semana) | Quem trabalha em tempo integral |
| **Intensivo (Bootcamp)** | 4 semanas | 12–15h / semana (2–3 módulos/semana) | Transição rápida ou sprint focado |

> **Sobre vídeos curtos (YouTube Shorts e TikTok):** Todos os links de YouTube Shorts abaixo foram verificados (formato vertical de 30s a 3 min, em **PT-BR** e **EN**). Para TikTok, cada módulo traz **termos exatos de busca** para encontrar micro-demos visuais sem depender de links que expiram facilmente.

---

# FASE 1 — Fundamentos & Mentalidade

## Módulo 1: AI Capabilities & Limitations
📁 Pasta do módulo: [`modulos/01-ai-capabilities-limitations`](./modulos/01-ai-capabilities-limitations/)

**Conceito-chave:** Entender o modelo mental correto de um LLM (previsão probabilística de tokens, não um banco de dados de fatos), por que ocorrem alucinações, o limite do corte de conhecimento e onde a IA brilha vs. onde exige verificação humana.

### 📱 Vídeos Curtos (1–2 min)
- 🇧🇷 **YouTube Shorts:** [O que a IA faz bem e o que ela faz mal (e quando desconfiar)](https://www.youtube.com/shorts/6jdwUSG7jIU)
- 🇧🇷 **YouTube Shorts:** [Por que a IA inventa com tanta confiança (Alucinação)](https://www.youtube.com/shorts/euVRjBznne8)
- 🇺🇸 **YouTube Shorts:** [How Do LLMs Actually Work? Next-Token Prediction & Hallucinations](https://www.youtube.com/shorts/FbOrhpk32Zs)
- 🇺🇸 **YouTube Shorts:** [How LLMs Work, Explained](https://www.youtube.com/shorts/V6ndRtMWtVs)
- 🎵 **Busca rápida no TikTok:** `alucinacao IA explicado simples` · `how LLMs work 60 seconds`

### 🎓 Cursos Disponíveis
- ⭐ **Anthropic — Claude Academy (Grátis, ~3,5h, 13 aulas + badge):** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations)
- ⭐ **Anthropic no Coursera (Grátis, ~4h):** [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations)

### 🛠️ Mini-Projeto 1: "Laboratório de Stress-Test e Mapa de Limites" (1h30)
Execute 6 tarefas reais (2 criativas/síntese, 2 estruturadas e 2 factuais de alto risco) sem ferramentas externas, registre acertos e alucinações e preencha [`mapa-de-limites.md`](./modulos/01-ai-capabilities-limitations/mapa-de-limites.md).

---

## Módulo 2: AI Fluency & Anthropic 4D Framework
📁 Pasta do módulo: [`modulos/02-ai-fluency-4d-framework`](./modulos/02-ai-fluency-4d-framework/)

**Conceito-chave:** Colaboração fluente com IA através dos **4Ds** (Rick Dakan, Joseph Feller e Anthropic): **Delegation**, **Description**, **Discernment** e **Diligence**.

### 📱 Vídeos Curtos (1–4 min)
- 🇺🇸 **YouTube Shorts:** [AI Fluency: Anthropic's 4Ds (explicação com exemplos práticos)](https://www.youtube.com/shorts/H5OcE7uich4)
- 🇺🇸 **YouTube Shorts:** [The 4 D's of AI Fluency — Anthropic's Framework](https://www.youtube.com/shorts/40S5BSfHKts)
- 🇺🇸 **YouTube (Aula oficial curta):** [Lesson 2B: The 4D Framework | AI Fluency](https://www.youtube.com/watch?v=W4Ua6XFfX9w)
- 🎵 **Busca rápida no TikTok:** `Anthropic 4D framework AI fluency` · `fluencia em IA framework`

### 🎓 Cursos Disponíveis
- ⭐ **Anthropic — Claude Academy (Grátis):** [AI Fluency: Framework and foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations)
- 📖 **Hub Oficial do Framework (Gratuito, CC BY-NC-SA):** [AI Fluency Framework](https://aifluencyframework.org/)

### 🛠️ Mini-Projeto 2: "Playbook 4D de um Fluxo Real" (2h)
Escolha um processo recorrente da sua semana e aplique os 4Ds no template [`playbook-4d.md`](./modulos/02-ai-fluency-4d-framework/playbook-4d.md), testando em 1 caso real.

---

# FASE 2 — Ambiente Agentic & Engenharia de Contexto

## Módulo 3: Agentic Coding Tools 101 (Claude Code, OpenAI Codex, Google Antigravity)
📁 Pasta do módulo: [`modulos/03-agentic-coding-101`](./modulos/03-agentic-coding-101/)

**Conceito-chave:** Entender a diferença entre chatbots de copiar-e-colar e **agentes de código** (um *loop* que lê arquivos, planeja, edita, roda terminal/testes e corrige erros). Comparar **Claude Code**, **OpenAI Codex** e **Google Antigravity**.

### 📱 Vídeos Curtos & Comparativos (1–12 min)
- 🇺🇸 **YouTube Shorts:** [Claude Code is basically just a While Loop](https://www.youtube.com/shorts/QupE1iaWBRM)
- 🇺🇸 **YouTube Shorts:** [Claude Code Projects & Multi-Agent Coding](https://www.youtube.com/shorts/iyoNBK2d8-A)
- 🇧🇷 **YouTube (Comparativo prático):** [Claude Code vs. Codex vs. Antigravity vs. OpenClaw](https://www.youtube.com/watch?v=YucNov-5Mlk)
- 🇺🇸 **YouTube (Teste real de limites e fluxo):** [Claude Code vs Codex vs Antigravity: Usage Limits Tested](https://www.youtube.com/watch?v=N9Bg_bIWpK8)
- 🎵 **Busca rápida no TikTok:** `Claude Code tutorial` · `Google Antigravity coding` · `OpenAI Codex CLI`

### 🎓 Cursos Disponíveis
- ⭐ **Claude Code — DeepLearning.AI + Anthropic (Grátis):** [Claude Code: A Highly Agentic Coding Assistant](https://www.deeplearning.ai/courses/claude-code-a-highly-agentic-coding-assistant)
- ⭐ **Claude Code — Coursera / Anthropic (Grátis):** [Claude Code in Action](https://www.coursera.org/learn/claude-code-in-action)
- ⭐ **OpenAI Codex — freeCodeCamp (Grátis):** [OpenAI Codex Essentials – AI Assisted Agentic Development Course](https://www.freecodecamp.org/news/openai-codex-essentials-ai-assisted-agentic-development-course/) (vídeo no [YouTube](https://www.youtube.com/watch?v=u-Jl7bzab8A))
- ⭐ **Google Antigravity — Google Codelabs (Grátis, hands-on):** [Getting Started with Google Antigravity](https://codelabs.developers.google.com/getting-started-google-antigravity) e [Google Antigravity Learn Docs](https://antigravity.google/docs/learn/)

### 🛠️ Mini-Projeto 3: "Mesmo Micro-App, 2 ou 3 Agentes" (2h–3h)
Construa o mesmo micro-app com testes automatizados em pelo menos 2 das 3 ferramentas e registre sua análise em [`comparativo-agentes.md`](./modulos/03-agentic-coding-101/comparativo-agentes.md).

---

## Módulo 4: Folder Structure (O Sistema de Arquivos como Prompt)
📁 Pasta do módulo: [`modulos/04-folder-structure`](./modulos/04-folder-structure/)

**Conceito-chave:** Para agentes de IA, **a estrutura de pastas é um prompt permanente**. `CLAUDE.md`, `AGENTS.md`, `docs/` e `skills/` definem convenções, arquitetura e restrições antes mesmo da primeira mensagem.

### 📱 Vídeos Curtos (1–2 min)
- 🇧🇷 **YouTube Shorts:** [A pasta que liga um time de agentes de IA (`CLAUDE.md`)](https://www.youtube.com/shorts/n2vEra-a9D0)
- 🇺🇸 **YouTube Shorts:** [Claude Code `.claude` Folder Structure Explained](https://www.youtube.com/shorts/oSHZqnhBVFc)
- 🇺🇸 **YouTube Shorts:** [Claude Code Project Structure Explained (rules, skills, agents, hooks)](https://www.youtube.com/shorts/iI1h1lgvRQo)
- 🇺🇸 **YouTube Shorts:** [How to use `CLAUDE.md` and `AGENTS.md` together](https://www.youtube.com/shorts/wObYsulCPEY)
- 🎵 **Busca rápida no TikTok:** `CLAUDE.md folder structure` · `AGENTS.md setup`

### 🎓 Guias & Materiais Práticos
- 📖 [Claude Code Folder Structure: The File System Is the Prompt](https://www.iwoszapar.com/p/the-file-system-is-the-prompt)
- 📖 [CLAUDE.md Project Context Files — Complete Guide (LayerFlow)](https://layerflow.dev/blog/claude-code-md-project-context)
- 📖 [Context Engineering: The Four-Layer Framework for AI Coding Tools](https://collinwilkins.com/articles/context-engineering)
- 📖 [Agent Skills — Google Antigravity Docs](https://antigravity.google/docs/skills/)

### 🛠️ Mini-Projeto 4: "Repositório Auto-Explicativo para Agentes" (1h30)
Adapte o [`template-projeto/`](./modulos/04-folder-structure/template-projeto/) para um projeto seu e teste em uma sessão nova se o agente segue suas regras sem precisar re-explicar nada.

---

## Módulo 5: Gestão de Contexto (Context Engineering)
📁 Pasta do módulo: [`modulos/05-gestao-de-contexto`](./modulos/05-gestao-de-contexto/)

**Conceito-chave:** A janela de contexto é a **memória de trabalho (RAM)** do modelo. Dominar *Context Engineering* evita *context rot*, *lost in the middle* e desperdício de tokens usando seleção, compactação, subagentes e handoff em arquivo.

### 📱 Vídeos Curtos (1–10 min)
- 🇧🇷 **YouTube Shorts:** [O que é janela de contexto? Por que a IA esquece](https://www.youtube.com/shorts/AAQ7LBRfx2k)
- 🇧🇷 **YouTube Shorts:** [Janela de Contexto: 6 técnicas (leitura seletiva, compact, subagentes e notas em arquivo)](https://www.youtube.com/shorts/fVl2PXD-tDw)
- 🇧🇷 **YouTube Shorts:** [O paradoxo do contexto na IA (Context Distracting)](https://www.youtube.com/shorts/-6dbb3eUd8M)
- 🇺🇸 **YouTube Shorts:** [Context Window Explained: Why LLMs Miss What's in the Middle](https://www.youtube.com/shorts/xiLxNqWkRf0)
- 🇺🇸 **YouTube Shorts:** [LLM Tokens & Context Window Explained: It's NOT Memory!](https://www.youtube.com/shorts/ni_aN89C7bk)
- 🇺🇸 **YouTube (Curto, IBM Technology):** [Context Engineering for AI Agents: 4 Failure Modes to Avoid](https://www.youtube.com/watch?v=BwXremQ-i6I)
- 🎵 **Busca rápida no TikTok:** `context engineering AI` · `janela de contexto IA`

### 🎓 Cursos & Leituras Essenciais
- ⭐ **DeepLearning.AI + Chroma (Curso completo):** [Context Engineering](https://www.deeplearning.ai/courses/context-engineering)
- ⭐ **Anthropic Engineering (Leitura obrigatória, grátis):** [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- 📖 **LangChain Blog (Grátis):** [Context Engineering for Agents](https://www.langchain.com/blog/context-engineering-for-agents)

### 🛠️ Mini-Projeto 5: "Experimento de Context Rot & Protocolo de Handoff" (2h)
Teste uma regra escondida em texto bruto vs. contexto curado e valide uma troca de sessão limpa usando [`handoff-template.md`](./modulos/05-gestao-de-contexto/handoff-template.md).

---

# FASE 3 — Conectando a IA ao Mundo Real

## Módulo 6: APIs (Fundamentos HTTP/REST + APIs de LLMs)
📁 Pasta do módulo: [`modulos/06-apis-e-llms`](./modulos/06-apis-e-llms/)

**Conceito-chave:** Anatomia de uma chamada HTTP (`GET`/`POST`, endpoint, headers/API Key, JSON, status codes) e chamadas programáticas a APIs de LLMs com saída JSON estruturada e `.env`.

### 📱 Vídeos Curtos (1 min)
- 🇧🇷 **YouTube Shorts:** [O que é API? (Analogia do garçom)](https://www.youtube.com/shorts/bpNw4YfzHU4)
- 🇺🇸 **YouTube Shorts:** [What is an API? The waiter analogy + the 4 parts of every API call](https://www.youtube.com/shorts/5H41T2W8A3k)
- 🇺🇸 **YouTube Shorts:** [What Is an API? (Explained Simply in 45 Seconds)](https://www.youtube.com/shorts/Ooebi3TSZNo)
- 🎵 **Busca rápida no TikTok:** `o que e API garcom` · `REST API explained 60 seconds`

### 🎓 Cursos Disponíveis
- ⭐ **freeCodeCamp (Grátis, ~2–3h):** [APIs for Beginners Tutorial](https://www.freecodecamp.org/news/apis-for-beginners/) (vídeo no [YouTube](https://www.youtube.com/watch?v=GZvSYJDk-us))
- ⭐ **Postman (Grátis, trilhas práticas):** [Learn APIs with Postman](https://www.postman.com/learn/)
- ⭐ **Anthropic — Claude Academy (Grátis, ~9h):** [Building with the Claude API](https://academy.claude.com/courses/building-with-the-claude-api) (também no [Coursera](https://www.coursera.org/learn/building-with-the-claude-api))

### 🛠️ Mini-Projeto 6: "Classificador Inteligente via API (JSON Estruturado)" (2h–3h)
Faça 1 requisição `GET` pública (ex.: ViaCEP) e depois crie um script em Python ou Node.js (partindo do [`.env.example`](./modulos/06-apis-e-llms/.env.example)) que classifica 10 mensagens via API de LLM e exporta `triagem.json`.

---

## Módulo 7: MCP (Model Context Protocol)
📁 Pasta do módulo: [`modulos/07-mcp-model-context-protocol`](./modulos/07-mcp-model-context-protocol/)

**Conceito-chave:** O **"USB-C das IAs"** — protocolo aberto para conectar qualquer agente/cliente de IA a ferramentas e dados externos (*Tools*, *Resources* e *Prompts*) sem integrações sob medida.

### 📱 Vídeos Curtos (1–8 min)
- 🇧🇷 **YouTube Shorts (90s):** [O que é MCP? Explicado em 90 segundos](https://www.youtube.com/shorts/8Dl6LY0YWJk)
- 🇧🇷 **YouTube Shorts:** [O que é MCP (analogia USB-C para IA)](https://www.youtube.com/shorts/gXjM6Bk9ses)
- 🇺🇸 **YouTube Shorts (2 min):** [MCP Explained In 2 Minutes](https://www.youtube.com/shorts/D2R5zjVSgP0)
- 🇺🇸 **YouTube (Curto, IBM Technology):** [What is MCP? Integrate AI Agents with Databases & APIs](https://www.youtube.com/watch?v=eur8dUO9mvE)
- 🎵 **Busca rápida no TikTok:** `o que e MCP IA` · `Model Context Protocol explained`

### 🎓 Cursos Disponíveis
- ⭐ **Anthropic — Claude Academy (Grátis, 10 aulas + quiz):** [Introduction to Model Context Protocol](https://academy.claude.com/courses/introduction-to-model-context-protocol) (também no [Coursera](https://www.coursera.org/learn/introduction-to-model-context-protocol))
- ⭐ **DeepLearning.AI + Anthropic (Grátis):** [MCP: Build Rich-Context AI Apps with Anthropic](https://learn.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic/lesson/fkbhh/introduction)
- ⭐ **Hugging Face + Anthropic (Grátis, com certificado):** [Model Context Protocol (MCP) Course](https://huggingface.co/learn/mcp-course/en/unit0/introduction)
- 📚 **Avançado (opcional):** [Model Context Protocol: Advanced topics — Claude Academy](https://academy.claude.com/courses/model-context-protocol-advanced-topics)

### 🛠️ Mini-Projeto 7: "Plugar 2 MCPs + Criar seu Primeiro Mini MCP Server" (3h)
Conecte 2 MCPs prontos ao seu agente e construa um mini MCP Server local com 2 ferramentas (`listar_tarefas` e `adicionar_tarefa`). Detalhes em [`modulos/07-mcp-model-context-protocol/README.md`](./modulos/07-mcp-model-context-protocol/README.md).

---

## Módulo 8: n8n (Automações e Agentes de IA)
📁 Pasta do módulo: [`modulos/08-n8n-automacoes-agentes`](./modulos/08-n8n-automacoes-agentes/)

**Conceito-chave:** Orquestrar fluxos visuais conectando **Triggers**, **Nodes**, **HTTP Requests** e **AI Agent Nodes** (LLM + Memória + Tools/MCP) para automatizar processos reais.

### 📱 Vídeos Curtos (1–2 min)
- 🇧🇷 **YouTube Shorts:** [N8N, A Melhor Ferramenta de Automações e IA para Devs](https://www.youtube.com/shorts/8UbNRPmTGjk)
- 🇧🇷 **YouTube Shorts:** [N8N: crie ferramentas (MCP) e automatize processos](https://www.youtube.com/shorts/PeHJP8mkD8g)
- 🇺🇸 **YouTube Shorts (60s):** [n8n Explained in 60 Seconds — Automate Your Workflows Easily](https://www.youtube.com/shorts/zkDPUjdHP3E)
- 🇺🇸 **YouTube Shorts:** [What is n8n? Triggers, Nodes & AI Agent Node](https://www.youtube.com/shorts/3skbVJcvygA)
- 🎵 **Busca rápida no TikTok:** `n8n agente de IA` · `n8n automation tutorial`

### 🎓 Cursos Disponíveis
- ⭐ **n8n Oficial (Grátis, com certificado e badges):** [n8n Education Hub](https://n8n.io/education/) e [n8n Quickstart (Workflows + AI Agent)](https://learn.n8n.io/courses/course-v1:n8n+QS101+2026H2/about)
- ⭐ **Playlist Oficial no YouTube (7 aulas práticas):** [Let's Build an AI Agent (n8n Agents Course 1/7)](https://www.youtube.com/watch?v=O1ZOvWV7spk)

### 🛠️ Mini-Projeto 8: "Agente de Triagem & Briefing Automático no n8n" (3h)
Monte um fluxo Trigger → AI Agent Node → Google Sheets/Notion + notificação e exporte o workflow `.json` para [`modulos/08-n8n-automacoes-agentes/`](./modulos/08-n8n-automacoes-agentes/).

---

# FASE 4 — Infraestrutura Simples, Conhecimento e Qualidade

## Módulo 9: VPS (de Forma Simples)
📁 Pasta do módulo: [`modulos/09-vps-simples-docker`](./modulos/09-vps-simples-docker/)

**Conceito-chave:** Uma **VPS** é "um computador Linux alugado na nuvem, ligado 24/7". Com **SSH + firewall básico (`ufw`) + Docker Compose + HTTPS**, você hospeda seu próprio n8n e apps de IA sem complicação.

### 📱 Vídeos Curtos (30s–2 min)
- 🇧🇷 **YouTube Shorts:** [Antes de contratar uma VPS, entenda isso (vCPU, RAM, Linux, IP, SSH)](https://www.youtube.com/shorts/iYuxgn9zRUU)
- 🇺🇸 **YouTube Shorts (30s):** [What Is a VPS? Explained in 30 Seconds](https://www.youtube.com/shorts/wbHqFn15tIg)
- 🇺🇸 **YouTube Shorts:** [What a VPS Really Is (And the Security Risk — SSH & Firewall)](https://www.youtube.com/shorts/91I1lBqm7Qc)
- 🇺🇸 **YouTube (2 min, Fireship):** [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ)
- 🇺🇸 **YouTube Shorts (60s):** [What is Docker? Explained in 60 Seconds](https://www.youtube.com/shorts/tNZleWexT-U)
- 🎵 **Busca rápida no TikTok:** `o que e VPS explicado simples` · `docker explained 60 seconds`

### 🎓 Cursos & Guias Práticos
- ⭐ **Documentação Oficial n8n (Hands-on):** [Install n8n with Docker](https://docs.n8n.io/deploy/host-n8n/install-options/install-with-docker)
- 🇧🇷 **Tutorial prático (YouTube):** [n8n Self-Hosted: Installation with Docker (Complete Tutorial)](https://www.youtube.com/watch?v=OwSDm5wfDNo)
- 🇺🇸 **Tutorial iniciante de VPS (YouTube):** [A Very Simple VPS Server Tutorial for Beginners](https://www.youtube.com/watch?v=YiwBkRukugw)
- 🇺🇸 **Deploy de n8n em VPS (YouTube):** [n8n Self-Hosted Setup Tutorial (VPS)](https://www.youtube.com/watch?v=CWxoDT05ED0)

### 🛠️ Mini-Projeto 9: "Seu Primeiro Servidor de IA 24/7 com Docker" (2h–3h)
Configure uma VPS básica usando o checklist e o [`docker-compose.example.yml`](./modulos/09-vps-simples-docker/docker-compose.example.yml) para rodar seu n8n do Módulo 8 com HTTPS e persistência.

---

## Módulo 10: RAG (de Forma Simples)
📁 Pasta do módulo: [`modulos/10-rag-simples`](./modulos/10-rag-simples/)

**Conceito-chave:** **RAG (Retrieval-Augmented Generation)** é dar ao modelo uma **"prova com consulta"**: documentos → *chunks* → *embeddings* → busca vetorial → geração fundamentada com citação das fontes.

### 📱 Vídeos Curtos (1–7 min)
- 🇧🇷 **YouTube Shorts:** [O que é RAG? IA com os documentos da empresa](https://www.youtube.com/shorts/OMkm3UhbcC0)
- 🇧🇷 **YouTube Shorts:** [O que é RAG? (e por que sua IA inventa respostas)](https://www.youtube.com/shorts/41BLQEotFPw)
- 🇺🇸 **YouTube Shorts:** [The simplest RAG explanation ever](https://www.youtube.com/shorts/qxr7ovnDBHg)
- 🇺🇸 **YouTube Shorts (3 min):** [What is RAG? Retrieval-Augmented Generation in 3 Minutes](https://www.youtube.com/shorts/rS0IaAL4KvY)
- 🇺🇸 **YouTube (Curto, IBM Technology):** [What Is RAG? Retrieval-Augmented Generation Explained Simply](https://www.youtube.com/watch?v=xPMQ2cVbUTI)
- 🎵 **Busca rápida no TikTok:** `o que e RAG IA` · `RAG explained simply`

### 🎓 Cursos Disponíveis
- ⭐ **freeCodeCamp (Grátis, tutorial com projeto simples):** [RAG Explained Simply with a Real Project](https://www.freecodecamp.org/news/rag-explained-simply-with-a-real-project/)
- ⭐ **DeepLearning.AI (Curso estruturado):** [Retrieval Augmented Generation (RAG)](https://www.deeplearning.ai/courses/retrieval-augmented-generation) (também no [Coursera](https://www.coursera.org/learn/retrieval-augmented-generation-rag))
- ⭐ **freeCodeCamp no YouTube (Curso completo grátis):** [RAG Fundamentals and Advanced Techniques – Full Course](https://www.youtube.com/watch?v=ea2W8IogX80)

### 🛠️ Mini-Projeto 10: "Chat com Seus Próprios Documentos (com Citação)" (3h–4h)
Coloque 5–10 arquivos na pasta [`documentos/`](./modulos/10-rag-simples/documentos/) e monte um RAG simples (via n8n ou Python) que cita a fonte e recusa responder o que não está na base.

---

## Módulo 11: Evals (Avaliação de Prompts, RAGs e Agentes)
📁 Pasta do módulo: [`modulos/11-evals`](./modulos/11-evals/)

**Conceito-chave:** Substituir testes no "olhômetro" (*vibe checking*) por **Evals**: conjunto versionado de casos reais (**Dataset**) + corretores objetivos via código ou *LLM-as-a-Judge* (**Graders**) + comparação de taxa de acerto antes de publicar mudanças.

### 📱 Vídeos Curtos (1 min)
- 🇺🇸 **YouTube Shorts:** [What Are AI Evals? LLM Evals Explained (Part 1/7)](https://www.youtube.com/shorts/csfGtLtg3-o)
- 🇺🇸 **YouTube Shorts:** [Explaining AI Evals (Answer Key, Grader, Report Card)](https://www.youtube.com/shorts/H6oR3tVYDdM)
- 🇺🇸 **YouTube Shorts:** [AI Evals Explained: How to Test LLM Apps Before You Ship](https://www.youtube.com/shorts/8tIfyLK1NsY)
- 🇺🇸 **YouTube Shorts:** [AI Evals Explained for QA Engineers — in 60 Seconds](https://m.youtube.com/shorts/mSIzcnaa7Tk)
- 🎵 **Busca rápida no TikTok:** `AI evals explained` · `LLM evaluation tutorial`

### 🎓 Cursos Disponíveis
- ⭐ **Anthropic — Claude Academy (Grátis):** [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals)
- ⭐ **Hamel Husain & Shreya Shankar (Grátis, 17 aulas por e-mail):** [AI Evals Email Course](https://ai.hamel.dev/eval-course) + [Crash Course em 50 min (YouTube)](https://www.youtube.com/watch?v=uiza7wp1KrE)
- ⭐ **DeepLearning.AI (Grátis):** [Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents) e [Evaluating and Improving Agentic Applications](https://www.deeplearning.ai/courses/evaluating-and-improving-agentic-applications)
- 📖 **FAQ definitivo de Evals (Grátis):** [AI Evals: Everything You Need to Know — Hamel Husain](https://hamel.dev/blog/posts/evals-faq/)

### 🛠️ Mini-Projeto 11: "Bateria de Evals para o Seu Projeto RAG/API" (3h)
Partindo de [`eval_dataset.example.json`](./modulos/11-evals/eval_dataset.example.json), crie 20 casos reais, combine checks determinísticos + LLM-as-a-Judge e comprove melhoria comparando `v1 vs. v2`.

---

## ✅ Checklist Mestre de Progresso

- [ ] **M1 — AI Capabilities & Limitations:** `mapa-de-limites.md` concluído
- [ ] **M2 — AI Fluency & 4D Framework:** `playbook-4d.md` aplicado a 1 fluxo real
- [ ] **M3 — Agentic Coding 101:** Mesmo micro-app construído em 2+ ferramentas
- [ ] **M4 — Folder Structure:** Repositório auto-explicativo testado em sessão limpa
- [ ] **M5 — Gestão de Contexto:** Teste de *context rot* + rotina de `handoff.md`
- [ ] **M6 — APIs:** Script chamando API de LLM com saída JSON estruturada e `.env`
- [ ] **M7 — MCP:** 2 MCPs conectados + 1 mini MCP Server próprio rodando
- [ ] **M8 — n8n:** Fluxo com Trigger + AI Agent Node exportado em JSON
- [ ] **M9 — VPS Simples:** n8n ou app rodando 24/7 via Docker + HTTPS
- [ ] **M10 — RAG Simples:** Assistente consultando documentos com citações
- [ ] **M11 — Evals:** 20 casos de teste + comparação `v1 vs. v2` medida
