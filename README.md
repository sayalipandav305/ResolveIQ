# ResolveIQ — AI-Powered IT Support & Incident Management Platform

ResolveIQ is a full-stack IT support and incident management platform designed to help support teams manage incidents, track service-level agreements (SLAs), access internal knowledge, and use AI-assisted workflows to improve support operations.

The platform combines a Java Spring Boot backend, React frontend, PostgreSQL with pgvector, and locally hosted LLMs through Ollama.

**Core principle:** AI assists support teams with recommendations and knowledge retrieval, while humans remain in control of decisions and actions.

---

## Project Status

**Development status:** Core application implemented and running locally.

Work completed so far includes:

- Full-stack application setup with React and Spring Boot.
- PostgreSQL database integration using Docker.
- Ticket and incident management interface.
- Authentication and role-based application structure.
- SLA tracking and ticket information.
- Knowledge base and document retrieval functionality.
- AI Knowledge Assistant integrated with Ollama.
- Local LLM and embedding model setup.
- Docker Compose environment for application services.
- Successful end-to-end testing of the AI Knowledge Assistant using a local language model.

Some additional AI workflows and integration tests still require verification.

---

## Tech Stack

| Layer               | Technologies               |
| ------------------- | -------------------------- |
| Frontend            | React 19, TypeScript, Vite |
| Styling             | Tailwind CSS 4             |
| Data Fetching       | TanStack Query             |
| Backend             | Java 21, Spring Boot 3.5   |
| Security            | Spring Security            |
| Database            | PostgreSQL 17              |
| Vector Search       | pgvector                   |
| ORM                 | Spring Data JPA            |
| Database Migrations | Flyway                     |
| AI Integration      | Spring AI, Ollama          |
| LLM                 | Llama 3.2 (3B)             |
| Embeddings          | nomic-embed-text           |
| Infrastructure      | Docker, Docker Compose     |
| Charts              | Recharts                   |

---

## Implemented Functionality

### 1. Incident & Ticket Management

- Create and manage IT support tickets.
- View ticket details and descriptions.
- Track ticket status and priority.
- View requester, assignee, category, and support team information.
- Access ticket conversation, files, and activity sections.
- View possible duplicate incidents.

### 2. SLA Tracking

- Display first-response and resolution deadlines.
- Track SLA status for individual incidents.
- Identify tickets that are on track or require attention.

### 3. Knowledge Base

- Support internal knowledge resources and documentation.
- Retrieve relevant documentation to answer support questions.
- Use retrieved passages as supporting context for answers.

### 4. AI Knowledge Assistant

- Integrated a locally hosted LLM through Ollama.
- Uses Llama 3.2 (3B) for response generation.
- Uses nomic-embed-text for text embeddings.
- Retrieves relevant knowledge-base passages to provide context.
- Provides source references and document match information.
- Includes a rule-based fallback when the language model is unavailable.

**Verified:** Successfully tested a knowledge-base question about responding to a phishing link. The application generated an LLM-based answer and displayed supporting document references.

### 5. AI-Assisted Architecture

The application includes an AI execution layer with configuration for:

- AI provider selection.
- Request timeouts.
- Retry attempts and backoff.
- Worker thread configuration.
- Circuit-breaker thresholds and cooldown.
- Fallback handling when AI services are unavailable.

AI-assisted ticket triage and resolution workflows are part of the project architecture, but their complete end-to-end behavior has not yet been independently verified.

### 6. Authentication & Application Structure

- Spring Security integration.
- Role-oriented application structure.
- Demo login for local testing.
- Protected application workflows.

---

## Architecture

```text
                    ┌──────────────────────┐
                    │      React UI        │
                    │  React + TypeScript  │
                    └──────────┬───────────┘
                               │
                         REST API
                               │
                    ┌──────────▼───────────┐
                    │    Spring Boot       │
                    │       Backend        │
                    ├──────────────────────┤
                    │ Spring Security      │
                    │ Ticket Management    │
                    │ SLA Management       │
                    │ Knowledge Base       │
                    │ AI Execution Layer   │
                    └───────┬───────┬──────┘
                            │       │
                  ┌─────────▼──┐  ┌─▼────────────────┐
                  │ PostgreSQL │  │     Ollama       │
                  │ + pgvector│  │                  │
                  └────────────┘  │ Llama 3.2 (3B)   │
                                  │ nomic-embed-text │
                                  └──────────────────┘
```

