# 🔬 Multi-Agent Research System

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://hiteshi-multi-agent-research-system.streamlit.app)

**Live Demo:** [https://hiteshi-multi-agent-research-system.streamlit.app](https://hiteshi-multi-agent-research-system.streamlit.app)

## Overview
An AI research assistant built with **Python, LangChain, Google Gemini, Tavily Search, BeautifulSoup, and Streamlit**. Instead of manually searching Google, opening multiple websites, and compiling notes, you enter a topic and three specialized agents collaborate to generate a structured research report automatically:

**Topic** → **Search Agent** (finds reliable sources via Tavily) → **Reader Agent** (scrapes & extracts key content via BeautifulSoup) → **Writer Agent** (synthesizes a structured report via Gemini).

## Tech Stack
- **AI & Orchestration:** LangChain, Google Gemini (`gemini-2.5-flash`)
- **Search & Scraping:** Tavily Search API, BeautifulSoup4, Requests
- **Frontend & Deployment:** Streamlit, Streamlit Community Cloud

## Run Locally
```bash
git clone [https://github.com/hiteshi2202/multi-agent-research-system.git](https://github.com/hiteshi2202/multi-agent-research-system.git)
cd multi-agent-research-system
pip install -r requirements.txt
