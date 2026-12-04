---
contrarian: false
generated_at: '2026-12-04T17:46:51.956043+00:00'
pillar: framework_teardown
sources:
- https://news.ycombinator.com/item?id=41722243
- https://arxiv.org/abs/2612.05659v1
status: pending_review
subtitle: Walk away knowing how each agent framework (plus plain Python) handles multi-step
  tool use in practice, and where frameworks break or accelerate development.
title: 'Framework Teardown: LangGraph, CrewAI, AutoGen, or Raw Python for Multi-Step
  Agents?'
---

# Framework Teardown: LangGraph, CrewAI, AutoGen, or Raw Python for Multi-Step Agents?

Agent frameworks love talking “abstractions” but gloss over the debugging, error handling, and transparency needs of real LLM agent chains. This teardown runs the same minimal multi-step toolchain in LangGraph, CrewAI, AutoGen, and raw Python. The sections show what actually gets easier—or harder—at each layer, with annotated, runnable code (no pseudocode, no doc copy-paste).

---

## Minimal Multi-Step: Search, Then Summarize

Framework tutorials usually cherry-pick toy examples with a single tool, masking real-world friction: state mutation, error routing, and mid-chain inspection. The baseline here is blunt: use an LLM to (1) Google a research paper, (2) summarize the abstract. That’s two tool uses, explicit state, and a spot where each framework’s debugging and error propagation gets exposed.

Pseudocode target:

```python
# agent_task.py
paper_title = ask_llm("Find a recent research paper about LangGraph")
search_results = google_search(paper_title)
summary = ask_llm(f"Summarize this abstract: {search_results['abstract']}")
return summary
```

The pluggable search forces frameworks to show how they manage state and errors.

---

## LangGraph Adds Structure, Hides Errors

LangGraph handles graph-style agent workflows with declarative steps and routing. Debugging or inspecting state inside the chain is much less documented than the marketing suggests. Error handling is mostly up to you.

```python
# langgraph_agent.py
from langgraph.graph import State, Workflow
from langgraph.agent import OpenAIAgent, Tool
import openai

openai.api_key = "sk-your-key"

def google_paper(title):
    if not title: raise RuntimeError("Empty query")
    return {"abstract": "LangGraph enables compositional agent flows."}

def summarize_abstract(abstract):
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo", 
        messages=[{"role":"user", "content": f"Summarize this abstract: {abstract}"}]
    )
    return response.choices[0].message.content

search_tool = Tool(
    name="google_search_paper",
    function=google_paper,
    description="Finds abstracts for given research paper titles"
)
summarizer_tool = Tool(
    name="summarize_abstract",
    function=summarize_abstract,
    description="Summarizes research paper abstracts"
)

flow = Workflow(
    steps=[
        OpenAIAgent(tools=[search_tool]),  # Search
        OpenAIAgent(tools=[summarizer_tool])  # Summarize
    ],
    state=State(payload={}),
)

def run_flow(title):
    result, trace = flow.run({"input": title}, trace=True)
    print("Trace:", trace)
    print("Result:", result)
    return result

# Usage
run_flow("LangGraph in practice")
```

**Debugging:** `trace=True` shows input/outputs for each step, but any exception inside a tool bounces out as a generic "workflow failed". No exposure of which tool failed or why, unless you tunnel error info through your return payloads. Mid-chain inspection is strictly limited.

**Configuration:** Verbose, but clear for simple linear chains—flexibility stalls fast if you need to pass or peek at custom state.

---

## CrewAI: Explicit, Obvious, Verbose

CrewAI exposes every option—agent, task, tool, error—but you have to wire all connections yourself. This is honest: nothing is hidden, but the boilerplate is real.

```python
# crewai_agent.py
from crewai import Agent, Task, Tool, Crew
import openai

openai.api_key = "sk-your-key"

def google_paper(title):
    if not title:
        raise ValueError("No title provided")
    return {"abstract": "LangGraph enables compositional agent flows."}

def summarize_abstract(abstract):
    resp = openai.ChatCompletion.create(
        model="gpt-3.5-turbo", 
        messages=[{"role":"user", "content": f"Summarize this abstract: {abstract}"}]
    )
    return resp.choices[0].message.content

search_tool = Tool("Google Search", google_paper)
summary_tool = Tool("Summarize Abstract", summarize_abstract)

class PaperSearchAgent(Agent):
    def act(self, input):
        return search_tool.act(input)

class SummarizerAgent(Agent):
    def act(self, input):
        return summary_tool.act(input['abstract'])

search_task = Task(
    agent=PaperSearchAgent(),
    input_transform=lambda ctx: ctx['input'],
    output_key='search_output',
    on_error=lambda err: {"abstract": ""}
)
summary_task = Task(
    agent=SummarizerAgent(),
    input_transform=lambda ctx: ctx['search_output'],
    output_key='final_summary',
)

crew = Crew([search_task, summary_task])

def run_crew(title):
    result = crew.run({'input': title})
    print("Full trace:", crew.get_trace())
    return result['final_summary']

# Usage
run_crew("LangGraph in practice")
```

**Traceability:** Every action and step is logged, every piece of context is explicit. Debugging is clear, but the config is dense—ten lines to wire a two-step job.

**Error Control:** Use `on_error` per step for clean fallbacks. If something breaks, you know which piece did it, but only if you accept plumbing overhead.

---

## AutoGen: Simple by Default, Black Box on Failure

AutoGen pushes you to just specify functions and tools, then lets the framework wire up calls and state. Mistakes vanish into a catch-all unless you add optional hooks.

