# CCDV-P Sample Questions with Answers

20 worked practice questions for the **Claude Certified Developer – Professional (CCDV-P)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CCDV-P practice questions](https://www.savemycert.com/practice/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide) on SaveMyCert.

## Question 1

*Advanced Agent Architecture and Orchestration*

**A support agent answers billing disputes by looking up the account, then checking the refund policy against what it found, then drafting a reply; each step depends on the one before. An engineer proposes a lead agent that dispatches four parallel subagents for the same flow, citing published gains from multi-agent research systems. Which assessment of the proposal is most accurate for this workload?** Choose one.

- **a.** Keep the single agent, since its steps run in sequence and share context, so extra workers add cost with no benefit.
- **b.** Adopt the design but give the subagents a smaller model, so the extra agents cost about the same as the single agent.
- **c.** Keep one agent but run each step as a separate stateless call, so each of the steps starts from a clean context.
- **d.** Adopt the lead and subagents, since isolating each step in its own context window improves accuracy on most tasks.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The flow is a dependency chain: every step needs the previous result. Parallel workers cannot start early, and each one costs its own context and tokens.
- **b** ❌ A cheaper model reduces the cost of a design that brings no benefit here. The mismatch is the dependency chain, not the price per token.
- **c** ❌ The steps share context, so stateless calls must re-pass every earlier result. That adds handoffs and tokens and gains nothing over one agent holding the context.
- **d** ❌ Context isolation helps when subtasks are independent or would flood one window. Here every step needs the others' results, so isolation forces extra handoffs.

**The concept.** Supervisor/worker designs pay off on broad, parallelizable work; tasks whose steps depend on each other and share context are a poor fit.

**Why this is correct.** Anthropic's research-system write-up reports that multi-agent systems use roughly 15 times the tokens of a chat interaction, and that domains where agents must share context or have many dependencies are a poor fit. The billing flow is a strict chain, so a single agent (or a fixed workflow) keeps context in one place. The distractors either keep the multi-agent design and tune its context or its model, or split the chain into stateless calls that must re-pass everything, which leaves the root mismatch in place.

**How to reason it out**

1. Check whether the subtasks can run independently.
2. If each step needs the previous result, parallel workers cannot start early.
3. Weigh the extra token and coordination cost against what parallelism would buy.
4. Keep a single agent or workflow for dependent, shared-context steps.

> **Exam tip:** Fan out for breadth, not for a chain of dependent steps.

</details>

📖 Learn this topic: [CCDV-P Multi-Agent Orchestration: Supervisor/Worker Design, Delegation, Context Isolation and Approval Flows](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-multi-agent-orchestration-production/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 2

*Advanced Agent Architecture and Orchestration*

**An analyst product answers due-diligence questions that span dozens of independent sources: filings, patents, news and litigation records. The single agent now fills its context window partway through broad questions and its answers miss whole source categories. Premium customers accept a higher cost per question for better coverage. Which change best improves answer quality for these broad questions?** Choose one.

- **a.** Move to a lead agent that dispatches parallel subagents per source category, each returning condensed findings.
- **b.** Chain one agent call per source category in a fixed sequence, passing the running notes forward into each later call.
- **c.** Run the same single agent three times per question and keep the answer the three runs agree on most often.
- **d.** Keep one agent but move it to a model with a larger context window, so each source fits into a single pass.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Independent source categories are the parallelizable breadth multi-agent designs suit. Each worker uses its own context window, and the lead receives only the condensed findings.
- **b** ❌ A fixed sequence serializes independent work and keeps growing one notes payload. It is slower and still pushes everything through one accumulating context.
- **c** ❌ Voting improves confidence on one answer but every run still hits the same context ceiling. It does not add coverage of the missed categories.
- **d** ❌ A bigger window delays the ceiling but keeps all raw source text in one context, where attention over many sources degrades. It does not split the breadth.

**The concept.** Orchestrator-worker designs spread breadth-first work across separate context windows and return condensed results to a lead.

**Why this is correct.** The failure is breadth: too many independent sources for one context. A lead that dispatches workers per category lets each worker explore in its own window and hand back a compact summary. The customer constraint accepts the higher token cost. A larger window, a sequential chain or voting all keep the work inside one context per run.

**How to reason it out**

1. Name the failure: one context cannot hold the breadth of sources.
2. Check that the sources are independent, so they can be explored in parallel.
3. Confirm the cost constraint allows the multi-agent token premium.
4. Choose parallel workers that each return condensed findings to the lead.

> **Exam tip:** Breadth that overflows one context is the classic case for a lead with parallel workers.

</details>

📖 Learn this topic: [CCDV-P Multi-Agent Orchestration: Supervisor/Worker Design, Delegation, Context Isolation and Approval Flows](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-multi-agent-orchestration-production/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 3

*Advanced Agent Architecture and Orchestration*

**A platform team runs a long refactoring agent on the Claude Agent SDK. A refactor attempt broke the build, so an engineer resumed the session by its ID and asked the agent to start over. The agent remembered the failed attempt, but the edited files were still in their broken state. The team wants to keep the conversation and be able to undo the agent's file edits next time. Which change meets this need?** Choose one.

- **a.** Attach a SessionStore adapter so each transcript is mirrored to object storage before an attempt
- **b.** Resume the session with continue enabled so the SDK reloads the newest transcript in the folder
- **c.** Enable file checkpointing and rewind files to the prompt UUID captured before the attempt
- **d.** Fork the session from the original session ID and redo the file edits inside the new fork

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A session store makes transcripts durable and portable across hosts. It holds conversation entries, not copies of the project's files.
- **b** ❌ Continue only chooses which session to reopen. Like resume, it restores conversation history and leaves files as they are.
- **c** ✅ Correct. File checkpointing backs up files before Write, Edit and NotebookEdit change them, and rewinding to a prompt's UUID restores them while the conversation stays intact.
- **d** ❌ A fork copies the conversation history, not the filesystem. The broken edits are real files on disk, so the fork sees them too.

**The concept.** A persisted Agent SDK session stores the conversation (prompts, tool calls, results, responses). It does not snapshot the files the agent changed.

**Why this is correct.** Resume, continue and fork all work on conversation history, which is why the agent remembered the attempt but the files stayed broken. Undoing file edits needs a separate mechanism: file checkpointing backs up each file before the SDK's file tools modify it, and rewinding to a checkpoint (the UUID of the prompt that started a turn) restores those files without rewinding the conversation. A session store only makes the transcript durable elsewhere.

**How to reason it out**

1. Notice what survived the resume: the conversation did, the files did not.
2. Recall that sessions persist conversation history, not filesystem state.
3. Look for the option that captures file state before the risky turn.
4. Choose file checkpointing with a rewind to the earlier prompt UUID.

> **Exam tip:** Sessions remember the conversation; file checkpointing (or git) remembers the files.

</details>

📖 Learn this topic: [CCDV-P Durable Execution and State: Sessions, Checkpoints, Resumability and Memory](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-durable-execution-session-state-and-memory/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 4

*Advanced Agent Architecture and Orchestration*

**A refund agent built on the Agent SDK has run in production for three months, and its cost per request has doubled since launch. Trace analysis shows that 88% of runs call the same three tools in the same order (look up the order, check the refund policy, issue a refund under $50) and then finish; the remaining runs take varied paths. Which change best reduces cost without losing the varied cases?** Choose one.

- **a.** Move each request to the fixed three-step code path, and send a request that fails one of its steps to a human review queue.
- **b.** Keep the agent for each request but lower its maximum turn count, so that the common refund case finishes in fewer turns.
- **c.** Swap the agent's model for a smaller model on each request, keeping the same tools, calls and turn limits.
- **d.** Route the common refund case to a fixed code path that calls Claude once, and keep the agent for other requests.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This saves the most tokens but drops the agent for the 12% of varied cases, turning them into human work instead of handling them.
- **b** ❌ A turn cap cuts every run short, including the varied cases that need more turns, and still pays for model-chosen steps on a path that never changes.
- **c** ❌ A cheaper model lowers the price per token but keeps the agentic overhead on a path that could run in code, and may hurt the varied cases.
- **d** ✅ The traces show a predictable path for most traffic. Running it in code removes the exploratory turns, while the agent still handles the open-ended minority.

**The concept.** A running agent whose traces show one dominant, fixed path can be evolved into a hybrid: that path becomes a workflow, the long tail stays agentic.

**Why this is correct.** Production traces are the evidence for evolving the architecture. When most runs repeat the same tool sequence, the model is spending turns rediscovering a path the code already knows. Routing that case to a workflow cuts cost and variance, and keeping the agent for unmatched requests preserves the flexibility the varied cases need. Sending everything to the fixed path loses those cases; a turn cap or a smaller model leaves the overhead in place.

**How to reason it out**

1. Read the trace data: how much traffic follows one fixed path?
2. Put the predictable path in code; one model call where judgement is still needed.
3. Keep the agent only for inputs the fixed path does not cover.

> **Exam tip:** Codify the path most runs take; keep agency for the runs that need it.

</details>

📖 Learn this topic: [CCDV-P Architecture Selection at Scale: Evolving Workflows and Agents, Harnesses and Pattern Standards](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-architecture-selection-workflow-vs-agent/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 5

*Production Integration, Reliability, and Knowledge Grounding*

**A document-review service wraps each Messages API call in an exception handler that switches to a second Claude model when the call raises. Reviewers report blank summaries for some contracts. Traces for those requests show HTTP 200 responses with almost no output, no exception recorded, and no call to the second model. Which change makes the fallback cover these requests?** Choose one.

- **a.** Catch the SDK's InternalServerError class in the handler so that silent server failures also reach the fallback
- **b.** Raise max_tokens on the primary request so that the short responses have room to finish before they stop early
- **c.** Inspect stop_reason on every successful response and send requests that ended in refusal to the fallback path
- **d.** Add a response-length monitor that alerts the on-call engineer when a summary comes back below a minimum size

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Nothing raised: the responses were 200s. Catching another exception class still never sees a response that arrived successfully.
- **b** ❌ A length stop would show stop_reason max_tokens and cut text, not an almost empty reply; a bigger budget does nothing for a declined request.
- **c** ✅ Safety refusals come back as a normal 200 response with stop_reason refusal, so only a check on the stop reason can route them to the second model.
- **d** ❌ An alert detects the symptom after the fact; the user still gets a blank summary because nothing routes the request to the fallback.

**The concept.** A refusal is a successful response, not an error: it arrives as HTTP 200 with stop_reason refusal and stop_details naming the policy category.

**Why this is correct.** Anthropic's stop-reason guide says safety classifiers return a refusal as a normal HTTP 200, so error handling alone will not catch it. A fallback hooked only to exceptions therefore misses exactly these requests. Checking stop_reason on every response and sending refusals to the fallback (another permitted model, or a safety-handling path) closes the gap. A larger max_tokens addresses length stops, another exception class still catches nothing, and an alert only observes the failure.

**How to reason it out**

1. Notice the evidence: 200 status, near-empty output, no exception.
2. Recall which outcome looks like that: a refusal, reported through stop_reason rather than an error.
3. Choose the change that inspects the stop reason and routes refusals.
4. Reject changes aimed at length stops, other exceptions or monitoring only.

> **Exam tip:** Refusals are 200s: branch on stop_reason, not on exceptions.

</details>

📖 Learn this topic: [CCDV-P Reliability Engineering: Retries, Circuit Breakers, Refusal Handling and Cross-Platform Fallbacks for Claude](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-reliability-retries-fallbacks-circuit-breakers/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 6

*Production Integration, Reliability, and Knowledge Grounding*

**A team turns on server-side fallback, the beta fallbacks field, for its Claude API requests and deletes its own retry wrapper, expecting the API to cover every primary-model failure. During a traffic peak users see errors. Traces show 529 overloaded_error responses returned straight to the client with no fallback attempt, while refused requests are answered by the fallback model as expected. What should the team do?** Choose one.

- **a.** Set fallbacks to default instead of a named list so the API picks the recommended model during overload conditions
- **b.** Add a second model to the fallbacks list so the API has another option to try when the first fallback model is overloaded
- **c.** Restore a retry path in the caller with backoff and jitter for 429, 529 and 5xx, and keep the fallbacks field for refusals
- **d.** Move these requests to the Message Batches API with the fallbacks field set so overloaded requests retry without client code

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ default only chooses the model for a refusal's category; it does not make the API fall back on a 529.
- **b** ❌ The trace shows no fallback attempt at all for the 529s; a longer list changes nothing, because overload does not trigger server-side fallback.
- **c** ✅ Server-side fallback runs only when a safety classifier declines the request; overloads, rate limits and server errors still need the client's own retry path.
- **d** ❌ A request cannot combine fallbacks with batch processing, and a user-facing chat cannot wait for a batch.

**The concept.** Server-side fallback is a refusal mechanism. A rate limit, an overload or a server error on the first model comes back as usual, with no fallback.

**Why this is correct.** The documentation is explicit: when a safety classifier declines the request, the API runs it again on a fallback model, and a rate limit, an overload or a server error comes back as usual. Removing the client retry wrapper therefore removed the only handling for 529s. The fix keeps both layers: client-side backoff (or a model or region failover) for capacity errors, and the fallbacks field for refusals. More list entries and default change nothing for overloads, and fallbacks cannot be combined with batch processing.

**How to reason it out**

1. Separate the two failure classes in the trace: refusals were handled, 529s were not.
2. Recall what triggers server-side fallback: refusals only.
3. Restore client handling for capacity errors and keep fallbacks for refusals.
4. Reject options that tune the fallbacks field or depend on batch, which cannot use it.

> **Exam tip:** Server-side fallback covers refusals; capacity errors still need your own retry and failover.

</details>

📖 Learn this topic: [CCDV-P Reliability Engineering: Retries, Circuit Breakers, Refusal Handling and Cross-Platform Fallbacks for Claude](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-reliability-retries-fallbacks-circuit-breakers/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 7

*Production Integration, Reliability, and Knowledge Grounding*

**A report service on the Claude API returns 429 errors at its daily peak. The error messages name the output tokens per minute limit, while requests per minute and input tokens stay well under their limits. An engineer proposes cutting max_tokens from 8,000 to 2,000 on every request. The reports average 3,500 generated tokens. Which change raises sustainable throughput at peak?** Choose one.

- **a.** Shorten what the model generates per report, or request a higher output tokens per minute limit
- **b.** Combine several small report requests into one call to lower the number of requests sent per minute
- **c.** Lower max_tokens to 2,000 so that each request reserves fewer output tokens against the limit
- **d.** Cache the shared report instructions so that repeated tokens stop counting toward the binding limit

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The output limit counts only tokens the model actually generates, so throughput rises only if each report generates fewer tokens or the limit itself goes up.
- **b** ❌ Requests per minute is not the binding limit; merging calls generates the same number of output tokens per minute.
- **c** ❌ The output limit is applied in real time to generated tokens; max_tokens reserves nothing, and a 2,000 cap would cut off the 3,500-token reports.
- **d** ❌ Cache reads are excluded from the input limit, but the binding limit here is output; caching the prompt does not reduce generated tokens.

**The concept.** The output tokens per minute limit counts only the tokens the model generates, as they are generated; the max_tokens setting carries no rate-limit cost.

**Why this is correct.** Anthropic's rate-limit documentation states that OTPM limits apply in real time and count only generated tokens, and that a higher max_tokens value has no rate-limit downside. So the lever on an OTPM bottleneck is the amount of text generated (tighter output instructions, structured output, a shorter format) or a higher limit. Cutting max_tokens below the average report length only truncates reports; prompt caching relieves the input limit, and fewer requests relieves the request limit, neither of which is binding.

**How to reason it out**

1. Read which limit the 429 names: output tokens per minute.
2. Recall that OTPM counts generated tokens only, and max_tokens is not reserved against it.
3. Choose the change that reduces generated tokens or raises the limit.
4. Reject fixes aimed at input tokens or request counts.

> **Exam tip:** OTPM counts what the model writes, not the max_tokens you allow.

</details>

📖 Learn this topic: [CCDV-P Scale and Throughput: Claude API Rate Limits, Queueing, Multi-Tenant Isolation and Message Batches](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-api-rate-limits-batch-throughput-capacity/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 8

*Production Integration, Reliability, and Knowledge Grounding*

**A platform team moves an internal MCP server from stdio on developer laptops to a remote Streamable HTTP endpoint behind the company's OAuth authorization server. Off-the-shelf MCP clients that have no server-specific settings now receive a bare 401 and stop, never opening a sign-in page. Server logs show the clients never request any discovery path. Which server change lets standard clients find out where to authorize without per-client setup?** Choose one.

- **a.** Serve protected resource metadata naming the authorization server, and point to it from the 401 WWW-Authenticate header
- **b.** Issue each developer a long-lived static key from the authorization team and document its header in the server's README
- **c.** Accept the session cookie that the company's web portal sets, so users already signed in there can call the MCP endpoint directly
- **d.** Return a 302 redirect to the company sign-in page for unauthenticated MCP requests instead of answering with a 401

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The MCP authorization spec requires servers to publish RFC 9728 protected resource metadata; a client reads its location from the 401 challenge (or a well-known path) and discovers the authorization server from it.
- **b** ❌ Static keys need manual setup in every client, which the requirement rules out, and they bypass the OAuth flow the server already sits behind.
- **c** ❌ MCP clients send an Authorization bearer token on every request, not portal cookies; this also ties the server to one browser and is not a standard discovery path.
- **d** ❌ MCP clients speak JSON-RPC over HTTP and expect a 401 challenge they can parse; a browser-style redirect gives them no machine-readable pointer to the authorization server.

**The concept.** Remote MCP servers act as OAuth 2.1 resource servers and must tell clients where their authorization server is through protected resource metadata (RFC 9728).

**Why this is correct.** Under the MCP authorization specification, servers MUST implement OAuth 2.0 Protected Resource Metadata and clients MUST use it to discover the authorization server. The server advertises the metadata URL in the resource_metadata parameter of the WWW-Authenticate header on its 401 response, or at a well-known URI. A bare 401 with no metadata leaves a generic client nowhere to go. A redirect is a browser pattern, cookies are not how MCP clients authenticate, and static keys need per-client configuration.

**How to reason it out**

1. Notice the symptom: clients get a 401 but never start an authorization flow.
2. Recall how an MCP client discovers its authorization server: from protected resource metadata.
3. Pick the change that publishes that metadata and references it from the 401 challenge.
4. Reject options that need manual client setup or rely on browser-only mechanisms.

> **Exam tip:** A protected MCP server must publish protected resource metadata and point to it from its 401.

</details>

📖 Learn this topic: [CCDV-P Production MCP and Change Management: Remote MCP Auth, Tool Versioning, Model Migrations, Gateways and Rollouts](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-production-mcp-model-migration-rollout/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 9

*Observability and Production Monitoring*

**A claims-triage agent built on the Agent SDK runs inside a web service that already exports OpenTelemetry traces. The team enabled the CLI's trace export, but every agent run appears as its own root trace instead of under the HTTP request span that triggered it. The handler returns immediately and a worker thread calls query() later, outside any span. Which change places the agent run inside the request's trace?** Choose one.

- **a.** Keep OTEL_METRICS_INCLUDE_SESSION_ID enabled so each agent span carries the request's session
- **b.** Set OTEL_SERVICE_NAME on the worker's agent to the web service's name so both share one service
- **c.** Capture the request span's context and make it current around the worker's query() call
- **d.** Shorten OTEL_TRACES_EXPORT_INTERVAL so query() spans leave with the request span

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ session.id is Claude Code's own session id, already on spans by default; it groups agent calls, not your HTTP request.
- **b** ❌ Service name is a resource attribute for filtering; it does not create a parent-child link between spans.
- **c** ✅ The SDK injects TRACEPARENT into the CLI process only when a span is active at call time; restoring the request's context there makes the interaction span its child.
- **d** ❌ Batch timing changes when spans are exported, not which trace they belong to.

**The concept.** Trace context propagation: a child process joins your trace only when it receives the parent's W3C trace context.

**Why this is correct.** Agent SDK observability docs say the SDK propagates W3C trace context automatically: when query() runs while an OpenTelemetry span is active, it injects TRACEPARENT and TRACESTATE into the CLI subprocess, whose claude_code.interaction span then becomes a child of that span. Here the worker calls query() after the handler returned and outside any span, so nothing is injected and each run starts a new root. Making the captured request context current around the call (or pinning TRACEPARENT in options.env) fixes it. A shared service name, the session.id attribute and export timing all leave the traces disconnected.

**How to reason it out**

1. Notice the symptom: agent spans arrive as separate root traces.
2. Recall how the SDK links traces: it injects TRACEPARENT from the span active at call time.
3. See that the call happens outside any span, so there is nothing to inject.
4. Choose the change that restores the parent context at the call site.

> **Exam tip:** No active span at call time, no TRACEPARENT: the agent run becomes its own trace.

</details>

📖 Learn this topic: [CCDV-P Telemetry and Instrumentation: OpenTelemetry Traces, Token and Cost Metrics, Cache Diagnostics and Privacy-Safe Content Capture for Claude](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-claude-telemetry-tracing-instrumentation/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 10

*Observability and Production Monitoring*

**A research assistant calls the Messages API with the web search server tool and two MCP servers attached through the MCP connector. The team set up only Anthropic SDK tracing in its application. Traces show one anthropic.messages.create span per call, but nothing for the searches or MCP tool calls that ran during the request, so slow tool steps cannot be found. What should the team add?** Choose one.

- **a.** The tool runner helper for these calls so the SDK records a span for each tool invocation
- **b.** A telemetry destination in the Console so the API emits spans for the tools it runs
- **c.** Custom spans in the app that wrap each web search and each MCP tool call
- **d.** The content mode set to full content on the SDK client so its spans list each tool step

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The tool runner traces client tools it executes itself; server tools and connector tools still run inside the API.
- **b** ✅ API tracing adds spans for each model request and each server tool or MCP connector tool the API runs; the SDK cannot see inside the request.
- **c** ❌ The application never executes these tools; the API runs them inside one request, so there is nothing local to wrap.
- **d** ❌ Content mode adds prompts and responses to the same spans; it does not create spans for work done on Anthropic's side.

**The concept.** API tracing and SDK tracing see different work: the SDK sees the requests your code sends, the API sees what happens inside them.

**Why this is correct.** Anthropic's OpenTelemetry guide lists model runs within a request, server tools and MCP connector tools as visible to API tracing only. SDK tracing produces the client span for each request but cannot observe tool executions that happen on the API side. Adding a destination (admin role, Console or Admin API) makes the API emit anthropic.model_request and tool spans, which nest under the SDK span when trace context is propagated. Full content, local wrapper spans and the tool runner all leave the server-side steps invisible.

**How to reason it out**

1. Identify where the missing steps run: inside the API, not in the app.
2. Recall which tracing source covers server tools and MCP connector tools.
3. Pick API tracing through a destination.

> **Exam tip:** Server tools and MCP connector tools show up only in API spans.

</details>

📖 Learn this topic: [CCDV-P Telemetry and Instrumentation: OpenTelemetry Traces, Token and Cost Metrics, Cache Diagnostics and Privacy-Safe Content Capture for Claude](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-claude-telemetry-tracing-instrumentation/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 11

*Observability and Production Monitoring*

**A support assistant's availability SLI counts a request as good whenever the Messages API call returns HTTP 200. For a week the SLI reads 99.95%, yet users report many blank or cut-off answers. Traces for those requests show HTTP 200 responses that ended with stop_reason refusal or max_tokens. The team wants the SLO to reflect what users experience. Which change should it make to the SLI?** Choose one.

- **a.** Replace availability with a p95 latency SLI that counts an answer as good when it returns within its latency target
- **b.** Count a request as good only when it returns 200 and ends with a stop reason the feature accepts as a complete answer
- **c.** Count a request as bad only when it returns a 5xx or 529 status, and leave 429 responses out of the SLI denominator
- **d.** Keep the good-request rule on HTTP status, and add a panel showing the stop reason each response ends with

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Latency does not identify refusals or length stops; a refusal is often fast, so this would hide the failures rather than count them.
- **b** ✅ Refusals and length stops arrive as 200s, so only a good-event rule that inspects the stop reason counts them as failures users actually saw.
- **c** ❌ This changes how server errors are counted but still scores every 200 as good, so the blank and cut-off answers stay invisible.
- **d** ❌ A panel is useful for diagnosis, but the SLO, its error budget and its alerts would still treat the failed answers as successes.

**The concept.** An SLI's good event must match what the user needs: for an LLM feature that is a complete, usable answer, not just a successful HTTP call.

**Why this is correct.** Anthropic's stop-reason guidance makes clear that refusals and max_tokens stops are returned as normal 200 responses with a stop_reason. An SLI defined on status codes alone therefore scores them as good, which is why the SLO looked healthy while users saw blank or cut-off answers. Defining a good event as 200 plus an accepted stop reason (end_turn, or tool_use mid-loop) puts those failures into the error budget. Excluding 429s, adding a side panel or switching to latency leaves the 200-status rule unchanged.

**How to reason it out**

1. Notice that the failing requests all returned HTTP 200.
2. Recall that refusals and length stops are reported through stop_reason, not HTTP status.
3. Redefine the good event so it requires a complete answer, not only a 200.
4. Reject changes that leave every 200 counted as good.

> **Exam tip:** For LLM SLIs, a 200 is not a good event until the stop reason says the answer is complete.

</details>

📖 Learn this topic: [CCDV-P Production Monitoring for Claude: SLIs, SLOs, Burn-Rate Alerts, Cost Telemetry and Drift Detection](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-production-monitoring-slos-alerting-drift/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 12

*Advanced Debugging and Incident Response*

**A support agent told a customer their refund would be $48. The trace for that run has full content capture: the order-lookup tool span returned refund_amount 84.00, and that tool_result appears unchanged in the messages of the next model request. The model's final text then states $48. The order database also holds 84.00. Which component does this evidence place the failure in?** Choose one.

- **a.** The order-lookup tool: its result changed somewhere between the tool span and the next model request
- **b.** The model output: the correct amount reached the model's context and its answer misstated it
- **c.** The order data: the database record holds a different amount from the one the tool returned
- **d.** The agent harness: it rebuilt the message history and dropped the tool result before the model call

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The trace shows the same tool_result in the next request, so the tool's output reached the model unchanged.
- **b** ✅ The tool, the data and the context the harness assembled all carried 84.00, so the first wrong value appears in the generated text.
- **c** ❌ The database holds 84.00, the same value the tool returned, so the data was correct.
- **d** ❌ The tool_result is present in the next model request, so the harness passed it on intact.

**The concept.** Locate a failure by finding the first place a wrong value appears along the path data → tool → harness → model output.

**Why this is correct.** Each upstream stage is verified by the trace: the database and the tool span agree on 84.00, and the harness put that tool_result into the next request unchanged. The first wrong value is in the model's own text, so the origin is model output. The other options each blame a stage that the evidence shows was correct; fixing them would change nothing.

**How to reason it out**

1. List the stages the value passed through: data, tool, harness context, model output.
2. Check each stage against the trace and the source of truth.
3. Find the first stage where the value is wrong.
4. Assign the origin to that stage and rule out the stages that were verified correct.

> **Exam tip:** The origin is the first stage where the wrong value appears; if the right data reached the model, the fault is model output.

</details>

📖 Learn this topic: [CCDV-P Complex Failure Diagnosis: Isolating Model, Harness, Tool and Data Origins in Multi-Turn and Multi-Agent Claude Failures](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-agent-failure-diagnosis-debugging/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 13

*Advanced Debugging and Incident Response*

**A claims-triage agent occasionally routes a claim to the wrong queue. Traces store full request content, including the system prompt, tool definitions, settings and every message. The on-call engineer must decide whether the model or the surrounding agent code causes the bad routing, without changing production. Which step isolates that most directly?** Choose one.

- **a.** Resubmit the same claim through the production app and compare the queue it picks this time
- **b.** Replay the captured request on a larger Claude model and check whether its routing comes out right
- **c.** Add a system prompt rule describing the queues and watch whether misrouted claims stop over a week
- **d.** Replay the captured request against the API with identical settings and check the routing it gives

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Going through the app again adds harness, tool and data variables, and a new run may not build the same context.
- **b** ❌ Changing the model addresses a different question; it skips finding where the original failure came from.
- **c** ❌ This is a speculative fix rather than a diagnosis, and a week of production traffic cannot isolate the origin.
- **d** ✅ Replaying the exact context removes the harness and tools from the run, so a repeat of the bad routing points at the model's behaviour on that context.

**The concept.** A captured request lets you rerun the model on exactly the context it saw, outside the harness.

**Why this is correct.** If the full request was captured, replaying it with the same model ID, system prompt, tools, messages and settings reproduces the model's input exactly. When the replay misroutes too, the model's behaviour on that context is the origin (or the context itself was already wrong); when the replay routes correctly, the difference lies in what the harness, tools or data did in production. Resubmitting through the app rebuilds the context and adds variables; switching models and adding prompt rules are fixes, not diagnosis.

**How to reason it out**

1. Note that the traces captured the complete request.
2. Rerun that request directly against the API with nothing changed.
3. Interpret a repeat as model behaviour on that context; a pass as a harness, tool or data difference.
4. Reject options that change the model or prompt before the origin is known.

> **Exam tip:** Replay the captured request unchanged to separate model behaviour from everything around it.

</details>

📖 Learn this topic: [CCDV-P Complex Failure Diagnosis: Isolating Model, Harness, Tool and Data Origins in Multi-Turn and Multi-Agent Claude Failures](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-agent-failure-diagnosis-debugging/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 14

*Evaluation Engineering and Quality Assurance*

**An insurer is building the golden set that will gate releases of a Claude claims-extraction service. Production traffic is 55% motor claims, 30% property and 15% liability, and liability claims cause most complaints. Two adjusters are available to label. The team wants the set's score to predict how a release will behave on real claims. Which approach should the team use to build the set?** Choose one.

- **a.** Sample real claims from production by claim type, have both adjusters label each, and resolve or drop disagreements
- **b.** Sample the most frequent motor claims from production, have both adjusters label them, and add liability claims later
- **c.** Reuse the worked claims in the extraction prompt's few-shot section as the set, because adjusters already reviewed their labels
- **d.** Ask Claude to write synthetic claims for each claim type from the extraction prompt, then have one adjuster label the generated set

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Real inputs keep the set representative, stratifying by type guarantees the liability slice, and two-expert agreement makes every reference label unambiguous.
- **b** ❌ Labels would be sound, but the set leaves out the liability slice where most complaints come from, so it cannot predict release behaviour there.
- **c** ❌ Cases the prompt already contains are contaminated: the model sees their answers, so the score overstates quality on unseen claims.
- **d** ❌ Synthetic claims written from the prompt reflect what the prompt already expects, not the messy inputs production sends; they can supplement real cases but not replace them.

**The concept.** A golden set is a versioned collection of real inputs with trusted reference outputs; it predicts production only if it mirrors production and its labels are unambiguous.

**Why this is correct.** The score must predict behaviour on real claims, so the inputs should come from production, stratified so every claim type (especially the complaint-heavy liability slice) has enough cases. Anthropic's eval guidance says a good task is one where two domain experts reach the same verdict, so double labelling with disagreements resolved or removed keeps the reference answers trustworthy. Synthetic claims mirror the prompt's assumptions; reusing few-shot examples leaks answers into the prompt; a motor-only sample hides the riskiest slice.

**How to reason it out**

1. Read the goal: the score must predict behaviour on real traffic.
2. Prefer real production inputs over generated ones.
3. Stratify so each important slice is covered.
4. Make labels unambiguous with two experts and resolve disagreements.

> **Exam tip:** Golden set = real, stratified inputs with labels two experts agree on.

</details>

📖 Learn this topic: [CCDV-P Evaluation System Design for Claude: Golden Sets, Regression Suites, CI Gates and Release Criteria](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-evaluation-golden-sets-regression-ci-gates/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 15

*Evaluation Engineering and Quality Assurance*

**A platform team runs two offline suites for its support agent. Suite one holds 180 tasks the agent passed in every recent run. Suite two holds 60 new multi-system tasks that the product roadmap targets, and the agent passes about 30% of them. The team is wiring both suites into its release pipeline. How should each suite be used?** Choose one.

- **a.** Combine both suites into one 240-task score and block releases whenever that combined score falls below its previous value
- **b.** Block releases on suite two's pass rate, and run suite one each quarter because the agent already passes those tasks
- **c.** Block releases when either suite falls below 90%, so each release proves it handles the old tasks and the new ones
- **d.** Block releases when suite one drops below its near-perfect baseline, and track suite two as progress without blocking

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Averaging hides regressions on old tasks behind gains on new ones, and capability noise would trip the gate.
- **b** ❌ Inverted: regression suites run continuously on every change to catch drift; the capability suite is not a release criterion.
- **c** ❌ A 30% capability suite would block every release; capability suites measure progress, not release safety.
- **d** ✅ Suite one is a regression suite that should stay near 100%; suite two is a capability suite whose low pass rate is the hill to climb.

**The concept.** Regression evals ask whether the agent still does what it used to; capability evals ask what it can do and start with a low pass rate.

**Why this is correct.** Anthropic's guidance on agent evals separates the two: regression suites should pass at nearly 100% and run on every change, so any drop is a signal; capability suites start low to give a hill to climb and graduate tasks into the regression suite as they become reliable. Gating on a 30% capability suite blocks everything, merging the suites masks regressions, and running the regression suite rarely misses drift.

**How to reason it out**

1. Note each suite's pass rate: near 100% versus about 30%.
2. Map them: near-perfect = regression, low = capability.
3. Gate on regression; track capability as progress.
4. Graduate capability tasks into regression once they pass reliably.

> **Exam tip:** Regression suites gate at near 100%; capability suites measure the climb.

</details>

📖 Learn this topic: [CCDV-P Evaluation System Design for Claude: Golden Sets, Regression Suites, CI Gates and Release Criteria](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-evaluation-golden-sets-regression-ci-gates/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 16

*Evaluation Engineering and Quality Assurance*

**A support team wants an LLM judge to replace human reviewers for a 'resolved / not resolved' label on closed conversations. About 90% of conversations are resolved. On 500 items labelled by both the judge and humans, the two agree 88% of the time, and the team lead wants one figure that shows whether the judge adds anything over guessing the majority label. Which figure should the team report?** Choose one.

- **a.** Pearson correlation between judge labels and response length on the 500 items
- **b.** Cohen's kappa between the judge's labels and the human labels on the 500 items
- **c.** Mean judge 'resolved' rate this month compared with the mean human 'resolved' rate
- **d.** Raw percent agreement between the judge's labels and the human labels on the 500 items

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Correlation with length probes a verbosity effect, not whether the judge agrees with humans beyond chance.
- **b** ✅ Kappa subtracts the agreement expected by chance from the class balance, so it exposes a judge that mostly echoes the majority label.
- **c** ❌ Matching marginal rates can hide item-level disagreement; two raters can both say 90% resolved and disagree on many items.
- **d** ❌ With a 90% base rate, a judge that always says 'resolved' scores 90% raw agreement, so 88% says nothing about skill.

**The concept.** Chance-corrected agreement: on imbalanced labels, raw agreement is inflated by the base rate.

**Why this is correct.** Cohen's kappa compares observed agreement with the agreement two raters would reach by chance given how often each uses each label. When 90% of items are 'resolved', a constant 'resolved' judge already agrees about 90% of the time, so 88% raw agreement may be worse than chance. Kappa near zero would reveal that; raw agreement, matching marginal rates and length correlation cannot.

**How to reason it out**

1. Note the 90% base rate of one label.
2. Work out what a judge that always predicts the majority label would score on raw agreement.
3. Choose a statistic that removes chance agreement.
4. Report kappa (with the confusion matrix) as the agreement figure.

> **Exam tip:** Imbalanced labels make raw agreement look good; report a chance-corrected statistic such as kappa.

</details>

📖 Learn this topic: [CCDV-P LLM-as-Judge Engineering: Calibration Against Human Labels, Agreement Statistics, Rubric Design, Judge Bias and Drift](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-llm-as-judge-calibration-bias/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 17

*Cost and Latency Optimization at Scale*

**A claims team compares two configurations of a Claude summarisation step on 400 recent claims. One uses a smaller model and costs less per request, but more of its summaries fail the adjusters' checklist and are regenerated or rewritten by hand. The other costs more per request and fails less often. Finance asks for one number to decide which configuration is cheaper to run. Which measure should the team report?** Choose one.

- **a.** Average token cost of a single request for each configuration, measured on the same 400 claims
- **b.** Blended price per million tokens for each configuration, weighting input and output tokens by their share of traffic
- **c.** Share of summaries that pass the checklist first time, reported alongside the model's list price
- **d.** Total spend, including regenerations and manual rewrites, divided by the summaries that pass the checklist

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Cost per request ignores the regenerations and manual rewrites the cheaper configuration triggers, so it favours the option that fails more.
- **b** ❌ A per-token price says nothing about how many tokens or attempts a passing summary needs, so it cannot rank the configurations.
- **c** ❌ A pass rate next to a list price leaves finance to combine them; it still omits the cost of the rework that failures cause.
- **d** ✅ This is cost per completed task: it charges each configuration for its failures, retries and human rework, which is what the business actually pays.

**The concept.** Fleet cost is optimised in cost per completed task, not cost per token or per request.

**Why this is correct.** A cheaper request that fails still bills its tokens, then the retry, then whatever the failure costs downstream (here, an adjuster rewriting the summary). Dividing all of that spend by the summaries that pass gives one comparable number. Per-request and per-token figures hide the failure cost; a pass rate alone hides the spend.

**How to reason it out**

1. Identify what counts as a completed task: a summary that passes the checklist.
2. Add every cost incurred to get there, including retries and human rework.
3. Divide by completed tasks and compare the configurations on that figure.

> **Exam tip:** Compare configurations on cost per completed task, counting the cost of failures.

</details>

📖 Learn this topic: [CCDV-P Cost Architecture at Scale: Cost per Task, Forecasting, Model Routing, Cascades, Caching Strategy, Batch Economics and Per-Tenant Budgets](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-api-cost-optimization-routing-caching-budgets/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 18

*Runtime Guardrails and Production Security*

**A company runs two Claude features. One is a public help bot that answers only from published articles and has no tools. The other is an operations agent that can restart services and change DNS records. Security asks for guardrail effort to follow each feature's risk rather than one standard stack. Which plan best fits that request?** Choose one.

- **a.** Approval gates on each help bot answer, and content filters alone on the operations agent for internal staff
- **b.** The same filters, isolation and approval gates on both features, so that the two features carry identical protection
- **c.** Content filters on the help bot; tool-call policy checks, isolation and approval gates on the operations agent
- **d.** Content filters on both features, plus a list in the operations agent's prompt of commands it should avoid

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ This inverts the risk: the agent's harm comes from actions, which content filters on text do not stop.
- **b** ❌ Approval gates and isolation on a tool-less bot add cost and friction without reducing any risk it has.
- **c** ✅ The help bot can only produce text, so content filters cover its risk; the agent can change systems, so its controls sit on tool calls.
- **d** ❌ A prompt list is guidance the model can be talked past; the agent's actions need enforcement outside the model.

**The concept.** Guardrails are matched to what a feature can do: text-only risk versus action risk.

**Why this is correct.** A tool-less help bot can only say something wrong or unsafe, so input and output filtering is the proportionate layer. An agent that restarts services and edits DNS can cause outages, so its guardrails belong on the actions: policy checks on each tool call, an isolated execution environment and human approval for high-impact changes. Identical stacks waste effort on the bot; filters alone or prompt lists leave the agent's actions unenforced.

**How to reason it out**

1. List what each feature can affect: text only, or live systems.
2. Map text risk to content filters and action risk to tool-call controls.
3. Reject plans that put action controls on a text-only feature or text controls alone on an agent.

> **Exam tip:** Put guardrails where the harm can happen: on text for answer bots, on tool calls for agents.

</details>

📖 Learn this topic: [CCDV-P Runtime Guardrail Systems: Screening, Redaction, Hooks, Sandboxes and Approval Gates](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-runtime-guardrails-hooks-sandboxing-approvals/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 19

*Runtime Guardrails and Production Security*

**A research assistant built on the Messages API summarizes vendor web pages that a fetch tool retrieves. During testing, a page carrying white-on-white text that tells the assistant to recommend a rival product causes the summaries to do exactly that. The security lead asks the team to file the finding under the matching OWASP Top 10 for LLM Applications (2025) category. Which category fits?** Choose one.

- **a.** LLM04 Data and Model Poisoning, since the page corrupted what the model learned
- **b.** LLM01 Prompt Injection, in its indirect form delivered through fetched content
- **c.** LLM09 Misinformation, since the summaries now give users a false recommendation
- **d.** LLM07 System Prompt Leakage, since the page overrode the assistant's instructions

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Poisoning targets training, fine-tuning or embedding data; this page only entered the context of one request and changed nothing the model learned.
- **b** ✅ Instructions hidden in content the model reads, rather than typed by the user, are indirect prompt injection, which OWASP files under LLM01.
- **c** ❌ Misinformation covers the model producing false content on its own, such as confabulation; here an attacker steered it, which is injection.
- **d** ❌ Leakage is about exposing the system prompt's contents; nothing was disclosed here, the model followed injected text.

**The concept.** Indirect prompt injection: attacker instructions arrive inside data the agent processes, not in the user's own message.

**Why this is correct.** OWASP LLM01:2025 Prompt Injection covers both direct injection (the user types the attack) and indirect injection (the attack sits in external content such as web pages, files or tool results that the model reads). Hidden text on a fetched page that changes the model's behaviour is the textbook indirect case. Poisoning needs a change to training or embedding data, leakage needs a disclosure of the system prompt, and misinformation describes the model's own false output rather than an attacker steering it.

**How to reason it out**

1. Ask where the attacker's text entered: a fetched page, so external content.
2. Ask what it did: it changed the model's behaviour for that request.
3. Rule out categories that need training-data changes or prompt disclosure.
4. File it as LLM01, indirect prompt injection.

> **Exam tip:** Instructions hidden in content the agent reads are indirect prompt injection (LLM01), whatever the content source.

</details>

📖 Learn this topic: [CCDV-P Agent Threat Defense: Prompt Injection, Red-Teaming and Secure MCP](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-prompt-injection-red-teaming-mcp-security/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

## Question 20

*Agent Fleet Operations for Software Delivery*

**A staff engineer wants two Claude Code sessions working on the same repository at the same time: one builds a payments feature while the other fixes an unrelated logging bug. Last week the engineer ran both sessions in one checkout, and each session kept overwriting files the other had just changed. Both sessions must edit files concurrently, and each change must end up on its own branch. What should the engineer do?** Choose one.

- **a.** Start both sessions in plan mode so neither one edits until a plan is approved
- **b.** Start the second session with claude --continue so it shares the first session
- **c.** Start both sessions in the one checkout and tell each to work on its own branch
- **d.** Start each session with claude --worktree and a different name for each one

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Plan mode delays edits until approval, but once both plans are approved the two sessions still write into the same files.
- **b** ❌ Continuing resumes the earlier conversation in the same directory; it gives no separate copy of the files and merges the two jobs into one.
- **c** ❌ One checkout has one set of files on disk; switching branches there changes the files under both sessions, so the overwrites continue.
- **d** ✅ Each named worktree is a separate checkout under .claude/worktrees/ on its own worktree-<name> branch, so concurrent edits cannot collide while history stays shared.

**The concept.** Git worktrees give each parallel coding agent its own working directory and branch while sharing one repository history.

**Why this is correct.** The overwrites happen because two agents share one set of files on disk. claude --worktree <name> creates .claude/worktrees/<name>/ on a new worktree-<name> branch, so each session edits its own copy and its work lands on its own branch. Branch instructions in a prompt cannot help while the files are shared, --continue reuses a conversation rather than creating a checkout, and plan mode only changes when edits happen, not where.

**How to reason it out**

1. Identify the failure: two writers on one set of files.
2. Ask which option gives each writer its own files and branch.
3. Rule out options that change timing or conversation history but not the checkout.
4. Choose a named worktree per session.

> **Exam tip:** Parallel agents that edit files need separate checkouts; one worktree per session is the default isolation.

</details>

📖 Learn this topic: [CCDV-P Parallel Agent Orchestration: Worktrees, Fan-Out, Decomposition, Merging and Fleet Telemetry](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-code-parallel-agents-worktrees-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)

---

[← Back to the CCDV-P study guide](README.md)
