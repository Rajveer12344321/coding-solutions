# AGAILAB07B

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

### AI Study Notes Assistant - Notes Analysis

Students often have pages of class notes but no quick way to see what is in them. In this live lab you start an **AI Study Notes Assistant** : a Python app that reads class notes and uses an LLM to pull out the topic, key concepts, definitions, examples and important points as structured JSON.

Prompt engineering concepts used: role prompting, instruction-based prompting, contextual prompting and structured output.

### Setup
```
pip install google-genai python-dotenv

```

Project files:

```
main.py main Python application
.env API credentials
sample_notes.txt sample class notes

```

`.env`:

```
GEMINI_API_KEY=your_api_key_here
GEMINI_MODEL=gemini-2.5-flash-lite

```

The model name is configurable and must be available to your API account. Never share your API key or upload the `.env` file publicly.

Put a few paragraphs of your own class notes (for example on Python variables, loops and functions) in `sample_notes.txt`.

### Step 1: Connect Python with the LLM
```
import os
from google import genai
from dotenv import load_dotenv

load_dotenv()
client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
MODEL = os.getenv("GEMINI_MODEL", "gemini-2.5-flash-lite")

```
### Step 2: Create the notes analysis prompt
```
notes_prompt = """You are an experienced teacher.
Study the following class notes.
Extract:
1. topic
2. key_concepts
3. definitions
4. examples
5. important_points
Rules:
- Use only information provided.
- Do not invent missing details.
- Mention missing information as Not Provided.
Return valid JSON using these keys.
Notes:
{notes}
"""

```
### Step 3: Create the analysis function
```
def analyse_notes(notes):
    prompt = notes_prompt.format(notes=notes)
    response = client.models.generate_content(
        model=MODEL,
        contents=prompt
   )
    return response.text

```
### Step 4: Run it
```
notes = open("sample_notes.txt").read()
print("\nNOTES ANALYSIS")
print(analyse_notes(notes))

``` ```
python main.py

```

The output should be JSON with the keys `topic`, `key_concepts`, `definitions`, `examples` and `important_points`.

### Test it
- **Notes analysis** : use your sample notes and check the extracted concepts.
- **Missing information** : remove all examples from the notes. Does the AI guess, or does it correctly report **Not Provided** ?
- Parse the reply with `json.loads()`. If the model adds extra text around the JSON, handle the error and tighten the output instructions.

## Solution

**Language:** Python  
**Runtime:** 0.00 s  
**Memory:** 0  
**Submitted:** 2026-12-24T05:00:55.869Z  

```py

# Step 2: Create the notes analysis prompt
notes_prompt = """You are an experienced teacher.
Study the following class notes.
Extract:
1. topic
2. key_concepts
3. definitions
4. examples
5. important_points

```

---

[View on CodeChef](https://www.codechef.com/problems/AGAILAB07B)