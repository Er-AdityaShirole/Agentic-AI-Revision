# you asked

teach me about middlewares and list different type of middlewares builtin in langchain
in detail teach only summerization middleware and human in the loop middleware

---

# chatgpt response

# Middleware in LangChain

Think of a **middleware** as a **checkpoint that sits between your application and the LLM/agent**.

Whenever your application sends something to the agent or whenever the agent returns something, middleware gets a chance to:

- inspect it
- modify it
- stop it
- replace it
- log it
- ask for approval

before execution continues.

---

## Simple Analogy

Imagine you're sending a letter.

```
You
 │
 ▼
Middleware
 │
 ▼
LLM / Agent
 │
 ▼
Middleware
 │
 ▼
You
```

Instead of directly talking to the LLM, every request passes through middleware.

So middleware can say

> "Wait... let me check something first."

---

# Why do we need middleware?

Suppose your agent has access to

- Gmail
- SQL Database
- Calculator
- Weather API

Without middleware

```
User
   │
   ▼
Agent
   │
   ▼
Deletes database
```

The agent immediately performs the action.

With middleware

```
User
   │
   ▼
Middleware
   │
   ▼
Agent
   │
   ▼
Middleware
   │
   ▼
Database
```

The middleware may say

> "Deleting a database is dangerous. Ask the human first."

or

> "This conversation is becoming too long. Summarize it first."

or

> "Log every tool call."

---

# Where middleware runs

Middleware can run

```
Before LLM call

After LLM call

Before Tool call

After Tool call

Before Agent executes

After Agent finishes
```

Basically anywhere in the execution pipeline.

---

# Types of Middleware in LangChain

LangChain provides several built-in middleware components (and you can also create your own). Common categories include:

| Middleware | Purpose |
|------------|----------|
| Summarization Middleware | Summarizes long conversations to reduce context size |
| Human-in-the-Loop Middleware | Requires human approval before selected actions |
| Tool Middleware | Intercepts tool execution (modify, block, validate, log) |
| Model Middleware | Changes or routes model requests/responses |
| Logging / Observability Middleware | Records execution for debugging or monitoring |
| Custom Middleware | Your own logic at any interception point |

Today we'll focus on the first two.

---

# 1. Summarization Middleware

This is probably the most useful middleware.

---

## The Problem

LLMs have a **context window**.

For example

```
128K tokens
```

Every conversation keeps growing.

```
User
↓

Assistant
↓

User
↓

Assistant
↓

User
↓

Assistant
↓

...
```

Eventually

```
Conversation > Context Window
```

The model can no longer fit the whole history into its input.

Without any strategy, you either hit the model's limit or have to discard older messages.

---

## Without Summarization

Imagine a chat of 200 messages.

```
User:
Hello

Assistant:
Hi

User:
...

Assistant:
...

200 messages later...
```

The agent sends

```
All 200 messages
```

to the LLM.

Problems:

- expensive
- slower
- token limit exceeded

---

## What Summarization Middleware Does

Instead of keeping every message forever, it compresses older conversation into a summary.

Instead of

```
Message 1
Message 2
Message 3
...
Message 100
```

it creates

```
Summary:
The user is building an AI assistant.
They prefer Python.
They already implemented authentication.
The assistant recommended LangGraph.

Recent Messages:
Message 101
Message 102
Message 103
```

Now the LLM receives

```
Summary
+
Recent conversation
```

instead of

```
Entire conversation
```

---

# Visualization

Without middleware

```
200 Messages
      │
      ▼
LLM
```

With middleware

```
200 Messages
      │
      ▼
Summarization Middleware
      │
      ▼

Summary
+
Last Few Messages

      │
      ▼
LLM
```

---

# Internal Working

Imagine the conversation

```
M1
M2
M3
...
M100
```

After a threshold

```
M1-M70
```

becomes

```
Summary
```

Now history looks like

```
Summary

M71

M72

M73

...

M100
```

Later again

```
Summary

M71-M120
```

becomes

```
New Better Summary
```

The summary evolves over time instead of remaining static.

---

# Example

Original conversation

```
User:
I am Aditya.

Assistant:
Nice to meet you.

User:
I'm learning LangChain.

Assistant:
Great.

User:
I built an OCR project.

Assistant:
Awesome.

...
```

After many turns

Instead of storing everything

The middleware produces

```
Conversation Summary

- User's name is Aditya.
- User is learning LangChain.
- User built an OCR project.
- User wants internship preparation.
```

