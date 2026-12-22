# Módulo 06 — APIs (REST + LLM APIs)

## 🎯 Objetivo
Dominar requisições HTTP (`GET`/`POST`, headers, JSON, status codes) e construir seu primeiro script chamando uma API de LLM com saída JSON estruturada.

## 📱 Vídeos Curtos
- 🇧🇷 [O que é API? (Analogia do garçom)](https://www.youtube.com/shorts/bpNw4YfzHU4)
- 🇺🇸 [What is an API? The waiter analogy + the 4 parts of every API call](https://www.youtube.com/shorts/5H41T2W8A3k)
- 🇺🇸 [What Is an API? (Explained Simply in 45 Seconds)](https://www.youtube.com/shorts/Ooebi3TSZNo)

## 🎓 Cursos Gratuitos
- [APIs for Beginners — freeCodeCamp](https://www.freecodecamp.org/news/apis-for-beginners/)
- [Learn APIs with Postman](https://www.postman.com/learn/)
- [Building with the Claude API — Claude Academy](https://academy.claude.com/courses/building-with-the-claude-api)

## 🛠️ Mini-Projeto (2h–3h)
1. Faça uma chamada `GET` pública (ex.: `https://viacep.com.br/ws/01001000/json/`) via `curl` ou Postman.
2. Copie [`.env.example`](./.env.example) para `.env` (nunca versione o `.env`!).
3. Escreva um script Python ou Node.js que classifica 10 mensagens via API de LLM retornando JSON estruturado (`categoria`, `urgencia`, `resumo`, `proxima_acao`).

## ✅ Critério de Conclusão ("Done")
- [ ] Requisição pública testada e inspecionada.
- [ ] Script gerando `triagem.json` válido sem chaves expostas no repositório.
