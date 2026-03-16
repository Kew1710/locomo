# locomo_gen

Synthetic benchmark generation pipeline based on [LoCoMo](https://github.com/nikiniki1/locomo).
Generates long-term conversation scenarios with QA pairs for evaluating memory systems.

## What was changed vs original

- **GigaChat compatibility** (`--no-structured-output` flag): routes generation through plain-text
  fallback for models that don't support OpenAI structured output
- **Batched QA generation** (`generation/stages/qa.py`): generates QA per-session instead of one
  large call; prevents truncation on models with limited output tokens
- **Stall protection** (`generation/services/event_service.py`): breaks infinite loops when a model
  returns unparseable output; ID sanitization for non-standard responses
- **Safe parse** (`generation/stages/qa.py`): returns empty result instead of raising on parse errors
- **`locomo_to_spade.py`**: converts generated benchmark JSON to YAML scenario format used by spade-llm bench

## Setup

```bash
cp .env.example .env  # fill in your API key and base URL
pip install -r requirements.txt
```

## Generate scenarios

```bash
python generate_benchmark.py \
  --out-dir outputs/my_run \
  --language ru \
  --num-samples 5 \
  --num-sessions 20 \
  --num-events 15 \
  --qa-per-sample 24 \
  --model openai/gpt-4o

# For GigaChat or other models without structured output:
python generate_benchmark.py ... --no-structured-output
```

## Convert to spade-llm format

```bash
python locomo_to_spade.py outputs/my_run/benchmark.json --out-dir ../locomo_scenarios/
```

Generated `outputs/` are gitignored. See `env.example` for required environment variables.
