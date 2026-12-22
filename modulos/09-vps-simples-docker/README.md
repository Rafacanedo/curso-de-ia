# Módulo 09 — VPS (de Forma Simples com Docker)

## 🎯 Objetivo
Perder o medo de servidor Linux e subir seu próprio n8n (ou app de IA) rodando 24/7 com Docker Compose, segurança básica e HTTPS.

## 📱 Vídeos Curtos
- 🇧🇷 [Antes de contratar uma VPS, entenda isso](https://www.youtube.com/shorts/iYuxgn9zRUU)
- 🇺🇸 [What Is a VPS? Explained in 30 Seconds](https://www.youtube.com/shorts/wbHqFn15tIg)
- 🇺🇸 [What a VPS Really Is (And the Security Risk)](https://www.youtube.com/shorts/91I1lBqm7Qc)
- 🇺🇸 [Docker in 100 Seconds — Fireship](https://www.youtube.com/watch?v=Gjnup-PuquQ)

## 🎓 Guias & Tutoriais
- [Install n8n with Docker — Documentação Oficial](https://docs.n8n.io/deploy/host-n8n/install-options/install-with-docker)
- 🇧🇷 [n8n Self-Hosted com Docker (Tutorial Completo)](https://www.youtube.com/watch?v=OwSDm5wfDNo)
- 🇺🇸 [A Very Simple VPS Server Tutorial for Beginners](https://www.youtube.com/watch?v=YiwBkRukugw)

## 🛠️ Mini-Projeto (2h–3h)
1. Provisione uma VPS Ubuntu simples (2 vCPU / 2–4 GB RAM).
2. Configure chave SSH e firewall mínimo (`ufw allow 22,80,443/tcp && ufw enable`).
3. Instale Docker + Docker Compose e adapte [`docker-compose.example.yml`](./docker-compose.example.yml) com HTTPS (Caddy/Traefik ou Cloudflare Tunnel).
4. Importe o workflow do Módulo 8 e confirme que ele roda com seu notebook desligado.

## ✅ Critério de Conclusão ("Done")
- [ ] Serviço acessível por HTTPS.
- [ ] Reinício do container testado mantendo dados persistentes.
