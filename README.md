Engineering Mastery: The Inside-Out Journey

[![CI](https://github.com/salainiyo/engineering-mastery-journey/actions/workflows/ci.yml/badge.svg)](https://github.com/salainiyo/engineering-mastery-journey/actions/workflows/ci.yml)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/)

"Complexity is the enemy of reliability. To own the system, you must understand the architecture from the first line to the final deployment."

The Mission

A record of high-intensity transition from abstraction-reliant development to Architectural Sovereignty. The focus is on mastering the underlying logic of backend systems, data engineering, computer vision, and autonomous AI.

Core Principles

Systems over Snippets: No code is implemented without a deep understanding of its role in the larger architecture.

Integrity by Default: 90%+ test coverage is the baseline.

Vision & Intelligence: Mastering the lifecycle of data—from pixels and text to private orchestration.

How to use this repository

Each numbered folder is a phase exercise, not a finished product. The tables
below link phases to the public projects where the same ideas are applied in
production-shaped code. Start with `01-task-cli` for persistence basics, then
`02-ETL-app` for ingestion, and use the project links for worked examples of
later phases.

Technical Milestones

Statuses are derived from code in the public repos: Covered / Partial / Planned.

| Phase | Project | Core Objective | Repo(s) | Status |
| --- | --- | --- | --- | --- |
| 01 | Task System | Manual state persistence & schema logic | [01-task-cli](https://github.com/salainiyo/engineering-mastery-journey/tree/main/01-task-cli), [auto-apply-alain](https://github.com/salainiyo/auto-apply-alain) | Covered |
| 02 | ETL Pipeline | Idempotent data ingestion & integrity guards | [02-ETL-app](https://github.com/salainiyo/engineering-mastery-journey/tree/main/02-ETL-app), [public-trading-engine](https://github.com/salainiyo/public-trading-engine), [xauusd-research-pipeline](https://github.com/salainiyo/xauusd-research-pipeline), [auto-apply-alain](https://github.com/salainiyo/auto-apply-alain) | Covered |
| 03 | Auth Infrastructure | Identity management & JWT claim validation | [auto-apply-alain](https://github.com/salainiyo/auto-apply-alain), [pdf-to-audio](https://github.com/salainiyo/pdf-to-audio), [public-trading-engine](https://github.com/salainiyo/public-trading-engine), [cooperative-system-management](https://github.com/salainiyo/cooperative-system-management) | Covered |
| 04 | Deployment Fortress | Automated verification & CI/CD pipelines | [cooperative-system-management](https://github.com/salainiyo/cooperative-system-management), [pdf-to-audio](https://github.com/salainiyo/pdf-to-audio), [public-trading-engine](https://github.com/salainiyo/public-trading-engine), [xauusd-research-pipeline](https://github.com/salainiyo/xauusd-research-pipeline) | Covered |
| 05 | CV Foundations | Image processing, edge detection, thresholding (OpenCV) | — | Planned |
| 06 | CV Deployment | Hosting CNN/YOLO models; multipart image uploads | — | Planned |
| 07 | Docker Stack | Orchestrating API + DB + Redis + CV inference containers | [pdf-to-audio](https://github.com/salainiyo/pdf-to-audio), [public-trading-engine](https://github.com/salainiyo/public-trading-engine) | Covered |
| 08 | Relational Power | Complex relational logic & N+1 query optimization | [08 prototype](https://github.com/salainiyo/engineering-mastery-journey/tree/main/08), [03-simple-app](https://github.com/salainiyo/engineering-mastery-journey/tree/main/03-simple-app), [cooperative-system-management](https://github.com/salainiyo/cooperative-system-management) | Covered |
| 09 | Event Logistics | Decoupling slow CV/AI tasks via message queues | [pdf-to-audio](https://github.com/salainiyo/pdf-to-audio), [auto-apply-alain](https://github.com/salainiyo/auto-apply-alain), [public-trading-engine](https://github.com/salainiyo/public-trading-engine) | Covered |
| 10 | RAG Engine | Semantic retrieval using document embeddings | [xauusd-research-pipeline](https://github.com/salainiyo/xauusd-research-pipeline) (FastEmbed + Chroma; cited evidence → strategy briefs) | Covered |
| 11 | Observability | Prometheus/Grafana monitoring for system health | [cooperative-system-management](https://github.com/salainiyo/cooperative-system-management) | Covered |
| 12 | Cloud IaC | Provisioning secure infrastructure via Terraform | [cooperative-system-management](https://github.com/salainiyo/cooperative-system-management) | Covered |
| 13 | Agentic Logic | Autonomous tool-use and "Thinking" loops | [auto-apply-alain](https://github.com/salainiyo/auto-apply-alain) (LLM role extraction), [xauusd-research-pipeline](https://github.com/salainiyo/xauusd-research-pipeline) (MCP tool-use loop) | Partial |
| 14 | Sovereign Vision | Self-hosting private CV/LLM models on isolated hardware | — | Planned |
| 15 | Orchestrated Systems | Multi-system agent collaboration | — | Planned |

Coverage: 10 phases covered, 1 partial, 4 planned. The phase-to-project index is also on the [profile README](https://github.com/salainiyo/salainiyo).

The Stack

Core: Python 3.12+, FastAPI, SQLModel

Infrastructure: Docker, Redis, PostgreSQL, Terraform, RabbitMQ

Vision: OpenCV, PyTorch, YOLO (Object Detection), Mediapipe

Intelligence: LangChain, ChromaDB, Ollama, CrewAI
