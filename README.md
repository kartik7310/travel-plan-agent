# ✈️ Travel Plan AI Agent

An AI-powered multi-agent travel planner built with **LangGraph**, **Groq LLM**, **Tavily Search**, **AviationStack Flights API**, and **Streamlit**.

The application orchestrates specialized AI nodes to search live flight schedules, find top hotels & accommodations, build day-by-day travel itineraries, and synthesize final travel plans with memory persistence.

---

## 🌟 Features

- **Streamlit Web UI**: Simple, clean, and intuitive conversational interface with real-time status indicators.
- **Multi-Agent Orchestration**: Powered by LangGraph (`Flight Agent` ➔ `Hotel Agent` ➔ `Itinerary Agent` ➔ `Final Agent`).
- **Live Flight Data**: Integrates with AviationStack API for flight status and options.
- **Hotel Web Search**: Uses Tavily API for finding top-rated hotels and prices.
- **PostgreSQL State Checkpointer**: Persists conversation thread memory across sessions.
- **Raw Data Inspector**: View intermediate raw flight data, hotel search results, and itinerary drafts directly in the UI.

---

## 📁 Directory Structure

```text
travel-plan-agent/
│
├── app.py              # Streamlit Web Frontend
├── main.py             # LangGraph Multi-Agent Backend & CLI Entrypoint
├── tools/
│   ├── flight_tool.py  # AviationStack API Flight Search Tool
│   └── tavily_tool.py  # Tavily Web Search Tool for Hotels
├── .env                # Environment Variables (Local)
├── .env.example        # Environment Variables Template
├── pyproject.toml      # Project Metadata & Dependencies (uv/pip)
├── requirements.txt    # Pip Dependencies List
└── README.md           # Project Documentation
```

---

## 🛠️ Setup & Installation

### 1. Clone the repository
```bash
git clone <repository-url>
cd travel-plan-agent
```

### 2. Set Environment Variables
Copy `.env.example` to `.env` and fill in your API credentials:

```bash
cp .env.example .env
```

Ensure `.env` contains:
```ini
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=postgresql://user:pass@host/dbname?sslmode=require
```

### 3. Install Dependencies
Using `uv`:
```bash
uv sync
```
Or using standard `pip`:
```bash
pip install -r requirements.txt
```

---

## 🚀 Running the Application

### Launch Streamlit Frontend (Recommended)
```bash
uv run streamlit run app.py
```
Or with standard python:
```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501`.

### Run Terminal / CLI Agent
```bash
uv run main.py
```
