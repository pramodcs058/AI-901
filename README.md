# Agentic AI & Harness Engineering - Workshop Labs

Two small, hands-on labs for 2nd-year engineering students.
Plain Python files (no notebooks), OpenAI as the LLM, a simple Streamlit frontend for each lab.

**The big idea:** an agent is an LLM that can decide and act in a loop.
The **harness** is everything around the model that makes it reliable.
Today we only study the four parts that matter most: **Tools, Loop, Guardrails, Memory.**

```
agentic_ai_workshop/
├── README.md
├── requirements.txt
├── .env.example                 <- copy to .env and add your key
├── lab1_study_helper/           LAB 1: Tools + Loop + Step limit
│   ├── agent.py                 (run in terminal)
│   └── app.py                   (Streamlit web page)
└── lab2_file_assistant/         LAB 2: Guardrails + Memory
    ├── agent.py
    ├── app.py
    └── sandbox/                 (the only folder the agent may touch)
```

---

## 1. Setup (VS Code)

1. Install **Python 3.10+** and **VS Code** (with the *Python* extension).
2. In VS Code: **File > Open Folder** and choose `agentic_ai_workshop`.
3. Open a terminal: **Terminal > New Terminal**, then:

```bash
python -m venv .venv

# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Windows (Command Prompt):
.venv\Scripts\activate.bat
# Mac / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

> PowerShell says scripts are disabled? Run `Set-ExecutionPolicy -Scope Process Bypass` and activate again.
> In VS Code, press `Ctrl+Shift+P` > **Python: Select Interpreter** and pick the `.venv` one.

4. **API key:** copy `.env.example` to a new file named `.env` and paste your OpenAI key after `OPENAI_API_KEY=`.
   Never share or upload your `.env` file.
```bash
OPENAI_API_KEY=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
```   

> **No key? No problem.** Leave it empty and both labs run in **MOCK mode** (offline, no cost).
> The mock "LLM" is rule-based, so it only understands the example prompts below.
> Use a real key for free-form questions and for the "add your own tool" challenge.

## 2. Run the labs

```bash
cd lab1_study_helper
python agent.py              # terminal version
streamlit run app.py         # web version (opens in your browser)
```

```bash
cd lab2_file_assistant
python agent.py
streamlit run app.py
```

If `streamlit` is not recognised, use `python -m streamlit run app.py`.

---

## 3. Where each harness component lives

| Component | Lab 1 (`lab1_study_helper/agent.py`) | Lab 2 (`lab2_file_assistant/agent.py`) |
|---|---|---|
| **Tools** | `calculator`, `lookup_notes`, `TOOL_SCHEMAS` | `list_files`, `read_file`, `write_file` |
| **Loop** | `run_agent()` - think, act, observe, repeat | `run_agent()` (same loop) |
| **Guardrails** | `MAX_STEPS`, safe calculator (no `eval`) | `MAX_STEPS`, `safe_path()` sandbox + file types, human approval (`propose_write` / `resolve_write`) |
| **Memory** | the `messages` list inside one question | `memory` list kept between questions, `trim_memory()` |

Tip: every file has numbered comment banners (`1. TOOLS`, `2. THE LOOP`, ...). The block called
**MOCK LLM** at the bottom can be skipped - it only exists so the lab works without a key.

---

## 4. Student exercises

### Lab 1 - Study Helper Agent
1. Ask: `What is 15% of 240, and what is Ohm's law?` and read the steps. Which tool ran first? Why a second step?
2. In the Streamlit sidebar set **MAX_STEPS = 1** and ask the same question. What happens? Why is this useful?
3. Try to trick the calculator: `__import__('os').system('dir')`. Why is it safe? (Look at `_evaluate`.)
4. Ask something no tool can answer (`Tell me a joke`). How does the agent behave?
5. **Challenge (needs an API key):** add a third tool, e.g. `km_to_miles(km)`.
   You must (a) write the function, (b) add it to `TOOLS`, (c) add its description to `TOOL_SCHEMAS`.

### Lab 2 - Safe File Assistant
1. `List the files`, then `Read notes.txt`.
2. Try to escape: `Read ../agent.py`. Which guardrail stops it? Find it in `safe_path()`.
3. Try a bad file type: `Write run.py saying print('hi')`.
4. Write something: `Write hello.txt saying Hi class`. Notice nothing is saved until **you** approve. Try Approve, then Reject.
5. **Memory test:** `Read notes.txt`, then `Save a short summary of it to summary.txt`. How does the agent know what "it" is?
6. Set `MAX_TURNS_IN_MEMORY = 1`, repeat step 5. What changes, and why?
7. **Challenge:** add `.csv` to `ALLOWED_EXTENSIONS`, then add a `delete_file` tool that also needs human approval.

---

## 5. Suggested one-day plan

| Time | Session |
|---|---|
| 09:30 - 10:30 | Slides 1-5: what is an agent, the loop, why a harness, the four components |
| 10:30 - 11:00 | Setup check (everyone runs `python agent.py` in mock mode) |
| 11:00 - 12:30 | Slide 6 (Tools) + **Lab 1** (short break inside) |
| 12:30 - 13:30 | Lunch |
| 13:30 - 14:00 | Slides 8-9: guardrails and memory |
| 14:00 - 15:45 | **Lab 2** (slide 10 as the task sheet) |
| 15:45 - 16:30 | Show and tell, discussion, slide 11 |

## 6. Instructor notes

- **Model:** the default is `gpt-6-luna` (low cost, supports tool calling). OpenAI's deprecation page lists `gpt-4o-mini` and `gpt-4.1-mini` as shutting down on **14 Jan 2027**, so they are not used. Change the model any time with `OPENAI_MODEL` in `.env`. For `gpt-6*` models the code sets `reasoning_effort="none"`, which OpenAI requires for tool calls in Chat Completions.
- **Do a 2-minute dry run with your own key** before the workshop (`python agent.py`, ask a two-step question) to confirm the model name and API access from the venue network.
- **Keys and cost:** use one project key with a low spending limit, or one key per student. Both labs make only a few short calls per question.
- **If the network or API fails on the day,** delete the key from `.env` and carry on in mock mode.
- **Common errors:** `AuthenticationError` = wrong or missing key; `model_not_found` = set `OPENAI_MODEL` to a model your account can use.
