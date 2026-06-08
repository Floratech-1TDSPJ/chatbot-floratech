# 🤖 FloraTechBot

Chatbot de IA da plataforma **Floratech**, desenvolvido para monitoramento climático e risco de incêndio em áreas rurais do Brasil.

Desenvolvido para a **Global Solution 2026/1 — FIAP | Turma 1TDSPJ**

---

## 📌 Sobre

O FloraTechBot é um assistente virtual integrado ao **Telegram** e ao **Webchat** do site da Floratech. Ele responde perguntas sobre risco de queimadas, chuvas, previsão do tempo e dicas de prevenção para as cinco macro-regiões do Brasil, com suporte a mensagens de voz (STT e TTS).

---

## ✅ Funcionalidades

- Consulta de risco de queimadas por região
- Consulta de chuvas e alertas climáticos
- Previsão do tempo por macro-região
- Dicas de prevenção a incêndios
- Informações sobre impactos ambientais
- Suporte a áudio: transcrição (STT) e resposta em voz (TTS)
- Memória de sessão por usuário

---

## 🛠️ Tecnologias

- IBM Watson Assistant
- IBM Watson Speech-to-Text (pt-BR)
- IBM Watson Text-to-Speech — voz Isabela (pt-BR)
- Node-RED
- Telegram Bot API

---

## 📁 Arquivos

| Arquivo | Descrição |
|---|---|
| `FloraTechBot.json` | Export do Watson Assistant (intenções, entidades e diálogo) |
| `flows.json` | Fluxo de integração Node-RED |

---

## 🚀 Como usar

1. Importe o `FloraTechBot.json` no IBM Watson Assistant
2. Importe o `flows.json` no Node-RED
3. Configure as credenciais dos nós Watson e Telegram
4. Clique em Deploy
5. Acesse o bot pelo Telegram: **@Flora_TechBot**

---

## 🔗 Links

- Repositório principal: [github.com/Floratech-1TDSPJ](https://github.com/Floratech-1TDSPJ)
- Bot no Telegram: [@Flora_TechBot](https://t.me/Flora_TechBot)
