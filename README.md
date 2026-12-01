# HR Compliance RAG Bot

> Modular full-stack prototype for document-grounded HR policy assistance.

[Portfolio case study](https://rugvedi-portfolio.vercel.app/projects/hr-compliance-rag)

## Overview
Developed during an AI in Cybersecurity internship to help employees retrieve relevant policy information through a conversational interface. This is the most modular full-stack snapshot among the three related repositories, based on its frontend component structure and deployment documentation.

## Technology stack
| Layer | Technology |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Authentication | NextAuth, backend authentication routes |
| Backend | Python, FastAPI |
| Retrieval | Document processing, vector retrieval, historical FAISS artifacts |
| Deployment | Frontend/backend deployment documentation |

## Architecture
```mermaid
flowchart TD
 A[Admin documents] --> B[Document processing]
 B --> C[Vector index]
 D[Employee question] --> E[Retrieval API]
 C --> E
 E --> F[Contextual answer workflow]
```

## Implementation
- Employee chat and administrator document management.
- Reusable frontend UI and feature components.
- Typed API clients, authentication and upload hooks.
- Separate backend document, authentication and retrieval services.

## Repository structure
- `frontend/components/` — reusable UI, chat and document features
- `frontend/lib/` — API clients, hooks and types
- `backend/app/` — API and retrieval services
- [Deployment checklist](DEPLOYMENT_CHECKLIST.md) and [deployment notes](PRODUCTION_DEPLOY.md)

## Related snapshots
| Repository | Distinction |
|---|---|
| [hr-compliance-rag-bot](https://github.com/rugvedi-patil/hr-compliance-rag-bot) | Earlier combined frontend/backend snapshot |
| [backend-rag-bot](https://github.com/rugvedi-patil/backend-rag-bot) | Backend-only development snapshot |

These are iterations of one project, not three independent applications. Later RAG experiments are not assumed to be implemented in this snapshot.

## Validation and security scope
The internship prototype was demonstrated using two policy documents. No quantified retrieval accuracy or production security audit is claimed. Review authentication, document isolation, grounding and prompt-injection resistance before production use.

**Configuration review required:** this historical repository tracks environment files. Remove them from version control, rotate any exposed credentials and review repository history before deploying. Do not load untrusted serialized vector-store artifacts. Setup and deployment have not been revalidated for this documentation update.
