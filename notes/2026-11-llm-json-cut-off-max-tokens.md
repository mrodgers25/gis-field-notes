# "Unterminated string": an LLM's JSON answer cut off mid-sentence

*Worked on: November 2026*

A client's grant pipeline uses an AI model to evaluate each grant and return a structured JSON answer, which the pipeline parses and feeds into a weekly digest. Most evaluations worked. Two of the longer ones failed with a JSON parse error: "Unterminated string."

## What went wrong

The JSON wasn't malformed because the model got confused. It was cut off. The request had max_tokens set to 1,000, and for those two longer grant evaluations the model's reply hit that limit partway through. The output just stopped, in the middle of a string value, so the closing quote and braces never arrived.

The code had no way to tell the difference between "the model finished" and "the model ran out of room." It tried to parse whatever came back.

## The fix

Several small changes, each closing one gap:

1. **Raise the limit** to 2,000 tokens, so normal long evaluations fit.
2. **Check `stop_reason`.** If it's `"max_tokens"`, the reply is incomplete. Treat it as a failure instead of trying to parse it.
3. **Extract the JSON object** from the reply even if it's wrapped in code fences or has stray text around it.
4. **Retry once** before giving up on that grant, so one bad response doesn't drop a grant from the digest.

```python
import json, re

def parse_json_reply(text):
    match = re.search(r"\{.*\}", text, re.DOTALL)
    if not match:
        raise ValueError("No JSON object in reply")
    return json.loads(match.group(0))

def evaluate_grant(grant, attempts=2):
    last_error = None
    for _ in range(attempts):
        resp = client.messages.create(
            model=MODEL, max_tokens=2000,
            messages=[{"role": "user", "content": build_prompt(grant)}],
        )
        if resp.stop_reason == "max_tokens":
            last_error = "Reply hit max_tokens"
            continue
        try:
            return parse_json_reply(resp.content[0].text)
        except (ValueError, json.JSONDecodeError) as e:
            last_error = str(e)
    raise RuntimeError(f"Evaluation failed: {last_error}")
```

## Watching the clock too

Raising the token limit and adding a retry both make each evaluation potentially slower. This same pipeline had recently been hitting its Lambda time limit, and the grant list is growing past 50. So I changed the evaluations to run in parallel instead of one after another:

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=8) as pool:
    results = list(pool.map(safe_evaluate, grants))
```

Here `safe_evaluate` catches the error for a single grant, so one failure doesn't stop the batch.

## Takeaway

- "Unterminated string" from model output usually means truncation, not bad formatting.
- Always check `stop_reason`. A `max_tokens` stop means the answer is incomplete.
- Parse defensively: pull the JSON object out of whatever surrounds it.
- One retry per item is cheap and saves the item.
- When you make each call bigger, check the overall runtime too. Parallelizing keeps a growing list from pushing the job toward its timeout.
