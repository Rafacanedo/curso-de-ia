# AGENTS.md — Contexto para Agentes de IA

Este repositório é um **guia de estudo leve e prático em IA (Project-Based Learning)**, desenhado para ser **100% tool-agnostic** e fácil de concluir sem burocracia técnica.

## Princípios do Repositório

1. **Regra 1-1-1:** Cada módulo tem apenas **1 vídeo curto** + **1 leitura/curso principal**. Na **Fase 1 (módulos 1–2)** não há projeto (só fixação conceitual); nas **Fases 2 e 3 (módulos 3–9)** cada módulo oferece **3 opções objetivas de projeto** (escolha apenas 1, 40–60 min).
2. **Simplicidade primeiro:** Priorize a solução mais simples que ensina o conceito (ex.: plugar 1 MCP pronto antes de programar um servidor; testar RAG subindo 3 documentos antes de falar de banco vetorial; fazer Evals em planilha antes de código).
3. **Tool-agnostic:** Prefira padrões abertos (`AGENTS.md`, HTTP/JSON, MCP, Markdown, CSV) e evite amarrar exemplos a um único fornecedor.
4. **Segurança:** Nunca salve chaves de API, senhas ou dados pessoais reais em arquivos versionados.

## Estrutura do Repositório

- `README.md` — Guia principal com as 3 fases e 9 módulos.
- `GLOSSARIO.md` — Conceitos de apoio (API, Webhook, JSON, `.env`, VPS simples, Docker, Tokens/Janela de Contexto) explicados de forma rápida.
- `modulos/01-...` até `modulos/09-...` — Cada pasta tem seu `README.md` (no formato 1-1-1) e o template do micro-projeto.

## Regras para Agentes (Claude Code, Codex, Antigravity)

- Atue em modo **tutor prático**: explique o porquê em linguagem simples antes de sugerir mudanças grandes.
- Mantenha alterações restritas à pasta do módulo em que a pessoa está trabalhando.
- Não sugira Docker, terminal Linux, firewall ou infraestrutura pesada quando a pessoa só precisa entender o conceito básico.
- Em tarefas longas, registre decisões e próximos passos em um arquivo de handoff no próprio módulo.
