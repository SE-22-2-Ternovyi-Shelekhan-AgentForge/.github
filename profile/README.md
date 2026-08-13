<p align="center">
  <img src="agentforge-icon.png" alt="AgentForge" width="120" />
</p>

<h1 align="center">AgentForge</h1>

<p align="center">
  Build teams of AI agents that solve tasks together — locally, on your own models.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-9-512BD4?logo=dotnet&logoColor=white" alt=".NET 9" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/LangGraph-supervisor-1C3C3C?logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Ollama-local_LLM-000000?logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/RabbitMQ-messaging-FF6600?logo=rabbitmq&logoColor=white" alt="RabbitMQ" />
  <img src="https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white" alt="Docker" />
</p>

<p align="center">
  <b>English</b> · <a href="#agentforge--українською">Українська</a>
</p>

---

## What is AgentForge

AgentForge lets you assemble a **team of specialized AI agents** — an analyst, a developer, a reviewer, or any roles you define — and hand it a task. A supervisor coordinates the work: it decides who speaks next, passes context between agents, and composes the final answer. You watch the discussion unfold in real time, token by token.

All inference runs **locally through Ollama** — no external APIs, no data leaving your machine.

## A quick tour

The path of a single message through the system:

```mermaid
flowchart LR
    U[👤 User] --> W[🌐 Web SPA<br/>React 19 + SignalR]
    W --> G[🚪 Gateway<br/>YARP · rate limiting · CORS]
    G --> O[🎼 Orchestrator<br/>ASP.NET Core · JWT · EF Core]
    O <--> DB[(SQL Server)]
    O <--> MQ[🐇 RabbitMQ]
    MQ <--> WK[🤖 Worker ×N<br/>LangGraph supervisor]
    WK <--> LLM[🦙 Ollama<br/>qwen2.5:7b · GPU]
    O -. real-time tokens .-> W
```

1. **You send a message** in the web app — pick a team of agents and describe the task.
2. **The gateway** receives the request: it enforces rate limits, handles CORS, and proxies onward.
3. **The orchestrator** is the heart of the system. It authenticates you via JWT, persists teams, sessions, and conversation history in SQL Server, and publishes the task to a queue.
4. **Workers** are stateless Python services that scale out to multiple replicas. Each runs a LangGraph graph where the supervisor routes the turn between agents: the analyst frames the requirements, the developer writes code, the reviewer checks it.
5. **Ollama** generates responses on a local GPU.
6. **Tokens flow back** through RabbitMQ → orchestrator → SignalR — and you watch each agent "type" its answer live, with syntax highlighting and markdown.

## Repositories

| Repository | Role | Stack |
|---|---|---|
| [`agentforge`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge) | ☂️ Umbrella: full-stack docker-compose, submodules for every service | Docker Compose |
| [`agentforge-web`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-web) | 🌐 SPA: authentication, team builder, streaming chat | React 19, Vite, SignalR |
| [`agentforge-gateway`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-gateway) | 🚪 API gateway: reverse proxy, rate limiting, health checks | ASP.NET Core, YARP |
| [`agentforge-orchestrator`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-orchestrator) | 🎼 Core: users, teams, sessions, agent routing | ASP.NET Core, EF Core, SignalR |
| [`agentforge-worker-service`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-worker-service) | 🤖 LLM task executor: multi-agent graph with a supervisor | Python, LangGraph, LangChain |

## Quick start

All you need is Docker. Clone the umbrella repository with submodules and bring the stack up:

```bash
git clone --recurse-submodules https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge.git
cd agentforge
docker compose up -d --build
```

The first run pulls the `qwen2.5:7b` model into Ollama automatically. Then:

- **Web app** — http://localhost:3000
- **API via gateway** — http://localhost:5000
- **RabbitMQ management** — http://localhost:15672

Sign up, create a team of agents, describe their roles — and give it your first task.

> 💡 If an NVIDIA GPU is available, inference uses it automatically — generation speeds up by an order of magnitude.

## Key features

- 🧠 **Multi-agent orchestration** — the LangGraph supervisor decides dynamically which agent acts next, or follows a predefined route
- ⚡ **Real-time streaming** — every agent's tokens are streamed to the browser over SignalR
- 🔐 **JWT authentication** — teams and sessions are isolated per user
- 🏠 **Fully local** — your own models via Ollama, with no external dependencies
- 📈 **Horizontal scaling** — stateless workers, competing RabbitMQ consumers
- 🩺 **Production practices** — health checks, rate limiting, DB migrations on startup, CI with tests and coverage

---

<h1 align="center" id="agentforge--українською">AgentForge</h1>

<p align="center">
  Платформа для створення команд ШІ-агентів, які спільно розв'язують задачі — локально, на ваших моделях.
