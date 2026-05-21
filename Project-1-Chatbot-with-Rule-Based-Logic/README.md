# Project 1: Chatbot with Rule-Based Logic

**Internship:** Coding Samurai — Artificial Intelligence  
**Level:** 1 — Beginner (Basic Concepts and Skills)  
**Status:** Completed  

---

## Project description (per internship brief)

Create a simple chatbot using **predefined rules**. The chatbot answers basic questions and performs simple tasks such as greeting users.

**Skills demonstrated:** conditional statements, string manipulation, interactive I/O.

**Reference video:** [How to Build a Simple Chatbot](https://www.youtube.com/results?search_query=how+to+build+a+simple+chatbot)

---

## What this project does

A console-based chatbot built in Python that:

- Normalizes user input (lowercase) for reliable matching  
- Responds to greetings, farewells, name/capability questions, thanks, help, and simple math  
- Runs in a loop until the user types `bye`  

No machine learning is used — all behavior comes from **if/elif rules** and substring checks.

---

## Files

| File | Purpose |
|------|---------|
| `Chatbot with Rule-Based Logic.ipynb` | Main notebook with `chatbot_response()` and interaction loop |
| `output/` | Sample conversation and notes for demo video / GitHub proof |

---

## How to run

### Option A — Jupyter / VS Code

1. Open `Chatbot with Rule-Based Logic.ipynb`.  
2. Run all cells.  
3. When prompted, type messages in the **You:** field (e.g. `hello`, `what can you do`, `bye`).

### Option B — Command line (extract logic)

Copy the `chatbot_response` function and loop from the notebook into a `.py` file, then:

```bash
python chatbot.py
```

---

## Supported intents (rules)

| User says (examples) | Bot response |
|----------------------|--------------|
| hello, hi | Greeting |
| how are you | Status reply |
| name / what is your name | Introduces itself |
| what can you do, your capabilities | Lists capabilities |
| who made you, who created you | Creator message |
| thank you, thanks | You're welcome |
| bye, goodbye | Exit |
| help | Help text |
| yes / no | Follow-up prompts |
| what is 2+2 | `2 + 2 equals 4.` |
| (anything else) | Fallback “not sure” message |

---

## Outputs and demonstration

- **Notebook:** Run the chat loop and capture a short screen recording for LinkedIn.  
- **output/sample_conversation.txt:** Example session for reviewers.  
- **output/README.md:** What to include in `output/` for submission.

For the internship demo video, show at least: greeting → capability question → thanks → goodbye.

---

## Author

Azfar — Coding Samurai AI Internship
