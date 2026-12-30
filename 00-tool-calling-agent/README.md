# Tool-calling agent

[← Back to Applied AI Journey](../README.md)

A small AI agent in plain Python that shows how **LLM tool calling** works, with no agent framework. The model decides which tool it needs, the code runs that tool, and the model uses the result to answer.

## How tool calling works here

```mermaid
sequenceDiagram
    participant U as User
    participant A as main.py
    participant M as LLM (OpenRouter)
    participant R as tool_registry.py
    U->>A: Question
    A->>M: Question + tool schemas
    alt Model needs a tool
        M-->>A: tool_calls (name + JSON arguments)
        A->>R: call_tool(name, args)
        R-->>A: Tool result
        A->>M: Conversation + tool result
        M-->>A: Final answer
    else No tool needed
        M-->>A: Direct answer
    end
    A-->>U: Print answer
```

1. `main.py` sends the question and every tool's JSON schema to the model.
2. If the model replies with `tool_calls`, the arguments are parsed and passed to `call_tool()`.
3. Each result goes back as a `role: "tool"` message, matched by `tool_call_id`.
4. A second model call turns the results into the final answer.

The model never runs code itself. It only asks for a tool by name, and the registry runs it.

## Tools

| Tool | Arguments | What it does | Source |
|---|---|---|---|
| `search_wikipedia` | `query` | Returns the summary of a Wikipedia page | Wikipedia REST API |
| `get_weather` | `city` | Returns the current weather for a city | wttr.in |
| `get_current_date` | none | Returns the current date and time | System clock |

## Run it

You need Python 3 and an [OpenRouter](https://openrouter.ai) API key.

```bash
git clone https://github.com/harshitduttshukla/applied-ai-journey.git
cd applied-ai-journey/00-tool-calling-agent
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in this folder:

```bash
OPENROUTER_API_KEY=your_key_here
```

Start the agent and type a question at the `>` prompt:

```bash
python main.py
```

Questions to try:

- `What is the weather in Mumbai?` should use `get_weather`
- `Who was Alan Turing?` may use `search_wikipedia`
- `What is today's date?` should use `get_current_date`

When a tool runs, the terminal shows the call and its result before the answer:

```text
[Tool Execution] Running: get_weather({'city': 'Mumbai'})
[Tool Response] Result: The weather in Mumbai is Smoky haze +24°C.

[AI Final Response]:
...
```

## Add your own tool

1. Write a function in `Agenets/` that returns a string.
2. Add it to `TOOLS` in `tool_registry.py` with its function (`fn`), description (`desc`) and JSON `schema`.

`main.py` reads the registry, so it needs no changes.

## Project structure

```text
main.py             Agent flow: ask, run tools, answer
tool_registry.py    Tool schemas and call_tool()
Agenets/            One file per tool
requirements.txt    Python dependencies
```

## Current limits

- Each run answers one question, with no memory between runs.
- There is one round of tool calls, so the model can't use one tool's result to choose the next tool.
- The model is set in `main.py` (`openai/gpt-3.5-turbo`).

The next step is a loop that keeps calling tools until the model has its answer.