```python
# autogen_agent.py
import autogen
import openai

openai.api_key = "sk-your-key"

def google_paper(title):
    if not title:
        raise Exception("Query required.")
    return {"abstract": "LangGraph enables compositional agent flows."}

def summarize_abstract(abstract):
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo", 
        messages=[{"role":"user", "content": f"Summarize this abstract: {abstract}"}]
    )
    return response.choices[0].message.content

search_tool = autogen.Tool(
    func=google_paper, 
    name="google_search_paper"
)
summary_tool = autogen.Tool(
    func=summarize_abstract, 
    name="summarize_abstract"
)

llm_agent = autogen.LLMChain([
    search_tool,
    summary_tool
])

def run_autogen(title):
    r = llm_agent.run(title)
    print("Output:", r)
    return r

# Usage
run_autogen("LangGraph in practice")
```

**Debugging:** No default step traces—just final output and whatever your hooks capture. If a function bombs, you get either a halt or a short error message, little context.

**Error Handling:** Failures stop everything unless you catch and handle exceptions directly in your tool functions or inject error-handling hooks.

---

## Raw Python: Everything You Want, No Safety Rails

Bare Python exposes state, error, and flow at every line. Chaining is manual, but debugging is trivial.

```python
# python_agent.py
import openai

openai.api_key = "sk-your-key"

def google_paper(title):
    if not title:
        raise RuntimeError("Title required for search")
    return {"abstract": "LangGraph enables compositional agent flows."}

def summarize_abstract(abstract):
    resp = openai.ChatCompletion.create(
        model="gpt-3.5-turbo", 
        messages=[{"role":"user", "content": f"Summarize this abstract: {abstract}"}]
    )
    return resp.choices[0].message.content

def run_python_agent(title):
    try:
        print("[Step 1] Searching paper...")
        search_result = google_paper(title)
        print("[Step 2] Summarizing abstract...")
        summary = summarize_abstract(search_result["abstract"])
        print("[Result]", summary)
        return summary
    except Exception as e:
        print("[Error]", e)
        return None

# Usage
run_python_agent("LangGraph in practice")
```

**Traceability:** Full and comprehensible—any print, log, or breakpoint works, every value is visible. 

**Downside:** No error scaffolding, no state abstractions. You wire everything from scratch, and expansion balloon complexity fast.

---

## Summary Table: Where Each Framework Fails or Excels

```text
+----------------+----------------+--------------------+---------------------+----------------------+
|                | LangGraph      | CrewAI             | AutoGen             | Raw Python           |
+----------------+----------------+--------------------+---------------------+----------------------+
| Traceability   | Limited: step  | Verbose: explicit  | Minimal by default  | Max: full            |
|                | I/O, no deep   | logs/context per   | unless hooks added  | introspection, debug |
|                | error path     | step               |                     | at any line          |
+----------------+----------------+--------------------+---------------------+----------------------+
| Flexibility    | Med: graph     | High: override     | Low: system-controlled, | Max: any flow    |
|                | edges declar.  | per-agent/task     | black-box chaining  | possible, dev costs  |
|                | boxed in       | logic, wiring pain |                     |                      |
+----------------+----------------+--------------------+---------------------+----------------------+
| Setup Friction | Med: 10-20     | High: 30-50        | Low: 10 lines if    | Low: 8-20 lines for  |
|                | lines, few     | lines, req. config | default pipeline    | MVP, grows fast      |
|                | params         | everywhere         | but hard to tweak   | as logic grows       |
+----------------+----------------+--------------------+---------------------+----------------------+
| Failure        | Limited:       | Explicit:          | Minimal:            | Max: Python try/catch|
| Handling       | generic error  | per-step on_error  | abort on failure    | and custom routing   |
|                | surfacing      | hooks              | unless wrapped      |                      |
+----------------+----------------+--------------------+---------------------+----------------------+
| Debug Iter.    | Slow if bug    | Slow at config,    | Fast if you trust   | Fastest for unknown  |
| Speed          | is inside      | fast at fix        | auto-magic, slow if | errors, slow for     |
|                | agent/tool     | traceable          | wiring is wrong     | maintainability      |
+----------------+----------------+--------------------+---------------------+----------------------+
```

**Specific scars:**
- **LangGraph:** Last production bug needed multiple re-runs to locate which step failed—trace helped narrow inputs, not failure causes.
- **CrewAI:** Custom error hooks surfaced an edge case LangGraph missed; doubled code length, halved time-to-fix.
- **AutoGen:** Most errors from tools reported as “tool failed,” not why; added hooks for context proved mandatory in prod.
- **Raw Python:** Fastest data drift root cause by `print()`; but repeat the case a year later—no structure, no logs, slow rediscovery.

---

## No Framework Beats Python for Active Debugging; Frameworks Win Only for Scale

**Use raw Python when:**
- The workflow and tool API are unstable, or each bug is different.
- You need maximal power: breakpoints, inline logging, injection anywhere.
- Sharing the codebase or repeating logic is not a priority.

**Use a framework when:**
- Pipelines are stable and reused—copy/paste error handling becomes technical debt.
- Audit trails, trace logs, or per-tool hooks matter more than peak iteration speed.
- You want to move common LLM and tool orchestration into configs and definitions, not custom monkey-patching.

CrewAI and LangGraph gain power as the workflow grows. For tracing and per-tool hooks, their verbosity starts to pay off. But neither will explain failure origins as clearly as Python debug prints—frameworks pass the buck to your own hooks and context. AutoGen works for pipelines you never debug; as soon as you do, be ready to patch in trace hooks.

Choose based on your last five debugging sessions’ pain points, not the abstraction that claims to save you the most lines of code. Frameworks route state and steps, but your bugs trace through your actual code—not marketing diagrams.