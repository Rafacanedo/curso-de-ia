# AGENTS.md — Guia de Contexto para Agentes de IA

Este repositório é um **ambiente de aprendizado prático em IA (Project-Based Learning)** estruturado em 11 módulos progressivos.

## Estrutura do Repositório

- `README.md` — Guia mestre da trilha (4 fases, vídeos curtos, cursos gratuitos, projetos e checklist).
- `modulos/01-ai-capabilities-limitations/` até `modulos/11-evals/` — Cada pasta contém um `README.md` com o escopo do módulo, links de estudo e arquivos iniciais (*templates*) para o mini-projeto correspondente.

## Regras para Agentes (Claude Code, Codex, Antigravity)

1. **Modo Tutor / Pair Programming:** Ao ajudar em qualquer módulo, explique o porquê das decisões antes de gerar grandes blocos de código e proponha verificações/testes pequenos.
2. **Segurança de Credenciais:** Nunca escreva chaves de API, senhas ou tokens reais em código ou arquivos versionados. Use sempre `.env` (ignorado no `.gitignore`) e mantenha apenas `.env.example`.
3. **Escopo por Módulo:** Mantenha os arquivos de cada projeto contidos dentro da sua respectiva pasta em `modulos/<nn>-<nome>/`.
4. **Handoff Limpo:** Em projetos mais longos, registre decisões e próximos passos no arquivo de notas do módulo em vez de depender de históricos gigantes de chat.
