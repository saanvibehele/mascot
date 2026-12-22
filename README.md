
# Mascot.ai — B2B Sales Intelligence Platform

An AI-powered, full-stack sales intelligence platform that autonomously discovers high-value B2B prospects, conducts multi-dimensional company research, and generates hyper-personalized sales strategies. Built using React, FastAPI, LangGraph, and Google Gemini.

---

## Features

- **Autonomous Prospect Discovery:** An AI-powered Market Researcher Agent analyzes the product catalog, identifies target industries, discovers 5 high-potential B2B companies, and ranks them based on AI-generated scores.
- **Multi-Agent Research System:** Uses LangGraph to execute 5 specialized research agents in parallel:
  - Company Research Agent – Collects company profiles, projects, and key decision makers.
  - Financial Research Agent – Extracts revenue, profits, capital expenditure, and investment information.
  - News Research Agent – Tracks expansions, acquisitions, partnerships, and upcoming projects.
  - Social Research Agent – Analyzes customer sentiment, reviews, and public perception.
  - Procurement Research Agent – Identifies procurement patterns, government tenders, and previous contracts.
- **AI-Generated Sales Strategies:** Combines research from all 5 agents into structured opportunity briefs containing personalized pitch strategies, selling points, and actionable sales signals.
- **Key Decision Maker Identification:** Highlights important executives, C-suite leaders, and procurement decision makers within target organizations.
- **Upcoming Project Insights:** Identifies potential business opportunities through company expansion plans, infrastructure projects, and investment activities.
- **Financial Intelligence:** Integrates financial data from sources such as Yahoo Finance, NSE/BSE, and public financial reports.
- **Intelligent File-Based Caching:** Stores prospect lists and company research results as JSON files to minimize redundant AI calls and improve response times.
- **Interactive Dashboard:** Provides KPI cards, top opportunities, market intelligence, alerts, company profiles, and detailed opportunity views.

---

## Tech Stack

| Tool / Library | Purpose |
|----------------|---------|
| React 18 | Frontend library for building the interactive dashboard |
| Vite | Frontend development server and build tool |
| TypeScript | Type-safe frontend development |
| Python 3.12 | Backend development |
| FastAPI | REST API backend for serving prospects and opportunity insights |
| Uvicorn | ASGI server for running the FastAPI application |
| Pydantic v2 | Data validation and structured AI response schemas |
| LangGraph | Orchestration of the multi-agent research workflow |
| LangChain | LLM integration and prompt management |
| Google Gemini 1.5 Flash | LLM for prospect discovery, research, and sales strategy generation |
| DuckDuckGo Search | Web search for company and market intelligence |
| yFinance | Financial data retrieval |
| feedparser | Google News RSS feed processing |
| requests | HTTP requests to external data sources |
| python-dotenv | Environment variable and API key management |
| JSON File Cache | Persistent storage of generated prospect and opportunity data |

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Mascot.ai
```

### 2. Set Up a Python Environment

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Navigate to the frontend directory and install Node.js dependencies:

```bash
cd ../frontend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend directory:

```env
USE_GEMINI=true
GOOGLE_API_KEY=your_google_gemini_api_key
```

Replace the placeholder with your actual Google Gemini API key.

---

## Run the App

The application consists of two independently running services: the FastAPI backend and the React frontend.

### 1. Start the Backend

Navigate to the backend directory:

```bash
cd backend
```

Activate your virtual environment if it is not already active.

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

The backend API will be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 2. Start the Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Start the Vite development server:

```bash
npm run dev
```

Open the URL displayed in the terminal, typically:

```text
http://localhost:5173
```

The frontend communicates with the FastAPI backend to retrieve prospect information and detailed opportunity insights.

---

## AI Research Pipeline

Mascot.ai uses a multi-stage AI workflow powered by LangGraph.

### Phase 1: Market Discovery

The Market Researcher Agent:

- Analyzes the product catalog (`mock_products.json`).
- Identifies relevant target industries.
- Discovers 5 high-value real-world B2B companies.
- Assigns AI-generated opportunity scores.
- Retrieves relevant company images.
- Saves the results to `prospective_leads.json`.

### Phase 2: Parallel Company Research

When a user opens an opportunity, five specialized research agents execute concurrently:

| Agent | Research Focus |
|-------|----------------|
| Company Agent | Company overview, projects, and decision makers |
| Financial Agent | Revenue, profits, CAPEX, and investments |
| News Agent | Expansion, acquisitions, partnerships, and upcoming projects |
| Social Agent | Customer reviews, sentiment, and public perception |
| Procurement Agent | Tenders, contracts, and procurement activities |

### Phase 3: Sales Strategy Synthesis

The Sales Strategy Synthesizer combines the outputs of all five agents and generates a structured opportunity brief using Google Gemini.

The generated output includes:

- Personalized sales pitch strategy
- Key selling points
- Opportunity and competitor signals
- Financial summary
- Recent company news
- Upcoming projects
- Key decision makers

The output is validated using Pydantic schemas and stored as JSON.

---




## Notes

- A valid Google Gemini API key is required for AI-powered functionality.
- Internet connectivity is required for external company research, financial data retrieval, news feeds, and image searches.
- The product catalog (`mock_products.json`) acts as the input for identifying relevant industries and prospects.
- Prospect discovery and detailed company research are handled by separate AI workflows.
- Company insights are generated lazily when an opportunity is accessed.
- Generated research is cached locally as JSON files.
- Financial and company information retrieved from external sources should be independently verified before making business decisions.
- Ensure that API keys and sensitive environment variables are not committed to version control.

---

**Mascot.ai — AI-Powered B2B Sales Intelligence**

*Discover prospects. Research opportunities. Generate smarter sales strategies.*