Recent messages remain untouched.

```
Last 15 messages
```

So the model still has fresh context while remembering the important past.

---

# Advantages

### Saves Tokens

Instead of

```
30,000 tokens
```

maybe only

```
4,000 tokens
```

---

### Faster

Less text

↓

Less processing

↓

Faster responses

---

### Lower Cost

API cost depends on tokens.

Fewer tokens

↓

Lower bill.

---

### Better Memory

Instead of forgetting everything,

the model remembers the important information through the summary.

---

# When is it triggered?

Usually when

```
Conversation Length >

Threshold
```

For example

```
50 messages
```

or

```
20,000 tokens
```

The exact trigger depends on how you configure the middleware.

---

# 2. Human-in-the-Loop Middleware

Now let's discuss one of the most powerful middleware features.

---

## Problem

Suppose the agent can use

```
Send Email

Delete File

Transfer Money

SQL DELETE

Git Push

Deploy Server
```

Should the AI execute these automatically?

Usually **no**.

---

Without middleware

```
User
 │
 ▼
Agent
 │
 ▼
Delete Database
```

Done.

Very dangerous.

---

## Human-in-the-Loop Solution

Instead

```
User
 │
 ▼
Agent
 │
 ▼
Human Middleware
 │
 ▼
Approval?
 │
 ├────Yes────► Execute Tool
 │
 └────No─────► Stop
```

Nothing dangerous happens without approval.

---

# Real Example

User says

```
Delete all employee records.
```

Agent decides

```
SQL DELETE
```

Before executing

Middleware interrupts.

```
Tool wants to run:

DELETE FROM employees
```

The human sees

```
Approve?

Yes / No
```

Only after approval

```
Execute SQL
```

---

# Another Example

Agent wants to send an email.

```
Send Email

To:
boss@company.com

Subject:
Resignation
```

Middleware stops execution.

```
Approve Email?

Yes / No
```

Human reviews it.

Only then

```
Email Sent
```

---

# Execution Flow

Without middleware

```
User
 │
 ▼
Agent
 │
 ▼
Tool
```

With Human-in-the-Loop

```
User
 │
 ▼
Agent
 │
 ▼
Middleware
 │
 ▼
Approval Required
 │
 ▼
Tool
```

---

# What can be approved?

Almost anything, for example:

- Sending an email
- Writing to a database
- Deleting files
- Executing shell commands
- Calling payment APIs
- Running production deployments
- Editing documents
- Any custom tool you decide is sensitive

---

# Why is this useful?

Suppose your agent has 100 tools.

Maybe only these are dangerous:

```
delete_file()

transfer_money()

shutdown_server()

send_email()
```

The middleware can intercept only these tools and let safe ones (like a calculator or weather lookup) run automatically.

---

# Benefits

### Safety

Humans approve sensitive operations before they happen.

### Fewer costly mistakes

The agent cannot accidentally perform irreversible actions without review.

### Better compliance

Many organizations require approval for actions like financial transactions or deleting records.

### Flexibility

You choose which tools require approval and which do not.

---

# Summary

| Feature | Summarization Middleware | Human-in-the-Loop Middleware |
|---------|--------------------------|------------------------------|
| Purpose | Reduce conversation size while preserving important context | Require human approval before selected actions |
| Trigger | Conversation exceeds a configured message/token threshold | Agent attempts a protected action or tool |
| Main Benefit | Saves tokens, lowers cost, keeps long conversations manageable | Improves safety and prevents unintended or irreversible actions |
| Modifies Context? | Yes, by replacing older messages with a summary | No, it pauses execution until approved |
| Typical Use Cases | Long-running chatbots, AI assistants, customer support | Email sending, database writes, file deletion, payments, deployments |

## Key Takeaways

- A **middleware** is an interception layer that can inspect, modify, pause, or block requests and responses during an agent's execution.
- **Summarization Middleware** automatically compresses older conversation history into a concise summary so the agent stays within the model's context window while retaining important information.
- **Human-in-the-Loop Middleware** pauses execution before selected high-impact actions and waits for explicit human approval, making agentic systems much safer for real-world use.
- These middlewares solve different problems: one optimizes **memory and cost**, while the other optimizes **safety and control**.

---
Powered by [AI Exporter](https://saveai.net)

Will see about human in the loop in LANGGRAPH...!!!(DONT WORRY)
