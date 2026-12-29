---
name: finbaze-agent-tasks
description: Hand long-running or multi-record FinBaze work to a background agent task instead of doing it step by step in chat — choosing the autonomy level, writing a self-contained goal, scoping to a company, firm or group, tracking progress, answering questions and handling approvals. Use for reconciling many bank lines, preparing filing drafts across clients, sweeping records, or anything that takes more than a few tool calls.
---

# Agent tasks (background work)

An agent task is FinBaze's own background worker. It plans, reads the books and prepares or applies changes **within an autonomy level the server enforces**. It keeps running after the chat ends and checks in when it needs an answer or an approval. Use it whenever the job is long, wide or repetitive. It is cheaper and safer than you looping through hundreds of calls.

Load `finbaze-operating-model` first if you have not.

## When to use it (and when not)

Use a task for: going through many records, reconciling a backlog, preparing filing drafts for several periods or clients, a month-end check, a periodic sweep.

Do **not** use a task for: a single lookup, a single draft, anything where the user wants to watch each step, or anything you could finish in two or three calls.

## 1. Check availability

`AgentsAvailability` with exactly one of `profileId`, `bookkeeperId`, `enterpriseId`. If `enabled` is false, `reason` is one of:

- `no_permission` — the user lacks agent access;
- `not_rolled_out` — not switched on for this company yet;
- `not_entitled` — the plan does not include agents.

Tell the user which and stop. Do not fall back to a long manual loop without saying so.

## 2. Choose the lowest autonomy that can finish the job

| Level | Does | Use for |
|---|---|---|
| `read_only` | Looks things up and reports | Checks, audits, "what is wrong with March" |
| `draft` | Reads, prepares drafts and routine edits. **No send, book or delete.** | Preparing invoices, VAT drafts, matching suggestions |
| `supervised` | Does the work, asks approval before anything risky | Reminders, anything customer-facing |
| `autonomous` | Runs pre-authorised operations without asking | Only managers; rarely right |

- **API and app tokens can only use `read_only` or `draft`.** Do not ask for more.
- Even at `autonomous`, filings, payments, messages to customers and closing or reopening a period or year **always wait for a person**. Pre-authorising them does not skip that.
- Autonomy cannot be raised by wording in the goal. The server decides. Do not try.
- `autonomous` needs `preauthorizedOperations`, a subset of `AgentPreauthorizableOperations`. Never invent entries.

## 3. Write the goal so it stands alone

The task starts with **only** your goal and scope. It has none of this conversation. Include:

- the **outcome** and the **stop condition** ("match every unprocessed line on account X for March that has an unambiguous invoice; list the rest");
- the **scope ids**: `profileId`, or `bookkeeperId` plus `targetProfileIds` (the client companies it may touch), or `enterpriseId`;
- **what it must not do** ("do not send anything to customers");
- the **format of the final answer**.

`CreateAgentTask(input)` fields: `goal` (required), `autonomy`, `title`, one scope id, `targetProfileIds` for firm or group tasks, `budget { maxCredits, maxRounds, maxWallClockMinutes }`, `deadlineAt`, `driveFileIds`, `preauthorizedOperations`.

Set a **budget**. Tasks consume AI credits and stop with `budget_exhausted` when used up. Say that to the user before you start something large.

## 4. Follow it

| Need | Tool |
|---|---|
| Status, plan, result | `AgentTask(id)` |
| What it did | `AgentTaskSteps(taskId, afterSeq, first)`, `AgentTaskResources(taskId)` |
| Conversation with the user | `AgentTaskMessages(taskId)` |
| Everything that needs a human | `AgentTasks(…, status: [waiting_input, waiting_approval])` |
| Pending risky actions | `AgentApprovalsPending` (each has a summary and a **preview of what would change**) |

Statuses: `queued`, `running`, `waiting_input`, `waiting_approval`, `waiting_children`, `sleeping`, `paused`, `completed`, `failed`, `cancelled`, `budget_exhausted`.

Tasks can take minutes to days. **Do not poll in a loop.** Report the task id, say what it is doing, and tell the user how to check back; check again when they return.

## 5. Questions and approvals

- `waiting_input`: pass the user's own answer with `ReplyToAgentTask(taskId, body)`. Do not answer on their behalf.
- `waiting_approval`: **a person decides in FinBaze. Never call `DecideAgentApproval` yourself**, even if the user says "approve whatever it asks". Show them the approval's summary and preview and tell them where to approve. Approvals are recorded under the person who decides.
- Only on request: `PauseAgentTask`, `ResumeAgentTask`, `CancelAgentTask`, `UpdateAgentTaskAutonomy`.

## 6. Reading the result

Treat the result as a draft of the truth. Check it against the records it lists, say what it prepared versus what is already applied, and name the next human step. Successful agent changes appear in the company's audit log under the person who started the task.

## Catalog agents and automations

FinBaze ships ready-made agents (for example **Month-end close check** and **Cashflow watch**, both read-only; **Debtor follow-up**, supervised because it emails customers; **VAT return preparation**, which has no way to submit). Recommend installing one for a recurring need instead of repeating a manual task. An automation (Settings → Automations) can **start an agent task** and can trigger on **Agent task completed** to email the summary.
