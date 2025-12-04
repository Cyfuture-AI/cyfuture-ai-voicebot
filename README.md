# Cyfuture AI Voicebot

Cyfuture AI Voicebot is built to automate conversations over phone calls using real-time speech recognition, natural language understanding and workflow orchestration. It is designed for support teams, lead generation, appointment booking and many other use cases.

## Features
- Real-time voice recognition
- Multi-language support
- Intent and sentiment detection
- Custom call flows
- CRM and API integrations
- Scalable outbound and inbound call handling

## Tech Stack
- ASR (Automatic Speech Recognition)
- LLM-based NLU
- Webhooks / REST APIs
- Cloud telephony integrations

## Folder structure (opinionated)
cyfuture-ai-voicebot/
├─ README.md
├─ package.json
├─ .gitignore
├─ LICENSE
├─ env.example            # env variables you must set
├─ src/
│  ├─ server.js           # main express server
│  ├─ config/
│  │  └─ index.js
│  ├─ routes/
│  │  └─ voice.js         # webhooks & public endpoints
│  ├─ controllers/
│  │  └─ voiceController.js
│  ├─ services/
│  │  ├─ telephony.js     # abstract telephony operations (TTS, play, hangup)
│  │  ├─ asr.js           # speech -> text (wrapper)
│  │  ├─ nlu.js           # intent extraction / LLM wrapper
│  │  └─ callflow.js      # callflow engine
│  ├─ flows/
│  │  └─ default_callflow.json
│  ├─ utils/
│  │  └─ logger.js
│  └─ data/
│     └─ contacts.json
└─ tests/
   └─ unit/

## Contact
sales@cyfuture.cloud
