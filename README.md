# Multi-Agent System: Supervisor-Worker Demo

An n8n workflow that demonstrates the Supervisor-Worker multi-agent pattern using real AI agents, live tool calls, and structured message passing between nodes.

![Workflow Overview](workflow-ss.png)

---

## What This Workflow Does

A user query enters the pipeline and is processed by four AI agents in sequence:

1. **Supervisor Agent** — receives the task, decomposes it into sub-tasks, and writes delegation instructions for each worker
2. **Researcher Agent** — queries the Wikipedia API to gather raw source material (live tool call, no API key needed)
3. **Summarizer Agent** — compresses each source into a 2-3 sentence summary with key bullet points
4. **Verifier Agent** — fact-checks every summary against the original source and assigns a confidence score (0.0–1.0)

The final **Merge Final Answer** node aggregates all verified results into a structured JSON output with verdicts (PASS / REVIEW / FAIL) and stats.

---

## Files

| File | Description |
|------|-------------|
| `Multi-Agent System_ Supervisor-Worker Demo.json` | n8n workflow — import this |
| `workflow-ss.png` | Screenshot of the workflow canvas |

---

## Setup

### Requirements
- n8n (self-hosted or cloud at app.n8n.cloud)
- An OpenAI API key (for the three GPT-4o-mini model nodes)
- No other API keys — the Wikipedia tool uses a public endpoint

### Import Steps

1. Open n8n and click **+** to create a new workflow
2. Click the **...** menu (top right) and select **Import from file**
3. Select `Multi-Agent System_ Supervisor-Worker Demo.json`
4. Open each of the three **GPT-4o-mini** nodes and connect your OpenAI credential
5. Click **Test workflow** to run

---

## Node Reference

```
Start — Manual Trigger
    |
Define Research Task       <-- set your query here
    |
Supervisor Agent           <-- decomposes task, no tools
    |
Parse Supervisor Plan      <-- extracts JSON plan
    |
Researcher Agent           <-- calls Wikipedia Search Tool
    |
Parse Research Results     <-- structures raw data
    |
Summarizer Agent           <-- compresses to 2-3 sentences/source
    |
Parse Summaries            <-- structures summaries
    |
Verifier Agent             <-- fact-checks against source
    |
Merge Final Answer         <-- aggregates, scores, delivers
```

### Sub-nodes (attached to each agent)

Each AI Agent node has two sub-nodes connected below it:

- **GPT-4o-mini · [AgentName]** — the language model (requires your OpenAI credential)
- **Wikipedia Search Tool** — HTTP GET to `en.wikipedia.org/api/rest_v1/page/summary/{topic}` (Researcher only)

---

## Configuration

### Changing the Research Topic

Open the **Define Research Task** node and edit the `query` field:

```
"Latest breakthroughs in multi-agent AI systems"   <-- change this
```

### Model

All three model nodes use `gpt-4o-mini` by default. To switch to `gpt-4o` or another model, open each **GPT-4o-mini** node and change the model field.

### Iteration Limits

| Agent | maxIterations | Notes |
|-------|--------------|-------|
| Supervisor | 3 | No tools, rarely needs more than 1 |
| Researcher | 6 | Calls Wikipedia 2-3 times per run |
| Summarizer | 3 | No tools |
| Verifier | 3 | No tools |

---

## Output Structure

The **Merge Final Answer** node outputs:

```json
{
  "task_id": "task_001",
  "original_query": "...",
  "overall_verdict": "PASS",
  "overall_confidence": 0.92,
  "stats": {
    "total": 2,
    "passed": 2,
    "needs_review": 0,
    "failed": 0
  },
  "verified_items": [
    {
      "title": "...",
      "summary": "...",
      "source_url": "...",
      "confidence": 0.95,
      "verdict": "PASS",
      "issues": []
    }
  ],
  "pipeline_stages": ["Supervisor", "Researcher", "Summarizer", "Verifier"],
  "pipeline_complete": true,
  "completed_at": "2026-06-15T..."
}
```

**Verdict thresholds:** PASS = confidence >= 0.80 | REVIEW = 0.60-0.79 | FAIL = below 0.60

---

## Key Concepts Demonstrated

**Supervisor-Worker Pattern** — The Supervisor never does research, summarization, or verification itself. It only plans and delegates, then merges results. Workers each have a narrowly scoped system prompt that prevents role overlap.

**Structured Message Passing** — Each Code node between agents parses the upstream agent's JSON output and reshapes it before passing it downstream. This mirrors how real multi-agent systems use typed message envelopes.

**Tool Use / ReAct Loop** — The Researcher Agent runs a Think -> Act -> Observe loop: it reasons about what to search, calls the Wikipedia tool, observes the result, then decides whether to search again or compose its final output. Enable `returnIntermediateSteps: true` on the Researcher node to see each iteration in the execution log.

**Quality Gate** — The Verifier compares every claim in the summaries against the raw source text and flags anything unsupported. This is a standard pattern in production multi-agent systems to reduce hallucinations before delivering results to users.

---

## Extending the Workflow

**Add a Formatter Agent** — after Merge Final Answer, add a new AI Agent node with the prompt: "Convert the verified JSON results into a clean Markdown report with a summary table." Connect a GPT-4o-mini model node to it.

**Add memory** — insert a Simple Memory node as a sub-node on the Researcher Agent so it avoids re-searching the same Wikipedia topics across runs.

**Parallelize** — the Summarizer and Verifier could run in parallel once research is complete. Split the sources array with a Split in Batches node and merge results with a Merge node before the final output.

**Add a notification** — append a Gmail, Slack, or HTTP Request node after Merge Final Answer to deliver the verified report automatically.

---

## Troubleshooting

**"No prompt specified" error on agent nodes** — ensure each AI Agent node has `promptType` set to `define` (not `auto`). The imported JSON already has this set correctly.

**Wikipedia returns 404** — the topic placeholder must match an exact Wikipedia article title (e.g. `Artificial_intelligence` not `AI`). Add an If node after Parse Research Results to handle empty sources.

**Agent exceeds max iterations** — increase `maxIterations` on the relevant agent node, or simplify the prompt to reduce tool call loops.