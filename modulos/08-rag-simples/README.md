# Módulo 08 — RAG Simples (~45 min)

> **Regra 1-1-1:** 1 vídeo curto · 1 leitura principal · 1 projeto prático (escolha **1 das 3 opções**).
> Sem configurar banco vetorial agora! Teste primeiro em ferramenta pronta para sentir o conceito de **resposta com citação**.

- **Vídeo curto:** 🇧🇷 [O que é RAG? IA com os documentos da empresa](https://www.youtube.com/shorts/OMkm3UhbcC0)
- **Principal:** 🇧🇷 [Aprenda os fundamentos de RAG e MCP — freeCodeCamp PT](https://www.freecodecamp.org/portuguese/learn/learn-rag-mcp-fundamentals)

## 🛠️ Projeto Prático — Escolha 1 das 3 opções

- **Opção A — NotebookLM (mais rápido, zero setup):** suba 3 PDFs/artigos de estudo ou trabalho, faça 5 perguntas presentes nos textos (checando as citações clicáveis) + 2 perguntas fora dos arquivos.
- **Opção B — Projeto / Gem / GPT com Arquivos:** crie um Projeto (Claude, ChatGPT ou Gemini) com 3 documentos anexados e instrução fixa de **citação + recusa quando não constar**, rodando os mesmos 5 + 2 testes.
- **Opção C — Chat com Docs no n8n:** importe um template simples de RAG/Chat com PDF no n8n (aproveitando o M7), aponte para 3 arquivos e rode as 5 + 2 perguntas.

### Passo a passo objetivo
1. Separe **3 documentos reais** (sem dados sigilosos) e, se quiser, guarde cópia em [`documentos/`](./documentos/).
2. Configure a opção escolhida exigindo: *"Responda apenas com base nos arquivos. Cite o nome do arquivo. Se não constar, diga que não encontrou."*
3. Rode **5 perguntas dentro da base** + **2 perguntas fora da base**.
4. Preencha os resultados em [`teste-rag.md`](./teste-rag.md).

## ✅ Concluído quando:
- [ ] 5 perguntas presentes nos documentos respondidas com citação correta.
- [ ] 2 perguntas fora da base recusadas sem alucinação.
- [ ] [`teste-rag.md`](./teste-rag.md) preenchido.

<details>
<summary>Quero ir além (Opcional)</summary>

- 🇧🇷 Short: [O que é RAG? (e por que sua IA inventa respostas)](https://www.youtube.com/shorts/41BLQEotFPw)
- 🇺🇸 Projeto guiado: [RAG Explained Simply with a Real Project — freeCodeCamp](https://www.freecodecamp.org/news/rag-explained-simply-with-a-real-project/)
- 🇺🇸 Curso open-source (dez/2026): [DataTalksClub/llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp)
- 🇺🇸 Notebooks (nov/2026): [NirDiamant/RAG_Techniques](https://github.com/nirdiamant/RAG_Techniques)
- 🟡 Coursera (legenda PT): [Retrieval Augmented Generation (RAG)](https://www.coursera.org/learn/retrieval-augmented-generation-rag)

</details>
