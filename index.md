# Pavel Liashkov

Senior Backend Engineer | AI/ML Engineer | Python Expert | 2.4M+ PyPI Downloads

- [LinkedIn](https://www.linkedin.com/in/liashkov/)
- [GitHub](https://github.com/bigbag)
- [Kaggle](https://www.kaggle.com/bigbag1983) (Competitions Expert, top 1%)
- [Credly](https://www.credly.com/users/pavel-liashkov/badges#credly)
- [LeetCode](https://leetcode.com/u/bigbag/)

---

## Summary

Senior Backend Engineer with 12+ years building production Python systems on AWS and Kubernetes: multi-agent LLM pipelines, RAG systems, microservices at 200M+ records/day. Daily stack: FastAPI, PostgreSQL, Redis, Docker, CI/CD. Open-source libraries at 2.4M+ PyPI downloads (220K+ monthly). Current focus: agentic AI workflows, prompt engineering, MLOps.

---

## Technical Skills

### Languages & Expertise
- **Python** (12+ years): FastAPI, Starlette, Django, Flask, asyncio
- **Go** (6+ years): Microservices, concurrent systems
- **Protocols**: gRPC, REST, GraphQL, Protocol Buffers, MCP (Model Context Protocol), AG-UI

### AI/ML & Data Science
- **LLM Integration**: Large language models (LLMs), PydanticAI, OpenAI GPT, Anthropic Claude, DeepSeek, prompt engineering, function calling
- **Agentic Systems**: Multi-agent pipelines, FastMCP, MCP tool servers, agentic workflows, LLM evaluation, groundedness checks
- **ML Frameworks**: PyTorch, Sentence-Transformers, BERT, KeyBERT, FastEmbed
- **Optimization**: ONNX Runtime (INT8/AVX512 quantization), CPU-optimized inference
- **Applied ML**: Keyword relevance scoring, keyword suggestions, bid optimization
- **RAG Systems**: Vector embeddings, semantic search, pgvector, DuckDB VSS, hybrid search (HNSW + BM25 + FTS)
- **NLP**: NLTK, language detection, multilingual models

### Databases & Storage
- **SQL**: PostgreSQL (including pgvector), MySQL, ClickHouse
- **NoSQL/Cache**: Redis
- **Data Warehouses**: Snowflake, StarRocks (OLAP), BigQuery

### Cloud & Infrastructure
- **Amazon Web Services (AWS)**: ECS, EC2, RDS, S3, CloudWatch, IAM, Bedrock
- **Containers & Deployment**: Kubernetes (CKA certified), Docker, Helm, Werf
- **Workflow**: Apache Airflow (certified), Celery, RabbitMQ, streaq
- **CI/CD**: Jenkins, GitHub Actions, GitLab CI/CD, ArgoCD

### Observability & Monitoring
- **Metrics**: Prometheus, Grafana, custom exporters
- **Tracing**: LangSmith, Pydantic Logfire, distributed tracing
- **Logging**: Structured logging, request ID tracking
- **Error Tracking**: Sentry

### Security & Authentication
- **Secrets Management**: HashiCorp Vault, Kubernetes service accounts
- **Cryptography**: RSA/AES hybrid encryption, JWT tokens, JWS/JWE
- **Authentication & Compliance**: OAuth 2.0, OpenID Connect (OIDC), Auth0, PCI DSS, authentication/authorization systems

### Additional Technologies
- **Message Queues**: Kafka, RabbitMQ, Redis Streams
- **Browser Automation**: Playwright
- **API Integration**: Apple Search Ads, Google Cloud Platform, OpenAI, Anthropic
- **Data Processing**: Pandas, Polars, PyArrow, SQLAlchemy, Alembic

---

## Professional Experience

### Backend Engineer, SplitMetrics
*July 2022 – Present*

- Led development of a 21-agent LLM research system in Python/PydanticAI for App Store competitive intelligence; parallel execution, AG-UI SSE streaming, and run cancellation
- Built a 53-tool FastMCP service with RAG over pgvector and DuckDB VSS; hybrid HNSW + BM25 + FTS retrieval and INT8-quantized ONNX embeddings keep queries under 100 ms
- Scheduled Deep Search runs four agents on streaq/Redis with retries and partial results
- Implemented OAuth 2.0/OpenID Connect authentication with Auth0, JWT/JWKS, and org access controls
- Offline LLM evaluation combines deterministic checks, an LLM judge, and groundedness scoring against tool-returned data; memory extraction rejects unsupported app IDs and names
- Built BERT/ONNX keyword analysis with sub-second responses at 5K+ requests/s; added PyTorch sentence-embedding relevance services and configurable bid-optimization runs over BigQuery data
- Airflow pipelines (Snowflake/StarRocks/BigQuery) process 200M+ records/day at 99.9% uptime
- Run services on AWS (ECS, RDS, S3, Bedrock) and Kubernetes with Jenkins CI/CD; LLM traffic routes across OpenRouter, DeepSeek, and Ollama with automatic fallback

### Senior Software Engineer, Exness
*August 2016 – April 2022*

- Designed a payment processing platform: 22+ microservices, JWS multi-signature validation, state machine invoice lifecycle, Kafka reconciliation across 50+ payment providers
- Integrated Bitcoin Core RPC and USDT-OMNI crypto deposits/withdrawals with wallet management and blockchain confirmation tracking
- Conducted 400+ technical interviews and hired 20+ engineers across backend and platform teams
- Implemented PCI DSS compliant authentication with HashiCorp Vault credential management and JWS cryptographic signing
- Built a KYC verification rules engine integrating 12+ MetaTrader servers, SumSub, and multi-database connectivity

### Software Engineer, Game Stream Joint LLC
*August 2014 – August 2016*

- Built a microservice-based coupon system. Led the premium shop redesign, which increased engagement and sales
- Developed APIs for external platform integration using Python, Django, PostgreSQL, and Redis

### Software Developer, Mobispot Social Systems
*October 2012 – August 2014*

- Led development of billing systems for payment terminals and vending machines using Python, Flask, and MySQL
- Created online shop for NFC tags and integrated social network features

---

## Open Source Contributions

### Embedded Firmware & Tools
- [papyrix-reader](https://github.com/bigbag/papyrix-reader): C++20 e-reader firmware for ESP32-C3/S3 with Xteink and Seeed reTerminal Sticky targets. Reads EPUB, FB2, Markdown, and other formats with Knuth-Plass line breaking and Arabic/Thai/CJK text layout. Touch controls, SD-card updates, Calibre, LocalSend, and AirPrint-compatible printing. 524 stars
- [papwick](https://github.com/bigbag/papwick): C++ app platform for M5Stack TriviaPOD (ESP32-S3) with 13 apps, AMOLED touch UI, Wi-Fi voice chat, and power management
- [epub-to-xtc-converter](https://github.com/bigbag/epub-to-xtc-converter): Browser and Node.js CLI EPUB optimizer and XTC/XTCH converter. CREngine WASM rendering, batch conversion, image optimization, and hyphenation in 42 languages. 139 stars
- [papyrix-flasher](https://github.com/bigbag/papyrix-flasher): Go CLI for flashing ESP32-C3/S3 firmware. Implements the Espressif ROM protocol with automatic device detection, image validation, and MCU mismatch checks. 25 stars

### Popular Python Libraries (2.4M+ total downloads, 220K+ monthly)
- [starlette-request-id](https://github.com/bigbag/starlette-request-id): Pure ASGI middleware for Starlette with request-ID generation, context propagation, and response headers. [120K downloads/month](https://clickpy.clickhouse.com/dashboard/starlette-request-id), 1.4M total
- [request-id-helper](https://github.com/bigbag/request-id-helper): Context-local request IDs for Python logging and async tasks, with scope cleanup on completion, errors, and cancellation. [100K downloads/month](https://clickpy.clickhouse.com/dashboard/request-id-helper), 970K total
- [starlette-i18n](https://github.com/bigbag/starlette-i18n): gettext localization for Starlette with language negotiation and per-request locale isolation

### AI/ML & Developer Tools
- [microrag](https://github.com/bigbag/microrag): Python RAG library with ONNX embeddings, read-only SQLite snapshots, memory-mapped vectors, and semantic/BM25 search
- [tknpack](https://github.com/bigbag/tknpack): Token-optimized Pydantic serialization (TOON/PLOON), up to 60% fewer LLM tokens vs JSON with full round-trip fidelity
- [pi-ml](https://github.com/bigbag/pi-ml): TypeScript ML research toolkit for the pi coding agent. Tracks experiments and artifacts, profiles datasets, manages cross-validation, checks data leakage, and searches ArXiv and the web
- [mcpsnag](https://github.com/bigbag/mcpsnag): Go CLI for MCP server testing over HTTP, with session reuse, SSE streaming, and Claude Code/Codex integrations
- [lfsnag](https://github.com/bigbag/lfsnag): Go CLI for Pydantic Logfire trace analysis: offline SQLite queries, slow spans, exceptions, and Claude Code/Codex integrations
- [mva-hackathon-2026](https://github.com/bigbag/mva-hackathon-2026): SageBio/MVA rare-disease hackathon (2026). Track 1 variant prediction scored 100.0 rank points (F-max 1.000) and identified the causal BUB1B variant pair

---

## Education

- **Master of Science in Information Technology (MSIT)**, University of the People (3.97 GPA) (2025)
- **Master's Degree in Theoretical Physics**, Kemerovo State University (2005)

---

## Certifications

- [**CKA: Certified Kubernetes Administrator**](https://www.credly.com/badges/24122208-e39b-4052-80fd-19f49ed1176b/public_url)
- [**Astronomer Certification for Apache Airflow 2 Fundamentals**](https://www.credly.com/badges/9148e9ff-f4a8-4028-a3d3-a34c0acdb77a)
- [**Professional Scrum Developer™ I (PSD I)**](https://www.credly.com/badges/f3c7117f-ac89-4160-919f-995082f365f5)
- [**Machine Learning Engineer Nanodegree**](https://github.com/bigbag/bigbag.github.io/blob/main/certifications/udacity_ml.pdf) (Udacity)
- [**Go Developer Professional Training Course**](https://github.com/bigbag/bigbag.github.io/blob/main/certifications/yandex_golang.pdf) (Yandex)
- [**AI Agents Course Certificate**](https://github.com/bigbag/bigbag.github.io/blob/main/certifications/hf_agents_course_2025.pdf) (Hugging Face, 2025)
- [**OxML 2024**](https://github.com/bigbag/bigbag.github.io/blob/main/certifications/oxml_2024.pdf): Oxford Machine Learning Summer School — ML theory, Health & Bio, Representation Learning & Generative AI
- Coursera Specializations: [Generative AI for Software Development](https://www.coursera.org/account/accomplishments/professional-cert/BSV952W3S4QC), [Agentic AI and AI Agents for Leaders](https://www.coursera.org/account/accomplishments/specialization/G84HKWXVXANF), [Data Structures and Algorithms](https://coursera.org/verify/specialization/8NKLJFF5QKZW), [Self-Driving Cars](https://coursera.org/verify/specialization/EDTCKBT5H78J), [Project Management](https://www.coursera.org/account/accomplishments/specialization/OTHQOGV48PRK), [Python 3 Programming](https://coursera.org/verify/specialization/59EV37F9US56), [Algebra](https://coursera.org/verify/specialization/QDWV3BG7QAWM), [Rocket Science 101](https://www.coursera.org/account/accomplishments/specialization/E7D87UJMA0CC)

---

## Kaggle

- [Competitions Expert](https://www.kaggle.com/bigbag1983): top 1% (rank 1,539 of 229,057; best rank 1,525), checked December 2026
- Silver medal in [ARC Prize 2026 - ARC-AGI-3](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3): 79th of 4,923 teams (top 1.6%)
- 5 bronze medals: cell tracking (Biohub), ARC-AGI (2026 NeuroGolf Championship), fraud detection (IEEE-CIS), credit risk (Home Credit), housing prices (Sberbank)
- [Biohub - Cell Tracking During Development](https://www.kaggle.com/competitions/biohub-cell-tracking-during-development): 261st of 3,947 teams (top 6.6%)
- 61 listed competitions: 56 completed and 5 active

---

## Languages

- **English**: Professional working proficiency
- **Russian**: Native

---
