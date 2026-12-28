# HealthBot

An interactive health **information** assistant that searches the web for trusted medical sources, summarizes what they say, and optionally checks your understanding with a short quiz. It runs as a Jupyter notebook with a simple text prompt loop.

**This is not medical advice.** The bot summarizes public web content for education only. Always consult a qualified clinician for personal care decisions.

## What it does

1. **You ask a topic** — for example, a condition, symptom, or health concept.
2. **Tavily searches the web** — advanced search tuned for symptoms, prevention, and treatment information (up to 20 results, plus an optional overview answer).
3. **An LLM writes a structured summary** — overview, key points, when to seek care (when sources support it), and a sourced reference list. Claims are tied to the search results, with preference for authoritative sites (CDC, WHO, NIH, and similar).
4. **Optional pop quiz** — one multiple-choice question based only on the summary, then AI grading with feedback.

You can explore another topic or exit when prompted (`quit`, `exit`, or `no` also ends the session).

## Tech stack

| Piece | Role |
|--------|------|
| [Tavily](https://tavily.com/) | Web search and excerpts |
| [OpenRouter](https://openrouter.ai/) | LLM API (default model: `nvidia/nemotron-3.5-super-vl:free`) |
| [LangChain](https://python.langchain.com/) | Prompt templates and `ChatOpenRouter` |
| [python-dotenv](https://github.com/theskumar/python-dotenv) | Load API keys from `.env` |

## Prerequisites

- **Python 3.14+** (see `.python-version`)
- **[uv](https://docs.astral.sh/uv/)** (recommended; `uv.lock` is included)
- API keys:
  - [OpenRouter API key](https://openrouter.ai/keys)
  - [Tavily API key](https://app.tavily.com/)

## Setup

```bash
cd HealthBot
uv sync
cp .env.example .env
```

Edit `.env` and set:

```env
OPENROUTER_API_KEY=your_openrouter_key
TAVILY_API_KEY=your_tavily_key
```

Do not commit `.env` (it is listed in `.gitignore`).

## Run the bot

The main experience is in **`bot.ipynb`**:

1. Create or select a kernel that uses this project’s virtual environment (`.venv`).
2. Run cells **in order** from top to bottom.
3. The last cell starts the interactive loop — use the notebook’s input prompts in the terminal/output area.

`main.py` is a minimal placeholder (`Hello from healthbot!`); the notebook is the application entry point today.

### Notebook structure

| Cell | Purpose |
|------|---------|
| 1 | Imports, `load_dotenv()`, `parse_llm_json()` helper |
| 2 | OpenRouter LLM and Tavily client |
| 3 | System/human prompts for summary, quiz generation, and grading |
| 4 | Main `while True` loop: search → summarize → optional quiz → another topic |

## Changing the model

In cell 2 of `bot.ipynb`, change the `model=` argument on `ChatOpenRouter`. Any model available on your OpenRouter account can be used; the default is a free-tier NVIDIA Nemotron model.

## Project layout

```
HealthBot/
├── bot.ipynb          # Interactive health assistant (main app)
├── main.py            # Placeholder CLI stub
├── pyproject.toml     # Dependencies and project metadata
├── uv.lock            # Locked dependency versions for uv
├── .env.example       # Template for API keys
└── README.md
```

## Development

Dependencies are declared in `pyproject.toml`. After changing them:

```bash
uv sync
```

Formatting tools (`black`, `isort`) are included as project dependencies if you want to run them on future Python modules.

## Limitations and safety

- Summaries depend on **search quality and LLM behavior**; wrong or outdated web content can appear in the output.
- The assistant is instructed **not to diagnose or prescribe**; prompts emphasize citing sources and stating limitations.
- Quiz questions are **comprehension checks** on the summary only, not clinical assessments.
- Free OpenRouter models may have rate limits or availability changes; switch models if calls fail often.

## License

No license file is included yet. Add one if you plan to distribute or open-source the project.