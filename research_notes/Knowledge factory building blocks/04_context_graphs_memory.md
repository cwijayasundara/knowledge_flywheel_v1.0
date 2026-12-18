# Knowledge layers, context graphs and agent memory (as of 18 Dec 2026)

**Reading status.** Raw text of all 8 assigned Neo4j posts was read in full. Diagrams, screenshots and videos in them were not viewed, so schemas shown only as images are described from the surrounding text. For the `knowledge-layer-demo` repo I read the README, demo narrative, walkthrough, composite/shadow-node requirements, the context-graph seed script and the start of the matching code; the rest was not read and nothing was executed. arXiv papers: **abstracts only**. Not readable: Letta's benchmark post (HTTP 403), The New Stack on Letta FrontierMemory (403), Snowflake's Ossie post (403).

**Tags.** [V] = vendor claim about its own product or category. [I] = independent or academic. [S] = secondary source.

## 1. How do knowledge graph, context graph, semantic layer, GraphRAG and agent memory relate?

### Takeaway
They are not rival options. Knowledge graph, semantic layer and context graph are *content* (what exists, what data means, what was decided and why). GraphRAG is a *retrieval method* over that content. Agent memory is a *lifecycle and scoping discipline* (write, consolidate, expire) that can be stored in the same graph. "Context graph" has at least three live definitions, so any offering must state which it means.

