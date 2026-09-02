# Hi, I'm Dmitriy 👋

**Python Backend Developer** focused on building reliable backend services, APIs, integrations, automation tools, and product infrastructure.

I work primarily with **Python, FastAPI, PostgreSQL, SQLAlchemy, Redis, asynchronous processing, and background workers**.

My experience includes designing APIs and data models, implementing business logic, integrating external systems, working with asynchronous workflows, optimizing database access, and improving reliability of backend services.

I’m available for **freelance, contract, and long-term backend projects**.

---

## How I Can Help

I can help with:

* **Backend development** — FastAPI / Django services, REST APIs, business logic
* **API integrations** — third-party services, ERP/1C, email, webhooks and external APIs
* **Async & background processing** — asyncio, Celery, TaskIQ, RabbitMQ, scheduled jobs
* **Database work** — PostgreSQL schema design, migrations, query optimization
* **Existing Python projects** — debugging, refactoring, performance and reliability improvements
* **Automation** — parsers, data processing, internal tools and backend scripts
* **Realtime features** — WebSocket updates, task progress and live statuses
* **Deployment-ready backend** — Docker, configuration, logging, tests and CI/CD

I’m comfortable both joining an existing codebase and building a backend service from scratch.

---

## Selected Products

### Mayak — Website Monitoring & External Infrastructure Control

