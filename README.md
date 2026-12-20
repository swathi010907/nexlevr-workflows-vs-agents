# Workflows vs Agents: When a Fixed Pipeline Beats a Free-Running Agent

**Author:** Swathi R | **Track:** Nexlevr Agentic AI Developer, Beginner Quest 3

## 1. The two approaches

- **Workflow:** a fixed, step-by-step pipeline written in advance. An AI model may be used inside a step (for example, to summarise text), but the order of steps is decided by the developer.
- **Agent:** an AI model that decides its own next step in a loop. It chooses which tools to call, looks at the results, and repeats until it thinks the goal is done.

| | Workflow | Agent |
|---|---|---|
| Who decides the steps | Developer | The model |
| Predictability | High, same path every time | Lower, path can change each run |
| Cost and speed | Low, few model calls | Higher, many model calls |
| Testing | Easy, each step can be checked | Harder, many possible paths |
| Best for | Repeatable tasks with known steps | Open-ended tasks where steps are unknown |

**Rule of thumb:** if you can write the steps down in advance, build a workflow. Use an agent only when the steps genuinely depend on what is found along the way.

## 2. Three business examples

### Example 1: Supplier invoice processing (accounts payable)

**Task:** Read each incoming invoice, extract the supplier, amount and date, check it against the purchase order, and send it for payment approval.

**Why:** The steps are always the same and the business rules are strict. A mistake means paying the wrong amount, so the process must be predictable and easy to audit.

**Recommendation: Workflow.** Use the AI model only for the "extract fields from the invoice" step. Matching and approval are fixed rules in code, with a human approving anything above a set amount.

### Example 2: Order confirmation and shipping updates for an online store

**Task:** When an order is placed, send a confirmation email, notify the warehouse, and send a tracking message when it ships.

**Why:** This runs thousands of times a day, and every customer should get the same reliable result. Speed and low cost matter, and there is nothing to "decide".

**Recommendation: Workflow.** A simple trigger-based pipeline is faster, cheaper and easier to test. An agent would add cost and risk with no benefit.

### Example 3: IT helpdesk troubleshooting for employees

**Task:** An employee says "my laptop cannot connect to the office VPN". Find the cause and fix it.

**Why:** The cause could be a wrong password, an expired certificate, a network issue or a software bug. The next step depends on what each check shows, so the steps cannot be written in advance.

**Recommendation: Agent**, with guardrails. Give it safe tools (check status, read logs, search the knowledge base). Require human approval before risky actions such as resetting an account or changing settings, and set a limit on the number of steps.

## 3. Summary

| Example | Recommendation | Main reason |
|---|---|---|
| Invoice processing | Workflow | Strict rules, must be auditable |
| Order notifications | Workflow | High volume, same steps every time |
| IT helpdesk troubleshooting | Agent (with guardrails) | Steps depend on what is found |

## 4. Note from my own projects

My Quest 2 "Daily trends digest" reads 5 feeds, summarises each story and writes a file in the same order every time. That makes it a **workflow** that uses an AI model in one step, not a free-running agent. Starting with a workflow and adding agent behaviour only when it is needed is a safer way to build.
