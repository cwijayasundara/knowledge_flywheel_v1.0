# Uber's agentic engineering, and the generic skills / tool gateway / evaluation / governance layer (as of 18 Dec 2026)

**Reading status.** All five Uber posts were fetched and read in full as raw page text (body text only; the numbers embedded in figure images were not read, except where a summariser surfaced alt text, which is flagged). Every Uber number is **self-reported and not independently verified**. Stripe/AWS, Ramp, LinkedIn, Shopify and Anthropic figures are also self-reported, and most come from companies with something to sell. Items under "Inferences" are this researcher's synthesis, not sourced claims.

**Recurring short links**
- [U-Factory] = Uber, "Running a Software Factory Efficiently at Uber Scale", 27 Aug 2026, https://www.uber.com/us/en/blog/efficient-software-factory/
- [U-Gateway] = Uber, "Designing MCP Gateway", 1 Oct 2026, https://www.uber.com/gb/en/blog/designing-mcp-gateway/
- [U-Skills] = Uber, "How Uber Evals 1 Million Agent Skill Invocations a Month", 23 Nov 2026, https://www.uber.com/gb/en/blog/optimizing-ubers-agent-skills/
- [U-Vibe] = Uber, "From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps", 10 Dec 2026, https://www.uber.com/gb/en/blog/ai-vibe-coding/
- [U-Bench] = Uber, "Uber SWE Benchmark", 16 Dec 2026, https://www.uber.com/gb/en/blog/uber-swe-benchmark/

## 1. Uber: what each post says and what generalises beyond software engineering

### Takeaway
Uber has published, in effect, a reference architecture: context graph + skills marketplace + tool gateway + managed-agent runtime + own-work benchmarks + cost-per-outcome telemetry + human-confirmed destructive actions. Almost none of it is specific to code. Only the verification oracle (build and tests) is, and that is the part a business-operations platform must replace.

### Cited Findings

**A. Software factory (efficiency and cost)**
- Problem: usage grew faster than spend could be allowed to. Weekly active users across engineers and non-engineers grew 7x and weekly agentic requests 9.4x from February to August 2026, while total spend "relatively stabilized since April". More than 70% of PRs are attributed to local or cloud agents; 3,600+ skills; 30K+ skill executions a day — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- A growing share of sessions is started by managed agents, not humans: code review, CI self-healing, alert triage, bug debugging, maintenance, with human review or escalation — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- With one model held constant (Feb to Jul): cost per 1,000 requests is down almost 34% from peak; cost per session is down 52% from its June peak (session data starts only at end of May) — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- Four layers of agent usage, each with its own unit of cost: (1) specialised agents, priced per merged PR / review / readout / alert / cleanup; (2) a general agent (Cortana), per query; (3) sessions with skills, per session; (4) raw sessions. More specialised layers give more control of cost, quality and model choice — [U-Bench, Table 1](https://www.uber.com/gb/en/blog/uber-swe-benchmark/), [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- Cost is decomposed into six multiplying terms, ending in tokens per request and price per token. The first two (adoption, engagement) should grow; the three middle ones are the optimisation target; the vendor sets the last — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- Five measurement layers: portfolio; unit economics per tool; model economics; driver decomposition (no unexplained residual); and managed-agent outcomes (cost per outcome + quality signal such as revert rate, F1 or MTTR + volume) — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- Model selection recipe, identical for every managed agent: build a benchmark from the agent's real work; run it on a harness that serves any model behind one interface; move to the Pareto-optimal one; keep moving — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- Defaults that cut cost: compaction at 400K tokens even on 1M-context models; medium reasoning effort; cheaper default model for subagents (called the most impactful default); 1-hour prompt-cache TTL for interactive threads, 5 minutes for subagents — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- **AI Context Graph**: 24M nodes, 80M edges, 86 node types, 117 edge types, from 30+ internal systems (services, teams, incidents, PRs, design docs, deployments, datasets, historical table-usage queries), queryable by any agent in natural language. Uber calls richer upfront information "the single most powerful lever" to cut search overhead — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- One paired example (an anecdote, not a benchmark): the grounded agent found the table used by 50+ analysts and answered in 38 seconds; the ungrounded one spent 20 minutes, spawned 2 subagents, hit 3 errors and wrongly concluded the data could not be queried — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- Spend governance by nudges rather than hard caps: live cost counter, one shared tier across interactive harnesses, separate tiers for managed agents, Slack alerts at 50/80/100% of expected spend, manager sign-off for a tier upgrade. A session analyser flags 16 anti-patterns, each with a cost and a fix — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)

**B. MCP Gateway**
- Problem: teams built their own integrations, producing fragmentation, duplicated infrastructure, poor discoverability and tight coupling. Scale: 800+ MCP servers and 5,000+ tools — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)
- Discrepancy: the earlier August post says the gateway covers "more than 1,000 MCP servers" including third-party SaaS. The counting basis is not reconciled — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/) vs [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)
- Control plane = MCP Registry (single source of truth for discovery, ownership, enablement). Data plane = Proxy Gateway, translating MCP to HTTP, gRPC or TChannel with no change to the downstream services — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)
- AutoCrawler (Cadence workflow on a cron) scans the IDL registry for new services, APIs and schema changes; parses Protobuf/Thrift; uses an LLM to write agent-friendly tool descriptions; translates schemas; and registers tools **disabled by default**. Native MCP servers are found by heartbeat and then `listTools` — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)
- Design principle: "discovery doesn't imply exposure". The owning team must review and enable each tool. Every description change creates a config diff that owners approve, with rollback — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)
- Security: tool-level authorisation through charter policies (server level, optional tool overrides) applied to the detected caller, which may be a human, a service or an agent; default redaction of PII and sensitive data in responses; user token relayed for third-party SaaS, then exchanged for a third-party token by a separate service — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)
- Context-bloat controls: **Omni MCP** (four meta-tools: `discover_server`, `discover_tools`, `get_tool_schema`, `invoke_tool`); **response projection** (the model names the field paths it needs and the gateway trims the rest); **Code Mode** via the `aifx mcp list/search/call` CLI, now the company default for coding agents — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)
- Numbers: 100+ preloaded tools cost about 50K–70K tokens before any work. Code mode cut tokens 55–71% on small SQL queries, and from 1,431,594 to 900 on a 50-row wide-table query. One vendor workspace suite alone carries 49 tools and ~22K schema tokens — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- No latency, reliability or incident figures are published — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)

