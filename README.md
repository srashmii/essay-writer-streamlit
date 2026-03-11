# Essay Writer App

Research-assisted essay generator with Streamlit, LangGraph, and LangChain: outline → optional web research (Tavily) → draft → critique → revision loop. Exports to MD/TXT/DOCX/PDF and ZIP bundles; LangSmith for tracing and feedback.

---

## Features

- **Streamlit UI:** Model, temperature, tone, audience, length, paragraphs; toggle for web research; max revisions; live panels for Plan / Research / Draft / Critique.
- **Workflow:** Planner → research → writer → critique → research-for-critique → revision until `max_revisions`.
- **Exports:** Markdown, TXT, DOCX, PDF; one-click ZIP with plan, notes, drafts, critiques, final, metadata.
- **LangSmith:** Tracing per run; 👍/👎 feedback and comments.

---

## Setup

**Requirements:** Python 3.10+ (3.11 recommended). API keys: **OpenAI** (required), **Tavily** (optional, research), **LangSmith** (optional, tracing/feedback).

```bash
git clone https://github.com/srashmii/essay-writer-streamlit.git
cd essay-writer-streamlit
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Secrets:** Create `.streamlit/secrets.toml` (do not commit):

```toml
OPENAI_API_KEY = "your-openai-key"
TAVILY_API_KEY = "your-tavily-key"
LANGCHAIN_API_KEY = "your-langsmith-key"
LANGCHAIN_TRACING_V2 = "true"
LANGCHAIN_PROJECT = "essay-writer-streamlit"
```

---

## Run

```bash
streamlit run app.py
```

Enter a topic, set options, click **Generate Essay**. Review outline, research, drafts, critiques, then export or download the ZIP bundle.

---

## Deployment

To deploy on Streamlit Community Cloud: push to GitHub, create an app pointing at this repo and `app.py`, add the same secrets in Cloud settings.

---

## License

MIT. See `LICENSE`.
