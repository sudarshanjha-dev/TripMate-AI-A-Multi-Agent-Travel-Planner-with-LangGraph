# TripMate AI — A Multi-Agent Travel Planner

**Live demo:** https://tripmate-ai-a-multi-agent-travel-planner-hv33.onrender.com/

TripMate AI takes a plain-English trip request — something like "plan a 5 day trip to Vietnam under $1000" — and turns it into an actual itinerary: flight options, hotel picks, and a day-by-day plan. It's built on a multi-agent setup using LangGraph, with FastAPI serving as the backend.

I started this because trip planning always turns into ten open tabs and a half-finished spreadsheet. The idea here was to let a set of coordinated agents do that legwork instead — one handles flights, one handles hotels, one puts together the itinerary, and a final agent stitches everything into a readable response.

## Architecture

```mermaid
flowchart LR
    U[Trip request] --> F["Flight agent<br/>AviationStack"]
    F --> H["Hotel agent<br/>Tavily search"]
    H --> I["Itinerary agent<br/>Groq LLM"]
    I --> R["Final response agent<br/>Groq LLM"]
    R --> O[Trip plan]
```

Four agents run in sequence and share a `TravelState` object. LangGraph checkpoints the state to PostgreSQL.

1. **Flight Agent:** reads the route from the request and fetches flight status data from AviationStack
2. **Hotel Agent:** searches for hotels with Tavily
3. **Itinerary Agent:** writes a day-by-day plan with the LLM
4. **Final Response Agent:** combines everything into one readable answer

## What it does
- Looks up flight status data (not ticket prices) through AviationStack
- Finds hotel suggestions through Tavily search
- Builds a day-by-day itinerary with `openai/gpt-oss-120b` on Groq
- Serves everything through a FastAPI backend with a web UI
- Uses a PostgreSQL connection pool that checks connections before use, so it can recover after the database sleeps

## Stack
- Python 3.10+
- FastAPI
- Jinja2, HTML/CSS/JS on the frontend
- LangGraph + LangChain
- Groq (`openai/gpt-oss-120b`)
- PostgreSQL (hosted on Neon)
- Tavily API
- AviationStack API

## Project layout
```text
.
├── app.py                # FastAPI entry point
├── backend.py             # LangGraph workflow logic
├── requirements.txt
├── static/                # frontend assets
├── templates/              # HTML templates
└── tools/                 # flight + search integrations
```

## Running it locally
You'll need:
- Python 3.10+
- A PostgreSQL database (a local one, or a hosted one such as Neon)
- API keys for Groq, Tavily, and AviationStack

Set up a `.env` file in the project root:
```env
DATABASE_URL=postgresql://user:password@host:5432/travel_db
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DEFAULT_ORIGIN_IATA=DEL
```

The app adds `sslmode=require` if the URL has no SSL mode. For a local database without SSL, add `?sslmode=disable`.

Then:
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The app will be running at `http://127.0.0.1:8000/`.

## API
- `GET /health` — basic health check
- `POST /api/travel` — submit a travel request

Example:
```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message":"Plan a 3-day trip to Tokyo with a budget of $1200"}'
```

## How the pipeline works
1. User sends a travel request.
2. Flight agent pulls relevant flight info.
3. Hotel agent searches for places to stay.
4. Itinerary agent puts together the day-by-day plan.
5. Final agent formats everything into one response.

## Contributing
Open to PRs. Fork the repo, make a branch, do your thing, and open a pull request. If you're adding a new agent or tool, a quick note in the PR about what it does helps a lot with review.

## Notes
Built as a hands-on way to learn LangGraph's multi-agent patterns applied to something real rather than a toy example. Still rough around the edges in places — feedback and issues are welcome.