</p>

<p align="center">
  <a href="#agentforge">English</a> · <b>Українська</b>
</p>

---

## Що таке AgentForge

AgentForge дозволяє зібрати **команду спеціалізованих ШІ-агентів** — аналітика, розробника, ревʼюера чи будь-які інші ролі — і поставити їй задачу. Супервізор координує роботу: вирішує, хто говорить наступним, передає контекст між агентами та формує підсумкову відповідь. Ви спостерігаєте за обговоренням у реальному часі, токен за токеном.

Уся інференція виконується **локально через Ollama** — жодних зовнішніх API, жодних витоків даних.

## Невеликий тур

Шлях одного повідомлення через систему:

```mermaid
flowchart LR
    U[👤 Користувач] --> W[🌐 Web SPA<br/>React 19 + SignalR]
    W --> G[🚪 Gateway<br/>YARP · rate limiting · CORS]
    G --> O[🎼 Orchestrator<br/>ASP.NET Core · JWT · EF Core]
    O <--> DB[(SQL Server)]
    O <--> MQ[🐇 RabbitMQ]
    MQ <--> WK[🤖 Worker ×N<br/>LangGraph supervisor]
    WK <--> LLM[🦙 Ollama<br/>qwen2.5:7b · GPU]
    O -. токени в реальному часі .-> W
```

1. **Ви пишете повідомлення** у веб-застосунку — обираєте команду агентів і ставите задачу.
2. **Шлюз** приймає запит: перевіряє ліміти, CORS та проксіює далі.
3. **Оркестратор** — серце системи. Автентифікує вас через JWT, зберігає команди, сесії та історію розмов у SQL Server і публікує задачу в чергу.
4. **Воркери** — Python-сервіси без стану, масштабуються реплікам. Кожен запускає граф LangGraph, де супервізор маршрутизує хід між агентами: аналітик формулює вимоги, розробник пише код, ревʼюер перевіряє.
5. **Ollama** генерує відповіді на локальній GPU.
6. **Токени летять назад** через RabbitMQ → оркестратор → SignalR — і ви бачите, як кожен агент «друкує» свою відповідь наживо, з підсвіткою коду та markdown.

## Репозиторії

| Репозиторій | Роль | Стек |
|---|---|---|
| [`agentforge`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge) | ☂️ Umbrella: docker-compose повного стеку, сабмодулі всіх сервісів | Docker Compose |
| [`agentforge-web`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-web) | 🌐 SPA: автентифікація, конструктор команд, чат зі стрімінгом | React 19, Vite, SignalR |
| [`agentforge-gateway`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-gateway) | 🚪 API-шлюз: reverse proxy, rate limiting, health checks | ASP.NET Core, YARP |
| [`agentforge-orchestrator`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-orchestrator) | 🎼 Ядро: користувачі, команди, сесії, маршрутизація агентів | ASP.NET Core, EF Core, SignalR |
| [`agentforge-worker-service`](https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge-worker-service) | 🤖 Виконавець LLM-задач: мультиагентний граф із супервізором | Python, LangGraph, LangChain |

## Швидкий старт

Потрібен лише Docker. Клонуйте umbrella-репозиторій із сабмодулями та підніміть стек:

```bash
git clone --recurse-submodules https://github.com/SE-22-2-Ternovyi-Shelekhan-AgentForge/agentforge.git
cd agentforge
docker compose up -d --build
```

Перший запуск завантажить модель `qwen2.5:7b` в Ollama автоматично. Далі:

- **Веб-застосунок** — http://localhost:3000
- **API через шлюз** — http://localhost:5000
- **RabbitMQ management** — http://localhost:15672

Зареєструйтесь, створіть команду агентів, опишіть ролі — і поставте першу задачу.

> 💡 За наявності NVIDIA GPU інференція автоматично використовує відеокарту — це прискорює генерацію на порядок.

## Ключові можливості

- 🧠 **Мультиагентна оркестрація** — супервізор LangGraph динамічно вирішує, який агент діє наступним, або виконує заздалегідь заданий маршрут
- ⚡ **Стрімінг у реальному часі** — токени кожного агента транслюються у браузер через SignalR
- 🔐 **JWT-автентифікація** — команди та сесії ізольовані між користувачами
- 🏠 **Повністю локально** — власні моделі через Ollama, без зовнішніх залежностей
- 📈 **Горизонтальне масштабування** — воркери без стану, конкурентні споживачі RabbitMQ
- 🩺 **Production-практики** — health checks, rate limiting, міграції БД на старті, CI з тестами та покриттям

---

<p align="center">
  <sub>Diploma project · Software Engineering Department, NURE · 2026<br/>Дипломний проєкт кафедри програмної інженерії ХНУРЕ · 2026</sub>
</p>
