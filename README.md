<div align="center">

# 🧠 Job Search Agent — with Memory

### AI-powered job hunting that remembers who you are.

Search live job postings across the web with **[Exa AI](https://exa.ai)**, orchestrate the whole thing with **LangChain** + **Groq**, and never repeat yourself thanks to **[Memori](https://github.com/GibsonAI/memori)** — a persistent, contextual memory layer that recalls your past searches, your resume, and every job you've ever looked at.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![uv](https://img.shields.io/badge/uv-package%20manager-DE5FE9?style=flat)](https://github.com/astral-sh/uv)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](#license)

**[▶ Live Demo](#-live-demo)** · **[Quick Start](#-installation)** · **[How It Works](#-how-it-works)** · **[Features](#-features)**

</div>

---

## 💡 Why this exists

Job hunting today means opening a dozen tabs — LinkedIn, Indeed, Glassdoor, Monster — running the same search over and over, and losing track of what you already applied to. This agent collapses all of that into one conversation:

- Tell it what you want once.
- It searches the real web, live, across every major job board.
- Upload your resume, and it tells you *which* of the results you're actually a fit for — and what's missing.
- Ask it anything later ("what did I search for last week?", "which of these wants more Kubernetes experience than I have?") and it remembers, because the memory layer persists across sessions.

## 🚀 Live Demo

> 🔗 **Try it here:** _add your deployed Hugging Face Space / Streamlit Cloud link here_

The app ships with a "bring your own key" sidebar, so anyone can try it live without you exposing your own API credentials.

## ✨ Features

| | |
|---|---|
| 🔍 **Smart Job Search** | Uses Exa AI's neural search to find real, recent job postings — not stale SEO spam |
| 🌐 **Multi-Site Coverage** | Searches LinkedIn, Indeed, Glassdoor, Monster, ZipRecruiter, CareerBuilder, and more in parallel |
| 🎯 **Flexible Filters** | Filter by job title, location, and work style (Remote / Hybrid / Onsite) |
| 📅 **Freshness Filter** | Only surfaces listings published in the last 7 days |
| 📊 **Configurable Results** | Choose 1–20 results per search |
| 🔗 **Direct Apply Links** | Every result links straight to the original posting |
| 📄 **Resume Upload** | Drop in a PDF or text resume for LLM-powered parsing |
| 🎯 **Resume-to-Job Matching** | Ask "which job am I best suited for?" and get a real answer grounded in your actual resume |
| ✏️ **Resume Gap Analysis** | Ask "what should I add to my resume for X role?" and get specific, actionable suggestions |
| 🧠 **Persistent Memory** | Every search, job description, and resume you've ever fed it is queryable in plain English — powered by [Memori](https://github.com/GibsonAI/memori) |
| 💼 **Rich Listings** | Title, company, location, work style, salary (when available), and full description |

## 🧩 How It Works

### Job Search Flow

```
 ┌─────────────┐     ┌──────────────┐     ┌───────────────────┐     ┌─────────────┐
 │  Your Query  │ ──▶ │   Exa AI      │ ──▶ │  LLM Extraction    │ ──▶ │  Streamlit   │
 │ title/loc/   │     │  neural web   │     │ (Groq + gpt-oss)   │     │   Results    │
 │ work style   │     │    search     │     │ company/salary/etc │     │    Feed      │
 └─────────────┘     └──────────────┘     └───────────────────┘     └─────────────┘
                                                                              │
                                                                              ▼
                                                                     ┌─────────────────┐
                                                                     │  Memori (SQLite)  │
                                                                     │ every listing +   │
                                                                     │ search gets stored │
                                                                     └─────────────────┘
```

1. **Query Building** — your job title, location, and work style are combined into a targeted search query.
2. **Exa AI Search** — the query is fanned out across grouped job-board domains (`indeed.com`, `glassdoor.com`, `monster.com`, `ziprecruiter.com`, `careerbuilder.com`, `jobs.com`, `linkedin.com`), deduplicated by URL, and filtered to postings from the last 7 days.
3. **Result Processing** — a Groq-hosted LLM (`openai/gpt-oss-120b`) extracts company name and salary from each result, falling back to regex extraction if the LLM call fails.
4. **Display** — results render as clean, expandable cards with a direct apply link.
5. **Memory Storage** — the search itself and every individual job description are recorded into Memori so they're retrievable in later conversations.

### Memory System

[Memori](https://github.com/GibsonAI/memori) gives the agent a durable, SQL-native memory (`memori.db`, created automatically on first run) that stores:

- Full search history and every conversation turn
- Your resume, once uploaded
- Every individual job description, indexed for retrieval

That means you can ask things like:

> *"What jobs did I search for this week?"*
> *"Which job am I best suited for with my resume?"*
> *"What can I add to my resume to make it fit for a Software Engineer role at Google?"*
> *"What companies did I find for data scientist positions?"*

...and get answers grounded in your actual history — not a fresh, context-free chat every time.

### Resume Matching

When you upload a resume:

1. Text is extracted from the PDF/text file and parsed by the LLM into a structured summary (skills, experience, education, contact info).
2. That summary is stored in Memori alongside every job description from your searches.
3. You can then ask personalized questions — job fit, resume gaps, skill alignment — and the assistant reasons over your resume *and* the specific postings you've pulled up.

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| UI | [Streamlit](https://streamlit.io/) |
| Web Search | [Exa AI](https://exa.ai/) (`exa-py`) |
| Orchestration | [LangChain](https://www.langchain.com/) |
| LLM Inference | [Groq](https://console.groq.com/) (`langchain-groq`, `openai/gpt-oss-120b`) — free tier, no credit card |
| Memory | [Memori](https://github.com/GibsonAI/memori) (`memorisdk`, SQLite-backed) |
| Resume Parsing | [pypdf](https://pypi.org/project/pypdf/) |
| Validation | [Pydantic](https://docs.pydantic.dev/) |
| Package Management | [uv](https://github.com/astral-sh/uv) |

## 📦 Project Structure

```
job-search-agent/
├── app.py              # Streamlit interface
├── workflow.py         # LangChain + Exa AI search & extraction workflow
├── resume_parser.py     # Resume text extraction and LLM-based parsing
├── pyproject.toml       # Project dependencies (uv format)
├── README.md            # This file
├── .env.example          # Template for required API keys
├── .streamlit/
│   └── config.toml       # Theme settings
├── assets/                # Logo images
│   ├── Memori_Logo.png
│   └── exa_logo.png
└── memori.db              # Memori database (created automatically on first run)
```

## ✅ Prerequisites

- Python 3.11+
- [uv](https://github.com/astral-sh/uv) package manager
- An [Exa AI](https://exa.ai/) API key
- A [Groq](https://console.groq.com/keys) API key (free, no credit card required)

## 📥 Installation

**1. Install uv**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Or with pip:

```bash
pip install uv
```

**2. Clone the repo**

```bash
git clone https://github.com/tirth163/job-search-agent.git
cd job-search-agent
```

**3. Install dependencies**

```bash
uv sync
```

This creates a virtual environment, installs everything from `pyproject.toml`, and gets the project ready to run.

**4. Set up environment variables**

Create a `.env` file in the project root (or copy `.env.example`):

```
EXA_API_KEY=your_exa_api_key_here
GROQ_API_KEY=your_groq_api_key_here
```

## ▶️ Usage

Activate the virtual environment and run Streamlit:

```bash
# Activate the environment (created by uv)
source .venv/bin/activate     # macOS/Linux
# or
.venv\Scripts\activate        # Windows

# Run the app
streamlit run app.py
```

Or run it directly with `uv`, no activation needed:

```bash
uv run streamlit run app.py
```

The app opens in your browser. From there:

1. **Enter API Keys** — in the sidebar, or via your `.env` file.
2. **Upload a Resume** *(optional)* — head to the **Resume** tab for personalized matching.
3. **Search Jobs** — go to the **Job Search** tab:
   - Enter a **Job Title** (required)
   - Optionally add a **Location**
   - Pick a **Work Style** (Any / Remote / Hybrid / Onsite)
   - Choose how many results you want (1–20, default 5)
   - Click **Search Jobs**
4. **Browse Results** — each listing links straight through to the original posting.
5. **Ask Questions** — head to the **Memory** tab to query your search history or get resume-matching advice.

## 🐳 Deploying with Docker

A `Dockerfile` is included for one-command deployment to any container host (Render, Fly.io, Railway, etc.):

```bash
docker build -t job-search-agent .
docker run -p 8501:8501 \
  -e EXA_API_KEY=your_exa_api_key_here \
  -e GROQ_API_KEY=your_groq_api_key_here \
  job-search-agent
```

The container reads the `$PORT` environment variable if present (falls back to `8501`), which is the convention most PaaS providers (including Render) use to route traffic automatically.

## 🗺️ Roadmap Ideas

- [ ] Multi-resume comparison
- [ ] Email/Slack alerts for new matching postings
- [ ] Application tracker (applied / interviewing / rejected)
- [ ] Support for additional LLM providers

## 🤝 Contributing

Issues and pull requests are welcome. If you spot a bug or have an idea, open an issue first so it can be discussed.

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built with **LangChain**, **Exa AI**, and **Memori**.

</div>
