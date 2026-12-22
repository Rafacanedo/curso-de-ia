# 📖 Glossário Rápido (Consulte Quando Precisar)

Você **não** precisa fazer um curso inteiro de API, servidor ou Docker antes de começar a trabalhar com IA. Use este glossário como consulta rápida de 1 minuto sempre que algum termo aparecer nos módulos.

Legenda de idiomas: `🇧🇷 PT-BR` · `🟡 EN c/ legenda PT` · `🇺🇸 EN`

---

### API (Application Programming Interface)
Uma ponte padrão que permite que um aplicativo peça dados ou execute ações em outro sistema sem precisar enxergar como ele funciona por dentro.
- **Analogia:** É o **garçom** do restaurante — você faz o pedido na mesa, ele leva até a cozinha e traz o prato pronto.
- **Vídeo curto:** 🇧🇷 [O que é API? (Analogia do garçom)](https://www.youtube.com/shorts/bpNw4YfzHU4) · 🇺🇸 [What is an API? Waiter analogy + 4 parts](https://www.youtube.com/shorts/5H41T2W8A3k)

### Webhook
Um endereço (URL) que fica esperando um evento acontecer em outro app para disparar uma ação automaticamente — muito usado como gatilho (*trigger*) no n8n.
- **Analogia:** É uma **campainha digital** — em vez de você abrir a porta toda hora para ver se chegou alguém (consulta manual), a campainha toca no momento exato em que algo acontece.

### JSON e `.env`
**JSON** é o formato de texto organizado (chaves e valores entre `{ }`) que os sistemas e IAs usam para trocar dados. **`.env`** é um arquivo secreto local onde você guarda suas chaves de API/senhas — ele **nunca** deve ser enviado ao GitHub (por isso está no `.gitignore`).
- **Analogia:** O **JSON** é uma **ficha preenchida**; o **`.env`** é o **cofre** das chaves fora do repositório.

### VPS (Virtual Private Server) — de forma simples
Um computador Linux alugado na nuvem que fica ligado 24/7 com endereço IP próprio, usado para rodar automações (como o n8n) ou apps mesmo com o seu notebook desligado.
- **Quando usar (sem complicar):** No começo, use **n8n Cloud trial** ou **templates de deploy em 1 clique** em vez de configurar servidor, SSH e firewall na mão.
- **Analogia:** Um **apartamento alugado** em um prédio na nuvem — você controla seu espaço sem precisar comprar o prédio inteiro.
- **Vídeo curto:** 🇧🇷 [Antes de contratar uma VPS, entenda isso](https://www.youtube.com/shorts/iYuxgn9zRUU) · 🇺🇸 [What Is a VPS? Explained in 30 Seconds](https://www.youtube.com/shorts/wbHqFn15tIg)

### Docker
Ferramenta que empacota um programa junto com tudo que ele precisa para funcionar, garantindo que ele rode igual no seu computador e em qualquer servidor.
- **Analogia:** Uma **marmita pronta** (ou contêiner de navio) — onde você abrir, o conteúdo vem inteiro e funcionando igual.
- **Vídeo curto:** 🇺🇸 [What is Docker? Explained in 60 Seconds](https://www.youtube.com/shorts/tNZleWexT-U)

### Tokens & Janela de Contexto
**Tokens** são os pedacinhos de texto que a IA lê e escreve (cerca de 3–4 letras por token). A **janela de contexto** é o limite máximo de tokens que a IA consegue considerar em uma única conversa/chamada — ela não é memória permanente.
- **Analogia:** Uma **mesa de trabalho** — só o que está em cima da mesa naquele momento a IA consegue usar; se lotar demais, coisas antigas caem da mesa.
- **Vídeo curto:** 🇧🇷 [O que é janela de contexto? Por que a IA esquece](https://www.youtube.com/shorts/AAQ7LBRfx2k)

---

<details>
<summary><strong>Quero ir além (Opcional): APIs e VPS/Docker na prática</strong></summary>

Se um dia quiser colocar a mão na massa em código ou servidor próprio:
- 🟡 [APIs for Beginners — freeCodeCamp](https://www.freecodecamp.org/news/apis-for-beginners/) (EN; vídeo no YouTube com legenda PT)
- 🇺🇸 [Install n8n with Docker — Documentação Oficial](https://docs.n8n.io/deploy/host-n8n/install-options/install-with-docker)
- 🇺🇸 [n8n-io/self-hosted-ai-starter-kit](https://github.com/n8n-io/self-hosted-ai-starter-kit) (atualizado em dez/2026)

</details>
