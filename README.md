# AI Web Research & Data Extraction Agent

**Natural-language research, browser automation and structured data collection with Python.**

An AI-powered travel research prototype that translates user instructions into flight and hotel searches, presents results in a Streamlit interface and supports follow-up research. The same engineering approach can be adapted to authorized product research, market analysis and business data collection.

## Capabilities

| Capability | Demonstrated use |
| --- | --- |
| Natural-language input | Extract travel dates, destination and preferences |
| Automated data collection | Flight and hotel search tasks |
| Research assistant | Follow-up questions and contextual summaries |
| Asynchronous task tracking | Poll backend task status and display progress |
| Interactive frontend | Streamlit search, results and research views |

## System architecture

```mermaid
flowchart TD
    U[User instructions] --> F[Streamlit frontend]
    F --> P[Travel preference extraction]
    P --> A[Flask API]
    A --> T[Background search tasks]
    T --> S[Flight scraper]
    T --> H[Bright Data hotel integration]
    T --> R[Task results and status]
    R --> F
    F --> L[AI summary and research assistants]
    L --> O[Results and follow-up research]
```

This diagram summarizes the inspected frontend and backend entry points; it is not a live execution trace.

## Example workflow

1. Describe a trip using natural language.
2. Review the parsed dates, destination and preferences.
3. Submit flight and hotel searches.
4. Follow task progress and inspect results.
5. Ask follow-up questions through the research assistant.

## Technology stack

- Python, Streamlit, Flask, Waitress
- LangChain, OpenAI/Ollama and Claude-related configuration
- Selenium/Playwright and Bright Data web data tooling
- DuckDuckGo search, ChromaDB and JSON-oriented data handling

The dependency list includes several optional or supporting libraries; not every library is necessarily used in every execution path.

## Key files and API

| File | Responsibility |
| --- | --- |
| [frontend/frontend.py](frontend/frontend.py) | Search UI, session state, results and research chat |
| [backend/app.py](backend/app.py) | Flask endpoints and background flight/hotel tasks |
| [requirements.txt](requirements.txt) | Python dependencies |
| [sample.env](sample.env) | Environment configuration template |

| Method | Endpoint |
| --- | --- |
| POST | /search_flights |
| POST | /search_hotels |
| GET | /task_status/{task_id} |

## Local setup

Clone the repository and create a Python virtual environment.

```bash
git clone https://github.com/Kavintha-Wijesinghe/AI-Powered-Web-Scraping-Agent.git
cd AI-Powered-Web-Scraping-Agent
python -m venv .venv
```

Activate the environment (PowerShell: `.\.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`).

```bash
python -m pip install -r requirements.txt
```

Copy `sample.env` to a local `.env` and configure the required provider credentials: `OPENAI_API_KEY`, `BRIGHTDATA_API_KEY`, `BRIGHTDATA_WSS_URL`, `ANTHROPIC_API_KEY` as applicable. Do not commit real credentials. Check browser/provider prerequisites for your chosen execution path.

Start the backend in one terminal:

```bash
cd backend
python app.py
```

From the repository root in a second terminal:

```bash
cd frontend
streamlit run frontend.py
```

## Business adaptation opportunities

Market research, product information extraction and custom research workflows are potential extensions, not claims of existing client deployments.

## Validation and responsible use

- Verify provider credentials, browser dependencies and API connectivity before running.
- Compare extracted results with their source pages and timestamp price or availability observations.
- Respect website terms, access controls, applicable privacy rules and rate limits.
- Live performance, extraction accuracy and current dependency compatibility have not been independently retested.
- Production deployment would require durable task storage, authentication, retries, monitoring and source-specific validation.
