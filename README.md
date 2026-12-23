---
title: Fot Recommender Api
emoji: ⚡
colorFrom: green
colorTo: pink
sdk: gradio
sdk_version: 5.41.0
python_version: "3.12"
app_file: app.py
pinned: false
license: mit
short_description: POC - Freshman On-Track RAG Intervention Recommender
---

# Freshman On-Track Intervention Recommender

Describe a ninth grader who is falling behind, and this proof of concept finds matching strategies in published
guidance, then asks Gemini to turn them into a short plan for a teacher, a parent or a principal. The pages it drew on
are listed under the plan.

For one of the app's example students, failing Math and English with attendance at 85%, it retrieves:

| Score | Strategy | Source |
|---|---|---|
| 0.52 | Differentiating Intervention Tiers | Network for College Success, *Freshman On-Track Toolkit*, p. 46 |
| 0.51 | Early Warning Systems | Institute of Education Sciences, *Strategies to Address Chronic Absenteeism*, p. 2 |
| 0.50 | Credit Recovery | Edmentum, *17 Quick Tips for Your Credit Recovery Program*, pp. 2, 4 |

## How it works

The knowledge base is 48 excerpts picked by hand from [six published documents](data/processed/citations.json) and
grouped by topic into 27 chunks. A small embedding model (`all-MiniLM-L6-v2`) and a FAISS index find the three closest
to the description, dropping any that score under 0.4. Those chunks and the description go to Gemini with a
[prompt for the chosen reader](src/fot_recommender/prompts.py) that tells it to use nothing else.

## Run it

You need [uv](https://docs.astral.sh/uv/) and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/chuckfinca/fot-intervention-recommender
cd fot-intervention-recommender
uv sync --extra dev
uv run python scripts/build_knowledge_base.py
uv run python app.py
```

Put these in `.env` first; the app asks for the password as its access key:

```
FOT_GOOGLE_API_KEY=...
DEMO_PASSWORD=...
```

`uv run pytest` runs the tests, which need no key.

## Good to know

- **Choose a current Gemini model.** The code still names `gemini-1.5-flash-latest`, and Google shut Gemini 1.5 Flash
  down in September 2025. Change `GENERATIVE_MODEL_NAME` in [config.py](src/fot_recommender/config.py).
- **The [hosted demo](https://huggingface.co/spaces/chuckfinca/fot-recommender-api) runs this same code**, so it has the
  same problem. It also needs an access key: [open an issue](https://github.com/chuckfinca/fot-intervention-recommender/issues/new)
  to ask for one.
- **It has not been evaluated with educators or students.** The scores measure similar wording, not whether a strategy
  works, and a person should judge every suggestion.
- **Descriptions are sent to Google.** Leave out names and anything else that identifies a student.

The code is [MIT](LICENSE). The documents in `data/source_pdfs` belong to their publishers.
