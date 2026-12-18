# Ingestion and knowledge-extraction engine: messy enterprise data to a trusted graph (as of 18 Dec 2026)

Reading guide. **[V]** = vendor claim or a vendor-authored benchmark. **[S]** = taken from a search-result summary, page not opened in full; verify before quoting. Everything else was read from the source page, PDF or figure. arXiv items are preprints unless a venue is named. "Inferences" are this researcher's design judgements, not sourced facts.

## 1. What exactly does Netflix's entropy reduction ladder do?

### Takeaway
Five rungs, cheapest and most deterministic first: regex, catalogue validation, API enrichment, LLM classification into a closed vocabulary, then probabilistic correlation. The transferable idea is the narrow typed output contract plus an authoritative catalogue gate. Netflix publishes no accuracy, cost or MTTR results, so it is a design pattern, not proof of benefit.

### Access note
The Netflix/Medium URL returned HTTP 403. The full text was read from an [RSS mirror (noise.getoto.net)](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/) and the ladder and correlation figures were viewed directly on Medium's image CDN. The ladder rungs exist **only in a figure**, so text-only summaries miss them. [Original URL](https://netflixtechblog.com/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale-421392cf5adf). Published 16 Oct 2026; authors Prasanna Vijayanathan and Renzo Sanchez-Silva.

