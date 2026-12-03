# Travel Planner AI ✈️

**Turn a travel idea into a structured trip plan with flights, hotel suggestions, and a day-by-day itinerary.**

Travel Planner AI is a full-stack travel planning application built with FastAPI, LangGraph, and Groq. It combines flight status data from AviationStack with hotel research from Tavily, then uses a language model to assemble a practical travel plan. PostgreSQL stores workflow checkpoints, while a browser interface lets users generate, copy, and export their plans as PDFs.

> Example request: “Plan a 7-day trip from Delhi to Tokyo with hotels, sightseeing, and an estimated budget of ₹2 lakh.”

## Features

- **Natural-language planning:** Describe a destination, trip duration, origin, and budget in one request.
- **Flight information:** Resolve supported countries, cities, and airport codes into routes and retrieve available flight status data.
- **Hotel research:** Find hotel information through Tavily search, with source links in the underlying search results.
- **Structured itineraries:** Generate a trip summary, flight information, hotel suggestions, daily itinerary, estimated budget, and recommendations.
- **Persistent workflow state:** Save LangGraph checkpoints in PostgreSQL under a thread ID, which the browser retains between requests.
- **Browser experience:** Render Markdown responses, show loading and error states, copy results, and download a PDF.
- **API access:** Submit requests through a JSON endpoint or explore FastAPI's interactive documentation.

## Architecture

```mermaid
flowchart TD
    UI[Browser: HTML, CSS, JavaScript] --> API[FastAPI: POST /api/travel]
    API --> F[Flight agent]
    F --> H[Hotel agent]
    H --> I[Itinerary agent]
    I --> R[Final response agent]
    F <--> A[AviationStack API]
    H <--> T[Tavily Search API]
    I <--> G[Groq LLM]
    R <--> G
    R --> API
    API --> UI
    PG[(PostgreSQL checkpoints)] --- W[LangGraph workflow state]
    W --- F
    W --- H
    W --- I
    W --- R
```

The graph runs four nodes sequentially. The flight and hotel nodes collect external information; the itinerary and final response nodes call Groq to turn those results into a readable plan. Shared typed state carries the request, messages, tool results, and itinerary through the workflow.

This project demonstrates API integration, stateful workflow orchestration, structured model prompting, database-backed checkpointing, and a complete browser-to-backend request flow.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, Jinja2, Marked, html2pdf.js |
| Web API | FastAPI, Pydantic, Uvicorn |
| Workflow | LangGraph, LangChain |
| Model provider | Groq; configurable with `GROQ_MODEL` |
| External data | Tavily, AviationStack, airportsdata, pycountry |
| Persistence | PostgreSQL, Psycopg, LangGraph PostgresSaver |
| Packaging | Docker |

## Run locally

### 1. Create an environment

From the project directory, create and activate a Python 3.12 environment:

```bash
conda create -n Travel-Planner-AI python=3.12 -y
conda activate Travel-Planner-AI
python -m pip install -r requirements.txt
```

### 2. Configure credentials

Create a `.env` file in the project root:

```dotenv
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=postgresql://user:password@host:5432/database?sslmode=require
GROQ_MODEL=openai/gpt-oss-120b
DEFAULT_ORIGIN_IATA=DAC
PORT=8080
```

| Variable | Purpose |
| --- | --- |
| `GROQ_API_KEY` | Authenticate model requests. |
| `TAVILY_API_KEY` | Authenticate hotel research requests. |
| `AVIATIONSTACK_API_KEY` | Authenticate flight lookups; missing credentials produce a flight-tool error message. |
| `DATABASE_URL` | Reachable PostgreSQL connection string. The app adds `sslmode=require` when absent. |
| `GROQ_MODEL` | Optional model override; defaults to `openai/gpt-oss-120b`. Your account must have access. |
| `DEFAULT_ORIGIN_IATA` | Optional fallback origin; defaults to Dhaka (`DAC`). Specify an origin in requests for clearer routes. |
| `PORT` | Optional local port for `python app.py`; defaults to `8080`. |