---

## Local Development Setup

### Prerequisites

- Java 21
- Node.js and npm
- Docker Desktop
- Docker Compose

### 1. Clone the Repository

```bash
git clone https://github.com/sayalipandav305/ResolveIQ.git
cd ResolveIQ
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Update the environment variables in `.env` as required.

**Important:** Never commit `.env` or expose database passwords, API keys, or JWT secrets.

### 3. Start the Application

```bash
docker compose up -d --build
```

The database, backend, frontend, and Mailpit services are configured through Docker Compose.

### 4. Access the Application

| Service    | Local URL                                      |
| ---------- | ---------------------------------------------- |
| Frontend   | [http://localhost:3000](http://localhost:3000) |
| Backend    | [http://localhost:8080](http://localhost:8080) |
| Mailpit    | [http://localhost:8025](http://localhost:8025) |
| PostgreSQL | localhost:5433                                 |

The PostgreSQL host port is configured as 5433 in the local environment because port 5432 was already occupied.

---

## Local AI Setup with Ollama

ResolveIQ supports local AI execution through Ollama.

### 1. Start Ollama

```bash
docker compose --profile ai up -d ollama
```

### 2. Download the Models

```bash
docker compose exec ollama ollama pull llama3.2:3b
```

```bash
docker compose exec ollama ollama pull nomic-embed-text
```

### 3. Configure the AI Environment

Set the following configuration in `.env`:

```env
AI_PROVIDER=ollama
AI_TIMEOUT=180s
AI_READ_TIMEOUT=210s
AI_WORKER_THREADS=1

OLLAMA_BASE_URL=http://ollama:11434
OLLAMA_CHAT_MODEL=llama3.2:3b
OLLAMA_EMBEDDING_MODEL=nomic-embed-text
```

### 4. Restart the Backend

```bash
docker compose up -d --force-recreate backend
```

### 5. Verify the Models

```bash
docker compose exec ollama ollama list
```

Expected models:

- `llama3.2:3b`
- `nomic-embed-text`

---

## Demo Access

The local demo environment includes a sample account:

| Field    | Value                                                                |
| -------- | -------------------------------------------------------------------- |
| Email    | [maya.patel@northwind.example](mailto\:maya.patel@northwind.example) |
| Password | Demo\@12345                                                          |

Use these credentials only with the local demo environment. Do not use demo credentials in a production deployment.

---

## Testing & Verification

The following have been verified during local development:

| Component           | Verification                                                 |
| ------------------- | ------------------------------------------------------------ |
| Docker environment  | Services started successfully                                |
| PostgreSQL          | Running through Docker Compose                               |
| Spring Boot backend | Running locally                                              |
| React frontend      | Running locally                                              |
| Ollama              | Running and healthy                                          |
| Llama 3.2 (3B)      | Model downloaded and generation tested                       |
| nomic-embed-text    | Model downloaded                                             |
| Knowledge Assistant | Successfully generated an answer using Ollama                |
| Knowledge retrieval | Relevant passages and source references displayed            |
| AI fallback         | Rule-based fallback observed when model generation timed out |

**Still to verify:**

- Complete AI ticket-triage workflow.
- Complete AI resolution-suggestion workflow.
- Full database integration-test suite.
- Broader end-to-end testing of all application workflows.
- Production deployment and performance testing.

---

## Project Structure

```text
ResolveIQ/
│
├── backend/
│   ├── src/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── docs/
│
├── .github/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## Engineering Highlights

- Full-stack development using Java, Spring Boot, React, and TypeScript.
- Containerized development environment using Docker Compose.
- Relational data management with PostgreSQL.
- Vector database capabilities through pgvector.
- Local LLM integration using Ollama.
- Embedding-based knowledge retrieval.
- AI timeout, retry, and fallback handling.
- Human-in-the-loop approach for AI-assisted support workflows.

---

## Future Improvements

The following are potential next steps rather than completed features:

- Complete verification of AI ticket triage and resolution suggestions.
- Run and document the full integration-test suite.
- Improve AI response latency and retrieval quality.
- Expand end-to-end workflow testing.
- Prepare a production deployment configuration.

---

## Author

**Sayali Pandav**

GitHub: [@sayalipandav305](https://github.com/sayalipandav305)

---

*ResolveIQ — Making IT support smarter with AI-assisted incident management.*
