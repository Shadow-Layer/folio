# WashWiki

WashWiki is a Shona-first sanitation education knowledge store for rural communities in Bikita District, Zimbabwe. It organizes water safety, handwashing, sanitation, and disease-prevention guidance in structured bilingual JSON content.

## Scope

The repository provides canonical questions, English and Shona phrasing variations, short answers, optional steps and warnings, follow-up prompts, and tags for intent matching. It is designed as a content foundation for downstream chatbot, API, and intent-recognition services.

## Technology

- Structured bilingual JSON content
- JavaScript content-store implementation
- Node.js tests
- Python/Flask API and Vercel deployment configuration

## Status and verification

The repository describes the knowledge store and future chatbot retrieval phases. It does not independently verify production conversation quality or downstream adoption. The repository also notes that process-memory conversation state and temporary analytics storage are reset or lost across Vercel function instances.

The live URL at [washwiki.alvinphiri.online](https://washwiki.alvinphiri.online) responded with HTTP 200 and exposed the “Wash Wiki Chat” page title. End-to-end bilingual response behavior was not independently verified during this portfolio update.

- [Source repository](https://github.com/Shadow-Layer/washwiki)