### Cited Findings
**The ladder** ([ladder figure](https://cdn-images-1.medium.com/max/1024/1*6w2aBzfjw69aM92HpbBaAA.png))

| Rung | Badge in figure | What it does |
|---|---|---|
| 1 Deterministic extraction | REGEX | Trace IDs, incident refs, user mentions; same input gives same triples |
| 2 Catalog validation | 49K APPS | Fuzzy match, then validate against the software catalogue |
| 3 API enrichment | User Directory + PD | User IDs to identity, teams, on-call; live APIs in, typed triples out |
| 4 LLM classification | CLAUDE | Stochastic model, constrained JSON, deterministic predicate |
| 5 Probabilistic correlation | ENGINE | DFS over weighted signals: deploy, error, alert, incident |

- Entropy is defined as the proportion of information still trapped in unstructured form. Each step is non-deterministic, but the aggregate is claimed to be deterministic — [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)
- Output constraint example: `category IN [incident, question, discussion, decision]`, `sentiment IN [positive, neutral, negative, urgent]` — [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)

**Enrichers (agents as entropy reducers)** — all from the [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)
- Dozens of enrichers. Contract: fetch noisy input, analyse (may be stochastic), emit typed triples, return success plus triple count. Each reads what earlier enrichers wrote.
- Three invariants: every entity has an `rdf:type`; every URI follows one naming scheme; the catalogue gates every `ops:Application`.
- Run **sequentially** (load, add, save) to avoid race conditions, accepting slower wall-clock time. External calls are best-effort: a slow API degrades the harvest, never blocks it.
- About 49,000 catalogue entries. Unvalidated strings (usernames, team names, scraped dependency names) never become applications. No generic "Service" type.
- Dependency edges are capped in both directions so popular services do not dominate the graph.

**Correlation engine**
- 13 signal types: log error, metric anomaly, slow trace, failed trace, alert, incident, deployment, config change, experiment, autoscale, commit, end-to-end bottleneck, error pattern — [correlation figure](https://cdn-images-1.medium.com/max/1024/1*jVcQa_dQRUXtWwxNgoVepA.png)
- Score = time_proximity x 0.6 + severity x 0.4; 10-minute window; chains under 0.6 discarded. Known causal pairs weighted 0.9: deployment to log error, config change to metric anomaly, alert to incident, failed trace to incident — [correlation figure](https://cdn-images-1.medium.com/max/1024/1*jVcQa_dQRUXtWwxNgoVepA.png)
- Example chain: commit, 14 min, deployment, 3 min, ConnectionTimeout, 2 min, p99 alert, 5 min, incident; confidence 0.87 — [correlation figure](https://cdn-images-1.medium.com/max/1024/1*jVcQa_dQRUXtWwxNgoVepA.png)
- Role is to "propose with evidence, not to make conclusions"; chains are stored with the graph records behind them — [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)

**Knowledge flywheel** — Observe (collect signals), Enrich (typed triples), Infer (find patterns), Adapt (patterns become detection rules), once per harvest cycle. The "40% of SEV-2s" and "30% of deployment issues" figures are illustrations, not results — [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)

**Storage, scale, numbers** — [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)
- RDF, OWL, SHACL, SPARQL. QuipuDB, an in-house distributed quad store on Rust `redb`. Full Turtle dump per harvest for archive and diffing. Twelve namespaces.
- Over 2bn requests/day and up to 38m log events/second. The example investigation took about 4 hours, of which an hour or two was context assembly.

**Eight lessons** — model identity first (one authoritative catalogue per entity kind); ontology as code via pull requests; separate concepts from instances; open standards; constrain stochastic tools with a type system (the one they "would defend hardest"); best-effort ordered enrichment; model human reasoning, since the most valuable edges came from discussion; humans approve fixes, enrichers and ontology changes — [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)

**Independent caution** — no measured accuracy, resolution-time or cost figures; temporal correlation can mislead; access control, retention and provenance of stored incident reasoning are not addressed — [ZenML LLMOps database](https://www.zenml.io/llmops-database/ontology-driven-observability-for-agentic-root-cause-analysis). Press coverage: [InfoQ, 13 Nov 2026](https://infoq.com/news/2026/11/netflix-ai-driven-observability)

### Inferences
- **"Deterministic" is overstated.** A closed vocabulary guarantees valid form, not truth: the model can still pick the wrong category. Re-running the LLM can give a different triple. Real reproducibility needs persisted outputs keyed by input, model and prompt version.
- The 0.6/0.4 weights look hand-set. The figure's first hop (14 min) exceeds the stated 10-minute window, so the window's scope is unclear.
- Generalised ladder for any business domain: patterns and parsers; master-data catalogue gate; system-of-record lookup; constrained model call; probabilistic linking (entity resolution and cross-event correlation). Process analogues for the correlation rung: PO to goods receipt to invoice to dispute; contract change to ticket spike to churn.
- Sequential single-writer enrichment is fine for one domain but will not scale to a multi-tenant factory. Partition by entity key and keep order within a partition.

### Gaps
- No published precision/recall, LLM cost, triple count or harvest duration. A third-party rebuild on public data exists but [returned 403](https://levelup.gitconnected.com/building-an-agentic-knowledge-graph-for-billions-of-events-9348cf08bc50).

## 2. What is the best extraction pattern per source type?

### Takeaway
Do not send structured sources through an LLM. Map relational and SaaS data declaratively, parse spreadsheets as formula graphs, template logs, and reserve model calls for documents and conversations. Parse quality and schema size, not the LLM tier, decide document accuracy.

### Cited Findings
**Relational databases and warehouses**
- Ontop translates SPARQL into SQL over R2RML mappings (virtual graph) and can also materialise all triples [S] — [Ontop paper, Semantic Web journal](https://journals.sagepub.com/doi/10.3233/SW-160217). Survey literature: virtualisation is query-aware but supports fewer source types; materialisation is flexible but generates unneeded triples [S] — [Arenas-Guerrero thesis](https://oa.upm.es/89079/1/JULIAN_ARENAS_GUERRERO.pdf)
- [V][S] Salesforce Data 360 zero copy federates queries over JDBC or reads Iceberg files directly, with optional cached acceleration — [Salesforce](https://www.salesforce.com/data/connectivity/zero-copy/). Direct file federation with Snowflake-managed Iceberg tables via Horizon Catalog is listed as public preview — [Salesforce blog](https://www.salesforce.com/blog/data360-snowflake)
- CDC: Debezium incremental snapshots read tables in primary-key chunks (default 1,024 rows) while streaming continues, and discard buffered rows superseded by a streamed change. Each event carries LSN, txId and timestamps. Tables without a primary key under default replica identity emit **no update or delete events** — [Debezium PostgreSQL docs](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)

**SaaS applications and chat**
- Slack: commercially distributed non-Marketplace apps get 1 request/minute and 15 objects per request on `conversations.history` and `conversations.replies`; internal customer-built and Marketplace apps are exempt [S] — [Slack changelog](https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps). Existing installs were covered from 3 March 2026 [S] — [Slack FAQ](https://api.slack.com/changelog/2025-05-terms-rate-limit-update-and-faq)
- Graphiti/Zep extracts edges from conversation episodes with resolved relative dates and validity intervals — [Zep paper, Jan 2025](https://arxiv.org/abs/2501.13956) [V authors]

**Documents: parsing**
- [V: LlamaIndex authors, own product ranks first] ParseBench, about 2,000 pages from 1,180 documents, overall score: LlamaParse Agentic 84.9 (about 1.2c/page), LlamaParse Cost Effective 71.9 (under 0.4c), Gemini 3 Flash 71.0, Reducto 67.8, Azure Document Intelligence 59.6, Docling 50.6, Google Document AI 50.4, AWS Textract 47.9. On tables alone Azure scores 86.0 and Textract 84.6 against Docling 66.4; on charts Azure scores 1.6 — [ParseBench, Apr 2026](https://arxiv.org/html/2604.08538v3)
- Azure Document Intelligence list price: about $1.50 per 1,000 pages for Read, $10 for Layout/prebuilt, $30 for custom extraction [S, secondary source] — [Rework comparison 2026](https://resources.rework.com/tools/ai-data-infra/best-document-parsing-apis-for-llms-2026)

**Documents: schema-guided extraction**
- [V: LlamaIndex authors] ExtractBench, 370 enterprise documents, 4,869 pages, 67 types. Receipts and invoices are largely solved (11 of 14 systems score above 89 F1). Cost ranges from 0.2c to 34c per page — [ExtractBench, Jul 2026](https://arxiv.org/pdf/2607.29677)
- Same paper: commercial VLMs silently drop rows on long documents. Gemini 3.5 Flash recall falls from 87.7 (short) to 26.5 (long) while precision stays at 83.7 — [ExtractBench](https://arxiv.org/pdf/2607.29677)
- Same paper: a pricier model is not reliably better. GPT-5.4 Nano, GPT-5.4 Mini and GPT-5.5 score 74.9, 85.2 and 88.7 F1 at 0.21c, 0.72c and 6.86c per page; Gemini is flat (79.6, 79.8, 78.2) from 0.17c to 3.83c; Claude tiers score about 30 — [ExtractBench](https://arxiv.org/pdf/2607.29677)
- A different benchmark with the same name (Contextual AI): 51% valid JSON, 4.6% aggregate pass rate, and 0% valid output on a 369-field schema across all models tested [S] — [ExtractBench, Feb 2026](https://arxiv.org/html/2602.12247)

**Excel**
- Formula graphs are DAGs: ranges point to the formula cell, and precedents/dependents come from traversal [S] — [TACO, 2023](https://arxiv.org/pdf/2302.05482)
- `xl-marinade` 0.8.1 (25 Nov 2026, Apache-2.0) extracts formula cells as nodes and references as edges into SQLite: cross-sheet references, named ranges, VBA mutation edges, formula families, per-edge provenance, and diffs. Deterministic with no network calls; LLM narration is optional — [PyPI](https://pypi.org/project/xl-marinade/)
- SpreadsheetLLM compresses sheets for LLMs: 25x average compression, 78.9% F1 on table detection, about 96% token cost reduction — [Microsoft, 2024](https://arxiv.org/pdf/2407.09025). It addresses layout, not formula lineage [S].

**Logs and traces**
- On LogHub-2.0 (50.4m logs, 14 systems), from the LibreLog authors — [LibreLog](https://arxiv.org/html/2408.01585v3):

| Parser | Group accuracy | Parsing accuracy | Total time |
|---|---|---|---|
| Drain | 0.843 | 0.468 | 1.60 h |
| LILAC (LLM + cache) | 0.829 | 0.678 | 16.38 h |
| LibreLog (Llama3-8B) | 0.872 | 0.854 | 5.94 h |
| LLMParser (T5-Base) | 0.635 | 0.751 | 258.20 h |

- OpenTelemetry gives ready-made identity: the `service.namespace`, `service.name`, `service.instance.id` triplet must be globally unique, and all three are stable — [OTel semantic conventions](https://opentelemetry.io/docs/specs/semconv/registry/entities/service/)

### Inferences
**Recommended pattern by source**

| Source | First-choice pattern | What enters the graph | Where an LLM is justified |
|---|---|---|---|
| Relational, Snowflake | Introspect schema, keys and query logs; map declaratively; virtualise by default and materialise only hot entities and keys | Master entities, keys, relationships, metric definitions, lineage | Draft mappings and column descriptions for approval |
| Salesforce, Jira, ServiceNow | Connector + webhook/CDC + periodic reconciliation; field mapping | Accounts, cases, issues, owners, links, **ACLs** | Free-text fields only |
| Confluence, SharePoint | Incremental sync, section-aware chunking, keep ACL and version | Page, section, owner, links, mentioned entities | Definitions, policies, decisions |
| Siebel and other legacy | Database-level CDC or scheduled extract; treat the repository/business-object layer as the schema | As relational | Decoding cryptic columns and codes |
| Contracts, policies | Layout parse, classify, schema-guided extraction per clause type with span citation | Parties, dates, obligations, clause nodes | Yes; small schemas, several passes |
| Invoices, POs | Deterministic EDI/XML first; else prebuilt model; verify with arithmetic and PO match | Header, lines, matches | Exceptions only |
| Excel | Formula graph extraction + table detection; collapse repeated formulas to families | Named inputs, outputs, formula families, cross-file links; not every cell | Naming and explaining a calculation |
| Chat | Thread-level grouping, relevance filter first, closed-vocabulary classification, then decision extraction | Decision, hypothesis, owner, superseded-by | Yes, after filtering |
| Logs, traces | Drain3 templates, OTel attributes; keep raw data in the observability store | Services, dependency edges (capped), templates, anomalies, incidents | Naming unseen templates, then cache |

- Throughput check from the table above: Drain is about 8,750 logs/second and LibreLog about 2,360/second on the authors' setup. Against Netflix's 38m events/second, per-line LLM or graph writes are not viable. Template, aggregate, then graph the exceptions.
- Drain's failure mode is wrong templates rather than wrong grouping, so use it to group and spend one LLM call per *new template*, not per line.
- For long list-type documents, add a **completeness check** (row count, totals, sequence gaps). Precision alone will look healthy while most rows are missing.
- Split wide schemas. Both ExtractBench papers point to breadth and length as the main failure drivers.
- Rate limits make the Slack route a product decision: ship as a customer-installed internal app or get Marketplace approval.

### Gaps
- No source found for Siebel-specific knowledge-graph extraction; that row is engineering judgement. Siebel's availability of supported CDC should be checked with the client's database licence.
- No benchmark for LLMs extracting formula dependencies, and no peer-reviewed benchmark for decision extraction from enterprise chat.
- No neutral parser ranking; the largest 2026 benchmarks are authored by a vendor.

## 3. Should all text become nodes and edges?

### Takeaway
No. Keep text in a hybrid (keyword + vector) index and put metadata, resolved key entities, typed high-value facts and chunk links in the graph. Full triple extraction costs roughly 12x the corpus in tokens, loses answer content, and pays off mainly on multi-hop and corpus-wide questions.

### Cited Findings
**Negative results for graph-only approaches**
- Independent study ([RAG vs. GraphRAG, Feb 2025](https://arxiv.org/html/2502.11371v2)), Llama 3.1-8B / 70B:

| Method | NQ F1 | HotpotQA F1 | MultiHop-RAG acc. |
|---|---|---|---|
| Plain RAG | 64.8 / 68.2 | 60.0 / 63.9 | 67.0 / 65.8 |
| Triples only | 34.3 / 28.5 | 25.0 / 30.7 | 41.2 / 51.0 |
| Triples + text | 50.3 / 53.9 | 42.6 / 48.8 | 48.5 / 54.6 |
| Community GraphRAG, local | 63.0 / 65.4 | 61.7 / 64.6 | 69.0 / 71.2 |
| Community GraphRAG, global | 54.5 / 55.1 | 45.2 / 47.0 | 64.4 / 65.7 |
| HippoRAG 2 | 61.0 / 64.0 | 63.0 / 64.9 | 70.3 / 69.9 |

- Only **about 65.8% (HotpotQA) and 65.5% (NQ) of answer entities exist in the extracted graph** — [same](https://arxiv.org/html/2502.11371v2)
- Combining both helps most: integrating RAG and GraphRAG reached 77.6 on MultiHop-RAG, about 6.4 points above the best single method; routing between them reached 72.3 — [same](https://arxiv.org/html/2502.11371v2)
- LLM-as-judge comparisons flip with presentation order, sometimes completely — [same](https://arxiv.org/html/2502.11371v2). This weakens "win-rate" claims from judge-only studies.

**Where graphs help** — [GraphRAG-Bench, "When to use Graphs in RAG", Jun 2025, rev. Feb 2026](https://arxiv.org/html/2506.05690v3), Novel set, accuracy %

| Method | Fact retrieval | Complex reasoning | Summarise | Tokens per query | Index tokens, 56k-token book |
|---|---|---|---|---|---|
| RAG + rerank | 60.9 | 42.9 | 51.3 | 879 | n/a |
| HippoRAG 2 | 60.1 | 53.4 | 64.1 | 1,008 | 329,993 |
| MS-GraphRAG | 49.3 | 50.9 | 64.4 | 38,707 local / 331,375 global | 654,673 |
| LightRAG | 58.6 | 49.1 | 48.9 | 100,832 | 474,172 |
| LazyGraphRAG | 51.7 | 49.2 | 58.3 | not given | 591,150 |
| Fast-GraphRAG | not captured | not captured | not captured | 4,204 | 251,817 |

- The graph advantage nearly vanishes on that paper's Medical set (RAG 64.7 / 58.6 / 65.8; HippoRAG 2 66.3 / 62.0 / 63.1; MS-GraphRAG 38.6 / 47.0 / 41.9) — [same](https://arxiv.org/html/2506.05690v3)
- **Conflict:** Microsoft says LazyGraphRAG indexing costs the same as vector RAG and 0.1% of full GraphRAG, by using noun-phrase extraction rather than an LLM [V] — [Microsoft Research, Nov 2024](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/). GraphRAG-Bench measured 591k index tokens for it, close to full GraphRAG. Probably a different implementation; unresolved. Microsoft's quality claim rests on one 5,590-article news corpus, synthetic queries and an LLM judge.

**Agentic search narrows but does not close the gap**
- RAGSearch benchmark ([Apr 2026](https://arxiv.org/html/2604.09666)), dense vs best graph backend, training-free GraphSearch agent: NQ 58.3 vs 61.2; HotpotQA 38.2 vs 58.6; MuSiQue 13.3 vs 55.3. Single-shot general QA gap averages only about 0.5 points.
- Graph build cost per 1m corpus tokens in that paper: GraphRAG $13.19, RAPTOR $6.38, HypergraphRAG $3.93, HippoRAG 2 $2.85, LinearRAG $0 API cost — [same](https://arxiv.org/html/2604.09666)
- Keyword tools inside an agent reached over 90% of traditional RAG performance with no vector database [S] — [Feb 2026](https://arxiv.org/abs/2602.23368)
- Grep generally beat vector retrieval on 116 LongMemEval questions, but the harness mattered more than the retriever [S] — [May 2026](https://arxiv.org/abs/2605.15184)

**Cheaper graph construction works**
- SAP: dependency parsing reached 61.87% vs 65.83% for GPT-4o extraction (94%) and 50.80% for dense retrieval, on 550 PDFs (about 2,000 chunks) and 150 questions [V: own data]. It produced 39,155 nodes and 47,613 relations. No time or cost figures are reported despite the cost claim — [SAP, Jul 2025](https://arxiv.org/html/2507.03226v3)
- Lightfoot: one extraction call per passage. On MuSiQue (11,402 passages) index cost was $1.64, against $2.23 HippoRAG 2, $4.89 fast-graphrag and about $9.50 LightRAG; Microsoft GraphRAG cost about 18x Lightfoot. No significant answer-accuracy difference from HippoRAG 2. Single author at a vendor, v4 dated 14 Dec 2026 — [Lightfoot](https://arxiv.org/pdf/2611.11010)

**Extraction fidelity**
- Financial reports: strict string matching flagged 65.2% of subjects as hallucinated; adding an LLM judge cut that to 1.6%, so most were wording variants rather than inventions. An ontology induced from the document reached 100% conformance; a hand-written one caused up to 10.6% relation violations. No recall reported, and the judge was hand-checked on only 10 decisions — [KTH, Feb 2026](https://arxiv.org/html/2602.11886v1)

### Inferences
**Option comparison**

| Option | Build cost | Best for | Main weakness | Verdict |
|---|---|---|---|---|
| Metadata-only graph + hybrid index | Near zero LLM | Ownership, lineage, access filters, fact lookup | Weak multi-hop inside text | Tier 0 for everything |
| Lexical graph (document, chunk, entity) | Low; NLP or GLiNER | Provenance, expansion around hits, deletion | Edges say "mentioned", not "why" | Tier 1 default |
| Typed ontology-bound facts for selected classes | Medium | Contracts, obligations, policy, decisions; agent actions | Needs ontology and review | Tier 2 for high-value types |
| HippoRAG 2 style (phrases + passages) | Medium | Multi-hop QA | Open vocabulary, not governed | Optional retrieval index |
| Community summaries (MS-GraphRAG) | High | "What are the themes?" | Costly refresh and deletion | Bounded, stable corpora |
| Open triples for all text, text discarded | High | Little | Loses about a third of answer entities | Avoid |
| Agentic file search | Zero build | Small or fast-changing corpora, code | Slow, variable, no entity identity | Always offer as a tool |

- **Promotion rule:** a fact moves from text to graph only when at least one holds: an agent will act on it; it joins two systems; it must be approved or audited; it changes over time and history matters; it is queried repeatedly. Otherwise leave it as text with entity links.
- Retrieval indexes (open vocabulary, rebuildable) and the governed knowledge graph (ontology-bound, approved) should be separate stores or namespaces. Mixing them contaminates the trusted layer.
- Public benchmarks do not test the main enterprise value of a graph: joining systems by identity, access control, lineage and audit. The evidence above argues against graph-for-all-text, not against the graph.

### Gaps
- Test corpora are tiny: GraphRAG-Bench's largest scaling test was about 1.1m tokens. No independent result at 10m+ enterprise documents was found.
- GraphRAG-Bench has an internal inconsistency: the "small corpus" RAG row of its scaling table repeats the Medical scores rather than the Novel ones. Treat its scaling conclusions with caution.

## 4. How should the escalation ladder be costed and calibrated?

### Takeaway
Escalate per item, not per pipeline, and stop at the first rung that passes validation. With late-2026 small-model batch prices, one LLM pass is cheap; page parsing, frontier models on every item and above all human review drive cost.

### Cited Findings
- Claude batch prices per million tokens (input/output): Haiku 5.5 $0.05/$0.25 (prompts up to 100k tokens), Sonnet 5.5 $1/$5, Opus 5.5 $2/$10 — [Anthropic pricing, read 18 Dec 2026](https://platform.claude.com/docs/en/about-claude/pricing)
- GLiNER2, 205m parameters, runs on CPU: zero-shot CrossNER F1 0.590 vs GPT-4o 0.599 and GLiNER-M 0.615. Classification latency 130 to 208 ms for 5 to 50 labels, vs 358 to 463 ms for GPT-4o — [GLiNER2, Jul 2025](https://arxiv.org/pdf/2507.18546) [V authors]
- Fine-tuned small models can match prompted large ones for entity matching [S] — [UvA cross-dataset study](https://pure.uva.nl/ws/files/331179344/A_Deep_Dive_Into_Cross-Dataset_Entity_Matching_with_Large_and_Small_Language_Models.pdf)
- LLM matching cost per 1,000 pairs: GPT-5 Nano $0.71 (F1 89.6), GPT-4o $2.71 (97.5), Claude Opus 4.5 $8.60 (97.8), GPT-5.2 Pro $21.83 (98.1); rules baseline F1 85.8 — [OpenSanctions Pairs, 2026](https://arxiv.org/html/2603.11051)

**Calibration**
- Miscalibration **changes direction by document type**: GPT-4.1 was underconfident on structured FDA labels and overconfident on free-text radiology reports. Conformal thresholds therefore ranged from about 0.06 to 0.99. At a 90% target, coverage was 88.5 to 90.8% with 9.2 to 11.5% of items rejected for review (FDA) — [Mar 2026](https://arxiv.org/html/2603.00924v1)
- That method needs token log-probabilities, which the paper says several frontier models do not expose — [same](https://arxiv.org/html/2603.00924v1)
- Plain verbalised confidence is overconfident and predicts failure poorly [S] — [2023 study](https://arxiv.org/pdf/2306.13063)

### Inferences
**Ladder for a generic factory**

| Rung | Tools | Accept when | Escalate when |
|---|---|---|---|
| 0 Skip | Content hash, dedupe, relevance and sensitivity filter | Unchanged or out of scope | New or changed |
| 1 Patterns | Regex, dictionaries, schema maps, checksums, parsers | Format and check digit valid | Candidate found but unvalidated |
| 2 Catalogue | Exact key, then RapidFuzz shortlist + catalogue lookup | One candidate, clear margin to runner-up | Several or none |
| 3 System of record | API/SQL lookup of owner, status, hierarchy | Attributes agree | Conflict |
| 4 Statistical | Splink; embeddings for candidate generation only | Above the upper threshold | Grey band |
| 5 Small model | GLiNER2, fine-tuned classifier | Calibrated score passes for this class | Low score or unseen class |
| 6 LLM, closed schema | Small model in batch, then larger | Schema, SHACL, quote-in-source and cross-field checks pass | Check fails, or two passes disagree |
| 7 Human | Review queue | Decision recorded and fed back as a label | n/a |

**Illustrative cost per 1,000 documents.** ASSUMPTIONS, not measurements: 5 pages per document, 600 tokens/page, 1,500 prompt tokens, 600 output tokens, batch prices above; 10 candidate facts per document; $50/hour reviewer; 25 to 70 seconds per fact (from [Gao et al.](https://arxiv.org/pdf/1907.09657)). Full-graph rows apply GraphRAG-Bench's measured token amplification for MS-GraphRAG (9.6x input, 2.1x output).

| Item | Haiku 5.5 | Sonnet 5.5 | Opus 5.5 |
|---|---|---|---|
| One schema-bound pass | $0.38 | $7.50 | $15.00 |
| Full GraphRAG-style index | $3.03 | $60.54 | $121.08 |

| Non-LLM item | Cost |
|---|---|
| Layout parsing, 5,000 pages at $10/1,000 | $50 |
| Human review of 5% of facts (500) | $174 to $486 (3.5 to 9.7 hours) |
| Human review of 100% of facts | $3,470 to $9,720 |

What this shows:
- Review rate is the largest lever. Cutting it from 5% to 2% saves more than switching the extraction model.
- Skip layout parsing where a native text layer exists.
- Choose the model on measured field accuracy; token price matters only at the larger tiers or with many passes.

**Entity-matching example** (assumed 20m candidate pairs after blocking 1m records): sending all pairs to an LLM costs $14,200 to $172,000 at $0.71 to $8.60 per 1,000. Sending a 1% grey band costs $142 to $1,720.

**Setting thresholds**
1. Label 200 to 500 items per (source type, predicate) pair; never one global threshold.
2. Set the upper cut from the required precision of that predicate's consequence (a payment term needs more than a topic tag).
3. Calibrate (isotonic, Platt or conformal) on held-out data and recheck after any model, prompt, parser or ontology change.
4. Prefer verifiable signals to self-reported confidence: quote found in source, agreement between two passes, catalogue hit, arithmetic check, SHACL pass.
5. Always auto-accept a small random share into audit, or errors above the threshold stay invisible.

### Gaps
- No public study measures a full seven-rung cascade end to end. The grey-band share (1%) and the review share (5%) must be measured on client data.
- No measured RapidFuzz or embedding cost per 1,000 items was collected; they are treated as negligible compute, which is an assumption.

## 5. How should entity resolution be built?

### Takeaway
Block, score probabilistically, use an LLM only in the grey band, and cluster with guards. Store match decisions as reversible evidence behind a stable canonical ID. Pairwise accuracy is near its ceiling; blocking, clustering and review are where systems fail.

### Cited Findings
- One million records imply about 500bn comparisons. Splink advises many strict blocking rules over a few loose ones, and counting comparisons before running — [Splink blocking guide](https://moj-analytical-services.github.io/splink/topic_guides/blocking/blocking_rules.html)
- Splink uses Fellegi-Sunter with no training data needed; stated to link 1m records on a laptop in about a minute and to support 100m+ on Spark or similar [S: project claim, not a benchmark] — [PyPI](https://pypi.org/project/splink)
- Zingg learns blocking and matching from interactively labelled pairs, natively on Spark, and emits a cluster ID [S] — [Zingg README](https://github.com/zinggAI/zingg)
- Senzing [V][S]: resolves each record against an entity profile, is "sequence neutral", and can split entities when new evidence arrives — [Senzing](https://senzing.com/how-entity-resolution-works-with-senzing/). List price: $187,200/year for 100m records, $1,195,200 for 1bn; updates and searches are not counted [S] — [pricing](https://senzing.com/pricing). An AWS Marketplace listing shows different figures, so get a quote.
- OpenSanctions Pairs (755,540 pairs, 293 sources): the production rule matcher had 99.95% recall but about 75% precision; GPT-4o lost about 4 F1 points on an entity-disjoint split (97.5 to 93.4), so random splits flatter results. An 8B open model fell from 88.3 F1 on Latin pairs to 59.4 on cross-script pairs — [paper](https://arxiv.org/html/2603.11051)
- That paper's authors point to blocking, clustering and uncertainty-aware review as the remaining problem — [same](https://arxiv.org/html/2603.11051)
- Adding an LLM only for ambiguous pairs on top of a probabilistic linker significantly reduced clerical review [S: abstract, no figures seen] — [ISI World Statistics Congress 2025](https://www.isi-next.org/abstracts/submission/3897/view/)
- Clustering records directly in a prompt cut LLM calls up to 5x at similar cost [S] — [LLM-CER, Jun 2025](https://arxiv.org/pdf/2506.02509)
- **Chained over-merging is real:** embedding-similarity clustering joined names differing only by number ("47 films" with "48 films"); 1,692 entities were affected in a 30,000-product catalogue. A simple number guard fixed most of it — [Lightfoot](https://arxiv.org/pdf/2611.11010)

### Inferences
- **Model:** immutable source records; `SAME_AS` assertions with score, method, version and reviewer; a computed cluster; a canonical ID that points at the cluster. Merging never rewrites source records, so un-merge means retracting an assertion and recomputing one component.
- **Canonical IDs:** use the system of record's key where one exists (customer, supplier, employee, application). Otherwise mint an opaque ID; never derive it from a mutable name. On a split, the larger or older cluster keeps the ID; publish a redirect/tombstone event for the rest.
- **Survivorship is per attribute**, not per record: source priority, then recency, then completeness. Keep losing values as alternates with provenance.
- **Guards:** cannot-link rules (different tax ID, different number, different country of registration), a maximum cluster size, and a review trigger when one weak edge joins two large clusters.
- Never use embedding similarity alone to merge; use it to propose candidates.
- **Order of build:** gated catalogues first (applications, customers, suppliers, products), then people, then free-text concepts.
- **Tool choice:** Splink for a transparent, licence-free default; Zingg where labelled pairs and Spark suit; Senzing where real-time resolution and explainability justify the licence.

### Gaps
- No independent head-to-head of Splink, Zingg and Senzing was found. Zingg's persistent-ID behaviour between runs was not confirmed.

## 6. How should provenance, confidence, time, quarantine and contradictions be modelled?

### Takeaway
Store assertions, not bare facts. Each carries a source span, method and version, confidence, four timestamps and a status. Contradictions close or coexist with earlier assertions; they never overwrite them.

### Cited Findings
- Zep/Graphiti tracks four timestamps per edge: created and expired in system time, valid and invalid in real-world time. An LLM compares new edges with related ones; on a temporal conflict the old edge is closed at the new edge's start, and **newer information always wins** — [Zep paper](https://arxiv.org/pdf/2501.13956) [V authors]
- Netflix stores confidence beside each claim and keeps the evidence records behind every correlation chain — [mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)
- Chunk-level provenance on every derived record is what enables exact deletion — [Lightfoot](https://arxiv.org/pdf/2611.11010)

### Inferences
- **Minimum assertion envelope:** subject, predicate, object; source URI, version and character span; extractor, model, prompt and ontology versions; raw and calibrated confidence; `valid_from/valid_to`, `recorded_at/superseded_at`; status (candidate, quarantined, approved, rejected, superseded); reviewer; sensitivity label and ACL inherited from source.
- In RDF this fits named graphs or RDF-star/RDF 1.2 plus PROV-O; in a property graph, put the envelope on edges or reify important facts as nodes.
- **"Newest wins" is unsafe in an enterprise.** A chat message should not override a signed contract. Resolve by authority of source for that predicate, then validity time, then recency. If authority ties, keep both, flag the conflict and route to the owner.
- **Quarantine on:** SHACL failure, unresolved entity, quote absent from source, confidence in the grey band, conflict with an approved fact, or suspected prompt injection. Agents must not read quarantined assertions by default.
- Give agents the status and confidence in the response, and let action-taking agents read approved assertions only.

### Gaps
- No measured comparison of source-authority against recency conflict policies was found.

## 7. How does the engine stay current: change, deletion and re-extraction?

### Takeaway
Treat every derived record as a deterministic function of cached per-chunk extractions plus versions. Updates, erasure and ontology changes then become dependency invalidation rather than rebuilds. Design choice matters enormously: deleting 10% of one corpus took 9 to 14 seconds in some designs and 3.7 hours in another.

### Cited Findings
- **Deletion** of 1,140 of 11,402 documents: Lightfoot 14 s, 0 model calls, store identical to a fresh rebuild; HippoRAG 2 9 s, 0 calls, exact here but not on a product catalogue; LightRAG 13,294 s and 2,187 calls; fast-graphrag has no deletion API — [Lightfoot](https://arxiv.org/pdf/2611.11010)
- Of 17 open-source GraphRAG frameworks reviewed, five offer document deletion and none documents or tests equality with a never-ingested state — [same](https://arxiv.org/pdf/2611.11010)
- Deduplicating chunks by text is a deletion trap: HippoRAG 2 removed passages still owned by surviving products — [same](https://arxiv.org/pdf/2611.11010)
- CocoIndex [V docs]: memoises by input, **code** and tracked context such as the model; reprocesses only changed items; reuses embeddings of unchanged chunks; deletes rows whose source disappears; safe to re-run after interruption — [CocoIndex docs](https://cocoindex.io/docs/getting_started/overview)
- FalkorDB GraphRAG SDK [V docs]: SHA-256 per document with no-op on match; stages new chunks then cuts over; removes only orphaned entities; facts backed by several documents survive. Concurrent updates to the same document are unsupported, and a new ontology needs a **forced** re-extraction — [FalkorDB docs](https://docs.falkordb.com/graphrag/incremental-updates.md)
- Debezium emits a delete event then a tombstone with a null value for log compaction [S] — [Red Hat Debezium guide](https://docs.redhat.com/en/documentation/red_hat_integration/2023.q2/html/debezium_user_guide/applying-transformations-to-modify-messages-exchanged-with-kafka). Events can repeat records already captured by a snapshot, so consumers must tolerate duplicates — [Debezium docs](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- **Erasure:** the EDPB's report (adopted 10 Feb 2026, [32 authorities](https://www.edpb.europa.eu/system/files/2026-02/edpb_cef-report_2025_right-to-erasure_en.pdf)) lists back-ups as a distinct problem and says it may issue more guidance on what "without undue delay" means there. Controllers are told to verify erasure and be able to demonstrate it. It also flags weak anonymisation used in place of deletion.

### Inferences
**Cache key:** `hash(chunk content) + parser version + extractor/prompt/model version + ontology-module version`.

| Change | Invalidate | Expensive part avoided |
|---|---|---|
| Source row or document edited | Its changed chunks and their assertions; affected clusters | Unchanged chunks |
| Source deleted or erased | All assertions with only that provenance; embeddings; caches; summaries; approval logs holding personal data | Re-extraction |
| Ontology: rename or relabel | Mapping only | No LLM call |
| Ontology: new class or property | Only document types likely to contain it | Full corpus |
| Ontology: split or tightened class | Assertions of that class; re-classify from cached spans | Re-reading documents |
| New model or prompt | Nothing automatically; shadow-run a sample, compare, then backfill by value | Blind re-run |
| Matching rule change | Re-score cached pairs; emit merge/split events | Extraction |

- **Staleness:** TTL per predicate (on-call hours, org chart weeks, contract terms event-driven). Expiry lowers trust and triggers re-verification; it should not delete.
- **Nightly reconciliation** against source counts and key lists is needed because webhooks and CDC miss events, and tables without primary keys emit no deletes.
- **Backfills:** separate low-priority queue and budget cap; write to a shadow graph version; diff; canary; switch a pointer. Order by query demand, not by age.
- **Erasure:** maintain a subject-to-source-to-derived index, avoid free-text LLM summaries of personal data (they cannot be cleanly unpicked), and produce a verifiable deletion receipt. Legal review is needed; this is not legal advice.
- Netflix's full Turtle dump per harvest is good for debugging but conflicts with erasure unless dumps expire or are crypto-shredded.

### Gaps
- No public benchmark of re-extraction cost after ontology version changes was found.

## 8. How do humans approve at scale?

### Takeaway
Nobody can review every fact: measured effort implies only about 50 to 145 facts per person-hour. Have people approve *schemas, mappings, rules and batches*, use statistical sampling for facts, and reserve item-by-item review for high-consequence or uncertain cases.

### Cited Findings
- Fitted human effort: about 45 seconds to identify an entity plus 25 seconds to check each triple. Cluster sampling (several facts per entity) cut annotation cost by up to 60% on static graphs and up to 80% when re-evaluating evolving ones — [Gao et al., Amazon/Duke, VLDB 2019](https://arxiv.org/pdf/1907.09657)
- Their example audits took about 3.9 hours for 174 separate triples, against about 1.5 hours for 178 triples grouped under 24 entities — [same](https://arxiv.org/pdf/1907.09657)
- Manual curation is estimated at $2 to $6 per triple; automatic creation is 15 to 250 times cheaper (older, assumption-based) [S] — [Paulheim](https://typeset.io/pdf/how-much-is-a-triple-estimating-the-cost-of-knowledge-graph-kuazcrqsk2.pdf)
- Hybrid human + LLM validation improved F1 by 5% with minimal human involvement [S] — [Tsaneva et al. 2025](https://www.boa.unimib.it/retrieve/b33d79d4-138c-4b90-9445-f2fa655929e5/Tsaneva-2025-Information%20Processing%20and%20Management-VoR.pdf)
- A conformal gate sent 9 to 13% of extractions to review at a 90% coverage target — [Mar 2026](https://arxiv.org/html/2603.00924v1)

### Inferences
**Approval tiers**

| Tier | Examples | Gate |
|---|---|---|
| A Structural | New class, relation, mapping, matching rule | Owner approves via pull request; impact preview |
| B High consequence | Payment terms, obligations, access, regulated data | Human per item, or two independent checks plus sampling |
| C Medium | Ownership, dependencies | Auto-accept above threshold; batch sampling |
| D Low | Topic tags, mentions | Auto-accept; drift monitoring |

- **Throughput:** 3,600/25 = 144 facts/hour at best; 3,600/70 = about 51 when each needs fresh context. Ten full-time reviewers (6 productive hours) clear about 3,000 to 8,600 facts/day. Size the escalation rate to that, not the reverse.
- **Queue priority:** consequence x uncertainty x downstream use x age. Group by entity and by *error pattern*, so one decision ("always map 'Ltd' variants") closes hundreds of items.
- **Batch acceptance:** sample each (source, predicate, extractor version) batch; accept if the lower confidence bound exceeds the target; otherwise quarantine the whole batch and fix the rule.
- Show the source span, competing candidates and the effect of approval. Seed known-wrong items to detect rubber-stamping.
- Every decision becomes a label: it tunes thresholds, adds catalogue aliases or becomes a regex. The flywheel's measure is the **share of items resolved at rungs 0 to 3 rising over time**.

### Gaps
- No published enterprise data on review-queue throughput, reviewer agreement or active-learning savings for ontology approval was found.

## 9. What reference architecture follows?

### Takeaway
An event-driven pipeline with immutable raw storage, a versioned extraction cache, an assertion store as the source of truth, and graph, vector and search stores as rebuildable projections.

### Cited Findings
- Pipeline properties with direct precedent: typed enricher contract, ordered enrichment, best-effort externals ([Netflix mirror](https://noise.getoto.net/2026/10/16/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale/)); memoisation on input and code ([CocoIndex](https://cocoindex.io/docs/getting_started/overview)); staged cut-over with hash written last ([FalkorDB](https://docs.falkordb.com/graphrag/incremental-updates.md)); source log position for ordering ([Debezium](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)); derived state as a pure function of cached extractions ([Lightfoot](https://arxiv.org/pdf/2611.11010))

### Inferences
```
Sources: RDBMS/Snowflake | SaaS | Docs | Excel | Chat | Logs/Traces
   |  virtualise / zero-copy ----------------------------------+
   v                                                            |
[1 Connect]    CDC, webhooks, sync; ACL + source version        |
[2 Land]       immutable raw store, content hash, PII tag       |
   v  event log (key = source record ID)                        |
[3 Parse]      layout | formula graph | Drain3/OTel | threads   |
[4 Extract]    ladder rungs 0-6 + extraction cache              |
[5 Resolve]    block -> score -> grey-band LLM -> cluster       |
[6 Validate]   SHACL, catalogue gate, span check, conflicts     |
      | pass              | fail or uncertain                   |
      |                   v                                     |
      |             [7 Quarantine + review queue] -> labels --+ |
      v                   | approved                          | |
[8 Assertion store: bitemporal, provenance, status] <---------+ |
      | projections (rebuildable)                               |
      +-> Knowledge graph  +-> Vector/BM25 index  +-> Lakehouse |
[9 Serve]      MCP/API: status, confidence, citations, ACL <----+
[10 Correlate + learn]  patterns -> proposed rules -> stage 7
Cross-cutting: ontology registry (Git) | orchestrator | lineage | evals | cost | audit
```

| Concern | Recommended default | Alternatives |
|---|---|---|
| Event backbone | Kafka-compatible log | Cloud queues for smaller estates |
| CDC | Debezium | Warehouse streams, Fivetran/Airbyte |
| Orchestration | Temporal for long-running and human-wait steps; Dagster or Airflow for batch assets | CocoIndex for index maintenance |
| Raw and cache | Object store + Iceberg | Delta |
| Assertion store | Postgres or Iceberg tables | Quad store with named graphs |
| Graph | RDF store if cross-organisation semantics and SHACL matter; property graph if traversal and developer adoption matter | Both, projected from the assertion store |
| Text index | Hybrid BM25 + vector + reranker | Agentic file search |

**Idempotency and ordering**
- Deterministic assertion ID: hash of (source version, span, predicate, extractor version, ontology version). Upsert by ID, so at-least-once delivery is harmless.
- Order by source log position or version, never arrival time. Partition by source record for extraction and by blocking key for resolution.
- Dead-letter queue per stage; replay from the raw store; circuit breaker on LLM spend.

**Observability (minimum set)**
- Rung share and cost per accepted fact, by source and predicate.
- Precision from continuous random audit; completeness checks for lists.
- Quarantine rate, review queue age, override rate; merge and split counts and largest cluster size.
- Freshness lag (source change to served fact); deletion lag with proof.
- Ontology drift: share of extractions with no matching class, which feeds ontology proposals.

**Build order**
1. One business process, two structured systems and one document type; catalogue gate and IDs first.
2. Hybrid text index and lexical graph with ACLs.
3. Typed extraction for a few high-value fact classes plus a review queue.
4. Entity resolution beyond the catalogue; contradiction handling; incremental deletes.
5. Correlation and flywheel, once labels and audit data exist.

**Decisions to carry into the main report**
1. Text stays text; identity, metadata and consequential facts go to the graph.
2. The assertion store, not the graph, is the system of record.
3. Catalogue gating precedes any LLM extraction.
4. Budget for people, not tokens: the review rate sets the running cost.
5. Deletion and re-extraction are day-one requirements, since retrofitting provenance is impractical.
6. Publish measured accuracy per fact class. Netflix did not, and buyers will ask.

### Gaps
- Product choices in the table are judgement calls, not benchmarked here. Licence terms were not checked, except `xl-marinade`.
- Physical scale limits (assertions per second, graph size) need a proof of concept.