### Cited Findings
- Neo4j defines a knowledge layer as a shared layer between agents and data with three parts: **ontologies** (entities, relationships, business rules), **data** (virtual graphs querying sources in place) and **memory** (long-term, short-term, procedural, context graphs). [V] 10 Nov 2026 — [Neo4j part 1](https://neo4j.com/blog/agentic-ai/build-a-knowledge-layer-give-your-ai-agents-the-shared-context-to-succeed/)
- In that scheme the context graph supplies the **memory** component. Fact graphs hold things true independently of any agent; the context graph holds what the agent decided and why. [V] 10 Nov 2026 — [Neo4j part 5](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-ground-decisions-in-precedent/)
- **Definition A, decision traces.** A context graph is the accumulated structure of decision traces stitched across entities and time, explicitly not the model's chain-of-thought. [V: VC thesis] 22 Dec 2025 — [Foundation Capital](https://foundationcapital.com/context-graphs-ais-trillion-dollar-opportunity/)
- **Definition B, temporal fact graph.** Graphiti calls a context graph "a temporal graph of entities, relationships, and facts", each fact with a validity window and tracing back to raw "episodes". Decisions are not required. [V] repo accessed 18 Dec 2026 — [Graphiti README](https://github.com/getzep/graphiti)
- **Definition C, all agent memory as one graph.** Neo4j Labs: a context graph is composed of short-term, long-term and reasoning memory. [V] 7 May 2026 — [Create Context Graph](https://neo4j.com/blog/genai/introducing-create-context-graph/)
- **Definition D, knowledge graph plus qualifiers.** Verdantix describes added provenance, temporal validity, authorisations and exceptions, often through quadruples or reified relationships. It calls the difference from a knowledge graph "incremental rather than transformational". [I: analyst] Jan 2026 — [Verdantix](https://www.verdantix.com/expertise/blog/context-graphs--transformational-architecture-or-familiar-ai-hype)
- Memgraph's CEO proposes a "graph of graphs" that tells agents where to look, with GraphRAG as the retrieval part. He maps decision traces mostly to *episodic* memory and says semantic and procedural memory are equally needed. [V: competitor] Apr 2026 — [InfoWorld](https://www.infoworld.com/article/4156909/contexts-graphs-ai-memory-and-enterprise-knowledge-are-decision-traces-enough.html)
- **GraphRAG** in the original Microsoft sense is an LLM-built entity graph plus pre-generated community summaries, aimed at global questions over a corpus. Gains were shown on roughly 1M-token datasets for comprehensiveness and diversity. [I, abstract] — [arXiv 2404.16130](https://arxiv.org/abs/2404.16130)
- GraphRAG is not a universal upgrade. A systematic comparison finds RAG and GraphRAG have distinct strengths by task, and combining them gives consistent improvements. [I, abstract] Feb 2025 — [arXiv 2502.11371](https://arxiv.org/abs/2502.11371)
- **Semantic layer**: governed definitions of metrics, dimensions and entity relationships mapped onto physical tables, e.g. Snowflake semantic views, which hold facts, metrics, dimensions and logical-table relationships as a schema-level object. [V docs] — [Snowflake docs](https://docs.snowflake.com/en/user-guide/views-semantic/overview)
- The boundary between semantic layer and ontology is blurring: the Apache Ossie (formerly OSI) specification now covers both, with ontology as its fourth layer. — [Ossie README](https://github.com/apache/ossie)

### Inferences
Working definitions for the report (synthesis, not a quoted source):

| Construct | Answers | Core records | Written by | Build components |
|---|---|---|---|---|
| Ontology / taxonomy | What kinds of things and rules exist? | classes, relations, constraints, terms | people approve, machines propose | editor, versioning, approval, validation |
| Knowledge graph | What is true of which entity? | entities, typed relations, provenance, validity time | pipelines | connectors, extraction, entity resolution, store |
| Semantic layer | How do I compute or find it correctly? | metrics, dimensions, joins, glossary, table/column metadata | data team | metadata ingest, glossary links, metric compiler, MCP server |
| Context graph (decision sense) | What did we decide, under which rule, and why? | decision events linked to entities, rules, evidence, approvers, outcomes | agents and workflow at commit time | trace contract, capture hook, precedent query, ageing |
| Agent memory | What should this agent carry forward? | messages, facts/preferences, traces, skills | agent runtime and background jobs | extract, consolidate, scope, retrieve, forget |
| GraphRAG | How do I fetch connected evidence? | none of its own (uses indexes) | query time | vector + keyword + traversal, reranking, ACL filter |

- Dependency order: ontology → knowledge graph and semantic layer → context graph. Decisions need something stable to attach to.
- The decision trace is where these meet: it points to KG entities, cites semantic-layer metric versions, records the GraphRAG evidence used, and becomes episodic memory for later runs.
- The same trace has two consumers with different needs: audit (immutable, complete) and agent recall (curated, current, small). Do not serve both from one unfiltered store.

### Gaps
- No standards body defines "context graph". I found no controlled study separating the benefit of a context graph from that of a good knowledge graph plus logging.

## 2. What exactly do the Neo4j sources describe?

### Takeaway
The five-part series is a clear, reproducible *reference pattern* shown on a fictional bank. The components vary widely in maturity: Virtual Graph and Document Intelligence are GA, Context Engine is private preview, and Neocarta, Create Context Graph and agent-memory are unsupported Labs projects.

### Cited Findings

**Series, all 10 Nov 2026 [V]**
- **Part 1** frames the problem and the three-part layer, and cites IDC (88% of AI pilots not reaching production) and S&P (42% of companies abandoning most AI initiatives in 2025, up from 17%). Use case: a $400,000 loan for a fictional bakery. I did not check the IDC/S&P figures at source. — [Part 1](https://neo4j.com/blog/agentic-ai/build-a-knowledge-layer-give-your-ai-agents-the-shared-context-to-succeed/)
- **Part 2, ontology graph.** Two node types only: `DataProduct` (a source as a whole) and `SchemaEntity` (an entity in a source). One generic `RELATES` edge carries the real relationship name as a property. Data products connect through four edge types: `RESOLVES` (same real-world entity), `SUPPLEMENTS`, `GOVERNS`, `CITES`. — [Part 2](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-map-your-data-with-an-ontology/)
- The agent uses two tools: `get_schema_help` (read the map) then `ontology_guided_query` (guarded, read-only). This replaces schema detail in every prompt, which goes stale and costs tokens. — [Part 2](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-map-your-data-with-an-ontology/)
- **Part 3, data to graph.** Document Intelligence extracts people, organisations and the loan request from the business plan. Virtual Graph puts a graph model over 12 Databricks tables and translates Cypher to warehouse SQL. The model can be made manually, from the schema, or by AI from table metadata. — [Part 3](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-turn-your-existing-data-into-context/)
- **Part 4, composite database.** Six constituents behind one connection, selected with `USE`: `meridian` (virtual, read-only), `documents`, `lendingpolicy`, `context`, `ontology`, `shadowDb`. Relationships cannot span constituents. Cross-source identity therefore lives in a writable **shadow database**: `:Shadow` nodes with `sourceGraph`, `sourceId` and a few identity properties, joined by `SIMILAR_TO`. — [Part 4](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-connect-your-data-sources-with-a-composite-database/)
- **Part 5, context graph.** `Decision` links to `Customer`, to each `PolicyRule` applied and to any `Escalation`. Precedent is defined deterministically: two decisions are comparable when they *failed the same policy rule*. The authors chose this over letting the model read everything, or embedding similarity. — [Part 5](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-ground-decisions-in-precedent/)
- Order of operations: gather facts → test rules → look up precedent only for failed rules (`get_decision_history`) → recommend → `record_decision` just before answering. — [Part 5](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-ground-decisions-in-precedent/)

**Demo repo** (created 28 Jul 2026, last push 24 Nov 2026)
- Actual persisted schema: `Decision {decisionId, customerId, productTypeCode, requestedAmount, recommendation, reasoning, appliedRuleIds, failedRuleIds, escalationRole, decidedAt}` with `ABOUT`, `APPLIED_POLICY {failed}`, `TRIGGERED` and `PRECEDENT_FOR` (written automatically when a later decision fails the same rule). — [seed_context_graph.py](https://github.com/neo4j-product-examples/knowledge-layer-demo/blob/main/entity-resolution/scripts/seed_context_graph.py)
- **What that schema lacks:** no policy version, no human approver identity, no outcome, no evidence snapshot and no validity/supersession field. Precedent is seeded from only seven synthetic decisions. — same file
- Matching is plain Python: exact ID first, then fuzzy name matching (threshold 0.85), because Virtual Graph supports only a narrow Cypher subset, per the code comment. — [matching.py](https://github.com/neo4j-product-examples/knowledge-layer-demo/blob/main/entity-resolution/resolver/matching.py)
- The repo's own demo narrative tells presenters not to oversell it and calls the layer "a *pattern on the platform*", delivered as infrastructure + Neocarta + services. It also labels the learning-from-corrections beat as optional/roadmap. — [DEMO_NARRATIVE.md](https://github.com/neo4j-product-examples/knowledge-layer-demo/blob/main/docs/DEMO_NARRATIVE.md)

**Create Context Graph** [V, Labs], 7 May 2026
- CLI scaffold: FastAPI + Next.js + agent framework of choice + Neo4j, on top of neo4j-agent-memory, with 22 domains. Entities use **POLE+O** (Person, Organization, Location, Event, Object) with domain types layered on top. Decisions are `:DecisionTrace` with `:TraceStep` (thought, action, observation). — [post](https://neo4j.com/blog/genai/introducing-create-context-graph/)
- It also *reconstructs* traces after the fact: Linear issue histories become traces; Claude Code sessions yield `:Decision` nodes from user corrections, deliberation, error-resolution and dependency changes, with a 0–1 confidence score. — [post](https://neo4j.com/blog/genai/introducing-create-context-graph/)
- README status: experimental, outside Neo4j's supported product lineup. — [repo](https://github.com/neo4j-labs/create-context-graph)

**Neo4j Context Engine** [V]
- **Private preview**, recruiting design partners. Six-layer business ontology: (1) business process, (2) domain, (3) data products, (4) physical systems, (5) tools and integration, (6) runtime knowledge. Three components: Business Ontology for Agents; Context Build and Runtime (with GraphRAG retrieval); Memory and Learning. Plus Context Studio UI. No performance data given. — [announcement](https://neo4j.com/blog/news/neo4j-context-engine/)

**Maturity table**

| Component | Status | Source |
|---|---|---|
| Virtual Graph | GA; on GCP, AWS and Azure from 23 Nov 2026. Read-only analytics, partial Cypher | [GA post](https://neo4j.com/blog/news/neo4j-virtual-graph-is-now-generally-available/) |
| Document Intelligence | GA, Dec 2026, on Free, Professional and Business Critical tiers | [GA post](https://neo4j.com/blog/news/document-intelligence-is-now-generally-available-build-a-knowledge-graph-from-your-documents-in-neo4j-aura/) |
| Multi-source virtual graphs / Composite in Aura | Listed as **coming** in the Virtual Graph GA post | [GA post](https://neo4j.com/blog/news/neo4j-virtual-graph-is-now-generally-available/) |
| Context Engine / Context Studio | Private preview | [announcement](https://neo4j.com/blog/news/neo4j-context-engine/) |
| Neocarta | Labs, "Experimental"; v0.8.0, 16 Jun 2026 | [repo](https://github.com/neo4j-labs/neocarta) |
| neo4j-agent-memory / NAMS | Labs, "Beta"; Python v0.9.0, 16 Dec 2026; no SLA | [repo](https://github.com/neo4j-labs/agent-memory) |
| NAMS skill distillation | Preview | [docs](https://neo4j.com/labs/agent-memory/explanation/skills/) |

- Virtual Graph connects as a warehouse role, so existing row-level and masking rules apply *to that principal*. Cypher-to-SQL is deterministic, and unsupported queries error rather than return wrong results. [V] — [GA post](https://neo4j.com/blog/news/neo4j-virtual-graph-is-now-generally-available/)

### Inferences
- Generic components to extract: source registry ("data products"), ontology map with schema-help tool, virtualised or materialised graph, document-to-graph extraction, identity crosswalk, policy-as-graph, decision store, read-only query guard, one gateway.
- The **identity crosswalk** (shadow graph) is the most reusable and least glamorous idea: it links systems without copying records or touching sources.
- **Policy rules as addressable nodes** are what make deterministic precedent possible. If policy stays prose, this pattern fails.
- A single service principal for a virtual graph does not give per-user permissions. Pass end-user identity through, or filter in the gateway.
- Buyer caution: the published composite pattern spans an Aura Virtual Graph, while the GA post of the same month still lists composite/multi-source support in Aura as coming. Verify before depending on it.

### Gaps
- No accuracy, cost or latency results are published for the series. The captured run is one synthetic case.

## 3. Context graphs: origin, critics, data model, proven versus hype

### Takeaway
The term was popularised by Foundation Capital in December 2025. The useful new idea is treating decisions, exceptions and precedent as first-class data captured at commit time. The idea is plausible and buildable, but analysts report pilots, not proven returns, and fidelity and precedent ageing are unsolved.

### Cited Findings

**Thesis** [V: investor with portfolio interest]
- Jaya Gupta and Ashu Garg, 22 Dec 2025. Rules say what should happen in general; decision traces capture what happened in a specific case: definition used, policy version, exception, approver, precedent, change made. — [essay](https://foundationcapital.com/context-graphs-ais-trillion-dollar-opportunity/); [author's republication](https://ashugarg.substack.com/p/ais-trillion-dollar-opportunity-context)
- They argue warehouses sit in the read path and receive data after the decision, so capture must happen in the orchestration/execution path. They advise starting with a human in the loop: agent proposes, routes approval, records. — [republication](https://ashugarg.substack.com/p/ais-trillion-dollar-opportunity-context)
- The worked example: policy caps renewals at 10%, an agent proposes 20% citing three SEV-1 incidents and a prior exception, Finance approves, and the CRM retains only "20% discount". — [republication](https://ashugarg.substack.com/p/ais-trillion-dollar-opportunity-context)

**Concessions one month later**, 30 Jan 2026
- Garg accepts the main objection: true intent is unobservable. You capture the *how* (policy, evidence, exception, approver) and infer the *why* from patterns. — [one month in](https://foundationcapital.com/context-graphs-one-month-in/)
- Open problems he lists: where the graph lives, who may query sensitive reasoning, retention, and that "Decisions have a half-life". He expects several domain-specific context graphs per organisation, not one. — [one month in](https://foundationcapital.com/context-graphs-one-month-in/)
- Ontology-first is contested: PlayerZero argues the schema is the output of agent use, not the starting point. [V, reported in] — [one month in](https://foundationcapital.com/context-graphs-one-month-in/)

**Critics**
- **Forrester**, Apr 2026: convergence, not invention; the decision layer is fragmented across existing tools, not missing. "persistence is never the hard part — fidelity is". Without governance it becomes a write-only log and agents learn from stale precedent. Traces without entity grounding float unmoored. Phone calls and meetings stay dark. [I: analyst] — [Forrester](https://www.forrester.com/blogs/context-graphs-are-a-convergence-not-an-invention/)
- **Verdantix**, Jan 2026: real implementations are immature, mostly pilots and research. Risk that one-off exceptions are encoded as repeatable pathways. Bias toward low-stakes decisions, because those are the ones documented. [I: analyst] — [Verdantix](https://www.verdantix.com/expertise/blog/context-graphs--transformational-architecture-or-familiar-ai-hype)
- **David Aronchick**, Jan 2026: execution-time capture is the last mile; upstream reasoning is already lost. — [DEV](https://dev.to/aronchick/the-upstream-problem-why-context-graphs-are-starving-79j)
- **Dharmesh Shah** (HubSpot), Jan 2026: intellectually compelling, but most companies are not ready. [S, quoted by Neo4j] — [Hands on with context graphs](https://neo4j.com/blog/agentic-ai/hands-on-with-context-graphs-and-neo4j/)
- **Gartner 2026 Hype Cycles**, as read by a catalog vendor: context graphs are a new profile at Innovation Trigger, in six cycles, under 1% penetration, "High" benefit; knowledge graphs are already climbing the slope. [S, vendor reading of paywalled research] 13 Aug 2026 — [Atlan](https://atlan.com/context-and-chaos/issue/gartner-hype-cycles-2026-nobody-owns-context/)

**Published data models**
- Neo4j's fuller January 2026 model: `Decision`, `DecisionContext` (state snapshot), `Exception`, `Escalation`, `Policy`, with `CAUSED`, `INFLUENCED`, `PRECEDENT_FOR`, `ABOUT`, `APPLIED_POLICY`, `GRANTED_EXCEPTION`, `TRIGGERED`. Precedent search there combines text embeddings with FastRP structural embeddings. [V] 14 Jan 2026 — [Hands on](https://neo4j.com/blog/agentic-ai/hands-on-with-context-graphs-and-neo4j/)
- So Neo4j itself has published **two precedent strategies**: hybrid similarity (Jan 2026) and deterministic shared-rule matching (Nov 2026).

### Inferences

**Proven versus hype**

| Claim | Assessment |
|---|---|
| Decision records with provenance can be captured when an agent or workflow commits an action | Buildable now; several working demos |
| Traces improve auditability | Reasonable by construction, if they record evidence and not just model-written rationale |
| Precedent retrieval improves decision quality | Plausible; no measured production evidence found |
| Traces compound into a proprietary moat | Investor thesis, unproven |
| Incumbents cannot build it | Contested by Forrester |
| One enterprise-wide context graph | Doubtful; even the originator expects several |

**Recommended decision-trace contract** (synthesis: bold fields are absent from the demo schema)

| Group | Fields |
|---|---|
| Identity | decision_id, type, subject entity IDs, run_id, agent + **model/prompt/skill version** |
| Time | decided_at, **valid_from / valid_to**, **superseded_by** |
| Inputs | **evidence references with source, query and as-of time**; **snapshot or hash of key values** |
| Rules | policy_rule_id, **policy version**, result (pass/fail), threshold, observed value |
| Choice | recommendation, **options rejected**, final action, short rationale |
| Exception | reason, scope (one-off or reusable), **expiry** |
| Authority | escalation role, **human approver**, approval time, channel |
| Outcome | **result, measured_at, reversed/overridden** — joined later, not at decision time |
| Precedent | cited decisions, match basis, **precedent status: candidate / approved / retired** |
| Governance | **sensitivity label, tenant, ACL, retention class** |

- Treat model-written "reasoning" as a claim, not evidence. Facts consulted, rules tested and approvals given are the auditable part.
- Default exceptions to **non-precedential** until a policy owner promotes them. This answers Verdantix's main risk.
- Prefer deterministic precedent matching (same rule, same decision type, valid policy version) and use similarity only to widen recall.
- Copying a consistent past error is a failure mode: without outcome data, precedent increases consistency, not correctness.

### Gaps
- No named enterprise case study with measured outcomes was found. Full Gartner notes are paywalled.
- No accepted rule exists for how precedent expires.

## 4. Neocarta and semantic layers

### Takeaway
Neocarta is a **metadata graph for finding the right tables and joins**, not a metric engine. It complements dbt, Snowflake semantic views or LookML, which define and often compile governed metrics. Evidence that explicit semantics improve text-to-SQL is reasonably strong and partly independent; evidence that the *graph form* of those semantics matters is thinner.

### Cited Findings

**What Neocarta does** [V, Labs]
- Metadata model: `Database-[:HAS_SCHEMA]->Schema-[:HAS_TABLE]->Table-[:HAS_COLUMN]->Column`, `Column-[:REFERENCES]->Column`, `Column-[:HAS_VALUE]->Value`. — [README](https://github.com/neo4j-labs/neocarta)
- Glossary overlay: `Glossary → Category → BusinessTerm`, with tables and columns joined by `TAGGED_WITH`. 11 Jun 2026 — [post](https://neo4j.com/blog/genai/build-a-semantic-layer-from-gcp-with-neocarta/)
- Query logs add `Query` and `CTE` nodes plus joins inferred from real SQL that foreign keys do not declare; stored queries can serve as few-shot examples. — [post](https://neo4j.com/blog/genai/build-a-semantic-layer-from-gcp-with-neocarta/)
- Connectors documented: BigQuery schema and logs, Dataplex/Knowledge Catalog, query-log JSON, CSV, and bidirectional OSI YAML (metrics with dialect expressions, composite joins). Only metadata enters Neo4j; data stays at source. — [README](https://github.com/neo4j-labs/neocarta)
- Text-to-SQL flow: the agent searches through the Neocarta MCP server, gets tables, columns, sample values and foreign keys, writes the SQL itself, and executes via a *separate* database MCP server. Best retrieval mode combines vector search, full-text search and a hop through business terms. — [post](https://neo4j.com/blog/genai/build-a-semantic-layer-from-gcp-with-neocarta/); [README](https://github.com/neo4j-labs/neocarta)
- The demo covers 33 tables, 327 columns and 76 terms, with three example questions and **no accuracy benchmark**. The architecture's feedback and memory component is explicitly not implemented in the walkthrough. — [post](https://neo4j.com/blog/genai/build-a-semantic-layer-from-gcp-with-neocarta/)

**Comparison**

| | Purpose | Who writes SQL | Scope | Source |
|---|---|---|---|---|
| Neocarta | Discovery, routing, join context over a graph | LLM, at query time | Cross-source metadata, glossary, query history | [README](https://github.com/neo4j-labs/neocarta) |
| dbt Semantic Layer | Governed metrics on dbt models; exposed by MCP | MetricFlow, deterministically | Modelled metrics only | [dbt docs](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl), [dbt blog](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) |
| Snowflake semantic views | Facts, metrics, dimensions, relationships as a database object | LLM reasoning combined with rule-based definitions, per docs | Snowflake | [docs](https://docs.snowflake.com/en/user-guide/views-semantic/overview) |
| LookML | Dimensions, measures, joins as version-controlled code | Looker, from the model | Looker | [docs](https://cloud.google.com/looker/docs/what-is-lookml) |
| Apache Ossie (ex-OSI) | Vendor-neutral JSON/YAML *exchange* format; not an engine | n/a | Metrics, query semantics (two layers still draft), ontology | [README](https://github.com/apache/ossie) |

- OSI entered the Apache Incubator and was renamed **Apache Ossie (Incubating)**; spec unchanged. Contributors include Snowflake, Salesforce, Databricks, dbt Labs, RelationalAI, GoodData and Honeydew. dbt-semantic-layer and Polaris converters are merged. 13 Jul 2026 — [dbt Labs](https://www.getdbt.com/blog/osi-is-now-apache-ossie)

**Accuracy evidence**
- **Independent:** adding a 4 KB hand-written semantics document raised accuracy by 17–23 points across three frontier models on 100 questions (45.5–50.5% to 67.7–68.7%). Model choice made no significant difference. [I, abstract] 28 Apr 2026 — [arXiv 2604.25149](https://arxiv.org/abs/2604.25149)
- **dbt** [V], 7 Apr 2026, 11 questions × 20 runs. On the well-modelled project: semantic layer 98.2% vs text-to-SQL 90.0% (Sonnet 4.6), and 100% vs 84.1% (GPT-5.3 Codex). On the full set with minimal modelling: 72.7% vs 64.5%. Questions needing too many entity hops scored **0%** through the semantic layer until new models were added. — [dbt](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- **data.world** [V-affiliated paper], Nov 2023: GPT-4 zero-shot on SQL 16% vs 54% over a knowledge-graph representation of the same database. The models are now old. [abstract] — [arXiv 2311.07509](https://arxiv.org/abs/2311.07509)

### Inferences
- Use both: governed metric compiler for high-stakes numbers (it fails by declining), graph-backed metadata for discovery and long-tail questions (it fails by being plausibly wrong).
- Store semantic definitions in Ossie-compatible form to avoid lock-in, and let the graph *index* them instead of owning them.
- The independent study used a plain markdown document. Start there: curated semantics matter before storage technology does.
- 68% accuracy with semantics is still too low for unattended action. Pair with query validation and human review.

### Gaps
- No Neocarta benchmark, and no head-to-head of graph-backed metadata against the same metadata in a flat catalogue, was found.

## 5. Agent memory: definitions, implementations, benchmarks, policies

### Takeaway
Short-term, long-term and reasoning memory are *product* categories; semantic, episodic and procedural are *cognitive* ones, and they do not map one to one. Skills are derived from memory instead of being a fourth store. Public benchmark scores should not drive vendor choice: the main ones are flawed, self-reported and test chat recall, not enterprise work.

### Cited Findings

**Definitions**
- Neo4j: **short-term** = conversations and messages in sequence; **long-term** = reusable declarative knowledge (entities, preferences, facts); **reasoning** = steps, tool calls, observations and outcomes an application records, "not access to a model's private internal reasoning". Short-term does *not* mean ephemeral; lifetime is a policy choice. [V docs] — [Memory types](https://neo4j.com/labs/agent-memory/explanation/memory-types/)
- LangGraph: short-term memory is **thread-scoped** state persisted by a checkpointer; long-term memory is JSON documents in custom **namespaces** shared across threads. [V docs] — [LangChain docs](https://docs.langchain.com/oss/python/concepts/memory)
- Cognitive mapping: semantic = facts; episodic = experiences, often used as few-shot examples; procedural = weights, code and prompts. LangChain credits the CoALA paper. — [LangChain docs](https://docs.langchain.com/oss/python/concepts/memory); [CoALA, arXiv 2309.02427](https://arxiv.org/abs/2309.02427)
- A skill is "derived from memory rather than a fourth memory layer". — [Neo4j skills docs](https://neo4j.com/labs/agent-memory/explanation/skills/)

**Mapping** (synthesis from the sources above)

| Product term | Cognitive type | Data model | Lifetime / scope |
|---|---|---|---|
| Working context (the prompt) | working | token window | one model call |
| Short-term | episodic (raw) | Conversation → ordered Messages; checkpointed state | thread/case |
| Long-term | semantic | Entity, Fact, Preference, typed relations, validity window | user/team/tenant |
| Reasoning / trace | episodic (structured) | ReasoningTrace → ReasoningStep → ToolCall, outcome | run, then retained by policy |
| Skill / playbook | procedural | versioned SKILL.md or typed step graph, with evidence links | organisation, released |

**Implementations**

| System | Approach | Write / forget policy | Source |
|---|---|---|---|
| neo4j-agent-memory | All three layers in one graph. Labels include Conversation, Message, Entity, Fact, Preference, ReasoningTrace, ReasoningStep, ToolCall, ConsolidationRun, MemoryReadAudit | Multi-stage extraction, entity resolution, consolidation primitives | [README](https://github.com/neo4j-labs/agent-memory), [schema](https://neo4j.com/labs/agent-memory/reference/schema-objects/) |
| Graphiti (OSS) / Zep (commercial) | Bi-temporal graph: entities, facts as edges, raw episodes; prescribed or learned ontology | Facts are **invalidated, not deleted** | [README](https://github.com/getzep/graphiti) |
| Mem0 | Extracted memories with entity linking; semantic + BM25 + entity retrieval | Since Apr 2026 **ADD-only**: no UPDATE/DELETE at extraction, time-aware ranking instead | [README](https://github.com/mem0ai/mem0) |
| Letta (ex-MemGPT) | Memory blocks pinned in context, editable by the agent and shareable; lineage in OS-style tiered memory. V1 server retired; code moved to `letta-code` | Agent-managed edits with size limits | [docs](https://docs.letta.com/guides/agents/memory-blocks), [README](https://github.com/letta-ai/letta), [MemGPT](https://arxiv.org/abs/2310.08560) |
| LangGraph / LangMem | Store primitives + memory manager + prompt optimiser | Hot-path tools or background consolidation; recall should weigh similarity, importance and recency/frequency | [LangMem](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/) |

**Write timing**
- Hot path: memory is available at once, but adds latency and divides the agent's attention. Background: no latency cost, but other threads may lack fresh context. — [LangChain docs](https://docs.langchain.com/oss/python/concepts/memory)
- A profile (one document) is easy to inspect but error-prone to update as it grows; a collection gives higher recall but harder reconciliation. — [LangChain docs](https://docs.langchain.com/oss/python/concepts/memory)

**Benchmark results and disputes**

| Claim | Who says so | Caveat |
|---|---|---|
| LoCoMo: Mem0 ~68%, Zep 65.99% | Mem0 paper, Apr 2025, as cited by Zep | Zep alleges wrong user model, timestamps and sequential search. [Zep](https://blog.getzep.com/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/) |
| LoCoMo: Zep 75.14% ± 0.17 | Zep | Zep itself corrected an earlier miscalculated score; later claims 80%. [Zep](https://blog.getzep.com/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/) |
| LoCoMo: plain full context ~73%, above Mem0's best | Mem0's own data, cited by Zep | Suggests the test does not need a memory system. [Zep](https://blog.getzep.com/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/) |
| LoCoMo: files + search tools 74.0% | Letta, 12 Aug 2025 | Search summary only; original page blocked. [Letta](https://www.letta.com/blog/benchmarking-ai-agent-memory) |
| LoCoMo 92.5, LongMemEval 94.4, BEAM-1M 64.1, BEAM-10M 48.6 | Mem0, Apr 2026 | Managed platform, not the OSS package. [README](https://github.com/mem0ai/mem0) |
| LongMemEval: up to 18.5% accuracy gain, 90% lower latency vs baseline | Zep paper, Jan 2025 | Vendor paper. [arXiv 2501.13956](https://arxiv.org/abs/2501.13956) |

- **Audit of LoCoMo:** 99 errors in 1,540 questions (6.4%), so a perfect system tops out near 93.6%. The LLM judge accepted 62.8% of deliberately vague wrong answers. It also argues LongMemEval-S (~115K tokens) fits modern context windows, so it tests context handling more than memory. [Author sells a memory product] Apr 2026 — [Penfield Labs](https://dev.to/penfieldlabs/we-audited-locomo-64-of-the-answer-key-is-wrong-and-the-judge-accepts-up-to-63-of-intentionally-33lg)
- **LongMemEval** tests extraction, multi-session reasoning, temporal reasoning, knowledge updates and abstention over 500 questions, and found a 30% accuracy drop for commercial assistants and long-context models. [I, abstract] — [arXiv 2410.10813](https://arxiv.org/abs/2410.10813)
- **BEAM** scales conversations to 10M tokens; even 1M-context models struggle as length grows. [I, abstract] — [arXiv 2510.27246](https://arxiv.org/abs/2510.27246)
- **ConvoMem:** below 150 conversations, simple full context reached 70–82% on its hardest multi-message cases vs 30–45% for RAG-based memory such as Mem0. Long context is best for the first ~30 conversations. [abstract] Nov 2025 — [arXiv 2511.10523](https://arxiv.org/abs/2511.10523)

### Inferences
- Mem0's 92.5 sits close to the audit's ~93.6% theoretical ceiling. Differences between vendors at that level are not interpretable.
- Invalidate-not-delete and ADD-only both favour history, which helps audit but **conflicts with erasure duties**. A platform needs separate *supersede* (normal) and *purge with cascade* (legal) operations, including to embeddings, summaries and derived skills.
- Suggested policy defaults: write raw events always; promote to long-term only with source, scope and confidence; merge on canonical entity ID; let newer authoritative sources win; keep conflicts visible; expire unverified items; never let an inference overwrite a system of record.
- Build a private evaluation set from the employer's own cases covering updates, contradictions, abstention, permission leaks and stale precedent. Always include a full-context and a simple file-search baseline.

### Gaps
- No neutral, current, same-conditions comparison of these products was found. No benchmark here measures improvement in business-process completion.

## 6. How should the three memories be combined through an agent run?

### Takeaway
Load little, look up on demand, record at commit, consolidate later. Each memory has a fixed moment in the run, and only governed promotion changes shared knowledge.

### Cited Findings
- Neo4j's loan agent shows the decision sequence: facts → rules → precedent by failed rule → recommendation → record. — [Part 5](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-ground-decisions-in-precedent/)
- LangGraph reads thread state at the start of each step and persists it with a checkpointer, so a run can resume. — [LangChain docs](https://docs.langchain.com/oss/python/concepts/memory)
- Neo4j's self-learning example loads a compact user profile at session start (max twelve bullets) and suggests up to five skill *names* per prompt, fetching the full procedure only on demand. [V] 24 Sep 2026 — [consolidation loop](https://neo4j.com/blog/genai/from-memory-to-behavior-skills-user-profiles-and-the-consolidation-loop/)
- Links across layers: `MENTIONS` (message → entity), `INITIATED_BY` (trace → triggering message), `TOUCHED` (reasoning step → entity). They exist only if the application records them. — [Memory types](https://neo4j.com/labs/agent-memory/explanation/memory-types/); [README](https://github.com/neo4j-labs/agent-memory)
- Shared graph memory lets several agents (KYC, credit, orchestrator) read each other's findings without messaging. [V, demo] 13 Apr 2026 — [multi-agent memory](https://neo4j.com/blog/genai/when-your-agents-share-a-brain-building-multi-agent-memory-with-neo4j/)
- Skill retrieval degrades with scale: as the pool grew from 5 to 100, actual-use precision fell from 29.6% to 3.3%, though downstream success stayed stable. [I, abstract] Aug 2026 — [arXiv 2608.14036](https://arxiv.org/abs/2608.14036)

### Inferences
**Reference run sequence** (synthesis)

| Step | Short-term | Long-term / knowledge | Reasoning / context graph | Control |
|---|---|---|---|---|
| 1. Intake | open case/thread, bind user identity | resolve subject to canonical entity | open trace with agent, model and skill versions | authenticate user *and* agent; set tenant |
| 2. Orient | load summary and recent turns | small profile; ontology map | skill names only | token budget |
| 3. Plan | write plan to state | fetch chosen skill | similar *successful and failed* traces | approved skills only |
| 4. Gather | checkpoint tool results | KG + semantic layer + documents | log each query, source and as-of time | permission filter before the model sees text |
| 5. Evaluate rules | hold results | current policy version | pass/fail per rule | deterministic code where possible |
| 6. Precedent | — | — | query by failed rule, filter by validity | exceptions excluded unless promoted |
| 7. Decide / escalate | pause and resume | — | options, rationale, approver | human gate by risk |
| 8. Act and record | final state | write business fact to the **system of record** | commit trace atomically with the action | idempotency key |
| 9. Outcome | close, summarise | — | attach result days or weeks later | outcome join job |
| 10. Consolidate | expire raw by policy | propose facts | cluster traces, propose skills | evaluation and approval |

- Step 8 matters most. If action and trace are not committed together (or reconciled through an outbox), the record drifts from reality.
- Step 9 is the piece most demos omit, and without it the system learns what was *done*, not what *worked*.
- For multi-agent use, share through governed long-term and decision stores. Keep scratch state private to each agent.

### Gaps
- No ablation was found showing the separate contribution of each memory type in an enterprise process.

## 7. Security: poisoning, permissions, multi-tenancy

### Takeaway
Persistent memory turns a one-off prompt injection into a lasting one, and shared memory spreads it. Treat each memory write as an untrusted data change, and enforce permissions before retrieval reaches the model. Memory libraries do not do this for you.

### Cited Findings
- OWASP lists **ASI06 Memory & Context Poisoning** in its Top 10 for Agentic Applications 2026. Vectors include RAG poisoning, shared-context poisoning, crafted content persisted through *summarisation*, gradual drift, cross-agent propagation and cross-tenant vector bleed. — [OWASP ASI06](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/)
- OWASP controls: scan writes before commit; segment by user and domain; require provenance; block automatic re-ingestion of an agent's own output; per-tenant namespaces; trust scores with decay; snapshots and rollback; quarantine; require two factors to surface high-impact memory. — [OWASP ASI06](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/)
- **MINJA** poisons agent memory through ordinary queries, without write access to the store. [I, abstract] — [arXiv 2503.03704](https://arxiv.org/abs/2503.03704)
- A follow-up cites MINJA at over 95% injection and 70% attack success under *idealised* conditions, and finds that pre-existing legitimate memories sharply reduce it. Trust-score defences are hard to calibrate: too strict blocks everything, too loose misses subtle attacks. [I, abstract] Jan 2026 — [arXiv 2601.05504](https://arxiv.org/abs/2601.05504)
- **AgentPoison** is a backdoor attack on long-term memory or RAG stores using optimised triggers, needing no model training. [I, abstract] Jul 2024 — [arXiv 2407.12784](https://arxiv.org/abs/2407.12784)
- Permission patterns: **post-filter** (retrieve, then batch-check; over-fetch 2–3×, may return fewer than K) or **pre-filter** (list permitted IDs, then search; suits users with few documents). Third-party permissions must be synced alongside content. [V docs] — [OpenFGA](https://openfga.dev/docs/modeling/agents/rag-authorization)
- Azure AI Search / Foundry IQ: SharePoint ACL ingestion with query-time filtering, and ADLS Gen2 ACL/RBAC, are GA in the 2026-10-01 API; Purview label enforcement is still preview. Every derived *chunk* must keep its permission metadata. [V docs] — [Microsoft Learn](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)
- **Isolation gaps in a real library:** on neo4j-agent-memory's self-hosted Bolt backend, user identifiers do "not provide universal authorization", and semantic message search accepts `session_id` but does not apply it. The hosted service uses the workspace as the tenant boundary. — [Backends docs](https://neo4j.com/labs/agent-memory/explanation/backends/)
- Its self-hosted MCP HTTP endpoint has no authentication; the README says to run it on a private network or behind an authenticating proxy. — [README](https://github.com/neo4j-labs/agent-memory)

### Inferences
- **Derived knowledge needs derived permissions.** An extracted fact, summary, community report or skill should inherit the most restrictive label of its sources until reviewed. Otherwise the graph launders access rights.
- **Precedent leaks.** A cited past decision can reveal another customer's data. Return a redacted pattern (rule, outcome, reason), not the case.
- Precedent poisoning is the context-graph version of memory poisoning: one manipulated approval can justify many. Only outcome-checked, human-approved decisions should be citable for high-risk types.
- Isolation tiers: separate database per tenant for regulated clients; namespace plus enforced filter for lower risk. Test with seeded cross-tenant canaries.
- Minimum controls: write gateway, provenance on every record, trust tier, quarantine state, as-of rollback, read audit, purge cascade.

### Gaps
- I found no independent test of poisoning against graph-based enterprise memory. Attack papers mostly cover small research agents.

## 8. How does a completed run become reusable knowledge?

### Takeaway
The pattern is trace → scope → cluster → synthesise → gate → human review → versioned release → drift monitoring. The best documented example is Neo4j's preview skill distiller. Independent evidence is cautious: distilled skills often fail to transfer, and raw trajectories can beat them, so keep the evidence and gate hard.

### Cited Findings

**Documented pipeline: NAMS skill distillation** [V, Labs preview], 6 Aug 2026
- Seven stages: scope → snapshot (locked, settled memory) → consolidate (cluster recurring actions, separate effective patterns from anti-patterns by outcome) → graph (step topology derived *deterministically* from traces) → synthesise (**the only LLM stage**) → gates → persist pending human review. — [Portable skills](https://neo4j.com/blog/genai/from-agent-memory-to-portable-skills/)
- Gates: grounding above 0.9, coverage of recurring patterns above 0.6, coherence (two procedures are split, not blended), spec lint and PII checks. Claims without sources are dropped. Under three recorded steps it falls back to prose. — [Portable skills](https://neo4j.com/blog/genai/from-agent-memory-to-portable-skills/)
- Evidence links: `GROUNDED_IN` edges from skill claims to source memory. Drift check: compare the step's expected tool status with current tool calls; repair only the failing step and issue a patch version, or flag a full re-distil. — [Portable skills](https://neo4j.com/blog/genai/from-agent-memory-to-portable-skills/)
- Stated limits: grounding "is not a guarantee of truth", and documented execution is gated dry-run planning, not autonomous running. — [Skills docs](https://neo4j.com/labs/agent-memory/explanation/skills/)

**Second design: consolidation loop** [V], 24 Sep 2026
- `Learning -[:TAGGED_WITH]-> TaskPattern`; `Skill -[:DERIVED_FROM]-> Learning`; `SkillVersion` keeps history. Each learning passes a safety screen and a consistency judge (merge, reject, supersede). Defaults: at least four eligible learnings, 24-hour cooldown, at least two learnings per new skill, pattern similarity 0.80. — [consolidation loop](https://neo4j.com/blog/genai/from-memory-to-behavior-skills-user-profiles-and-the-consolidation-loop/)
- Once a skill is live, its source fragments leave ordinary recall; if a source is retracted, the affected skill is flagged. Human review is **optional** here and skills go live automatically by default, unlike NAMS. — [consolidation loop](https://neo4j.com/blog/genai/from-memory-to-behavior-skills-user-profiles-and-the-consolidation-loop/)

**Research evidence** (abstracts)

| Finding | Direction | Source |
|---|---|---|
| Inducing reusable workflows raised relative success 24.6% (Mind2Web) and 51.1% (WebArena) | For | [AWM, 2409.07429](https://arxiv.org/abs/2409.07429), Sep 2024 |
| Skills with activation, execution and termination conditions plus a verification gate improved reuse | For | [Skill-Pro, 2602.01869](https://arxiv.org/abs/2602.01869), Feb 2026 |
| Compiling successful traces into parameterised state-machine skills improved success and cut turns | For | [SkillDisCo, 2606.26669](https://arxiv.org/abs/2606.26669), Jun 2026 |
| Typed skill graphs raised pass rate from 53% to 67% over prose on 27 tasks. These were *human-written* skills compiled to graphs, not distilled ones | For structure | [AIP, 2606.04781](https://arxiv.org/abs/2606.04781), Jun 2026 |
| Agents "rarely form robust reusable skills"; raw trajectories often beat distilled skills; more skills add drift and clutter (180 tasks, ten model configurations) | **Against** | [SkillEvolBench, 2605.24117](https://arxiv.org/abs/2605.24117), May 2026 |
| Skills beat workflow memory by 6.06 points, mainly by stabilising action, not by adding facts | Mixed | [2608.14036](https://arxiv.org/abs/2608.14036), Aug 2026 |

### Inferences
**Recommended promotion path** (synthesis)

| Stage | Action | Exit test |
|---|---|---|
| 0 Capture | immutable trace with evidence | schema-valid, actor and versions present |
| 1 Label | attach outcome, human edits, overrides, cost | outcome known, not assumed from completion |
| 2 Sanitise | remove PII, secrets and instruction-like text; set trust tier | scan passes |
| 3 Distil | route by type: fact → KG proposal; rule gap → policy owner; procedure → skill; exception → context graph only | every claim cites a source |
| 4 Evaluate | replay on held-out cases, against no-skill **and** raw-trace baselines; include adversarial and permission tests | beats both, no regressions |
| 5 Approve | domain owner reviews a diff with evidence | named approver |
| 6 Release | versioned, signed, scoped; shadow, then limited rollout | live metrics hold |
| 7 Monitor | drift by source, policy version or tool schema; usage and outcome | auto-suspend on breach |
| 8 Retire | supersede or purge, cascade to dependants | no live references |

- Outcome labels are the scarce input. A completed run is not a successful one.
- Route by knowledge type. Pushing everything into "skills" or everything into "facts" loses information.
- Keep raw traces linked even after release. SkillEvolBench suggests abstraction discards useful cues, so agents may need to fall back to an example.
- Use auto-promotion only for low-risk, reversible items (formatting, tool tips). Anything touching money, policy, access or customers needs an owner.

### Gaps
- No production data was found on promotion rates, reviewer effort, or how many distilled skills survive over time.
- SkillEvolBench and Skill-Pro point in different directions. Settings differ and I read only abstracts, so the conflict is unresolved.

## 9. Cross-cutting: components to build and key caveats

### Takeaway
A minimal platform needs about a dozen components. The distinctive ones are the identity crosswalk, the decision-trace contract, the memory write gateway and the promotion pipeline. The graph database itself is the replaceable part.

### Cited Findings
- Neo4j's six Context Engine layers (process, domain, data products, physical systems, tools, runtime knowledge) are a usable vendor-neutral checklist, though the product is in private preview. — [announcement](https://neo4j.com/blog/news/neo4j-context-engine/)
- Forrester's requirements: entity layer needs authoritative sources, ownership and lifecycle; trace layer needs provenance, versioning, access control and supersession. — [Forrester](https://www.forrester.com/blogs/context-graphs-are-a-convergence-not-an-invention/)

### Inferences

| # | Component | Build / buy lean | First version |
|---|---|---|---|
| 1 | Source and data-product registry | buy or extend catalogue | 5–10 sources with owners |
| 2 | Ontology and glossary studio | configure | propose / approve / version |
| 3 | Structured mapping or virtual graph | buy | one domain |
| 4 | Document extraction with provenance | buy, tune | top document types |
| 5 | Identity crosswalk | **build** (IP) | exact ID, then fuzzy, then review |
| 6 | Semantic metrics layer | buy; exchange through Ossie | top 20 metrics |
| 7 | Policy-as-graph | **build** (IP) | rules with IDs and versions |
| 8 | Decision-trace contract and store | **build** (IP) | one decision type |
| 9 | Memory service with write gateway | buy + wrap | three stores, trust tiers |
| 10 | Retrieval gateway (hybrid, MCP, ACL) | build thin | user identity passed through |
| 11 | Distil–evaluate–promote pipeline | **build** (IP) | human-approved only |
| 12 | Evaluation, drift and audit | buy tracing, build tests | golden cases plus canaries |

- Suggested starting wedge: one exception-heavy, digitally recorded process with explicit rules (credit exceptions, discount approvals, AP disputes). This is where Forrester and Verdantix think the thesis is strongest.
- Suggested positioning: lead with auditability and consistency, which are defensible now. Do not promise autonomous learning or a decision moat.

### Gaps
- The build/buy column and first-version sizes are my judgement, not sourced figures.
- Pricing and total cost of ownership were not researched.
