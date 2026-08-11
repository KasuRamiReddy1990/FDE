# 08 — Agentic AI

## Agents vs. Chatbots

A **chatbot** responds to a message. An **agent** takes actions to achieve a goal.

| Dimension | Chatbot | Agent |
|---|---|---|
| Behavior | Responds to input | Plans and acts autonomously |
| Tool use | None or limited | Can call APIs, run code, search, write files |
| Memory | Short-term (within conversation) | Short + long-term (persisted) |
| Iteration | Single response | Multiple steps until goal achieved |
| Error handling | Returns error message | Retries, uses fallbacks, adapts |
| Example | "What is the weather?" | "Monitor inventory, reorder when below threshold, send PO to supplier" |

Enterprise AI is moving fast toward agents. FDEs who can build reliable agentic systems are at the frontier of customer value delivery.

---

## The ReAct Loop

ReAct (Reasoning + Acting) is the core pattern behind most LLM agents.

```mermaid
flowchart TD
    START[User Goal] --> THINK[Think\nWhat action is needed?]
    THINK --> ACT[Act\nCall a tool]
    ACT --> OBSERVE[Observe\nRead tool output]
    OBSERVE --> THINK2{Goal achieved?}
    THINK2 -- No --> THINK
    THINK2 -- Yes --> RESPOND[Respond to User]
    THINK2 -- Error --> HANDLE[Handle Error\nRetry or Adapt]
    HANDLE --> THINK

    style START fill:#74c0fc
    style RESPOND fill:#69db7c
    style HANDLE fill:#ff6b6b
```

Each loop iteration: the LLM reasons about what to do, calls a tool, observes the result, and decides whether to continue or stop. The LLM is the reasoning engine; tools are its hands.

---

## Tool Use

Tools extend what an agent can do beyond pure text generation.

```python
from openai import OpenAI
import json

client = OpenAI()

# Define tools
tools = [
    {
        "type": "function",
        "function": {
            "name": "search_documents",
            "description": "Search internal knowledge base for relevant documents",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "Search query"},
                    "top_k": {"type": "integer", "description": "Number of results", "default": 5}
                },
                "required": ["query"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "create_ticket",
            "description": "Create a support ticket in the CRM system",
            "parameters": {
                "type": "object",
                "properties": {
                    "title": {"type": "string"},
                    "description": {"type": "string"},
                    "priority": {"type": "string", "enum": ["low", "medium", "high", "critical"]},
                    "assignee": {"type": "string"}
                },
                "required": ["title", "description", "priority"]
            }
        }
    }
]

def run_agent(user_message: str, max_iterations: int = 10) -> str:
    messages = [{"role": "user", "content": user_message}]

    for _ in range(max_iterations):
        response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            tools=tools,
            tool_choice="auto"
        )
        msg = response.choices[0].message

        # No tool calls = final answer
        if not msg.tool_calls:
            return msg.content

        messages.append(msg)

        # Execute each tool call
        for tool_call in msg.tool_calls:
            result = execute_tool(
                tool_call.function.name,
                json.loads(tool_call.function.arguments)
            )
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": json.dumps(result)
            })

    return "Max iterations reached without completing the task."

def execute_tool(name: str, args: dict) -> dict:
    if name == "search_documents":
        return search_knowledge_base(args["query"], args.get("top_k", 5))
    elif name == "create_ticket":
        return crm_create_ticket(**args)
    else:
        return {"error": f"Unknown tool: {name}"}
```

---

## Agent Memory

```python
from dataclasses import dataclass, field
from typing import Any
import json

@dataclass
class AgentMemory:
    """Multi-layer agent memory."""

    # Short-term: current conversation
    conversation: list[dict] = field(default_factory=list)

    # Working memory: facts gathered this session
    working_facts: dict[str, Any] = field(default_factory=dict)

    # Long-term: persisted across sessions (stored in DB)
    user_preferences: dict[str, Any] = field(default_factory=dict)

    def add_message(self, role: str, content: str):
        self.conversation.append({"role": role, "content": content})

    def remember(self, key: str, value: Any):
        self.working_facts[key] = value

    def recall(self, key: str) -> Any:
        return self.working_facts.get(key)

    def get_context_window(self, max_messages: int = 20) -> list[dict]:
        """Return recent messages to avoid exceeding context limits."""
        return self.conversation[-max_messages:]

    def summarize_for_persistence(self) -> str:
        """Compress conversation for long-term storage."""
        key_facts = json.dumps(self.working_facts, indent=2)
        return f"Session summary:\n{key_facts}"
```

---

## Multi-Agent Systems

Complex enterprise workflows benefit from multiple specialized agents working together.

