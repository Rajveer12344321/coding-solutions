# AGAILAB05

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

### Token and Context Window Checker

Before a prompt is sent to a large language model, it helps to know how many tokens it uses and whether it fits in the model's context window. Input and output share one window, so the reply needs room too.

In this live lab you build a **token and context window checker** in `main.py`. For any text the user pastes, it shows:

- **Token estimator** : a quick guess of about 4 characters per token
- **Exact token counter** : the real count from the Gemini tokenizer
- **Context window check** : whether the input and the reply fit in the window together
- **Usage report** : characters, tokens and percent of the window used
- **Tiny demo window** : a 100-token window, so overflow is easy to see
### Setup

Install the libraries in the lab terminal:

```
pip install google-genai python-dotenv

```

Create a `.env` file next to `main.py`:

```
GEMINI_API_KEY=your_api_key_here
GEMINI_MODEL=gemini-2.5-flash-lite

```

Never share your API key or upload the `.env` file publicly.

### Step 1: Estimate and count tokens
```
import os
from dotenv import load_dotenv
from google import genai

load_dotenv()
client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
MODEL = os.getenv("GEMINI_MODEL", "gemini-2.5-flash-lite")

def estimate_tokens(text):
    return max(1, round(len(text) / 4)) # rule of thumb

def count_tokens(text):
    result = client.models.count_tokens(model=MODEL, contents=text)
    return result.total_tokens

```

`count_tokens()` asks the API for the exact count. No text is generated, so it costs no output.

### Step 2: Check the context window
```
CONTEXT_LIMITS = {
    "Demo window": 100,
    "Gemini 2.5 Flash-Lite": 1_048_576,
}
RESERVED_OUTPUT = 20 # room kept free for the reply

def check_fit(tokens, limit):
    available = limit - RESERVED_OUTPUT
    used_pct = tokens / limit * 100
    fits = tokens <= available
    return fits, used_pct

```

`RESERVED_OUTPUT` keeps room for the reply. If the input fills the window, the model has no space left to answer.

### Step 3: Report and run
```
def report(text):
    estimate = estimate_tokens(text)
    exact = count_tokens(text)
    print(f"\nCharacters : {len(text)}")
    print(f"Estimated : {estimate} tokens")
    print(f"Exact (API): {exact} tokens\n")
    for name, limit in CONTEXT_LIMITS.items():
        fits, pct = check_fit(exact, limit)
        verdict = "FITS" if fits else "TOO LONG"
        print(f"{name:22}{pct:7.2f}% used {verdict}")

text = input("Paste your text: ")
report(text)

```
### Run it
```
$ python main.py
Paste your text: Large language models read text as tokens.

Characters : 41
Estimated : 10 tokens
Exact (API): 8 tokens

Demo window 8.00% used FITS
Gemini 2.5 Flash-Lite 0.00% used FITS

```

Illustrative output. Actual counts may vary.

### Try it
- Paste one short sentence and compare the estimated and exact counts.
- Paste three or four paragraphs and watch the demo window flip to **TOO LONG**.
### Troubleshooting
- **Invalid API key** : `GEMINI_API_KEY` is missing or wrong in `.env`.
- **Module not found** : `google-genai` is not installed in the active Python environment.
- **Quota error (429)** : free-tier or rate limit reached. Wait and retry.
- **Model not found (404)** : wrong model name, or the model is not available for this key.

## Solution

**Language:** properties  
**Runtime:** 0.00 s  
**Memory:** 0  
**Submitted:** 2026-12-23T08:24:21.069Z  

```properties
GEMINI_API_KEY=AIzaSyAvr5DB0AkOseJi83wrqMHZyfkFyZugkIA
GEMINI_MODEL=gemini-3.5-flash-lite


```

---

[View on CodeChef](https://www.codechef.com/problems/AGAILAB05)