**C. Skills** (detail in section 2)
- 1 skill (Oct 2025) to 5,000+ in a year; 1M+ invocations in one month; thousands of authors; users include account managers answering merchant support questions and teams retrieving metrics — [U-Skills](https://www.uber.com/gb/en/blog/optimizing-ubers-agent-skills/)

**D. Vibe (employee-built apps and workflows) — the most relevant post for business operations**
- 30,000+ apps built; more than half of the builders work outside Engineering. Examples: a supply team's 180-day device-shortage forecast; a partner-integration certification flow that replaced a manual ticket queue, with the owner estimating ~100 hours a month saved; a product organisation's annual planning flow — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- "Thousands of weeks" saved is based on owner surveys, so treat it as weak evidence — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- Architecture: one MCP server (web server, MCP router, skill host, test harness, observability, access control) plus a set of skills. Any agent that loads skills and calls MCP can build. The 66 tools no longer confuse agents, and the skills have got smaller as models improved — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- **Identity**: an app "holds no credential for company data". Each call goes through the gateway as the person using the app; the source system applies its own permissions; calls with no verified person are refused. Uber explicitly did not want "a second set of permissions for AI" — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- **Confirmed actions**: for delete or transfer, the agent's tool only records a request. Vibe messages the person with Confirm/Cancel, and the action runs only if confirmed within 30 minutes — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- **Graduation path**: private by default; 11 staging slots with test data; every publish can be restored; important apps graduate to release-only-from-main — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- **Second-agent QA**: a support bot answers, and a second agent re-checks past answers for resolution and tool failures, then improves the first with evals — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- Agent-run migrations: 15,000 apps moved in one day; 25M+ rows and 100 GB of data in two weeks; possible because agents could run and verify every app end to end — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)

**E. Uber SWE Benchmark** (detail in section 4)
- 1,075 tasks from merged, human-reviewed PRs in 3 monorepos; 19 models from 5 vendors. On go-code, 11 models share the top rank while internal cost per task varies by more than 5x — [U-Bench](https://www.uber.com/gb/en/blog/uber-swe-benchmark/)

### Inferences: what generalises

| Uber component | Generic knowledge-factory block | What changes outside software |
|---|---|---|
| AI Context Graph | Context graph / knowledge layer with a natural-language query service | Sources become CRM, ERP, contracts, tickets, policies |
| AutoCrawler over the IDL registry | Source and API crawler that proposes tools (and concepts) **disabled until an owner approves** | Same propose/approve pattern fits ontology candidates shown to business users |
| MCP Registry + Proxy Gateway | Tool registry + policy-enforcing gateway | More SaaS, fewer clean IDLs; on-behalf-of token exchange matters more |
| Skills marketplace, 3 tiers | Business-capability catalogue: domain → core → always-on | Reviewers are process owners |
| Skill Workshop (spec → compile → test) | Skill compiler fed by spec **and** ontology | Adds concept bindings |
| Papercuts | Agent-filed knowledge and tool defects, routed to the owner | Add "missing, conflicting or stale fact" as a defect type |
| UberBench | Benchmark replayed from completed business cases | No compiler oracle: use final system state, policy checks and expert labels |
| Cost per merged PR / alert | Cost per resolved case, invoice, review | Pair with rework or overturn rate |
| Vibe confirm-by-DM | Out-of-band approval service for irreversible actions | Add segregation of duties and value limits |

- The most transferable single idea: **machine proposes, named owner enables, everything is versioned and reversible**. It appears in tools (disabled by default), skills (peer approval and CI), apps (staging and graduation) and papercuts (people at two steps).

### Gaps
- Uber does not say how the AI Context Graph is built, modelled (RDF or LPG), refreshed or evaluated, nor how identity resolution works. No accuracy figure is given for it beyond one anecdote.
- No controlled productivity or quality outcome for the factory as a whole.

## 2. Agent Skills: standard, lifecycle, cost, sprawl

### Takeaway
SKILL.md is now a portable cross-vendor packaging format, and MCP gained a final Skills extension in September 2026. The format standardises almost nothing about ownership, versioning, freshness or evaluation, so those are the platform's job. Evidence is strong that curated skills help, and equally strong that they rot quickly and that selection degrades with library size.

### Cited Findings

**The standard**
- A skill is a directory with a required `SKILL.md` plus optional `scripts/`, `references/`, `assets/`. Required frontmatter: `name` (≤64 characters, must match the directory) and `description` (≤1,024 characters). Optional: `license`, `compatibility`, `metadata` (free string map), and experimental `allowed-tools` — [Agent Skills spec, accessed 18 Dec 2026](https://agentskills.io/specification)
- Progressive disclosure: metadata ~100 tokens, always loaded; body recommended <5,000 tokens and <500 lines, loaded on activation; resources on demand. Version appears only as an example inside `metadata`; there are no fields for owner, dependencies, expiry or evaluation — [Agent Skills spec](https://agentskills.io/specification)
- **MCP Skills extension (SEP-2640)** has status Final. It serves skills as MCP resources, normally under `skill://<path>/SKILL.md`; servers must implement `skills/list`; each listed file carries a SHA-256 digest and size unless the skill is marked `"dynamic"`; a skill's identity is server + URI, not its name — [SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension.md). Working-group material dates the merge to 13 Sep 2026 (read via search result only) — [charter](https://modelcontextprotocol.io/community/skills-over-mcp/charter)
- Adoption caveat: the approach depends on clients implementing MCP Resources, which many did not at the time of writing (search extract) — [AAIF blog](https://aaif.io/blog/skills-over-mcp)

**Lifecycle at Uber** — all from [U-Skills, 23 Nov 2026](https://www.uber.com/gb/en/blog/optimizing-ubers-agent-skills/)
- One Git repository as marketplace: Git supplies owner, review and history. Tiers: *domain* (one peer approval + CI), *core* (platform team reviews every change), *always-on* (~100 skills). Graduation requires evals plus quality and usefulness checks.
- Six merged configuration layers (company → team → repository → directory → user → local). Later layers add plugins and never remove them.
- **Spec first**: `spec.md` holds the goal, outputs, required/forbidden tool actions, and target agents and models. Skill Workshop compiles `SKILL.md` and its test prompts from the spec, and recompiles when a model or harness changes.
- Linter: numbered single-objective steps, concrete commands with a check after each, and an error-recovery table.
- Telemetry via OpenTelemetry hooks: skill, version, and whether the agent or user triggered it; no prompt text or file contents. Twelve measures per skill, including retention, cost, latency and errors.
- Eval mix: ~5% golden cases with tool mocks, ~80% real prompts graded on trajectory, ~15% author-judged. Uber finds suites passing 70–90% can be more informative than 100%.
- **Ablation**: replay real prompts with and without the skill under a blind judge. For the warehouse-query skill, sessions without it made 13% more tool calls, had 6x the tool errors and took 31% longer; with-skill answers won 87% of comparisons.
- Biggest wins came from skills that provide something the agent "couldn't easily find or understand", such as internal documents or warehouse queries.
- Cost levers: move fixed steps into scripts; run the skill in a cheaper-model worker returning a bounded summary (a tracing skill fell 46% in cost; a deployment skill did not improve); run the script at load time (search skill −32%); move polling out of the main session.
- Papercuts: thousands filed in three months, hundreds fixed. Loop: group → triage → root cause → fix → evaluate → approve → measure. Skills retire when a better model makes them unnecessary.
- Plugins and skills may not bundle `.mcp.json` files, so nobody can bypass the gateway.
- Stated open problem: evaluating workflows that run rarely, matter a lot and are hard to judge. **This describes much of business operations.**

**Independent and peer evidence**
- SkillsBench (arXiv v4, 14 Jun 2026): 87 tasks, 8 domains, 18 model-harness configurations. Curated skills lifted the average pass rate from 33.9% to 50.5%. Focused skills with at most three modules beat exhaustive bundles — [arXiv 2602.12670](https://arxiv.org/abs/2602.12670). The February v1 (86 tasks, 11 domains) reported that *self-generated* skills gave negligible or negative benefit, about −1.3 points — [v1](https://arxiv.org/html/2602.12670v1) (search extract)
- Realistic retrieval hurts: with Claude Opus 4.6, the pass rate was 51.2% when curated skills were supplied, 40.1% when they had to be found among 34,198 skills, and 38.4% without curated skills in the pool, against a 35.4% no-skill baseline. Query-specific refinement recovered to 48.2% — [arXiv 2604.04323, 6 Apr 2026](https://arxiv.org/html/2604.04323v1)
- Selection accuracy against library size, one sweep cited in a survey: ~96–98% at 16–32 skills, 92% at 64, 78% at 128, 64% at 256; hierarchical routing is the suggested mitigation — [arXiv 2607.10113, Jul 2026](https://arxiv.org/pdf/2607.10113) (secondary report of the "Single-Agent-Skills" paper)
- **Staleness is the sharpest datum.** Anthropic's data team saw offline accuracy drift from ~95% at launch to ~65% over a month. The fix was putting skills in the same repository as the data models, with a code-review hook that flags model changes not touching a skill. About 90% of data-model PRs now include a skill change — [Anthropic, 3 Jun 2026](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude) (vendor, self-reported)
- The same team: accuracy never exceeded 21% without skills and is consistently above 95% with them, on its own evals; 95% of business analytics queries are automated — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude) (vendor, self-reported)
- LinkedIn's CAPT has the same two-layer shape: meta-tools that find and invoke internal tools by tag, plus skills. 500+ community-authored skills; non-engineers use it; claimed 70% faster issue triage — [QCon AI Boston abstract, 1 Jun 2026](https://boston.qcon.ai/presentation/boston2026/context-engineering-linkedin-how-we-built-organizational-context-layer-ai) (self-reported)

### Inferences
- "Auto-generate thousands of skills from documents" is contradicted by the evidence. Generation is fine for *drafts*; value comes from curation, ablation and an owner.
- Keep the visible set small (roughly under 64 candidates per agent), scoped by persona and domain, with search or hierarchical routing for the rest. The exact threshold rests on thin evidence and will move with models.
- Sprawl controls: an ablation gate for promotion; automatic demotion on low retention or no measured lift; duplicate detection by shared concepts and tools; expiry dates.

### Gaps
- No public data found on the share of Uber's 5,000+ skills that are actively used, duplicated or retired.
- Evidence on skills in non-technical business processes is sparse; most benchmarks are coding or data work.

## 3. Representing business knowledge: skill vs ontology vs graph vs tool vs policy, and making staleness visible

### Takeaway
Use the declarative/procedural split: the ontology and graph hold what is true, the skill holds how to do the work, the tool performs the effect, and the policy engine decides whether it is allowed. Skills should *reference* concepts by stable, versioned identifier and never restate definitions. That reference is what lets a concept change mark a skill stale.

### Cited Findings
- Anthropic's formulation: sources of truth are the agent's *declarative* knowledge (what a metric means); a skill is its *procedural* knowledge (which sources, in what order, what finished work looks like) — [Anthropic, 3 Jun 2026](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)
- Its working pattern is a **pair**: a thin *knowledge skill* that routes to the semantic layer first and then ~30 reference files per domain, and a *runbook skill* encoding a senior analyst's process, ending in adversarial review — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)
- **Negative result 1:** an LLM-generated semantic layer (metric definitions from raw tables and query logs) encoded the very ambiguities it was meant to remove and was net-negative against a smaller human-curated one. Advice: let the model draft documentation, but "have a human own the definition" — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)
- **Negative result 2:** giving the agent raw access to thousands of past queries moved accuracy by less than a point, even though the answer was present ~80% of the time for the questions it got wrong. The bottleneck was structure, not access — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)
- Shopify returns *just-in-time instructions* alongside tool results instead of growing the system prompt ("Death by a Thousand Instructions"). It saw tool boundaries blur at 20–50 tools and the system become hard to reason about beyond 50 — [Shopify Engineering, 26 Aug 2025](https://shopify.engineering/building-production-ready-agentic-systems)
- Contrast: in December 2026 Uber reports that 66 tools no longer confuse current agents — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/). Tool-count thresholds are model-dependent.
- Ramp separates deterministic rules (dollar limits, vendor blocklists, category restrictions) from LLM judgement over the customer's written expense policy, and cites the policy section behind each decision — [Ramp Engineering, undated](https://engineering.ramp.com/post/how-to-build-agents-users-can-trust)
- **Ontology → tools**: a research prototype compiles ontologies into executable tool interfaces over MCP, so constraints are enforced during generation instead of afterwards. Proof of principle in chemistry — [arXiv 2602.03439, 3 Feb 2026](https://arxiv.org/abs/2602.03439)
- **Skills → ontology**: OntoSkills, an open-source project, compiles `SKILL.md` files to OWL/Turtle with SHACL validation, queried by SPARQL through an MCP server — [GitHub](https://github.com/mareasw/ontoskills) (search extract; maturity not assessed). SkillNet proposes a skill ontology with taxonomic, relational and package layers — [arXiv 2603.04448](https://arxiv.org/html/2603.04448v1) (search extract)
- The Agent Skills `metadata` map is the standards-compliant place for custom links, since clients may store properties the spec does not define — [spec](https://agentskills.io/specification)

### Inferences: placement rules

| Put it in… | When | Invoice example | Owner | Changes |
|---|---|---|---|---|
| **Ontology / taxonomy / semantic layer** | Shared meaning, type, constraint or metric used by several processes | "Invoice", "three-way match", `Supplier` isa `Party` | Domain steward | Slowly, versioned |
| **Knowledge / context graph** | Facts about instances, relationships, decisions, provenance, validity time | PO-123 belongs to supplier X; exception approved by Y on date Z | Source system / curator | Continuously |
| **Document index (linked to the graph)** | Long prose needed verbatim or as evidence | The contract PDF and its clauses | Document owner | On new version |
| **Skill** | Procedure and judgement: order, sources, edge cases, definition of done | "Resolve a price mismatch" runbook | Process owner | Often |
| **Tool / API** | Deterministic read, calculation or side effect | `match_invoice`, `post_credit_note` | Service team | By API release |
| **Policy engine** | Anything that must hold *even if the model is wrong or hijacked* | Payments > £10k need two approvers; no self-approval | Risk / control owner | By control process |
| **Eval set** | Proof that the above still work | 60 closed disputes with known outcomes | Process owner + platform | With every defect |

- Tests for placement: *Would two skills need it?* → ontology. *Is it about one customer or case?* → graph. *Can it be computed?* → tool. *Would breaking it be a compliance event?* → policy engine (the skill may mention it, but must not be the enforcement point). *Is it how an expert proceeds?* → skill.

**Generating skills from ontology concepts with visible staleness (proposed design; no public end-to-end implementation found)**
1. **Bind.** `spec.md`/frontmatter metadata lists dependencies, e.g. `kf.concepts: "fin:ThreeWayMatch@3.2 fin:Supplier@2.0"`, `kf.tools: "erp.match_invoice@sha256:…"`, `kf.policies: "AP-07@5"`, `kf.owner`, `kf.review_by`, `kf.eval_suite`. Use ontology IRIs, not prose.
2. **Compile.** Generate the mechanical parts (definitions, allowed values, SHACL-derived input checks, entity/tool routing table) into `references/*.generated.md`. Humans write the judgement steps. This extends Uber's spec-compiles-to-skill pattern to the ontology.
3. **Store the edges in the graph.** `Skill -DEPENDS_ON-> Concept/Tool/Policy`, `Skill -EVALUATED_BY-> Suite`, `Agent -USES-> Skill`. Impact analysis then becomes a graph query.
4. **Detect.** On a concept, tool-schema or policy change, compare the pinned version or digest. Mark `suspect` (non-breaking) or `stale` (breaking), re-run linked evals, open a PR to the owner.
5. **Show.** The gateway or runtime attaches status to the skill listing and the answer footer. Policy decides: warn for read-only use, block for write actions.
6. **Catch silent drift** with signals no version bump reveals: papercuts, correction language in chats, falling eval score, rising overrides.
- The MCP Skills extension's per-file digests give a standard integrity signal for step 4. They detect that *content* changed, not that *meaning* is out of date; the concept binding is still needed.

### Gaps
- No primary source found showing a production ontology-to-`SKILL.md` generator with automatic staleness propagation. This looks like a genuine R&D and differentiation area.
- No controlled comparison found of the same knowledge represented as a skill, as graph context and as tool logic.

## 4. MCP gateway, MCP spec and A2A: current state

### Takeaway
MCP's 2026-07-28 release makes it stateless, header-routable and cacheable, and Enterprise-Managed Authorization is stable, so a central gateway is now a natural fit. A2A 1.0 covers agent-to-agent calls. Discovery, ownership, approval, redaction and per-tool policy remain outside the protocol and are what an offering must supply.

### Cited Findings
- **MCP 2026-07-28 is the current spec revision found.** It removes the initialise handshake and protocol sessions. Each request carries version and capabilities; servers must implement `server/discover`; state moves to explicit handles passed as tool arguments — [MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- Gateway-relevant: required `Mcp-Method` and `Mcp-Name` headers (route, meter and filter without parsing bodies); `ttlMs` and `cacheScope` on list and read results; deterministic tool ordering to improve prompt-cache hits; OpenTelemetry trace-context conventions — [MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- Human input: servers return `input_required` and the client retries with answers (multi-round-trip requests), replacing server-initiated elicitation. Long-running work is the Tasks extension, poll-based — [MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- Deprecated: Roots, Sampling, Logging, HTTP+SSE, and OAuth Dynamic Client Registration (in favour of Client ID Metadata Documents), with a minimum twelve-month window — [MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- **Enterprise-Managed Authorization** became stable on 18 Jun 2026. Admins set access once in the identity provider; the client obtains an identity assertion grant (ID-JAG) and exchanges it for an MCP access token with no per-server consent screen. Okta is the first supported IdP; servers include Asana, Atlassian, Canva, Figma, Linear and Supabase — [MCP blog, 18 Jun 2026](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/)
- **A2A v1.0**: signed agent cards (cryptographic identity), multi-tenancy, multi-protocol support; 150+ supporting organisations; positioned as complementary — MCP connects agents to tools, A2A connects agents to agents across organisational boundaries. "Supporting organisations" is not the same as production use — [Linux Foundation, 9 Apr 2026](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)
- Reference gateway design: see section 1B (registry, auto-generated tools disabled by default, owner approval, per-tool policy by caller type, redaction, tool search, projection, code mode) — [U-Gateway](https://www.uber.com/gb/en/blog/designing-mcp-gateway/)

### Inferences: gateway building blocks
1. Source adapters (OpenAPI, Protobuf, GraphQL, SQL views, SaaS MCP) → **tool compiler** → draft tool with description, schema, risk class and ontology bindings for inputs and outputs.
2. Registry: owner, version and digest, side-effect class, data classification, enablement state, deprecation date.
3. Runtime chain: authenticate caller **and** agent → resolve on-behalf-of user → token exchange → policy check on (user, agent, tool, arguments, purpose) → approval if required → invoke → validate, redact, project → audit event.
4. Effective permission = intersection of the user's rights and the agent's charter. Autonomous runs with no user need their own narrow identity, never a shared service account.
5. Discovery through a few meta-tools or a CLI, ranked by persona and by graph links. Note that code mode moves risk: agents run scripts, so the sandbox and gateway-only egress become the control points.
6. Use A2A only at trust boundaries (other business units, suppliers, vendor agents). Inside one platform a tool call or workflow step is simpler to audit.

### Gaps
- Uber does not publish how it treats an agent acting with no human principal. A December Uber post on workload authentication exists but could not be read (the fetch was blocked), so it may cover this — [Uber, 15 Dec 2026](https://www.uber.com/gb/en/blog/scaling-workload-authentication/)
- No independent survey found of how widely the 2026-07-28 revision is deployed.

## 5. Evaluation: agents, judges, gates, and the knowledge layer itself

### Takeaway
Build benchmarks from your own completed work, use hard gates before any judge, report confidence intervals and cost per task, and feed production corrections back as test cases. The knowledge layer needs its own suite (competency questions, groundedness, freshness, coverage, resolution quality), or agent failures cannot be attributed.

### Cited Findings

**Offline benchmark from own work (UberBench)** — all from [U-Bench, 16 Dec 2026](https://www.uber.com/gb/en/blog/uber-swe-benchmark/)
- Pipeline: select reviewed work → rewrite the instruction as a goal without the method → pin the environment → extract hidden tests → validate that the tests fail without the fix and pass with the gold solution → score.
- Score S = gate pass rate × mean quality of passing patches, with both components reported. Only machine gates can zero a patch. Quality combines a checklist review with an LLM judge that sees the gold answer, and treats "different but valid approach" as full marks.
- 95% bootstrap intervals; differences below ~0.07 should not be read as real; run-to-run flakiness ~3.8%.
- Leak found and fixed: a model read the solution commit in git history.
- Token price and cost per task correlate only 0.73 (Spearman). One model lists at twice another's price yet costs less per task.
- Runtime for one model fell from ~3 days to under 2 hours. Judge-bias limitation is acknowledged (a single Claude judge); a judge panel and per-task rubrics are planned.

**Trace grading, judges, calibration**
- Uber scores trajectory (right sources, tools and recovery steps, regardless of outcome) separately from outcome, and says judges work best with a human-annotated set — [U-Skills](https://www.uber.com/gb/en/blog/optimizing-ubers-agent-skills/)
- Shopify raised a judge's Cohen's kappa from 0.02 to 0.61 against a human-human baseline of 0.69, replaced curated golden sets with sampled production conversations labelled by at least three experts, and replays goals with an LLM merchant simulator. It also warns of reward hacking — [Shopify, 26 Aug 2025](https://shopify.engineering/building-production-ready-agentic-systems)
- Ramp warns against treating user actions as ground truth, because lenient approvals teach the wrong lesson. It uses Approve / Reject / Needs review instead of numeric confidence — [Ramp](https://engineering.ramp.com/post/how-to-build-agents-users-can-trust)

**Regression gates and online signals**
- Anthropic's data team: evals wired into CI; results stored with skill version, git SHA, model and tokens; a domain launches only after clearing ~90% on its slice; ground truth pinned to a snapshot date; diminishing returns past a few dozen evals per topic; one-component ablations in every meaningful skill PR — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)
- Online: share of queries resolved through the governed layer, share of replies containing correction language, and a scheduled agent that turns corrections into a one-line fix PR to the domain owner plus a new eval — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)
- Adversarial review added 6% accuracy on its evals, at 32% more tokens and 72% more latency. Each answer carries a provenance footer (source tier, freshness, owner). Silent, plausible wrong answers remain unsolved — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)

**Knowledge-layer evaluation**
- Competency questions (CQs) executed as SPARQL are used as functional tests of ontologies and graphs, sometimes paired with RAG-based assessment and LLM-judge panels for architecture quality — [arXiv 2604.23090, 2026](https://arxiv.org/html/2604.23090v1) (search extract)
- LLMs can assist CQ verification at about the level of an average user, on a dataset of 1,393 CQs — [arXiv 2507.14552, 2025](https://arxiv.org/abs/2507.14552v1) (search extract). That supports triage, not sign-off.

### Inferences: knowledge-layer scorecard

| Dimension | Test | Gate idea |
|---|---|---|
| Competency | 20–50 CQs per domain, agreed with the business, run as graph queries against a pinned snapshot | Publish the ontology version only if critical CQs pass |
| Structural validity | SHACL / property constraints, orphan and cardinality checks | Block the load |
| Extraction quality | Precision and recall by entity and relation type on a labelled sample | Per-type threshold; below it → review queue |
| Entity resolution | Pairwise precision and recall; false merges weighted more heavily | Very high precision before auto-merge |
| Groundedness | Share of answer claims entailed by the cited node or passage | Release gate for agents |
| Freshness | Source-change-to-graph lag against SLA; share of facts past `valid_to` or `review_by` | Alert; label or block use |
| Coverage | Share of real user questions answerable; unresolved-entity rate | Prioritises the curator backlog |
| Marginal value | Same tasks with and without the graph (Uber-style ablation) | Justifies the investment |

- Attribution order for a failed case: missing fact → wrong fact → retrieval missed → skill misled → tool failed → model error. Log enough in the trace to choose one.
- Business-process equivalent of UberBench: take closed cases, freeze the systems at case-open time, hide the outcome, and score final system state + policy compliance + expert-rated rationale.

### Gaps
- No primary source found with published production targets for graph freshness or coverage. The scorecard above is a proposal.

## 6. Agent governance

### Takeaway
Treat each agent as a governed non-human actor with its own identity, sponsor, scope, budget, expiry and off-switch, and route approvals by reversibility and impact. Two regulatory facts changed in 2026: the EU delayed most high-risk duties to December 2027, and NIST's AI RMF 1.0 now has a draft successor, renamed the **SI RMF 2.0**.

### Cited Findings

**Identity, registry, kill switch**
- Microsoft Entra Agent ID is generally available (page updated 9 Dec 2026): agent identities and blueprints; access packages for both on-behalf-of and autonomous use; sponsors with automatic transfer when a sponsor changes role or leaves; Conditional Access that blocks high-risk agents. Agent registry functions are converging into Microsoft Agent 365 — [Microsoft Learn](https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id) (vendor)
- NIST's NCCoE is setting up a project on agent identity and authorisation after a February 2026 concept paper that drew 600+ responses. The goal is an SP 1800-series practice guide, released iteratively. No final guidance yet — [NCCoE](https://pages.nist.gov/nccoe-ai-identity/index.html)

**Threats: OWASP Top 10 for Agentic Applications 2026** (published 9 Dec 2025 — [OWASP](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/); list taken from a secondary summary — [Cycode](https://cycode.com/blog/owasp-top-10-agentic-applications/))
- ASI01 Agent Goal Hijack; ASI02 Tool Misuse & Exploitation; ASI03 Identity & Privilege Abuse; ASI04 Agentic Supply Chain Vulnerabilities; ASI05 Unexpected Code Execution; **ASI06 Memory & Context Poisoning**; ASI07 Insecure Inter-Agent Communication; ASI08 Cascading Failures; ASI09 Human-Agent Trust Exploitation; ASI10 Rogue Agents.
- Suggested mitigations include validated memory writes, short-lived task-scoped credentials, confirmations that show the raw action, an owner and expiry for each agent, and a *tested* kill switch — [Cycode](https://cycode.com/blog/owasp-top-10-agentic-applications/) (vendor)

**Frameworks and law**
- **NIST**: on 9 Dec 2026 NIST released NIST SP 2400-101 (initial public draft), the "Super Intelligence Risk Management Framework (SI RMF 2.0)". The document says it succeeds AI RMF 1.0 and that the rename follows a 29 Sep 2026 executive order. Voluntary; keeps Govern / Map / Measure / Manage; intended to be backwards compatible with 1.0 mappings; comments close **8 Feb 2027** — [NIST SP 2400-101 ipd](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf)
- Agent content in the draft is thin. One passage advises that agentic systems have clear scope constraints, traceable logging and permission controls such as identity management and least privilege. It also covers a system inventory (Govern 1.6), decommissioning (Govern 1.7) and the ability to disengage or deactivate (Manage 2.4) — [NIST SP 2400-101 ipd](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf)
- **EU AI Act**: the Digital Omnibus was published 24 Jul 2026 and entered into force 27 Jul 2026. Annex III stand-alone high-risk obligations moved from 2 Aug 2026 to **2 Dec 2027**; high-risk AI embedded in regulated products to **2 Aug 2028**. Article 50 transparency duties (e.g. telling people they are dealing with AI) have applied since **2 Aug 2026**; synthetic-content marking for systems already on the market applied from 2 Dec 2026 — [Lewis Silkin, 27 Jul 2026](https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today-102nedo); numbered Regulation (EU) 2026/1744 (search extract) — [Cuatrecasas](https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-ai-has-been-published)
- **ISO/IEC 42001**: the 2023 AI management-system standard remains the certifiable baseline. It was adopted in Europe as EN ISO/IEC 42001:2026 with no technical differences — [BSI](https://knowledge.bsigroup.com/products/information-technology-artificial-intelligence-management-system-1/standard) (search extract). No agent-specific amendment was found.

**Approvals and budgets in practice**
- Uber: agents can only *request* destructive actions, with out-of-band confirmation that expires in 30 minutes — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/); budgets by tier with 50/80/100% alerts — [U-Factory](https://www.uber.com/us/en/blog/efficient-software-factory/)
- Ramp: an autonomy slider, from human review of every expense over $50 to review only of suspicious ones; customers progress from suggestions, to a subset, to full autonomy — [Ramp](https://engineering.ramp.com/post/how-to-build-agents-users-can-trust)

### Inferences: approval matrix

| Class | Example | Default control |
|---|---|---|
| R0 Read, low sensitivity | Look up PO status | Auto; log |
| R1 Read, sensitive | Customer PII, salary | Auto if the *user* is entitled; redact; purpose logged |
| R2 Reversible write | Draft reply, add tag | Auto with undo; sample review |
| R3 Costly to reverse or external | Send customer email, change terms | One human confirmation showing the raw action |
| R4 Irreversible, financial or regulated | Payment, termination, filing | Deterministic policy check + dual approval; agent never the approver |

- **The knowledge layer is an attack surface.** Documents ingested today are instructions read by agents tomorrow (ASI01 + ASI06). Minimum controls: provenance and trust tier on every node; untrusted text never becomes a skill or ontology change without human approval; quarantine and roll back by source; separate the agent that reads untrusted content from the one holding write tools.
- Kill switch needs four scopes: one agent, one skill version, one tool, one knowledge source. All can be enforced at the gateway or registry, which is another reason to ban bypass paths.
- Agent registry record: ID, owner/sponsor, purpose, skills and digests, tool scopes, data classes, autonomy level, budget, eval status, expiry, regulatory class.
- Do not design to "AI RMF 1.0" alone. Map controls to the four functions, which survive in the 2.0 draft, and track the final text.

### Gaps
- NIST's agent-specific control overlays were still described as planned in the material found — [NCCoE slides, May 2026](https://www.nccoe.nist.gov/sites/default/files/2026-05/Cyber-AI-Profile-Working-Session-Extending-Tech-Content-Slides-Slido.pdf) (search extract). Status after May 2026 was not confirmed.
- The EU regulation text itself was not read; dates come from law-firm summaries. Not legal advice.

## 7. Comparable examples, with business operations first

### Takeaway
The strongest non-coding examples share a shape: decompose the process, let agents gather and draft, keep deterministic rules outside the model, cite evidence, and widen autonomy only as measured quality allows.

### Cited Findings
- **Stripe, compliance reviews (26 Jun 2026)**: analysts spent up to 80% of their time gathering documents. Reviews are split into a DAG of small questions, each quality-tested; ReAct agents research each one; humans answer every sub-task, and their validated answers feed later questions. Reported: median handling time −26%, 96%+ helpfulness, full run logs retained. The shared agent service grew to 100+ agents in under a year; an LLM proxy provides one API, fallbacks, quotas and monitoring; prompt caching cut costs 60% — [AWS/Stripe](https://aws.amazon.com/blogs/machine-learning/production-grade-ai-agents-for-financial-compliance-lessons-from-stripe/) (co-written vendor post)
- **Ramp, expense approvals (undated)**: 65%+ of approvals fully handled by the agent; customers edit the policy in-product when they disagree, so the written policy improves over time — [Ramp](https://engineering.ramp.com/post/how-to-build-agents-users-can-trust) (self-reported, vendor)
- **Anthropic, internal analytics (3 Jun 2026)**: semantic layer + lineage + curated references + company knowledge graph (documents, roadmaps, decision logs, org structure) + skills + evals. The same skill is distributed to the IDE, hosted apps and over MCP from one repository — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude) (vendor)
- **Uber Vibe (10 Dec 2026)**: supply forecasting, partner certification, yearly planning; majority non-engineer builders — [U-Vibe](https://www.uber.com/gb/en/blog/ai-vibe-coding/)
- **Shopify Sidekick (26 Aug 2025)**: merchant-facing assistant; just-in-time instructions, calibrated judges, simulator; advises against early multi-agent designs — [Shopify](https://shopify.engineering/building-production-ready-agentic-systems)
- **LinkedIn CAPT (1 Jun 2026)**: an "organizational context layer" over MCP, used by product managers and data scientists; lists discovery, access control and tool reliability as the hard parts — [QCon AI Boston](https://boston.qcon.ai/presentation/boston2026/context-engineering-linkedin-how-we-built-organizational-context-layer-ai)

### Inferences: consolidated lego blocks for this layer
1. **Capability registry** — agents, skills, tools, policies and evals as first-class nodes in the same graph as the business concepts they touch.
2. **Skill factory** — spec → compile (with ontology bindings) → lint → ablate → tier → distribute → monitor → retire.
3. **Tool factory and gateway** — crawl → draft → owner enables → enforce, redact, project, audit.
4. **Identity and policy plane** — on-behalf-of by default, per-agent identity, policy decisions outside the model.
5. **Approval service** — risk-classed, out-of-band, expiring, showing the raw action.
6. **Managed-agent runtime** — sandbox, sessions, credential isolation, tracing, model gateway (Uber AES; Stripe agent service + LLM proxy).
7. **Evaluation plane** — own-work replay benchmark, calibrated judges, knowledge-layer scorecard, CI gates.
8. **Feedback plane** — papercuts, correction harvesting, override capture → curator agent drafts a fix → named owner approves → new eval case.
9. **Economics plane** — cost per outcome paired with a quality signal, budgets, Pareto model choice.

Suggested build order: (a) gateway + identity + registry; (b) one domain's ontology + 20–50 competency questions + a few dozen replayed cases; (c) two or three paired knowledge/runbook skills; (d) feedback loop and staleness propagation; (e) only then broaden authoring and autonomy. Anthropic's advice supports starting small: a handful of canonical datasets, a few dozen evals and a thin knowledge skill "capture most of the upside" — [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)

### Gaps
- Block and Spotify were searched, but no primary post was read in depth on a *business-operations* skills or governance system, so nothing is claimed about them.
- None of these examples publishes independently audited outcomes, failure rates or total programme cost.
- No example was found of fully autonomous, irreversible, high-value business actions with published error rates.