[**mayakpulse.ru →**](https://mayakpulse.ru)

**Mayak** is a B2B monitoring platform that continuously checks websites, APIs, and public-facing infrastructure from the outside.

The goal is to detect problems before users or clients report them and provide a clear view of the current technical state of a service.

**Core functionality:**

* website and API availability monitoring;
* periodic HTTP checks;
* SSL/TLS certificate monitoring and expiration tracking;
* domain and DNS checks;
* external infrastructure diagnostics;
* Telegram alerts;
* incident-oriented monitoring;
* public status pages;
* service health history;
* scheduled background checks.

The system is designed around asynchronous monitoring workloads and clear separation between the core domain and infrastructure-specific integrations.

**Engineering focus:**

`FastAPI` · `PostgreSQL` · `asyncio` · `HTTP` · `DNS` · `TLS` · `background workers` · `monitoring` · `reliability` · `notifications`

---

### Reppi — Offline-First Workout Tracker

[**reppy.ru →**](https://reppy.ru)

**Reppi** is a mobile-first workout planner and training journal for people who train independently in the gym.

The product is designed to make an active workout as frictionless as possible: the user opens the app, sees the planned session, records results, and continues training without constantly navigating through forms or making unnecessary decisions.

The application also works in unstable network conditions through an **offline-first architecture**.

**Core functionality:**

* workout plans and reusable training programs;
* exercise catalog;
* exercise substitutions;
* active workout sessions;
* sets, repetitions and working weight tracking;
* rest and workout timing;
* RIR / perceived difficulty tracking;
* workout history;
* progress by exercise;
* progress charts;
* workout preview before starting;
* local workout drafts;
* offline mode;
* queued mutations and synchronization;
* optimistic UI updates;
* installable PWA.

The backend is implemented as a **modular monolith**, while offline synchronization is built around local state, queued mutations, deduplication, and incremental synchronization with the server.

**Stack:**

`FastAPI` · `SQLAlchemy` · `PostgreSQL` · `React` · `TypeScript` · `React Query` · `IndexedDB` · `PWA`

**Engineering focus:**

`offline-first architecture` · `synchronization` · `API design` · `domain modeling` · `optimistic updates` · `product backend development`

---

### RECALL.EXE — Developer Knowledge & Interview Training

[**recall.dvzverev.ru →**](https://recall.dvzverev.ru)

**RECALL.EXE** is a developer-focused knowledge retention and technical interview training system.

Instead of being another general-purpose note-taking app, Recall turns technical knowledge into a continuous active learning loop:

```text
LEARN
  ↓
CAPTURE
  ↓
QUESTION
  ↓
RECALL
  ↓
REVIEW
  ↓
ANALYZE
  ↓
REPEAT
```

Users create concise technical notes, attach recall questions to them, retrieve answers from memory, and let the system decide what should be repeated next.

**Core functionality:**

* Markdown-based technical knowledge base;
* hierarchical topics;
* linked notes and backlinks;
* recall questions attached to notes;
* active recall sessions;
* spaced repetition;
* FSRS-based scheduling;
* daily review planning;
* review backlog redistribution;
* weak-area detection;
* technical interview sessions;
* mistake tracking;
* keyboard-first navigation;
* global command palette;
* retro developer-oriented interface.

One of the central backend problems is **review load balancing**.

The spaced-repetition algorithm determines an ideal date for each review:

```text
ideal_due_at
```

while an additional planning layer determines when the review should actually appear in the user's daily workload:

```text
planned_due_at
```

This allows the system to smooth review spikes across several days while keeping weak and critically overdue knowledge prioritized.

Recall also distinguishes between newly created questions and questions already introduced into the learning cycle, preventing a large batch of newly written material from immediately creating an unmanageable review queue.

**Stack:**

`Python` · `FastAPI` · `PostgreSQL` · `SQLAlchemy` · `Pydantic` · `FSRS` · `React` · `TypeScript`

**Engineering focus:**

`scheduling algorithms` · `load balancing` · `domain logic` · `spaced repetition` · `PostgreSQL` · `testing` · `system design`

---

## Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white" alt="RabbitMQ">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white" alt="Pytest">
</p>

### Backend

`Python` · `FastAPI` · `Django` · `Django REST Framework` · `Pydantic` · `SQLAlchemy` · `Alembic`

### Data

`PostgreSQL` · `MySQL` · `Redis` · `SQL`

### Async & Messaging

`asyncio` · `Celery` · `TaskIQ` · `RabbitMQ` · `background workers`

### APIs & Integrations

`REST API` · `WebSocket` · `OData` · `SMTP/IMAP` · `webhooks` · `external APIs`

### Engineering

`Docker` · `Linux` · `Git` · `CI/CD` · `pytest` · `logging` · `metrics` · `observability`

---

## What I Work With

### Backend Engineering

* REST API design and implementation
* asynchronous Python and I/O-bound workloads
* background processing
* external service integrations
* WebSocket and realtime updates
* authentication and authorization
* validation and error handling
* retries and timeouts
* idempotent operations

### PostgreSQL & Data

* relational data modeling
* SQLAlchemy 2 / AsyncSession
* transactions
* isolation levels
* MVCC
* indexing
* query optimization
* `EXPLAIN ANALYZE`
* migrations
* connection pooling
* ORM performance
* N+1 detection

### Reliability

* graceful shutdown
* background job reliability
* retry strategies
* failure handling
* structured logging
* health checks
* metrics and tracing
* external service degradation

---

## Good Fit For

I’m especially interested in projects involving:

* SaaS products;
* backend-heavy MVPs;
* internal business systems;
* API integrations;
* automation;
* data processing;
* PostgreSQL-heavy applications;
* asynchronous workloads;
* background processing;
* monitoring and infrastructure tooling;
* extending or modernizing an existing Python backend.

---

## What You Can Expect

* clear communication about scope and progress;
* readable and maintainable code;
* pragmatic architecture without unnecessary complexity;
* attention to failure scenarios and edge cases;
* tests around important backend behavior;
* Git-based development;
* documented setup and deployment;
* realistic technical trade-offs instead of overengineering.

---

## Let's Work Together

Have a backend task, integration, automation idea, or an existing Python project that needs improvement?

Send me a short description of the project, the current stack, and what you need to build or fix.

**Telegram:** [@zverev_dmitry](https://t.me/zverev_dmitry)

Available for **freelance, contract, and long-term project work**.