Use a PostgreSQL database with SSL support and credentials permitted to create the checkpoint tables. Database connection and checkpoint setup happen during backend import, so the database must be available before startup. Keep real credentials out of version control.

### 3. Start the application

```bash
python app.py
```

Open **http://127.0.0.1:8080**. Interactive API documentation is available at **http://127.0.0.1:8080/docs**.

If that port is occupied:

```bash
PORT=9000 python app.py
```

For the command-line planning interface:

```bash
python test.py
```

`test.py` runs a real request through the backend and external services; it is a manual demo script.

## API example

```bash
curl -X POST http://127.0.0.1:8080/api/travel \
  -H 'Content-Type: application/json' \
  -d '{"message":"Plan a 5-day trip from Delhi to Tokyo with hotels and sightseeing"}'
```

A successful response includes `success`, `thread_id`, `answer`, `flight_results`, `hotel_results`, `itinerary`, and `llm_calls`. Pass the returned `thread_id` in later requests to reuse that workflow thread.

| Endpoint | Purpose |
| --- | --- |
| `GET /` | Travel planner interface |
| `POST /api/travel` | Generate a plan from `message` and an optional `thread_id` |
| `GET /health` | Basic application status; does not check external service health |
| `GET /docs` | Interactive OpenAPI documentation |

## Docker

The included Dockerfile runs Uvicorn on container port `8000`. Before building, add `.env`, `.env.*`, and `.git` to `.dockerignore` so local credentials and Git history stay outside the image. Pass credentials at runtime:

```bash
docker build -t travel-planner-ai .
docker run --rm --env-file .env -p 8080:8000 travel-planner-ai
```

Open **http://localhost:8080**. The PostgreSQL host in `DATABASE_URL` must be reachable from inside the container. The Docker launch command uses its own fixed port and does not use the `PORT` setting from `python app.py`.

## Project structure

```text
Travel-Planner-AI/
├── app.py                  # FastAPI routes and local server entry point
├── backend.py              # LangGraph workflow, Groq, and PostgreSQL checkpoints
├── tools/
│   ├── flight_tools.py     # Route parsing and AviationStack integration
│   └── tavily_tools.py     # Hotel search and result formatting
├── templates/index.html    # Planner interface
├── static/
│   ├── style.css           # Interface styles
│   └── script.js           # API calls, thread storage, copy, and PDF export
├── test.py                 # Interactive command-line demo
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container configuration
└── README.md
```

## Scope and limitations

- AviationStack supplies flight status data. Ticket prices, seat availability, and booking are outside this application's scope.
- Hotel suggestions come from web search; availability and rates require confirmation with the provider.
- Budgets and itineraries are model-generated estimates. Verify travel details before making reservations.
- Route extraction uses rules and location mappings, so ambiguous requests may need explicit origin and destination cities.
- Requests run the workflow synchronously. Authentication, rate limiting, background jobs, and production concurrency handling are future improvements.
- Checkpoints persist state, but each request supplies a fresh travel query and regenerates its research and itinerary.

## Troubleshooting

| Issue | Action |
| --- | --- |
| `ModuleNotFoundError` | Activate the intended environment and run `python -m pip install -r requirements.txt`. |
| Groq `model_not_found` | Set `GROQ_MODEL` to a model available to your Groq account. |
| PostgreSQL connection failure | Check database status, hostname, credentials, SSL settings, and network access. |
| `Address already in use` | Start with a free port, for example `PORT=9000 python app.py`. |
| No flight results | Try explicit airport codes or another route; provider coverage and API plan limits affect results. |

## Possible next steps

- Add automated tests with mocked external services.
- Add flight fare and hotel availability integrations.
- Stream progress as each workflow node completes.
- Add user accounts and saved-trip management.
- Move long-running requests to background workers and improve database connection management.

## License

See [LICENSE](LICENSE) for the project's license terms.