```mermaid
graph TD
    USER[User Request] --> ORCH[Orchestrator Agent]
    ORCH --> RESEARCH[Research Agent\nSearches documents]
    ORCH --> DATA[Data Agent\nQueries databases]
    ORCH --> ANALYST[Analyst Agent\nInterprets results]
    RESEARCH --> ORCH
    DATA --> ORCH
    ANALYST --> ORCH
    ORCH --> WRITER[Writer Agent\nFormats final response]
    WRITER --> RESPONSE[Response to User]

    style USER fill:#74c0fc
    style ORCH fill:#ff9900,color:#fff
    style RESPONSE fill:#69db7c
```

### When to Use Multi-Agent

Use multi-agent when:
- Tasks require specialized expertise (research + analysis + writing)
- Parallel execution speeds up complex workflows
- A single agent's context window is insufficient
- You need independent verification (critic agent reviews output)

Keep single-agent when:
- Tasks are straightforward
- Latency matters (multi-agent adds overhead)
- Debugging simplicity is important

---

## Orchestration Frameworks

### LangGraph

Best for: complex stateful workflows, branching logic, human-in-the-loop patterns.

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated
import operator

class AgentState(TypedDict):
    messages: Annotated[list, operator.add]
    next_action: str
    tool_results: list

def create_agent_graph():
    graph = StateGraph(AgentState)

    graph.add_node("reason", reasoning_node)
    graph.add_node("act", action_node)
    graph.add_node("observe", observation_node)

    graph.set_entry_point("reason")
    graph.add_conditional_edges(
        "reason",
        decide_next_step,
        {"act": "act", "done": END}
    )
    graph.add_edge("act", "observe")
    graph.add_edge("observe", "reason")

    return graph.compile()
```

### CrewAI

Best for: role-based multi-agent workflows, sequential/parallel task execution.

```python
from crewai import Agent, Task, Crew, Process

researcher = Agent(
    role="Senior Research Analyst",
    goal="Find accurate information about the topic",
    backstory="Expert at searching and synthesizing information",
    tools=[search_tool, rag_tool],
    verbose=True
)

writer = Agent(
    role="Technical Writer",
    goal="Write clear, structured summaries",
    backstory="Specializes in turning research into readable reports",
    tools=[],
    verbose=True
)

research_task = Task(
    description="Research {topic} and gather key findings",
    agent=researcher,
    expected_output="Bullet points of key findings with sources"
)

write_task = Task(
    description="Write a structured report based on the research",
    agent=writer,
    context=[research_task],
    expected_output="A 500-word structured report"
)

crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.sequential,
    verbose=True
)

result = crew.kickoff(inputs={"topic": "AI adoption in financial services"})
```

### AutoGen

Best for: conversational multi-agent patterns, code execution, research pipelines.

```python
import autogen

config_list = [{"model": "gpt-4o", "api_key": "..."}]

user_proxy = autogen.UserProxyAgent(
    name="User",
    human_input_mode="NEVER",
    max_consecutive_auto_reply=10,
    code_execution_config={"work_dir": "workspace", "use_docker": True}
)

assistant = autogen.AssistantAgent(
    name="Assistant",
    llm_config={"config_list": config_list},
    system_message="You are a helpful AI assistant."
)

user_proxy.initiate_chat(
    assistant,
    message="Analyze the sales data in sales.csv and generate a summary report."
)
```

---

## Agent Evaluation

Agents are harder to evaluate than RAG. Key metrics:

| Metric | How to Measure |
|---|---|
| Task completion rate | % of tasks fully completed |
| Step efficiency | Actual steps / optimal steps |
| Tool call accuracy | % of tool calls with correct args |
| Hallucination rate | % of false claims in final output |
| Error recovery | % recovery from tool failures |
| Latency | Total time to complete task |

### Evaluation Pattern

```python
@dataclass
class AgentEvalCase:
    task: str
    expected_outcome: str
    success_criteria: list[str]  # Checklist of what "done" looks like
    max_steps: int = 15

def evaluate_agent(agent, test_cases: list[AgentEvalCase]) -> dict:
    results = {"passed": 0, "failed": 0, "details": []}
    for case in test_cases:
        result = agent.run(case.task)
        passed = all(criterion in result for criterion in case.success_criteria)
        results["passed" if passed else "failed"] += 1
        results["details"].append({
            "task": case.task,
            "passed": passed,
            "result": result
        })
    return results
```

---

## What to Learn Next

- [09 — AI Security](../09-ai-security/README.md) — agents can be attacked via tool inputs
- [10 — Enterprise AI](../10-enterprise-ai/README.md) — deploying agents at enterprise scale
- [Project: Customer Support Agent](../../projects/04-customer-support-agent/README.md) — build a production agent
- [Project: AI Operations Agent](../../projects/05-ai-operations-agent/README.md) — autonomous ops automation
