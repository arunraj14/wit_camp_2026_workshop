# From Vibe Check to CI Check

Workshop materials for **Women in Tech Camp 2026**: evaluating and regression-testing AI agents
with Google ADK and an open model. You take a small agent, find its bugs by hand, turn them into
automated tests, grade answers in different ways, run every test several times, and finish with a
test that fails on a bad version of the agent and passes on a good one, like CI does.

## Open the workshop

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arunraj14/wit_camp_2026_workshop/blob/main/notebooks/workshop.ipynb)

Run the notebook top to bottom. The first cells install everything and connect to a model with
**your own API key**. A free key is enough: the simplest is a Gemini key from
[Google AI Studio](https://aistudio.google.com/apikey) (sign in with a Google account, click
**Create API key**, no credit card). Groq and OpenRouter free keys work too; see "Use your own
model" below. Nothing is installed on your laptop.

Stuck on a TODO? [`notebooks/workshop_solutions.ipynb`](notebooks/workshop_solutions.ipynb) has
every answer:
[![Open the solutions in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arunraj14/wit_camp_2026_workshop/blob/main/notebooks/workshop_solutions.ipynb)

## What is in here

| Folder | What it is |
|---|---|
| `notebooks/workshop.ipynb` | The workshop: run the agent, build the evaluation |
| `notebooks/workshop_solutions.ipynb` | The same notebook with every TODO answered |
| `concierge_agent/` | The agent, the *Workshop Concierge*: `agent.py`, the instructions in `prompts.py`, the tools in `tools_v1.py` (the version you start with) and `tools_v2.py` (the fixed version) |
| `workshop_eval/` | Helpers for the evaluation: building cases, the grading settings, running an evaluation, checking the judge |
| `data/` | The synthetic event the agent knows about: documents, a schedule and a registration list. All names are fictional |
| `eval_data/` | The test cases (`core.evalset.json`), extra cases for you to try (`take_home.evalset.json`), and the rubrics |
| `tests/` | The regression gate: `python -m pytest -m model` |

## Hands-on 5: your own CI gate

In Hands-on 5 you turn the gate into a real CI check on GitHub: every pull request runs the test,
and a bad release goes red. All in the browser, with a GitHub account.

The answer is already in this repository: [`.github/workflows/eval.yml`](.github/workflows/eval.yml).
To use it as it is, do steps 1–3, then skip to step 5. To build it yourself, first delete it in
your fork (open the file, **⋯ → Delete file**, commit to `main`), then follow every step.

1. **Fork** this repository: the **Fork** button at the top right. Keep "Copy the `main` branch
   only" ticked.
2. **Check Actions** in your fork: open the **Actions** tab. If GitHub shows a green button
   *"I understand my workflows, go ahead and enable them"*, click it; if it shows *"Get started
   with GitHub Actions"*, there is nothing to do.
3. **Give CI the model**: in your fork, **Settings → Secrets and variables → Actions**.
   CI needs the same two things as the notebook's setup: the model name and your API key. The
   notebook's section 5 prints both names and your model.
   - **Secrets** tab → *New repository secret*: name `MODEL_API_KEY`, value: **your API key**
     (only the key: no spaces, no line break). The secret stays hidden, also in the logs.
   - **Variables** tab → *New repository variable*: name `CONCIERGE_MODEL`, value: the model,
     for example `gemini/gemini-2.5-flash`.
4. **Add the gate in a pull request**: **Add file → Create new file**, name it
   `.github/workflows/eval.yml`, paste the skeleton below and fill in the two TODOs. Choose
   *"Create a new branch for this commit and start a pull request"*.
   **Check the base repository: it must be your fork**, not `arunraj14/wit_camp_2026_workshop`
   (GitHub picks ours by default). The gate runs on release v1 and goes **red**. Read why: click
   **Details** next to the failing check, then **Summary**. It shows every case with ✅ or ❌ and,
   for each ❌, what went wrong. Then **merge** the pull request: you are adding the gate, and
   `main` is still v1, so red is expected. From now on every pull request is checked.
5. **Ship the fix**: open `concierge_agent/agent.py`, click the pencil, change `RELEASE = "v1"`
   to `RELEASE = "v2"`, and start a pull request (base: your fork). It should go **green**.
   Merge it: `main` is now the fixed release.
6. **Try a regression**: open one more pull request that sets `RELEASE = "v1"` again, as if
   someone "simplified the concierge". It should go **red**: the gate caught the regression. Don't
   merge it.
7. **Stretch, make it block**: **Settings → Branches → Add rule** for `main`, require the status
   check `gate`. The red pull request can no longer be merged.

```yaml
name: eval

# TODO 1: when should the gate run? On every pull request, and on every push to main.
on: ...

jobs:
  gate:
    runs-on: ubuntu-latest
    env:
      CONCIERGE_MODEL: ${{ vars.CONCIERGE_MODEL }}  # step 3, Variables tab
      MODEL_API_KEY: ${{ secrets.MODEL_API_KEY }}     # step 3, Secrets tab
      EVAL_NUM_RUNS: "1"   # one run per case: free API tiers have rate limits. Real CI uses 3.
    steps:
      - uses: actions/checkout@v4        # get the code
      - uses: actions/setup-python@v5    # install Python
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      # TODO 2: run the gate: the pytest tests marked "model" (see tests/test_concierge_eval.py).
```

| Symptom | Fix |
|---|---|
| Nothing runs after you add the file | Actions not enabled (step 2), the file is not at `.github/workflows/eval.yml`, or TODO 1 does not include pull requests |
| "Invalid workflow file" | YAML indentation (spaces, not tabs), or a TODO left as `...` |
| "No model backend is configured" | The secret or the variable is missing or misspelled (step 3) |
| "AuthenticationError", "API key not valid" or every case without a score | The key is wrong, has a space or line break, or does not match the provider in `CONCIERGE_MODEL` (step 3) |
| "RateLimitError" (HTTP 429) | The free tier's limit was reached: wait a minute, then **Re-run jobs** |
| Your pull request shows up on `arunraj14/…` | Close it and open it again with base repository = your fork |
| "recorded as failed without producing any metric results" | The model did not answer (busy or rate-limited): **Re-run jobs** |

## Take it home

### Use your own model

The agent and the judge reach the model through [LiteLLM](https://docs.litellm.ai/docs/providers),
so any provider it supports works. Set `CONCIERGE_MODEL` to a `provider/model` string and
`MODEL_API_KEY` to that provider's key (optionally `CONCIERGE_JUDGE_MODEL` for a different judge).
Free options:

| Provider | Free key | `CONCIERGE_MODEL` |
|---|---|---|
| Google AI Studio | <https://aistudio.google.com/apikey> | `gemini/gemini-2.5-flash` |
| Groq | <https://console.groq.com/keys> | `groq/llama-3.3-70b-versatile` |
| OpenRouter | <https://openrouter.ai/keys> | `openrouter/<a model ending in :free>` |

Free tiers have rate limits. If you see `RateLimitError` (HTTP 429), wait a minute and run again.
Your own OpenAI-compatible server works too: set `MODAL_URL` and `WORKSHOP_TOKEN` instead.

### Run the gate on your laptop

```bash
pip install -r requirements.txt
export CONCIERGE_MODEL=gemini/gemini-2.5-flash MODEL_API_KEY=your-key
CONCIERGE_VERSION=v1 python -m pytest -m model    # fails: the bugs are caught
CONCIERGE_VERSION=v2 python -m pytest -m model    # passes
```

The repository ships with `RELEASE = "v1"`, so the gate is red by design; set `RELEASE = "v2"` in
`concierge_agent/agent.py` for a green build.

Ideas to try next: add cases from `eval_data/take_home.evalset.json` to your own suite, write a
case for a bug you find yourself, lower a threshold and see what slips through, or put the gate in
your own project's CI.

Further reading:
- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Hamel Husain, [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- ADK, [Evaluation](https://adk.dev/evaluate/)
