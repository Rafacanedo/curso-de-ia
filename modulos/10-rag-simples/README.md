# Módulo 10 — RAG (de Forma Simples)

## 🎯 Objetivo
Construir um sistema de "prova com consulta" para LLMs: quebrar seus próprios documentos em *chunks*, indexar em busca vetorial e gerar respostas com citação de fonte.

## 📱 Vídeos Curtos
- 🇧🇷 [O que é RAG? IA com os documentos da empresa](https://www.youtube.com/shorts/OMkm3UhbcC0)
- 🇧🇷 [O que é RAG? (e por que sua IA inventa respostas)](https://www.youtube.com/shorts/41BLQEotFPw)
- 🇺🇸 [The simplest RAG explanation ever](https://www.youtube.com/shorts/qxr7ovnDBHg)
- 🇺🇸 [What is RAG? Retrieval-Augmented Generation in 3 Minutes](https://www.youtube.com/shorts/rS0IaAL4KvY)
- 🇺🇸 [What Is RAG? Explained Simply (IBM Technology)](https://www.youtube.com/watch?v=xPMQ2cVbUTI)

## 🎓 Cursos Gratuitos
- [RAG Explained Simply with a Real Project — freeCodeCamp](https://www.freecodecamp.org/news/rag-explained-simply-with-a-real-project/)
- [Retrieval Augmented Generation (RAG) — DeepLearning.AI](https://www.deeplearning.ai/courses/retrieval-augmented-generation)
- [RAG Fundamentals and Advanced Techniques — YouTube / freeCodeCamp](https://www.youtube.com/watch?v=ea2W8IogX80)

## 🛠️ Mini-Projeto (3h–4h)
1. Adicione 5 a 10 arquivos (`.md` ou `.pdf`) na pasta [`documentos/`](./documentos/).
2. Construa o fluxo RAG (via **n8n** ou **Python** com ChromaDB/FAISS).
3. Exija no prompt: responder **apenas** com base nos trechos recuperados, citando o arquivo-fonte e recusando perguntas fora da base.

## ✅ Critério de Conclusão ("Done")
- [ ] 5 perguntas presentes nos documentos respondidas com citação correta.
- [ ] 2 perguntas fora da base recusadas sem alucinação.
