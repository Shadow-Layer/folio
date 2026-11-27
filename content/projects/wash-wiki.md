# Wash-wiki

Wash-wiki is a sanitation education chatbot knowledge base focused on Bikita District, Zimbabwe. Its Shona-first, bilingual guidance covers water safety, handwashing, sanitation, and disease prevention for rural communities.

## Architecture and technology

The repository contains structured JSON content modules, a Python Flask API and web chat, and modular conversation and response logic. The API documentation describes a message endpoint and an optional WhatsApp webhook integration.

## Content and behavior

- Bilingual Shona and English questions, short answers, steps, warnings, and follow-up prompts.
- Guidance organized into water safety, handwashing, sanitation, and disease prevention.
- A documented API response includes the selected intent, language, steps, warnings, and fallback or escalation indicators.

## Status and limitations

The live page identifies itself as "Wash Wiki Chat", but its interactive behavior was not verified. The repository documentation notes that conversation state is process-local and analytics use temporary storage on Vercel; neither is durable or shared across function instances.

## Links

- [Open Wash-wiki](https://washwiki.alvinphiri.online)
- [Wash-wiki source repository](https://github.com/Shadow-Layer/washwiki)
- [Repository README](https://github.com/Shadow-Layer/washwiki/blob/main/README.md)
- [Flask API documentation](https://github.com/Shadow-Layer/washwiki/blob/main/api/README.md)
