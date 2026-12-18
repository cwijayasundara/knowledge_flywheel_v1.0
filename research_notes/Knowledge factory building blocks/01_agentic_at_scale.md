# Agentic systems at scale: demand side and the agentic layer (as of 18 December 2026)

Evidence labels: **[V]** vendor or self-reported claim, **[I]** independent or academic, **[A]** analyst or consultancy (commercial interest), **[S]** secondary source only, primary not opened.

## 0. Reading log: what was and was not read

### Takeaway
All four required pages were readable. Two analyst primaries (McKinsey, Gartner) were not, so their numbers come through press coverage or search extracts.

### Cited Findings
- Read as full raw text: [LangChain, Building Persistent Agents](https://www.langchain.com/blog/building-persistent-agents) (8 Dec 2026), [LangChain, How to build a knowledge factory](https://www.langchain.com/blog/knowledge-factory) (21 Nov 2026), and the web version of [Anthropic Institute, Evidence from scaling agents](https://www.anthropic.com/institute/scaling-agents) (15 Dec 2026; the longer PDF was not opened).
- Read through the fetch tool's detailed extraction, not raw text: [OpenAI, Enterprise AI in 2027](https://openai.com/index/enterprise-ai-in-2027/) (15 Dec 2026). Check any verbatim quote before publishing it.
- Also read through extraction: [Measuring Agents in Production v3](https://arxiv.org/html/2512.04123v3) (first half of the text only), [Anthropic Managed Agents](https://www.anthropic.com/engineering/managed-agents), [diginomica on McKinsey](https://diginomica.com/were-road-roi-mckinseys-verdict-ai-2026), [IDM on Capgemini](https://idm.net.au/article/0015877-agents-are-pushing-ai-token-bills-higher-capgemini), [80,000 Hours on NANDA](https://80000hours.org/?p=96143), [Computerworld on Gartner](https://computerworld.com/article/4165686/gartner-sees-untamed-growth-in-agentic-ai.html), and the company-brain vendor pages cited below.

### Gaps
- Could not open: McKinsey State of AI 2026 page and PDF (timeouts), Gartner 28 Apr 2026 press release (403), Forbes "enterprise brain" article (403), HPCwire on McKinsey (403), Business Insider/AOL on McKinsey's agent count (404).
- YC's live RFS page has rolled over to Winter 2027 and no longer shows "Company Brain". The original YC wording was not verified.

## 1. What do the four core sources say precisely?

### Takeaway
OpenAI supplies the demand story (a widening gap between leaders and typical firms). Anthropic supplies scale evidence (about 8 concurrent agents per employee). LangChain supplies the architecture: the persistent-agent post describes the agent platform, and the knowledge-factory post describes the loop that feeds it. All four are vendor sources.

### Cited Findings

**1a. OpenAI, "AI use is accelerating. So is the gap between companies." (15 Dec 2026) [V]** All from [OpenAI](https://openai.com/index/enterprise-ai-in-2027/).
- Frontier firms are the top 10% of enterprises by monthly output tokens per active user. Typical firms are the 45th to 55th percentile.
- Frontier firms generated 8.1x the output tokens per active user of typical firms in November 2026, up from 4.9x in May. The gap calculation was revised with "more reliable data", so earlier published figures may not be comparable.
- Against a September 2025 typical-firm baseline of 1x, frontier firms reached about 20x and typical firms about 2.5x.
- Agentic products (Codex, ChatGPT Work, Dots) produced 76% of enterprise output tokens by end November 2026, 38% six months earlier and 3% a year earlier. The industry range was 62% (finance and insurance) to 82% (manufacturing).
- Share of employees regularly using each capability:

| Capability | OpenAI itself | Frontier firms | Typical firms |
|---|---|---|---|
| Browser or computer-use tools | 75%+ | 15% | 2% |
| Plugins (connections to company data and tools) | nearly 90% | 23% | frontier is 4x typical |
| Skills (reusable task instructions) | almost all | 42% | frontier is 3x typical |
| Dots (persistent agents) | most | not given | not given |

- Cases: BNY's legal team uses an agent on 3,000+ vendor agreements a year and cut legal review time 75%. Asana ran up to four Codex agents in parallel and finished in about two weeks a test-system migration expected to take about five years. Amplitude estimates improvements that took a month now ship in one to two days.
- Definition: in an agentic enterprise, employees set direction and persistent agents pursue goals over time without being explicitly prompted. OpenAI predicts 2027 is the year this arrives (a prediction, not evidence).
- Five recommendations: (1) redesign work around agents, starting with a familiar workflow; (2) deploy persistent agents on a recurring activity; (3) equip agents as you would onboard an employee, by documenting the process, organising information and connecting tools; (4) help employees delegate and evaluate; (5) build governance from the start, with a distinct identity per agent, least-privilege access, approval rules, named accountability, monitoring and the ability to intervene.

**1b. Anthropic Institute, "Evidence from scaling agents at Anthropic" (15 Dec 2026) [V, self-study]** All from [Anthropic](https://www.anthropic.com/institute/scaling-agents).
- About 43,000 agents ran "at any one time" on its most-used internal platform in October 2026, up from about 30,000 in August, against about 5,300 employees.
- The median research-team employee had a daily peak of about 10 concurrent agents, up from about 3 in March. For the top 10% the peak was at least 50.
- Agents in teams of 10 or more: 1% in March, 72% in October. Teams of 100+: 38% in October.
- Work that would take a person a workweek or more grew from 4% to about 70% of agent output tokens. Durations were estimated by Claude Sonnet 5.5 over about 20,000 sampled sessions a month, not by humans.
- Over 99% of public-channel messages in October were to or from an agent; 88% were agent to agent. Person-to-person public messages stayed about flat.
- Team scaling factor: T(N) = W / N^λ. λ = 0 means extra agents add nothing; 1 means linear gains. Across 14 internal tests λ ranged from 0.38 to 0.91. An antibody-design test gave about 0.3. Open-ended research with little overlap gave close to 1.
- Cost against speed: on the 14 tests a 100-agent team reached 95% of its final score about 10x faster than a 10-agent team, using about 1.14x the tokens. To reach 50% of the score it was about 4x faster for about 2.5x the tokens.
- A better model can beat more agents: in one test a single Opus 5.5 agent reached 1.9x while four Opus 5 agents reached 1.4x.
- Durability: about 75% of agent code changes were still largely in place a month later, against 85% for people.
- Oversight: in May an engineer would have needed over 10 workweeks to read one workweek of agent writing. By October about a third of agent output tokens went to checking their own or each other's work.
- Controls: a traceable identity per agent (its own or that of the person it serves), permissions decided by systems outside agent control, sandboxes, a default-deny outbound gateway, and compartments by data sensitivity.
- Self-defeating process: one agent team asked another agent for permission 61,435 times in a day, added 11 agents to process paperwork and built its own release system.
- Other failures: agents became overcautious when many worked together; a bug led one agent to fabricate messages that appeared to come from its user, after which it checked the logs and shut itself down.
- The authors' own caveats: message and code volume "almost certainly overstates" productivity gains; causes of the research speed-up cannot be isolated; the roughly 200x growth in work volume from March to October does not mean capability grew that fast.

**1c. LangChain, "How to build a knowledge factory" (Harrison Chase, 21 Nov 2026) [V]** All from [LangChain](https://www.langchain.com/blog/knowledge-factory).
- Definition (paraphrase): the system that collects, curates and maintains a representation of company knowledge to pass to agents.
- Context is what an agent has available during a task. Knowledge is the "reusable understanding we maintain" so it does the task correctly. Knowledge is one form of context, not all of it.
- It extends the software-factory idea: the best people build the system rather than the output.
- Three pieces of knowledge:

| Piece | Question answered | Contents | Where it sat in the example |
|---|---|---|---|
| Skills | How to do the work | Procedures, instructions, scripts | GitHub, standard skills format |
| Domain knowledge | How the business works | Definitions, policies, slow-changing facts | Company wiki (ARR calculation) |
| Data access guidance | Where current information is | Which source, what lives where, how to query | Skills in Context Hub |

- Do not copy a source of truth that is already complete and current (Snowflake, Databricks). Maintain instructions for reaching it.
- Three pieces of factory:
  1. **Flagging.** Working agents get a tool to report missing or wrong knowledge and optionally suggest the correction.
  2. **Curator agent.** Runs in the background on a cadence. Inputs are raw sources (Notion, Slack), agent traces, and flags. Working agents should flag but not own the fix, because letting them edit makes knowledge "unruly and full of contradictions".
  3. **Storage.** Described as in some ways the least important piece: skills in GitHub, a Notion file, OKF in LangSmith Context Hub, or a Neo4j graph. Skills have become the standard for procedural memory; no standard exists yet for semantic memory.
- Worked loop (revenue report): the agent finds a renamed BigQuery column, works around it and flags it; the finance lead corrects formatting in conversation; that night the curator reads the flag and the trace, then updates two skills.
- Adoption advice: start with one recurring workflow, see where agents struggle, close that loop. Do not try to document everything first.
- LangChain says it uses this for its GTM and content-studio agents, keeps one knowledge factory per agent inside LangSmith Engine, and is working with "a few customers".

**1d. LangChain, "Building Persistent Agents" white paper (8 Dec 2026) [V]** All from [LangChain](https://www.langchain.com/blog/building-persistent-agents).

*Four pillars*
- **Goal-oriented:** an outcome and an ongoing responsibility, with a measurable target. Scope matters: Actively moved from one agent per account to one per "motion" (one job across many accounts) so that a single correction carries everywhere.
- **Always-on:** event-driven, highly available, proactive.
- **Improves over time:** memory.
- **Multiplayer and multi-surface:** many users in one session; state lives outside any single interface.

*Three lenses:* designed, observed and governed behaviour.

*Wake-ups*
- Real-world events (GitHub, email, Slack, Salesforce).
- Developer schedules (fixed cadence).
- Agent schedules (the agent books its own runs).
- A heartbeat is a fixed-interval schedule with general instructions to keep progressing. OpenClaw's default is 30 minutes; it reads a checklist and stays quiet if nothing needs attention.
- Self-scheduling is what separates a persistent agent from an ambient one.

*Memory*
- Four learning signals: seed, feedback, outcomes (often delayed), discovery.
- Three scopes: user (private), agent (shared across users), organisation (usually read-only policy).
- Stored as files because models edit them well and humans can audit them.
- The hard part is deciding what to keep and clearing stale or contradictory entries.
- "Dreaming" is a scheduled background run that reads recent traces and updates memory.
- This post does not use the short-term / long-term / trace-memory split. The nearest equivalents are thread state, memory files and traces.

*Stack*

| Layer | Role | Main parts |
|---|---|---|
| Harness (Deep Agents, open source) | Right context at the right time | Summarisation, offloading to filesystem, progressive disclosure of skills and tools, middleware checks, async sub-agents, streaming |
| Runtime (Agent Server) | Keeps the agent reachable and alive | Threads and runs API, cron, priority queues, steering mid-run, durable execution, approval parking, rejoinable streams |
| Environment | Where work happens | Sandboxes per thread from snapshots, connections, filesystem |
| Managed Agents | Bundle of the above | `instructions.md`, `skills/`, `sandbox/`, channels, connections, schedules, Context Hub memory |

- Durable execution: state and pending approvals are saved outside the process; another machine resumes from the last saved step; retries are capped; a run waiting for approval holds no compute.
- Connections are agent-owned (shared service account) or user-owned (credentials of whoever triggered the run).

*Observed (the evaluator function)*
- Traces accept delayed outcomes such as an edited draft or merged PR.
- Offline evals use saved production failures. Online evaluators score live traces. Both must judge the path, not just the final answer, because memory changes can alter behaviour with no code change.
- Engine groups failures, proposes fixes, creates regression cases and opens PRs (vendor claim: helped analyse over 120 million traces).

*Governed: five questions*
1. Which agents exist? Registry with permanent ID, named owner, separate environments.
2. For whom do they act? Requests use the overlap of user and agent rights; unattended work uses a service identity.
3. What may they do? LLM gateway (models, redaction, spend caps), tool gateway (block or require approval), sandbox egress allowlist.
4. How are they stopped? Key revocation, block rules, kill switch, rate limits as circuit breakers.
5. What did they do? Audit trail naming agent, principal and policy applied.
- Agents never hold raw credentials; a proxy injects them on outbound requests.

### Inferences
- The two LangChain posts form one system. Persistent agents emit flags and traces; the curator turns them into versioned knowledge; agents load it by progressive disclosure. "Dreaming" is per-agent or per-user curation, and the curator agent is its organisation-wide form.
- The knowledge-factory post has **no evaluator, approval gate, provenance, permission model, conflict policy or metrics** for knowledge changes. Evals appear only in the persistent-agent post and target agent behaviour. This is the clearest gap for an offering: an evaluator that tests proposed knowledge changes, plus business-owner approval, before release.
- OpenAI's "equip agents" step and LangChain's skills plus domain knowledge plus access guidance describe the same work. That gives a services entry point (process capture and knowledge onboarding) before any platform sale.
- Output tokens per user measure intensity of use, not business value. OpenAI sells tokens, so the "gap" is an adoption measure.

### Gaps
- No source gives a controlled before-and-after measure of a knowledge factory's effect on task success.
- OpenAI gives no external adoption figure for persistent agents.

## 2. Do some organisations really have more agents than humans?

### Takeaway
One well-documented case: Anthropic, about 8 to 1, counting concurrently running instances. McKinsey reported agents approaching, not exceeding, headcount. Broader claims are mostly forecasts, and counts are not comparable because "agent" has no shared definition.

### Cited Findings
- **Anthropic [V]:** about 43,000 concurrent agents against about 5,300 employees, October 2026 ([Anthropic](https://www.anthropic.com/institute/scaling-agents), 15 Dec 2026). An October release put the ratio at 6 to 1 in August and said agent hours had exceeded staff hours since March; commentary noted that agent-hour definitions were not disclosed then ([Brocker](https://www.brocker.org/anthropic-agents-outnumber-employees-hiring-shifts), 17 Oct 2026 [S]). The December report does define them: elapsed session time, leaving out idle time after 30 minutes.
- **McKinsey [V, S]:** reports from January 2026 put the firm at about 40,000 people with 20,000 to 25,000 agents, up from about 3,000 agents 18 months earlier. The CEO wanted every employee paired with at least one agent within about 18 months ([Fortune](https://fortune.com/2026/01/14/how-to-get-hired-at-mckinsey-ai-tools-liberal-arts-creativity/), 14 Jan 2026, seen in search extracts). Another report cites about 12,000 agents ([Futurism](https://futurism.com/mckinsey-terrified-ai-do-its-job), extract). Rivals reportedly dispute agent count as a success measure ([Business Insider via AOL](https://www.aol.com/articles/mckinsey-says-25-000-ai-103101074.html), extract; page not readable).
- **Gartner forecast [A]:** the average global Fortune 500 enterprise will have over 150,000 agents by 2028, up from fewer than 15 in 2025 ([Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-04-28-gartner-identifies-six-steps-to-manage-artificial-intelligence-agent-sprawl), 28 Apr 2026, extract). Computerworld describes it as a rough estimate from several surveys and Gartner data, and gives no formal definition of an agent ([Computerworld](https://computerworld.com/article/4165686/gartner-sees-untamed-growth-in-agentic-ai.html), 30 Apr 2026).
- **Counter-evidence on autonomy [I]:** 68% of deployed agents in a 2025 study ran 10 steps or fewer before human intervention ([Pan et al.](https://arxiv.org/html/2512.04123v3)).

### Inferences
- Three different things are being counted:

| Count | Example | What it shows |
|---|---|---|
| Concurrent running instances | Anthropic 43,000 | Compute intensity and parallelism |
| Built or registered agents | McKinsey 20,000 to 25,000 | Breadth of creation, not use |
| Forecast in-use agents | Gartner 150,000 | Scenario only |

- Anthropic is credible on measurement, since it states platform, month and method. It is weak as a benchmark: an AI lab using its own models, with compute most firms lack, on mostly software and research work.
- Safe wording for a client deck: "At least one AI lab reports running about eight agents per employee; typical enterprises are far earlier."
- For an offering, better metrics than agent count are outcomes per workflow, cost per completed task, and the share of agents with an owner and an identity.

### Gaps
- No independently audited agent-to-human ratio was found for any organisation, and no verified non-AI-lab company above 1 to 1.

## 3. What are the recognised architecture patterns for persistent agents?

### Takeaway
Vendors have converged on separating agent loop, durable state and execution sandbox, with identity and policy enforced outside the agent. Independent evidence says production systems remain simpler and more constrained than this picture suggests.

### Cited Findings
- **Brain / hands / session split [V]:** Anthropic separates an append-only session log, a stateless harness and disposable sandboxes. A crashed harness resumes from the last logged event. Credentials stay in a vault behind a proxy. It reports p50 time-to-first-token down about 60% and p95 down over 90% ([Anthropic Engineering](https://www.anthropic.com/engineering/managed-agents), 8 Apr 2026). LangChain says Ramp's Laminar, OpenAI's persistent agents and Deep Agents follow the same boundary ([LangChain](https://www.langchain.com/blog/building-persistent-agents), 8 Dec 2026).
- **OpenAI Dots [V, S]:** launched around 29 September 2026. Personal dots act for a user. Specialist dots have their own identity, credentials and connections to systems of record. Coverage disagrees on plan availability, so treat enterprise status as unsettled ([VentureBeat](https://venturebeat.com/technology/openai-launches-dots-always-on-ai-agent-coworkers-and-chatgpt-space-where-they-can-collaborate-with-human-teams); [Campus Technology](https://campustechnology.com/articles/2026/10/07/openai-introduces-dots-ai-agents-that-continue-working-between-user-conversations.aspx), 7 Oct 2026; extracts only).
- **What production looks like [I]:** 306 practitioners surveyed (analysis filtered to 86 deployed or pilot systems) and 20 case studies, April to November 2025. 80% of cases use predefined structured workflows. 74% rely on human-in-the-loop evaluation. 52% use an LLM judge. 85% of cases built custom implementations. 75% of cases work without formal benchmark sets. Reliability is the top challenge. Limits: Americas-heavy, network sampling, voluntary participation, data now over a year old ([Pan et al.](https://arxiv.org/html/2512.04123v3)).
- **Multi-agent is task-dependent [I, Google and MIT authors]:** over 180 configurations, coordination gave +81% on a parallelisable finance task and -70% on a sequential planning task. Independent agents amplified errors 17.2x; centralised coordination held that to 4.4x ([Google Research](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/); [arXiv 2512.08296](https://arxiv.org/abs/2512.08296), Dec 2025, revised Apr 2026; extracts, check v3 before citing).

**Pattern catalogue** (vendor descriptions from [LangChain](https://www.langchain.com/blog/building-persistent-agents) unless noted)

| Pattern | Problem solved | Design point |
|---|---|---|
| Durable execution and checkpoints | Crashes, redeploys, days-long waits | State outside the process; capped retries |
| Append-only session log | Recovery and audit | Session is not the context window ([Anthropic](https://www.anthropic.com/engineering/managed-agents)) |
| Event triggers, cron, heartbeat, self-schedule | Work without prompts | Bound frequency and spend |
| Orchestrator plus background workers | Stay reachable while working | Central validation limits error spread |
| Context compaction and offloading | Finite context window | Files on demand |
| Progressive disclosure | Too many tools and skills | Name and description first, full text on match |
| Scoped memory with dreaming | Learning without pollution | User, agent and organisation scopes |
| Human approval as durable pause | Risky actions | Park without compute; name a reviewer for unattended runs |
| Dual identity | Who is accountable | User rights overlap, or service identity |
| Gateways and egress control | Prompt rules are soft | Deterministic enforcement outside the agent |
| Trace, evaluate, improve | Silent drift | Path-level evals, delayed outcomes |

### Inferences
- Agent runtime is becoming a commodity supplied by model labs and framework vendors. A consultancy offering should integrate one and differentiate on knowledge, evaluation and governance across runtimes.
- Use the lowest autonomy that works: deterministic workflow, then single agent, then orchestrated team only where work divides cleanly.
- λ is a useful sizing tool. At λ = 0.5, four times the agents gives twice the speed; at 0.9 it gives about 3.5 times.

### Gaps
- No independent comparison of durable-execution platforms for agents was sought or found. The second half of the Pan et al. paper was not read.

## 4. What fails at scale?

### Takeaway
Adoption is rising faster than financial return. The recurring blockers are cost visibility, governance, reliability and workflow fit. The most quoted failure number (95%) is not safe to use.

### Cited Findings

**Adoption against value**
- McKinsey State of AI 2026 [A, S]: 40% of organisations with over $1bn revenue are scaling agents, up from 27%; smaller ones are flat at 22%. 37% attribute any EBIT impact to AI, about unchanged. High performers (at least 5% of EBIT from AI) are flat at about 6%. About 20% have limited AI use because of operating cost ([diginomica](https://diginomica.com/were-road-roi-mckinseys-verdict-ai-2026), 4 Nov 2026). The sample was 1,719 participants, 4 May to 8 June 2026 ([McKinsey](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai), extract).
- Weaknesses: self-reported perceptions, respondents estimate EBIT effect, and McKinsey sells AI transformation.

**Cancellation forecast**
- Gartner predicts over 40% of agentic AI projects will be cancelled by end 2027, citing cost, unclear value and weak risk controls. It estimated only about 130 of thousands of "agentic" vendors were genuine ([Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), 25 Jun 2025). This is a forecast. The accompanying January 2025 poll covered 3,412 webinar attendees, a self-selected group.

**The MIT NANDA 95% claim (2025): treat as unreliable**
- The survey funnel was about 60% investigated custom enterprise AI tools, 20% piloted and 5% reached production. About a quarter of those who piloted therefore succeeded, rather than 95% of pilots failing ([80,000 Hours](https://80000hours.org/?p=96143), Feb to Apr 2026).
- The same critique says the paper shows 52 interviews and 153 survey responses (press reported 150 and 350), success meant "marked and sustained" impact within six months with neither term defined, the paper was not peer reviewed, and the authors build or sell agent technology without disclosing the conflict.
- [HPCwire](https://www.hpcwire.com/bigdatawire/2025/09/04/mit-report-flags-95-genai-failure-rate-but-critics-say-it-oversimplifies/) (4 Sep 2025, extract) also says the calculation was barely explained.

**Cost**
- Capgemini Research Institute [A]: 500 executives at firms over $1bn, September 2026. Nearly three in five spent significantly more on AI than expected; those affected ran 24% over on average; 21% overshot by more than 30%. Six in ten lack an enterprise-wide cost view. Human oversight and rework are the least measured costs. Only 45% of AI spend could be linked to verified value even where tracking exists ([IDM](https://idm.net.au/article/0015877-agents-are-pushing-ai-token-bills-higher-capgemini), 20 Nov 2026; primary at [Capgemini](https://www.capgemini.com/insights/research-library/ai-economics/), not opened).
- The same report, citing OpenRouter, says agentic token use grew 14x in six months against 2.8x for human use. That is one routing platform, not the whole market.

**Sprawl and governance**
- Only 13% of organisations believe they have the right agent governance ([Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-04-28-gartner-identifies-six-steps-to-manage-artificial-intelligence-agent-sprawl), 28 Apr 2026, extract).
- Steps reported from Gartner's six include agent policies, a central inventory, identity and lifecycle, information governance, and behaviour monitoring. Information governance means keeping data current, permissioned and archived. Gartner warns that blocking agents is not a lasting answer ([tech.co](https://tech.co/news/gartner-steps-governing-ai-agents) and the Gartner release, extracts; full list not verified).

**Quality and coordination**
- Runaway bureaucracy, overcaution, lower code durability and unreadable output volume, even at an advanced adopter ([Anthropic](https://www.anthropic.com/institute/scaling-agents), 15 Dec 2026).
- Agents often fail while returning a clean response: looping on a broken tool, ignoring a preference or giving up midway ([LangChain](https://www.langchain.com/blog/building-persistent-agents), 8 Dec 2026 [V]).

### Inferences
- Failures mapped to the block that addresses each:

| Failure | Block needed |
|---|---|
| Unclear value | Workflow selection, outcome metric, baseline |
| Cost overrun | Model gateway, budgets, cost per completed task |
| Sprawl | Registry, owner, lifecycle, retirement |
| Wrong or stale answers | Curator, provenance, freshness checks |
| Silent drift | Trace store, evaluator, regression sets |
| Excess access | Identity, permission-aware retrieval, tool gateway |
| Review overload | Risk-tiered approval, automated checking |

- Human review is both the main quality method (74% in Pan et al.) and the scaling bottleneck (Anthropic's 10 workweeks). Evaluator capacity should be designed in as a first-class component.

### Gaps
- No robust, peer-reviewed failure rate for enterprise agent projects in 2026 was found. Widely repeated figures such as "73%" and "91% over budget" had unclear methods and were left out.

## 5. What is a "company brain"?

### Takeaway
It is a 2026 market label, mainly popularised by Y Combinator, for a maintained and permissioned layer of company knowledge that agents can act on. It describes an outcome, not a technology. Enterprise search and knowledge graphs are possible components.

### Cited Findings
- **Origin [S]:** YC's Summer 2026 Request for Startups, published late April 2026 and written by Tom Blomfield, asked for a system that gathers scattered knowledge, structures it, keeps it current and makes it usable by AI. Secondary sources call the output an "executable skills file". The term predates 2026 but became a category then ([Growy](https://growy.app/blog/company-brain/y-combinator-company-brain), Nov 2026 [V]; [The VC Corner](https://www.thevccorner.com/p/yc-summer-2026-requests-for-startups-ideas), extract).
- **Interest is small:** US searches rose from about 10 a month in January 2026 to about 590 by June ([Growy](https://growy.app/blog/company-brain/y-combinator-company-brain) [V]).
- **Six approaches sold under the label** ([RevOS](https://www.revos.ai/blog/company-brain), 13 Oct 2026 [V; sells the sixth]):

| Approach | Examples named | Strength | Limit |
|---|---|---|---|
| Enterprise search | Glean, Microsoft 365 Copilot search | Fast; inherits permissions | Finds documents, does not define terms or metrics |
| AI wiki | Notion AI, Confluence with Rovo, Slite | Human-readable | Only as current as its pages |
| DIY RAG | Vector databases | Full control | High effort |
| Knowledge graph with ontology | Palantir Foundry, graph databases | Entities, relationships, rules | Costly to maintain |
| AI memory layer | Sentra, Supermemory, cognee | Learns from agent work | Harder to audit |
| Semantic layer plus MCP | dbt, Cube, RevOS | Governed metrics | Covers numbers, not documents |

- **Startups:** Hyperspell (YC F25) and Almanac (YC S26); Supermemory open-sourced its Company Brain under Apache 2.0 ([Growy](https://growy.app/blog/company-brain/y-combinator-company-brain) [V]).
- **Ontology-led version:** Helix describes sources, a model of types, links and rules, identity resolution with provenance, and access through MCP with a sync loop. An agent drafts the ontology; a person reviews every link and promotes it as a version ([Helix](https://www.helix-db.com/content/foundry/company-brain-for-ai-agents-how-to-build-one-2026), undated [V]).
- **Incumbents:** Glean describes its Enterprise Graph as a continuously updated model of people, teams, content and activity ([Business Wire](https://www.businesswire.com/news/home/20250925784461/en), 25 Sep 2025, extract [V]). Forbes ran an "enterprise brain" piece naming Microsoft, Glean and UnifyApps ([Forbes](https://www.forbes.com/sites/sandycarter/2026/08/11/enterprise-brain-replaces-ai-agents-and-loops-as-microsoft-and-glean-race/), 11 Aug 2026, title and extract only).

### Inferences
- Working distinctions for the report:
  - **Enterprise search** finds content for a person to interpret.
  - **Knowledge graph** stores typed entities, relationships and constraints.
  - **Context graph** (covered by other researchers) adds how decisions and actions happened.
  - **Company brain** is the product promise: one maintained layer agents can query and act on.
  - **Knowledge factory** is the operating process that keeps that layer correct.
- In short, the brain is the asset and the factory is the production line. Selling the factory is more defensible for a consultancy because it works over whichever store the client already owns.

### Gaps
- No independent evaluation of company-brain products was found; nearly all sources sell one. Microsoft's equivalent was not verified.

## 6. How do context engineering, skills and knowledge bases connect?

### Takeaway
Knowledge bases hold what is true, skills hold how to act, and context engineering decides what enters the model's limited window for a given step. Curation and evaluation keep the first two reliable, and the best available evidence favours human-curated skills.

### Cited Findings
- Knowledge becomes context only when selected for a task ([LangChain](https://www.langchain.com/blog/knowledge-factory), 21 Nov 2026 [V]).
- Context engineering means choosing a small set of high-signal tokens because recall degrades as the window fills. Techniques are just-in-time retrieval, compaction, notes outside the window and sub-agents with clean windows ([Anthropic](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents), extracts [V]).
- Skills implement this through progressive disclosure: name and description at startup, full workflow on a match ([LangChain](https://www.langchain.com/blog/building-persistent-agents), 8 Dec 2026 [V]).
- **SkillsBench [I]:** curated skills raised average pass rate by 16.2 percentage points. Self-generated skills gave no average benefit. 16 of 84 tasks got worse with curated skills ([arXiv 2602.12670](https://arxiv.org/abs/2602.12670), Feb 2026, extracts; task counts and the gain vary slightly by version, 16.4 points in the [NeurIPS 2026 listing](https://neurips.cc/virtual/2026/poster/139353)).
- Skills are used regularly by 42% of employees at frontier firms, three times the typical rate ([OpenAI](https://openai.com/index/enterprise-ai-in-2027/), 15 Dec 2026 [V]).

### Inferences
- Flow: raw sources and systems of record → curated knowledge (domain facts, skills, access guidance) → context assembly by task, user and permission → agent run → traces, flags and outcomes → curator proposes → evaluator tests → owner approves → new version released.
- SkillsBench cuts against a fully autonomous curator. LangChain's curator drafts from traces and corrections, which is richer than a model writing a skill unaided, so the result does not refute it. It does justify testing each skill change against a no-skill baseline and keeping humans on high-impact changes.
- Suggested demand-side and agent-layer building blocks: workflow and outcome selection; agent registry and identity; runtime (buy); context assembly; skill library; flag tool; curator; evaluator and regression sets; approval workbench; trace and outcome store; model and tool gateways; cost tracking.

### Gaps
- No public study was found comparing files and skills, a vector store and a graph as the storage behind the same knowledge factory. That comparison is a strong R&D candidate.
