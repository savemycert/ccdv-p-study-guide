# CCDV-P Study Guide: Claude Certified Developer – Professional

A free, open study guide for the **Claude Certified Developer – Professional (CCDV-P)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide) are a one-time paid upgrade.

## Contents

- [What is free and what is paid for CCDV-P](#what-is-free-and-what-is-paid-for-ccdv-p)
- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Advanced Agent Architecture and Orchestration](#domain-1-advanced-agent-architecture-and-orchestration)
  - [Domain 2: Production Integration, Reliability, and Knowledge Grounding](#domain-2-production-integration-reliability-and-knowledge-grounding)
  - [Domain 3: Observability and Production Monitoring](#domain-3-observability-and-production-monitoring)
  - [Domain 4: Advanced Debugging and Incident Response](#domain-4-advanced-debugging-and-incident-response)
  - [Domain 5: Evaluation Engineering and Quality Assurance](#domain-5-evaluation-engineering-and-quality-assurance)
  - [Domain 6: Cost and Latency Optimization at Scale](#domain-6-cost-and-latency-optimization-at-scale)
  - [Domain 7: Runtime Guardrails and Production Security](#domain-7-runtime-guardrails-and-production-security)
  - [Domain 8: Agent Fleet Operations for Software Delivery](#domain-8-agent-fleet-operations-for-software-delivery)
- [How to study for CCDV-P](#how-to-study-for-ccdv-p)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## What is free and what is paid for CCDV-P

- **In this repo:** 20 original [sample questions](sample-questions.md), with every option explained.
- **On SaveMyCert, no account:** [25 sample questions](https://www.savemycert.com/practice/claude-certified-developer-professional/sample-questions/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide) with every option explained, plus 2 more practice questions a day.
- **Free account:** every lesson, 5 practice questions a day and one 10-question timed mock.
- **Pro, $39 once:** unlimited practice and full-length mocks. You pay once for this exam. It is not a subscription.

These questions follow the CCDV-P [exam guide, version 1.0](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf), in effect since November 2026. None are copied from the real exam.

## Exam at a glance

| | |
|---|---|
| Exam code | CCDV-P |
| Level | Professional |
| Questions | 70 (60 scored) |
| Time limit | 120 min |
| Passing score | 720/1000 |
| Format | Scenario-based multiple choice and multiple response |
| Exam fee | $175 |
| Valid for | 12 months |

Exam details change. Always confirm them in the official [Claude Certified Developer – Professional (CCDV-P) exam guide, v1.0](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf) from Anthropic.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Advanced Agent Architecture and Orchestration](#domain-1-advanced-agent-architecture-and-orchestration) | 17% | 4 |
| 2 | [Production Integration, Reliability, and Knowledge Grounding](#domain-2-production-integration-reliability-and-knowledge-grounding) | 20% | 4 |
| 3 | [Observability and Production Monitoring](#domain-3-observability-and-production-monitoring) | 12% | 3 |
| 4 | [Advanced Debugging and Incident Response](#domain-4-advanced-debugging-and-incident-response) | 10% | 2 |
| 5 | [Evaluation Engineering and Quality Assurance](#domain-5-evaluation-engineering-and-quality-assurance) | 12% | 3 |
| 6 | [Cost and Latency Optimization at Scale](#domain-6-cost-and-latency-optimization-at-scale) | 8% | 2 |
| 7 | [Runtime Guardrails and Production Security](#domain-7-runtime-guardrails-and-production-security) | 11% | 3 |
| 8 | [Agent Fleet Operations for Software Delivery](#domain-8-agent-fleet-operations-for-software-delivery) | 10% | 4 |

That is 8 domains and 25 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Advanced Agent Architecture and Orchestration

**Weight: 17%.** Production multi-agent orchestration, durable execution and state for long-running agents, evolving a running system between workflow and agentic designs, and context and memory policies near context or cost limits.

- [ ] **Multi-Agent Orchestration**
  <br>Judging orchestration patterns and inter-agent failures in production multi-agent systems: supervisor and worker hierarchies, parallel subagent dispatch, where delegation and context isolation stop, how agents communicate, and human-in-the-loop approval flows.
  - 📖 Lesson: [CCDV-P Multi-Agent Orchestration: Supervisor/Worker Design, Delegation, Context Isolation and Approval Flows](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-multi-agent-orchestration-production/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Fan out for valuable, independent breadth that overflows one context; keep dependent, shared-context and mechanical work on one agent, a workflow or a script.
  - Must know: Scale subagent count to the request type with explicit rules; vague efficiency instructions change nothing, and runtime caps are what actually bound a tree.
- [ ] **Durable Execution and State Management**
  <br>Using session persistence, checkpoints, resumability and memory architectures so long-running agents survive interruption, restart and a change of model version.
  - 📖 Lesson: [CCDV-P Durable Execution and State: Sessions, Checkpoints, Resumability and Memory](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-durable-execution-session-state-and-memory/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: A session restores the conversation, not the filesystem: file checkpointing undoes Write/Edit/NotebookEdit in the main conversation, and a pre-run git commit undoes the rest.
  - Must know: Resume by session ID whenever several conversations share a directory; continue is for one conversation at a time, and forks branch history but not files.
- [ ] **Architecture Selection at Scale**
  <br>Reading production cost, reliability and quality data to decide whether a running system should move between workflow and agentic patterns, and choosing the agent harness, framework and reusable-pattern standards a team adopts.
  - 📖 Lesson: [CCDV-P Architecture Selection at Scale: Evolving Workflows and Agents, Harnesses and Pattern Standards](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-architecture-selection-workflow-vs-agent/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Prove the gap is architectural first: a failing tool, index, data source or prompt is fixed where it fails, then re-measured.
  - Must know: Price designs by cost per resolved task: all spend including failed and retried runs, plus human handling, over cases that stay resolved for a follow-up window, the same for both designs.
- [ ] **Context and Memory Architecture**
  <br>Choosing context policies for long-running agents nearing context or cost limits: compaction and context editing, persistent memory, changing instructions mid-conversation without breaking the cache, and tool-use techniques that keep large tool catalogs out of context.
  - 📖 Lesson: [CCDV-P Context and Memory Architecture: Compaction, Context Editing, Memory, Cache-Safe Changes and Tool Search](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-claude-context-memory-architecture/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Find the binding limit first: caching cuts cost, not context, and a bigger window fixes neither cost nor quality loss
  - Must know: Near-zero cache reads with a small context point at something varying early in the prefix: put stable content first and varying content last

### Domain 2: Production Integration, Reliability, and Knowledge Grounding

**Weight: 20%.** Resilience patterns and fallbacks for Claude services, rate limits, throughput and multi-tenant capacity, production MCP and change management for prompts and models, and retrieval and grounding architecture at scale.

- [ ] **Reliability Engineering for Claude Services**
  <br>Designing retries and backoff, circuit breakers, graceful degradation and cross-model, cross-region and cross-platform fallbacks that treat rate limits, safety refusals and context-window stops differently and respect which features each platform supports.
  - 📖 Lesson: [CCDV-P Reliability Engineering: Retries, Circuit Breakers, Refusal Handling and Cross-Platform Fallbacks for Claude](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-reliability-retries-fallbacks-circuit-breakers/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Rate limits and overloads, max_tokens stops, model_context_window_exceeded stops and refusals are different failure classes; one undifferentiated retry path is the root cause.
  - Must know: A refusal is an HTTP 200 with stop_reason refusal and stop_details; exception-based fallback never sees it, and streamed refusals arrive on message_delta with no error event.
- [ ] **Scale and Throughput Management**
  <br>Rate-limit strategy, queueing and backpressure, batch pipelines, multi-tenant quotas and isolation, and capacity planning for high-volume workloads, including telling whether rate limits, token throughput or batch economics is the real constraint.
  - 📖 Lesson: [CCDV-P Scale and Throughput: Claude API Rate Limits, Queueing, Multi-Tenant Isolation and Message Batches](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-api-rate-limits-batch-throughput-capacity/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: RPM, ITPM and OTPM are separate limits; compute each with the API's counting rules to find the one that binds before choosing a fix.
  - Must know: OTPM counts tokens as they are generated; max_tokens has no rate-limit cost, so cut generated length or raise the limit, and never meter max_tokens as a reservation.
- [ ] **Production MCP and Change Management**
  <br>Operating MCP servers and changing models and prompts safely: remote MCP deployment and authentication, tool and schema versioning, migration testing for breaking behaviour changes, configuration parity across platforms, gateway and routing designs, prompt versioning, and progressive rollout with rollback.
  - 📖 Lesson: [CCDV-P Production MCP and Change Management: Remote MCP Auth, Tool Versioning, Model Migrations, Gateways and Rollouts](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-production-mcp-model-migration-rollout/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: A protected remote MCP server publishes protected resource metadata and points to it from its 401; without the header, clients try the path-inserted well-known URI, then the root one.
  - Must know: Clients register by pre-registration, then Client ID Metadata Documents, then Dynamic Client Registration, and must refuse to authorize when the metadata does not advertise PKCE.
- [ ] **Retrieval and Knowledge Grounding at Scale**
  <br>Choosing retrieval architecture for grounded applications — agentic search or RAG, chunking and embeddings, hybrid search and reranking — designing citation, uncertainty and confidence signals, and finding which retrieval stage a quality failure comes from.
  - 📖 Lesson: [CCDV-P Retrieval and Knowledge Grounding: Agentic Search vs RAG, Chunking, Hybrid Search, Reranking and Citations](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-rag-retrieval-grounding-citations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Start with agentic search when latency allows and the corpus churns; precompute a hybrid, reranked index when the latency target rules out many tool round trips, or add semantic search as one more tool beside search and read.
  - Must know: A small, stable knowledge base (roughly under 200,000 tokens) can go whole into a cached prefix with citations; documents first, query last, wrapped in XML tags.

### Domain 3: Observability and Production Monitoring

**Weight: 12%.** Instrumenting Claude systems with traces, metrics and logs under privacy constraints, defining SLIs and SLOs and alerting on cost, quality and drift, and analysing traces at volume to find systemic issues.

- [ ] **Telemetry and Instrumentation**
  <br>Instrumenting production Claude systems for debugging and privacy: distributed traces across agent loops and tool calls, token and cost metrics, cache-performance diagnostics, tracing grounding and reasoning, structured log events, and content-capture settings under constraints such as zero data retention.
  - 📖 Lesson: [CCDV-P Telemetry and Instrumentation: OpenTelemetry Traces, Token and Cost Metrics, Cache Diagnostics and Privacy-Safe Content Capture for Claude](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-claude-telemetry-tracing-instrumentation/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Trace context propagates only from an active span: call query() inside the request's context, and add the W3C propagator beside B3 so the Claude API can read traceparent.
  - Must know: API tracing (a Console destination, admin role) sees model runs, server tools, MCP connector tools and Managed Agents turns; SDK tracing sees tool-runner tools and other in-process work.
- [ ] **Production Monitoring and Alerting**
  <br>Defining SLIs and SLOs for LLM-backed services, designing alerts and dashboards that include token and cost telemetry, and detecting quality drift, behavioural regressions and anomalous usage, including drift after a model update.
  - 📖 Lesson: [CCDV-P Production Monitoring for Claude: SLIs, SLOs, Burn-Rate Alerts, Cost Telemetry and Drift Detection](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-production-monitoring-slos-alerting-drift/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Refusals, max_tokens stops and schema-enforcement failures are HTTP 200s: a good event is a 200 with an accepted stop reason, measured where the user receives the result.
  - Must know: For streamed chat, measure time to the first answer text the user sees, in the client, at a percentile; queued and batch work needs deadline-from-enqueue and output-validity SLIs.
- [ ] **Trace Analysis at Scale**
  <br>Working with high-volume trace data — sampling, aggregation and failure-cohort analysis — to find and size systemic problems no single trace shows.
  - 📖 Lesson: [CCDV-P Trace Analysis at Scale for Claude Systems: Sampling, Aggregation and Failure-Cohort Analysis](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-trace-analysis-sampling-failure-cohorts/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Head sampling decides before the outcome and suits uniform samples; tail sampling at the collector is the only way to keep every failed run whole.
  - Must know: Downstream services use parent-based samplers so one trace gets one sampling decision.

### Domain 4: Advanced Debugging and Incident Response

**Weight: 10%.** Isolating where complex multi-turn, multi-agent and non-deterministic failures originate, and running incident response for outages and quality regressions that feeds back into evaluations and monitoring.

- [ ] **Complex Failure Diagnosis**
  <br>Using the evidence from a complex production failure — multi-turn, multi-agent or non-deterministic — to place its origin in the model output, the agent harness, a tool or the data, including refusals and retrieval-grounding failures as failure classes.
  - 📖 Lesson: [CCDV-P Complex Failure Diagnosis: Isolating Model, Harness, Tool and Data Origins in Multi-Turn and Multi-Agent Claude Failures](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-agent-failure-diagnosis-debugging/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: If the correct value reached the model and the answer contradicts it, the origin is the model output; if the request was already wrong, look upstream at the harness, a tool or the data.
  - Must know: Replay the exact request as sent to the API, after every middleware; change one component per replay to confirm the origin. Never diagnose by switching models.
- [ ] **Incident Response and Learning Loops**
  <br>Choosing triage, mitigation, rollback and communication during an LLM-system outage or quality regression, then turning the incident into regression evaluations, monitoring coverage and postmortem findings.
  - 📖 Lesson: [CCDV-P Incident Response for Claude Systems: Triage, Rollback, Communication and Postmortems](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-incident-response-rollback-postmortems/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Stop the harm first: roll back or switch off to a known-good state, then diagnose offline from saved traces.
  - Must know: When several cheap, independent changes overlap the onset and the evidence cannot separate them, revert them all and reintroduce them one at a time behind a canary.

### Domain 5: Evaluation Engineering and Quality Assurance

**Weight: 12%.** Offline evaluation systems and release gates, engineering LLM-as-judge evaluators against human labels, and measuring quality on live traffic.

- [ ] **Evaluation System Design**
  <br>Designing offline evaluation for Claude applications — golden sets, regression suites, behavioural checks, CI/CD evaluation gates, retrieval precision and groundedness metrics, release criteria for prompt, model and agent changes — and keeping suites valid against contamination, saturation and coverage gaps.
  - 📖 Lesson: [CCDV-P Evaluation System Design for Claude: Golden Sets, Regression Suites, CI Gates and Release Criteria](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-evaluation-golden-sets-regression-ci-gates/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: A golden set is real production inputs sampled by slice, with reference labels two experts agree on, versioned like code; start with 20 to 50 tasks from real failures rather than waiting for a perfect set.
  - Must know: Regression suites run on every change at near 100% and block releases; capability suites start low and track progress; reliably solved capability tasks graduate into regression.
- [ ] **LLM-as-Judge Engineering**
  <br>Measuring an LLM judge against human-labelled data: calibration, rubric design, bias and position effects, inter-rater reliability, and judge drift across model versions.
  - 📖 Lesson: [CCDV-P LLM-as-Judge Engineering: Calibration Against Human Labels, Agreement Statistics, Rubric Design, Judge Bias and Drift](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-llm-as-judge-calibration-bias/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Calibration labels are valid only if humans label blind to the judge; report agreement on a held-out split, never on the items you tuned the judge prompt against.
  - Must know: Raw agreement on imbalanced labels flatters a judge; use Cohen's kappa for two raters, weighted kappa for ordinal scores and Krippendorff's alpha for many raters or missing labels.
- [ ] **Online Quality Measurement**
  <br>Measuring quality on live traffic with sampling, A/B tests and feedback loops, and choosing metrics that fit the task: extraction, generation, agentic or retrieval-grounded.
  - 📖 Lesson: [CCDV-P Online Quality Measurement: Live-Traffic Sampling, A/B Testing, Feedback Loops and Metrics by Task Type](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-online-evaluation-ab-testing-live-traffic/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Offline suites block known regressions before release; online sampling sees the live, shifting input mix and finds what the suite never contained. Retire neither, and feed confirmed live failures into the regression suite.
  - Must know: Stratify live samples by intent, tenant or model version, oversample rare risky strata, record sampling rates, and weight results by traffic share. The unweighted mean of an oversampled sample is biased.

### Domain 6: Cost and Latency Optimization at Scale

**Weight: 8%.** Fleet-level cost modelling, routing, caching and batch economics with per-tenant budgets, and engineering latency against a target.

- [ ] **Cost Architecture at Scale**
  <br>Using usage and cost data across a fleet: cost models and forecasts, model routing and cascades across the Claude model family, caching strategy and diagnostics, batch-versus-realtime economics, and enforcing per-tenant budgets.
  - 📖 Lesson: [CCDV-P Cost Architecture at Scale: Cost per Task, Forecasting, Model Routing, Cascades, Caching Strategy, Batch Economics and Per-Tenant Budgets](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-api-cost-optimization-routing-caching-budgets/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Cost per completed task, with failures and rework priced in, is the unit for comparing configurations; per-request and per-token figures hide the cost of failure.
  - Must know: Forecast per meter (uncached input, cache writes by duration, cache reads, output including thinking) and by turn depth; loop cost grows faster than turn count.
- [ ] **Latency Engineering**
  <br>Profiling an application against a latency target, separating time to first token from total latency, and applying streaming, parallel tool execution, cache checkpoints and effort-level tuning.
  - 📖 Lesson: [CCDV-P Latency Engineering for Claude: Time to First Token, Streaming, Parallel Tools, Caching and Effort](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-latency-engineering-ttft-streaming-caching/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: State every latency target as metric, percentile and path: TTFT for voice and chat starts, total latency for consumers that need the whole output, and the first answer-text delta when thinking is hidden.
  - Must know: Profile before optimising: total time ≈ calls × TTFT + output tokens ÷ output speed + tool time. Output tokens are often the biggest term.

### Domain 7: Runtime Guardrails and Production Security

**Weight: 11%.** Layered runtime guardrails matched to an agent’s risk, threat defence and adversarial testing for tool-using agents, and enterprise identity, secrets and audit.

- [ ] **Runtime Guardrail Systems**
  <br>Matching layered guardrails to a production agent’s risk: input and output filters, PII redaction, hook-based policy enforcement, preventing destructive actions, sandboxes that give tool and web access without exposing production systems, approval gates, refusal handling and safety fallbacks, deterministic enforcement for irreversible actions, and tuning false positives against false negatives.
  - 📖 Lesson: [CCDV-P Runtime Guardrail Systems: Screening, Redaction, Hooks, Sandboxes and Approval Gates](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-runtime-guardrails-hooks-sandboxing-approvals/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Match layers to capability: content filters for a tool-less bot; tool-call policy, isolation and approval for an agent that changes systems. A new tool changes the risk class.
  - Must know: A rule that must hold whatever the model does is enforced in code outside it — hook, handler, database, OS or network — never only in the prompt.
- [ ] **Threat Defense and Adversarial Testing for Agentic Systems**
  <br>Mapping the attack surface of tool-using agents that read untrusted content — prompt injection, tool and memory poisoning, exfiltration paths, unsafe autonomy, and the dangerous mix of private data, untrusted input and outbound communication — and applying defence in depth, red-team design and secure MCP configuration, with reference to the OWASP Top 10 for LLM Applications and the NIST AI RMF and its Generative AI Profile.
  - 📖 Lesson: [CCDV-P Agent Threat Defense: Prompt Injection, Red-Teaming and Secure MCP](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-prompt-injection-red-teaming-mcp-security/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Untrusted input is defined by who can write it, not which system serves it: a company tool that returns outsider-written text is an injection channel.
  - Must know: Prompt rules, classifiers and bigger models lower injection success rates; they never close the risk, so serious capabilities need a control that holds when detection misses.
- [ ] **Identity, Secrets, and Audit at Scale**
  <br>Enterprise identity and secrets for production Claude deployments: agent identity, workload identity federation in place of static API keys, credential and secrets management, least-privilege tool permissions, and audit logs of security-relevant agent actions.
  - 📖 Lesson: [CCDV-P Identity, Secrets and Audit: Workload Identity Federation, Vaults and Audit Logs](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-workload-identity-federation-secrets-audit-logging/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Workload Identity Federation exchanges a JWT the workload already has for a short-lived Anthropic token; it removes the stored secret, which rotation, short expiries and IP allowlisting only manage.
  - Must know: Let the SDK own the exchange: zero-argument client, federation settings as per-environment variables, and a rotating identity token file; a minted token lives at most twice the JWT's remaining life.

### Domain 8: Agent Fleet Operations for Software Delivery

**Weight: 10%.** Running parallel coding agents on large engineering tasks, verification and AI code review when generation outpaces review, unattended and event-driven agents, and organization-wide coding-agent configuration and governance.

- [ ] **Parallel Agent Orchestration for Engineering Work**
  <br>Fanning large engineering tasks out to parallel agents on isolated worktrees, decomposing the work, choosing merge and conflict strategies, and diagnosing fleet-level failures from fleet telemetry.
  - 📖 Lesson: [CCDV-P Parallel Agent Orchestration: Worktrees, Fan-Out, Decomposition, Merging and Fleet Telemetry](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-code-parallel-agents-worktrees-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Parallel agents that edit files need separate checkouts: claude --worktree, isolation: worktree or /batch give one worktree per agent; agent teams share one checkout, so isolate them by file ownership.
  - Must know: Worktree isolation refuses Edit/Write/NotebookEdit into the main checkout, commands run from it and visible git redirects, but not script or plain shell writes — confine those with the Bash sandbox.
- [ ] **Verification and AI Code Review Operations**
  <br>Running verification where generation outpaces review: introducing AI code review in shadow mode, calibrating it against human review before it gates merges, and designing human oversight.
  - 📖 Lesson: [CCDV-P Verification and AI Code Review Operations: Shadow Mode, Calibration Against Human Review and Human Oversight Design](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-ai-code-review-shadow-mode-calibration/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: More agents without more verification capacity turns review into rubber-stamping; fix it with small single-purpose pull requests and risk-tiered review, not extra sign-offs layered on overloaded reviewers.
  - Must know: Review in a fresh context that did not write the change; an agent reviewing its own diff in the same session confirms its own assumptions.
- [ ] **Unattended and Event-Driven Agent Operations**
  <br>Running engineering agents toward goals, on schedules or as event-driven responders such as first response to CI/CD incidents, with checkpoints, notifications and escalation.
  - 📖 Lesson: [CCDV-P Unattended and Event-Driven Agent Operations: Scheduled Tasks, Goals, CI First Response and Escalation](https://www.savemycert.com/revision/claude-certified-developer-professional/claude-code-unattended-scheduled-event-driven-agents/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Cloud scheduled tasks (formerly routines) run from a fresh clone on Anthropic's cloud with an hourly minimum; /loop runs in your open session at a 1-minute minimum; Desktop tasks need your machine on; GitHub Actions schedules run from the default branch and are disabled after 60 quiet days in public repositories.
  - Must know: The /goal evaluator is a small fast model that reads only the conversation, so a condition needs a measurable end state, a check whose proof appears in the transcript, and a stop clause such as 'or stop after 30 turns'.
- [ ] **Organization-Wide Coding Agent Configuration**
  <br>Configuring coding agents across an organization: managed settings and policies, MCP allowlists, telemetry, gateway routing, and governance that sets a quality and safety bar for sharing prompts, Skills and MCP servers between teams.
  - 📖 Lesson: [CCDV-P Organization-Wide Claude Code Configuration: Managed Settings, MCP Allowlists, Plugins, Telemetry and Governance](https://www.savemycert.com/revision/claude-certified-developer-professional/ccdv-p-claude-code-managed-settings-mcp-governance/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
  - Must know: Single-value keys take the highest scope that sets them (managed > --settings > project local > shared project > user); list keys such as permission rules merge, and deny is checked first, so a deny anywhere beats an allow anywhere.
  - Must know: Server-managed settings from the claude.ai admin console reach every developer whose fetch succeeds, unmanaged laptops and Anthropic-hosted cloud sessions; MDM policy and the managed file stay on the device.

## How to study for CCDV-P

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CCDV-P revision notes](https://www.savemycert.com/revision/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CCDV-P practice questions](https://www.savemycert.com/practice/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CCDV-P mock exam](https://www.savemycert.com/mocks/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CCDV-P cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CCDV-P questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Claude Certified Developer – Professional (CCDV-P) exam guide, v1.0](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf): the official source (Anthropic)
- [CCDV-P certification overview](https://www.savemycert.com/certifications/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide)
- [CCDV-P revision notes](https://www.savemycert.com/revision/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide): every lesson, free with an account
- [CCDV-P practice questions](https://www.savemycert.com/practice/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide): with an explanation on every option
- [CCDV-P mock exams](https://www.savemycert.com/mocks/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CCDV-P cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-developer-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-p-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Anthropic. Claude Certified Developer – Professional and CCDV-P are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
