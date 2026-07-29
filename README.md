# TripMate AI — A Multi-Agent Travel Planner

**Live demo:** https://tripmate-ai-a-multi-agent-travel-planner-hv33.onrender.com/

TripMate AI takes a plain-English trip request — something like "plan a 5 day trip to Vietnam under $1000" — and turns it into an actual itinerary: flight options, hotel picks, and a day-by-day plan. It's built on a multi-agent setup using LangGraph, with FastAPI serving as the backend.

I started this because trip planning always turns into ten open tabs and a half-finished spreadsheet. The idea here was to let a set of coordinated agents do that legwork instead — one handles flights, one handles hotels, one puts together the itinerary, and a final agent stitches everything into a readable response.

## Architecture

![TripMate AI multi-agent architecture](./architecture.png)

Four agents run in sequence, each with its own tools, and share state through a `TravelState` object that also gets persisted to PostgreSQL for long-term memory:

1. **Flight Agent** — searches flights and finds the best options (AviationStack, Tavily Search)
2. **Hotel Agent** — searches hotels and compares options (Tavily Search, Google Places API)
3. **Itinerary Agent** — builds a day-wise itinerary of places and activities (Tavily Search, Google Maps API)
4. **Final Response Agent** — combines everything into the final response (Groq LLM / Llama 3, Tavily Search)

## What it does
- Looks up flights via AviationStack
- Pulls hotel and destination info through Tavily search
- Runs a LangGraph pipeline to coordinate the different agents
- Builds out a structured day-by-day itinerary
- Serves everything through a FastAPI backend with a basic web UI
- Keeps conversation state in PostgreSQL, so context isn't lost between requests
- Uses Groq for fast LLM inference

## Stack
- Python 3.10+
- FastAPI
- Jinja2, HTML/CSS/JS on the frontend
- LangGraph + LangChain
- Groq
- PostgreSQL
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
- A running PostgreSQL instance
- API keys for Groq, Tavily, and AviationStack

Set up a `.env` file in the project root:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/travel_db
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DEFAULT_ORIGIN_IATA=DAC
```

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
