FloraTechBot

Chatbot de IA da plataforma **Floratech**, desenvolvido para monitoramento climático e risco de incêndio em áreas rurais do Brasil.

Desenvolvido para a **Global Solution 2026/1 — FIAP | Turma 1TDSPJ**

======================================================================

Sobre

O FloraTechBot é um assistente virtual integrado ao **Telegram** e ao **Webchat** do site da Floratech. Ele responde perguntas sobre risco de queimadas, chuvas, previsão do tempo e dicas de prevenção para as cinco macro-regiões do Brasil, com suporte a mensagens de voz (STT e TTS).

======================================================================

Funcionalidades

- Consulta de risco de queimadas por região
- Consulta de chuvas e alertas climáticos
- Previsão do tempo por macro-região
- Dicas de prevenção a incêndios
- Informações sobre impactos ambientais
- Suporte a áudio: transcrição (STT) e resposta em voz (TTS)
- Memória de sessão por usuário

======================================================================

Tecnologias

- IBM Watson Assistant
- IBM Watson Speech-to-Text (pt-BR)
- IBM Watson Text-to-Speech — voz Isabela (pt-BR)
- Node-RED
- Telegram Bot API

======================================================================

Arquivos

| Arquivo | Descrição |
|---|---|
| `FloraTechBot.json` | Export do Watson Assistant (intenções, entidades e diálogo) |
| `flows.json` | Fluxo de integração Node-RED |

======================================================================

Como usar

1. Importe o `FloraTechBot.json` no IBM Watson Assistant
2. Importe o `flows.json` no Node-RED
3. Configure as credenciais dos nós Watson e Telegram
4. Clique em Deploy
5. Acesse o bot pelo Telegram: **@Flora_TechBot**

======================================================================

Links

- Repositório principal: [github.com/Floratech-1TDSPJ](https://github.com/Floratech-1TDSPJ)
- Bot no Telegram: [@Flora_TechBot](https://t.me/Flora_TechBot)

Credenciais:

======================================================================

Telegram:

Token : 8988546274:AAHXR-k0JwYN9jQoG7OdoCcbES5oHMvxoQQ
Url : https://t.me/Flora_TechBot

======================================================================
Watson-Assistent:

Webchat : https://web-chat.global.assistant.watson.appdomain.cloud/preview.html?region=https://integrations.us-south.assistant.watson.appdomain.cloud&integrationID=bff5218c-5bbb-4fa0-b519-aedfa2277129&serviceInstanceID=17b1816c-9ace-4e29-9af9-9b91c042aacf
ID : 1d208d23-babf-4f20-aedd-ac8982967347
ApiKey : wmn9kg7qprI7yqcLj1ebD8iOwYq69Z_pqW2wE6ZkMA7f
URL : https://api.us-south.assistant.watson.cloud.ibm.com/instances/17b1816c-9ace-4e29-9af9-9b91c042aacf

======================================================================

Text to Speech:

ApiKey : pUrytttC_E8TkHOSt8KA_oSq8bvNKgr9fi8Ac89b-N9r
Url : https://api.us-south.text-to-speech.watson.cloud.ibm.com/instances/ea99b6a1-c0ab-4cc2-871c-6f9be3859f47

======================================================================

Speech to Text: 

ApiKey : hr_2bF8SRe4Mf6_0nUXlGNs-kS946r_4rRDi4XdAAknz
Url : https://api.us-south.speech-to-text.watson.cloud.ibm.com/instances/8ec78111-edb4-4f8c-8c5f-f316898c56b4

======================================================================