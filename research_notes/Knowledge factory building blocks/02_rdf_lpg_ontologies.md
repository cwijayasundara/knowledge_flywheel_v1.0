# Knowledge graph representation (RDF vs LPG) and ontology strategy

As of 18 December 2026. Evidence tags: **[P]** primary/spec/docs/repo, **[I]** independent or academic, **[V]** vendor or vendor-adjacent claim, **[S]** secondary or search-summary only (page not read in full). "BG" = background knowledge, not verified in this session.

**Access notes on the three mandated sources**
- *Neo4j "The Ontologies You Shouldn't Build Yourself"* (Medium): **HTTP 403, not read.** No mirror found. Only search-snippet metadata was recovered: author Konrad Kaliciński, 2 July 2026, covers SNOMED, FIBO, LKIF, Gene Ontology "and the rest", who owns them, which industries use them, and when reuse beats rolling your own — [Medium URL](https://medium.com/neo4j/the-ontologies-you-shouldnt-build-yourself-a-field-guide-for-knowledge-graph-builders-7088dab7c37c) [S]. **Do not attribute any detailed decision rule to it.** The build/reuse rule below is ours.
- *Netflix UDA*: the original returned 403, but a syndicated copy, two W3C mailing-list posts by the lead designer, and InfoQ were read.
- *NVIDIA auto-ontology*: repo cloned and read (no code executed).

---

## 1. What is the state of the RDF stack?

### Takeaway
RDF is the stronger *interchange, identity and governance* stack, but the 1.2 generation is **not finished**: RDF 1.2 is at Candidate Recommendation, while SPARQL 1.2 and SHACL 1.2 are Working Drafts. Build on RDF 1.1 / SPARQL 1.1 / SHACL 2017 today and treat 1.2 as an upgrade path.

### Cited Findings

**Standards status**

| Standard | Role | Status (Dec 2026) |
|---|---|---|
| RDF 1.2 Concepts | Data model, triple terms | Candidate Recommendation *Draft*, 16 Nov 2026 — [W3C](https://www.w3.org/TR/rdf12-concepts/) [P] |
| SPARQL 1.2 Query | Query | Working Draft, 17 Dec 2026; the current Recommendation is still SPARQL 1.1 (21 Mar 2013) — [W3C](https://www.w3.org/TR/sparql12-query/) [P] |
| SHACL 1.2 (Core, Inference Rules, Node Expressions, SPARQL, UI, Profiling) | Validation, rules | All Working Drafts; Core WD 17 Dec 2026 — [W3C Data Shapes WG](https://www.w3.org/groups/wg/data-shapes/activity/2026/) [P] |
| SHACL | Validation | Recommendation, 20 Jul 2017 — [W3C](https://www.w3.org/TR/shacl/) [P] |
| OWL 2 Profiles (EL, QL, RL) | Tractable inference subsets | Recommendation, 11 Dec 2012 — [W3C](https://www.w3.org/TR/owl2-profiles/) [P] |
| SKOS | Taxonomies, thesauri | Recommendation, 18 Aug 2009 — [W3C](https://www.w3.org/TR/skos-reference/) [P] |
| PROV-O | Provenance | Recommendation, 30 Apr 2013 — [W3C](https://www.w3.org/TR/prov-o/) [P] |
| R2RML | Relational-to-RDF mapping | Recommendation, 27 Sep 2012 — [W3C](https://www.w3.org/TR/r2rml/) [P] |
| RML | Mapping for CSV/JSON/XML etc. | Community Group draft (16 Mar 2026), explicitly *not* on the Standards Track — [RML-Core](https://kg-construct.github.io/rml-core/spec/docs/) [P] |
| JSON-LD 1.1 | Developer-friendly serialisation | Recommendation, 16 Jul 2020 — [W3C](https://www.w3.org/TR/json-ld11/) [P] |
| DCAT 3 | Data catalogue | Recommendation, 22 Aug 2024 — [W3C](https://www.w3.org/TR/vocab-dcat-3/) [P] |

**What RDF 1.2 changes**
- A *triple term* is a triple used as the **object** of another triple. A *reifier* is the subject of an `rdf:reifies` triple and can carry further properties (confidence, source, validity). The proposition is not asserted unless separately stated — [RDF 1.2 Concepts, 16 Nov 2026](https://www.w3.org/TR/rdf12-concepts/) [P].
- One proposition can have several reifiers, so two sources can make the same claim with different provenance — [same](https://www.w3.org/TR/rdf12-concepts/) [P].
- There are two conformance levels, Full (triple terms) and Basic (none). 1.1 data is valid 1.2-basic data — [same](https://www.w3.org/TR/rdf12-concepts/) [P].

**Engines and market**
- *Popularity, not quality*, DB-Engines Dec 2026: MarkLogic 3.91, Neptune 3.03, Stardog 2.59, GraphDB 2.41, Jena TDB 2.28, Virtuoso 2.27. Neo4j scores 45.15 — [RDF stores](https://db-engines.com/en/ranking/rdf+store), [graph DBMS](https://db-engines.com/en/ranking/graph+dbms) [I, proxy metric].
- Neo4j's score fell 6.61 points in a year while Stardog's rose 0.86 — [DB-Engines, Dec 2026](https://db-engines.com/en/ranking/graph+dbms) [I].
- Consolidation: Semantic Web Company (PoolParty) and Ontotext (GraphDB) merged as Graphwise in Oct 2024 — [Intelligent CIO, 23 Oct 2024](https://www.intelligentcio.com/apac/2024/10/23/semantic-web-company-and-ontotext-merge-to-create-knowledge-graph-and-ai-powerhouse-graphwise/) [S]. Altair acquired Cambridge Semantics (2024) — [KMWorld](https://www.kmworld.com/Articles/News/News/Altair-acquires-Cambridge-Semantics-marrying-data-analytics-and-AI-with-knowledge-graph-power-163879.aspx) [S]. Samsung acquired Oxford Semantic Technologies, the RDFox maker — [Enterprise Knowledge](https://enterprise-knowledge.com/?p=22218) [S].
- Open source health (GitHub API, 18 Dec 2026): [Apache Jena](https://github.com/apache/jena), [QLever](https://github.com/ad-freiburg/qlever) and [Ontop](https://github.com/ontop/ontop) (5.5.0, Feb 2026) are Apache-2.0; [RDF4J](https://github.com/eclipse-rdf4j/rdf4j) is BSD-3. All four were pushed to in Nov-Dec 2026 [P].
- Wikidata's query service is moving from Blazegraph to QLever, with migration running 2026-2027 — [Phabricator](https://phabricator.wikimedia.org/T430911), [WDQS manual](https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual) [S].

### Inferences
- RDF 1.2 reifiers would close the long-standing "edge properties" gap with LPG, but production use needs engine support. Until then, named graphs plus PROV-O are the portable way to carry provenance.
- Avoid new Blazegraph deployments. RML is usable but is not a standard.

### Gaps
- No engine-by-engine support matrix for RDF 1.2 was found. Test this in vendor selection.
- Profile meaning (BG): EL = large terminologies, QL = query rewriting to SQL, RL = rule engines. OWL is open-world, SHACL behaves closed-world.
- Commercial pricing was not researched.

---

## 2. What is the state of the LPG stack?

### Takeaway
LPG now has an ISO query language (GQL), native vectors and, in Neo4j from June 2026, GA graph-level schema enforcement, so "LPG has no schema" is out of date. Portability is still partial. Two assumptions to correct: **SQL/PGQ did not ship in PostgreSQL 19**, and **Kuzu is archived**.

### Cited Findings

**Neo4j / Cypher / GQL**
- Cypher 25 supports most mandatory ISO/IEC 39075:2024 GQL features and many optional ones; a few mandatory ones remain unsupported — [Neo4j GQL conformance](https://neo4j.com/docs/cypher-manual/25/appendix/gql-conformance/) [P/V].
- **GRAPH TYPE** was preview in 2026.02 and **GA in 2026.06**. It declares and enforces node-label existence and relationship source/target label constraints across the graph, as an *open* schema — [Cypher 25 changelog](https://neo4j.com/docs/cypher-manual/25/deprecations-additions-removals-compatibility/) [P].
- A native `VECTOR` type arrived in 2025.10, vector `SEARCH` in `MATCH` in 2026.01, and full-text `SEARCH` in 2026.09 — [same](https://neo4j.com/docs/cypher-manual/25/deprecations-additions-removals-compatibility/) [P].
- GRAPH TYPE couples schema definition and enforcement. SHACL separates them, so one shape file can serve transactions, CI and audits — [Neo4j developer blog, GraphAware CTO](https://neo4j.com/blog/developer/neo4j-graph-type-a-pragmatic-comparison-with-the-rdf-shacl-world/) [V, S].
- PG-Schema (2023) is the basis for extending schema support in GQL — [SIGMOD Record, 2026](https://sigmodrecord.org/publications/sigmodRecord/2606/pdfs/03_Principles_Hidders.pdf) [I, S].

**Graph in relational and cloud databases**
- **PostgreSQL 19 does not include SQL/PGQ.** It was committed in March 2026, then reverted on 7 Sep 2026 across 49 commits and 124 files; the commit states no reason — [PostgreSQL commit b1f106c](https://git.postgresql.org/gitweb/?p=postgresql.git;a=commit;h=b1f106c80cbeb18d3a0219994d98a51a6eca8ede) [P]. The PG 19 release notes (released 19 Nov 2026) do not mention it — [release notes](https://www.postgresql.org/docs/19/release-19.html) [P]. PostgreSQL 20 is the earliest it could return — [Neon](https://neon.com/postgresql/postgresql-19/sql-pgq-graph-queries) [V]. Many 2026 blog posts still say it shipped.
- Apache AGE (openCypher on Postgres) is Apache-2.0; the latest listed release is a PG18 *release candidate*, v1.8.0-rc0 (9 Jul 2026) — [GitHub](https://github.com/apache/age) [P].
- Spanner Graph has been GA since 30 Jan 2025, with GQL and SQL interoperability over tables mapped to a graph — [Google](https://cloud.google.com/blog/products/databases/spanner-graph-is-now-ga) [V, S]. Built-in algorithms are listed as Preview — [release notes](https://docs.cloud.google.com/spanner/docs/release-notes?hl=en) [P, S].
- Amazon Neptune supports Gremlin and openCypher for property graphs and SPARQL for RDF, as separate model choices — [AWS docs](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html) [P].

**Kuzu and other engines**
- Kuzu's repo was archived on 10 Oct 2025 — [GitHub](https://github.com/kuzudb/kuzu) [P]. Apple agreed to buy the company on 9 Oct 2025 — [University of Waterloo](https://uwaterloo.ca/computer-science/news/waterloo-based-graph-database-start-up-kuzu-acquired-apple), [BetaKit](https://betakit.com/?p=400841) [S].
- The LadybugDB fork is active: MIT licence, v0.23.1 on 29 Nov 2026, about 2,000 stars — [GitHub](https://github.com/LadybugDB/ladybug) [P]. Competitor ArcadeDB criticises such forks as lacking funding and a roadmap — [ArcadeDB](https://arcadedb.com/blog/neo4j-alternatives-in-2026-a-fair-look-at-the-open-source-options/) [V, competitor].
- FalkorDB and Memgraph are active, but GitHub detects no standard licence (NOASSERTION) — [FalkorDB](https://github.com/FalkorDB/FalkorDB), [Memgraph](https://github.com/memgraph/memgraph) [P].

### Inferences
- For a vendor-neutral offering, write a repository interface over GQL/openCypher-compatible queries. Keep Neo4j-specific features (GRAPH TYPE, `SEARCH`, GDS) behind adapters.
- Legal should review FalkorDB and Memgraph licences before embedding them in a commercial product.

### Gaps
- TigerGraph was not researched beyond benchmarks. BigQuery Graph status was not confirmed. The ISO page blocked access.

---

## 3. Head-to-head: RDF vs LPG

### Takeaway
RDF wins on global identity, interchange, portable validation and formal inference. LPG wins on paths, algorithms, developer ergonomics and talent pool. LLM query-generation evidence favours Cypher without examples, but the gap nearly closes with good example retrieval, so it should not decide the architecture.

### Cited Findings

| Dimension | RDF | LPG | Evidence |
|---|---|---|---|
| Identity | Global IRIs | Often application-scoped ids | [AWS Neptune team, ISWC 2024](https://ceur-ws.org/Vol-3828/paper29.pdf) [P; vendor of both] |
| Edge properties | Reification; RDF 1.2 reifiers (CR) | Native | [RDF 1.2](https://www.w3.org/TR/rdf12-concepts/), [AWS](https://ceur-ws.org/Vol-3828/paper29.pdf) |
| Paths | Property paths, but binding and returning a path is hard or impossible | First-class | [AWS](https://ceur-ws.org/Vol-3828/paper29.pdf) |
| Schema and validation | SHACL, portable | GRAPH TYPE, engine-specific | [SHACL](https://www.w3.org/TR/shacl/), [Neo4j](https://neo4j.com/docs/cypher-manual/25/deprecations-additions-removals-compatibility/) |
| Inference | OWL/RDFS/rules in-standard | No built-in semantics; app code | [AWS](https://ceur-ws.org/Vol-3828/paper29.pdf) |
| Federation | Built into SPARQL | Vendor features | [AWS](https://ceur-ws.org/Vol-3828/paper29.pdf) |
| Typical buyer | Data architects | Application developers | [AWS](https://ceur-ws.org/Vol-3828/paper29.pdf) |
| Popularity | 2-4 points per engine | Neo4j 45.15 | [DB-Engines, Dec 2026](https://db-engines.com/en/ranking/graph+dbms) |

**LLM query generation**
- **SM3-Text-to-Query** (NeurIPS 2024; same medical data in four databases). Best model at each setting, execution accuracy — [arXiv 2411.05521, Tables 3-4](https://arxiv.org/pdf/2411.05521) [I]:

| Setting | SQL | Cypher | SPARQL | MongoDB |
|---|---|---|---|---|
| Schema, 0-shot | 47.05% | 34.45% | 3.30% | 21.55% |
| Schema, 5-shot fixed | 57.50% | 57.07% | 30.49% | 40.35% |
| 5-shot retrieved by similarity (GPT-3.5) | 88.55% | 78.30% | 75.75% | 78.70% |

- The authors link this to training data: 673K SQL, 33K Cypher and 6K SPARQL Stack Overflow posts — [same](https://arxiv.org/pdf/2411.05521) [I]. Models are 2024-era (GPT-3.5, Llama 3, Gemini 1.0).
- **UniQGen** (2026; same Freebase graph on Neptune): GraphQ F1 is Cypher 0.803 vs SPARQL 0.769; WebQSP F1 is SPARQL 0.794 vs Cypher 0.788. The winner depends on schema shape — [arXiv 2605.00845](https://arxiv.org/html/2605.00845) [I].
- **CypherBench**: GPT-4o reached 60.18% execution accuracy; no model under 10B parameters passed 20% — [arXiv 2412.18702](https://arxiv.org/html/2412.18702v2) [I, S].

**Does an ontology or semantic layer improve accuracy?**
- data.world: GPT-4 zero-shot accuracy was 16.7% on SQL and 54.2% over a knowledge graph of the same insurance data (2023) — [arXiv 2311.07509](https://arxiv.org/pdf/2311.07509) [V]. Adding ontology-based query checks and LLM repair gave 72.55% (2024) — [arXiv 2405.11706](https://arxiv.org/pdf/2405.11706) [V].
- **The baseline has since moved.** dbt's April 2026 rerun on its ACME Insurance subset (11 questions, 20 runs): raw text-to-SQL is now 64.5%. With modelled data, text-to-SQL reached 84-90% and the semantic layer 98-100% — [dbt, 7 Apr 2026](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) [V].
- In dbt's test the semantic layer fails with an error when out of scope, whereas text-to-SQL can return plausible wrong numbers — [same](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) [V].
- Across three frontier models and 100 questions, adding a semantic-layer *document* raised accuracy 17-23 points (45.5-50.5% to 67.7-68.7%); model choice made no significant difference — [arXiv 2604.25149](https://arxiv.org/abs/2604.25149) [I, S; author affiliations not checked].

**Performance**
- LDBC SNB Interactive audited results are dominated by LPG or native engines: e.g. Galaxybase 135,335 ops/s at SF1000 (30 Sep 2026). The only RDF entry, GraphDB at SF30 (Jan 2023), shows 3-12 ops/s. No Neo4j entry is listed — [LDBC](https://ldbcouncil.org/benchmarks/snb/interactive) [I audit, vendor-sponsored runs]. Hardware and configurations differ, so this is **not** a clean RDF-vs-LPG ratio.
- LDBC policy: unaudited numbers must not be presented as LDBC Benchmark Results — [LDBC fair use](https://ldbcouncil.org/benchmarks/fair-use-policies) [P]. TigerGraph says its own page is unaudited — [TigerGraph](https://www.tigergraph.com/benchmark/) [V, S].
- Sparqloscope, Wikidata truthy (~8B triples), geometric mean per query: QLever 2.3 s, Virtuoso 10 s, MillenniumDB 23 s, GraphDB 108 s, Blazegraph 124 s, Jena 216 s — [Freiburg, ISWC 2025](https://ad-publications.informatik.uni-freiburg.de/ISWC_sparqloscope_BKTU_2025.slides.pdf) [V: authors build QLever; S]. A separate study also found QLever fastest of four — [CEUR Vol-4108](https://ceur-ws.org/Vol-4108/paper3.pdf) [I, S]. Commenters dispute Virtuoso's tuning — [Phabricator](https://phabricator.wikimedia.org/T206560) [S].

### Inferences
- Invest in **retrieved query examples, validated query templates and ontology-based checks** before switching graph model: in SM3, example retrieval moved SPARQL about 52 points, far more than the Cypher-SPARQL gap.
- Do not headline "3x accuracy from knowledge graphs". The defensible claim: *explicit business semantics raise accuracy by roughly 8-23 points on current models (dbt and arXiv 2604.25149 above), and make failures visible*.
- RDF engine choice matters more than RDF vs LPG in many cases (about 100x spread within Sparqloscope).

### Gaps
- No 2026 frontier-model, same-data SPARQL-vs-Cypher agent benchmark with ontology on and off. **This is a good R&D item for the offering.**
- No independent total-cost comparison or reliable skills-market data was found.

---

## 4. When to use which, hybrids, and when no graph is needed

### Takeaway
Default to a **hybrid**: a small, standards-based semantic control plane (RDF/SHACL/SKOS, or at least exportable to it) with projections into whatever serves the workload (warehouse, LPG, search, API). Start relational when hops are shallow. Adopt a dedicated graph engine only when depth, concurrency or algorithms require it.

### Cited Findings

**Netflix UDA: the best-documented hybrid pattern (12 June 2025)**
- Problem: duplicated models, inconsistent terms, data-quality issues and weak connectivity. Response: model once, then project everywhere — [syndicated Netflix post](https://noise.getoto.net/tag/rdf/) [P, via syndication].
- They chose RDF and SHACL but hit four limits: no guidance on organising named graphs, ownership or governance (`owl:imports` covers only ontologies); SHACL assumes global URIs and one data graph; no shared authoring practice; weak tooling for modular team ownership — [same](https://noise.getoto.net/tag/rdf/) [P].
- **Named-graph-first:** every named graph conforms to a governing model, itself a named graph — [same](https://noise.getoto.net/tag/rdf/) [P]. Each is also owned by a team — [Bertails, W3C list, June 2025](https://lists.w3.org/Archives/Public/public-shacl/2025Jun/0025.html) [P].
- **Upper** is a self-describing, self-validating metamodel of keyed entities, attributes and relationships, extended monotonically. It hides RDF from domain teams — [syndicated post](https://noise.getoto.net/tag/rdf/) [P]. Plain SHACL as the modelling tool "didn't work well"; SHACL is now one projection — [Bertails](https://lists.w3.org/Archives/Public/public-shacl/2025Jun/0027.html) [P].
- They tried GraphQL first and rejected it as a data-modelling language — [Bertails on HN, 14 June 2025](https://news.ycombinator.com/item?id=44275575) [P].
- **Projections** generate GraphQL and Avro schemas (and Iceberg tables via Data Mesh). **Mappings** link concepts to containers in both directions, enabling discovery and automated data movement — [syndicated post](https://noise.getoto.net/tag/rdf/) [P].
- **Instance data mostly stays in source containers**; materialising it in the graph was listed as future work — [same](https://noise.getoto.net/tag/rdf/) [P].
- Consumers: PDM (controlled vocabularies on SKOS, with SKOS terms hidden) and Sphere (concept search that generates SQL) — [same](https://noise.getoto.net/tag/rdf/) [P].

**Other named deployments**

| Organisation | Choice | Facts |
|---|---|---|
| SAP | RDF + SHACL + named graphs | Production KG, hundreds of millions of triples. Each "data package" bundles content, metadata, SHACL and documentation graphs. Scoping queries gave up to ~12-14x speedups on some queries and almost none on others. Embeddings and LLM output are versioned as *derived packages* — [ISWC 2026 industry paper](https://ceur-ws.org/Vol-4348/paper9.pdf) [P] |
| Airbnb | LPG (JanusGraph/Gremlin on DynamoDB) | ~7B nodes, 11B edges, 4-8 hop queries; P95 read 2.1 s to 1.0 s after leaving a SaaS graph database — [Airbnb, 19 May 2026](https://airbnb.tech/infrastructure/scaling-airbnbs-identity-graph-with-a-unified-knowledge-graph-infrastructure/) [P] |
| Wikimedia | RDF/SPARQL | Blazegraph to QLever, 2026-27 — [Phabricator](https://phabricator.wikimedia.org/T430911) [S] |
| Gates Foundation | LPG (Neo4j) | Strategic Intelligence Platform, ~4,000 staff, 2026 — [ZenML LLMOps DB](https://www.zenml.io/llmops-database/enterprise-knowledge-graph-platform-for-agentic-ai-retrieval) [S] |
| Bosch | Virtual KG (Ontop) over manufacturing data | [ISWC 2020](https://www.inf.unibz.it/~calvanese/papers/guze-etal-ISWC-2020.pdf) [P, S] |
| NVIDIA auto-ontology | Postgres + pgvector, **no graph DB** | [GitHub](https://github.com/NVIDIA/auto-ontology) [P] |

**Bridges between the two stacks**
- *Neptune OneGraph*: loads LPG and RDF into one graph queried with openCypher — [AWS, ISWC 2024](https://ceur-ws.org/Vol-3828/paper29.pdf) [V]. openCypher over RDF is in **Neptune Analytics** (Aug 2024) — [AWS](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-neptune-analytics-opencypher-queries-graphs) [V, S]. Named graphs and blank nodes were still future work in 2024 — [paper](https://ceur-ws.org/Vol-3828/paper29.pdf) [P]. No 2026 update found.
- *neosemantics (n10s)*: RDF import/export and SHACL validation for Neo4j. It is a Labs plugin, self-hosted only, **not available on Aura** — [Neo4j Labs](https://neo4j.com/labs/neosemantics/) [P, S]. Still maintained: release 2025.06.1 on 16 June 2026 — [GitHub](https://github.com/neo4j-labs/neosemantics) [P].
- *Virtual KG*: Ontop rewrites SPARQL to SQL over relational sources, using R2RML or native mappings, with optional materialisation — [Ontop/W3C wiki](https://www.w3.org/2001/sw/wiki/Ontop) [S]. A recent case combined Ontop with Trino to leave sources in place — [CEUR](https://ceur-ws.org/Vol-4293/paper17.pdf) [I, S].

**Platform vendors are converging on "semantic layer + ontology + MCP"**
- **Databricks Unity Ontology** (announced 16 Dec 2026, evolved from Genie Ontology): *modelled* knowledge governed by stewards plus *learned* snippets; agents can draft pages into a review queue; **RDF and OWL import/export**, with Ossie "coming soon"; Ontology Manager is GA — [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai) [V]. Snippets carry authority scores based on source, usage and freshness, and respect catalogue permissions — [docs, 15 Dec 2026](https://docs.databricks.com/aws/en/genie/genie-ontology) [P].
- **Microsoft Fabric IQ ontology** (preview): entity types, relationships, rules and actions bound to data — [Microsoft Learn](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview) [P, S].
- **Apache Ossie** (formerly Open Semantic Interchange) entered the Apache Incubator on 22 June 2026; a YAML standard for metrics, dimensions and joins — [Apache Incubator](https://incubator.apache.org/projects/ossie.html), [Ossie](https://ossie.apache.org/) [P, S].
- **Neo4j's** own knowledge-layer reference stores the ontology in the LPG as `DataProduct` and `SchemaEntity` nodes with a generic `RELATES` edge, not OWL — [Neo4j, 10 Nov 2026](https://neo4j.com/blog/graph-database/build-a-knowledge-layer-map-your-data-with-an-ontology/) [V].

**When a graph is not needed**
- Capital One's rule of thumb: Postgres is probably enough if the graph fits in one instance's memory, traversals stay under 3-4 hops and concurrency is modest. Re-evaluate when any two apply: multi-million nodes, 5+ hops, hundreds of simultaneous graph queries, or heavy interactive algorithms — [Capital One Software, 9 June 2026](https://capitalonesoftware.com/blog/graph-database-evaluation) [V, sells Snowflake tooling].
- GraphRAG vs plain RAG with reranking (GPT-4o-mini, novels): fact retrieval 60.1 vs 60.9 (no gain); complex reasoning 53.4 vs 42.9; summarisation 64.4 vs 51.3. Tokens per query ranged from about 1.1x (HippoRAG2) to 377x (MS-GraphRAG global) — [arXiv 2506.05690, ICLR 2026](https://arxiv.org/html/2506.05690v3) [I].
- NVIDIA says direct SQL may be enough for one well-modelled source and a fixed question set — [auto-ontology README](https://github.com/NVIDIA/auto-ontology) [P].

### Inferences

**Decision rules (our synthesis)**

| If the dominant need is... | Choose |
|---|---|
| Exchange across organisations, regulated vocabularies, formal inference, long-lived identifiers | RDF + SHACL (OWL 2 profile only if a named inference is needed) |
| Deep traversal, path explanation, algorithms, agent/context memory, app-team ownership | LPG |
| Answers from governed warehouse metrics | Semantic layer (Ossie/dbt/Unity); no graph DB |
| Shallow relationships, one team, early stage | Postgres + pgvector, recursive CTEs or AGE. Do not plan on PG 19 SQL/PGQ |
| Sources cannot be copied | Virtual KG (Ontop) or catalogue-level mappings |
| Fact lookup in documents | Hybrid search with reranking; add a graph only for multi-hop or corpus-level questions |

**Reference hybrid for the knowledge factory**
1. **Control plane** (small, slow-changing, versioned in Git): concepts, SKOS taxonomies, SHACL shapes, mappings, ownership. One named graph per module, with a governing model and an owner.
2. **Projections** (generated, not hand-written): Neo4j GRAPH TYPE, SQL/dbt/Ossie YAML, JSON Schema for LLM extraction, API schemas, MCP tool descriptions.
3. **Operational context graph** (large, fast-changing): LPG or Postgres, holding entities, events, decisions and traces with stable IRIs as a property.
4. **Evidence**: raw text stays in object/search/vector stores; the graph holds entities, typed claims and pointers.

- Minimum portability rule if RDF is rejected: every node type, edge type and entity carries a stable IRI, and the model exports to SHACL/OWL and Ossie. This is cheap early and expensive later.
- Copy Netflix on hiding RDF. Domain users should see forms, graphs and questions, not Turtle.

### Gaps
- No quantified business outcome from Netflix, and no public evidence of an RDF-control-plane plus LPG-runtime pattern at scale with measured cost. The hybrid is well reasoned but is our synthesis.
- Uber, Novartis and Klarna deployments were searched for but not verified.

---

## 5. Taxonomy, ontology, schema, semantic layer, knowledge graph

### Takeaway
These are layers, not rivals. Taxonomy classifies, ontology defines meaning, schema constrains storage, the semantic layer computes metrics, and the knowledge graph holds connected instances.

### Cited Findings
- Taxonomy: a parent-child hierarchy of categories. Ontology: domain meaning and logical rules. Knowledge graph: connected real-world instances organised by either — [Neo4j, 16 June 2026](https://www.neo4j.com/blog/knowledge-graph/taxonomy-vs-ontology-vs-knowledge-graph/) [V].
- In Ossie, the semantic layer is declarative metrics, dimensions and joins — [Ossie](https://ossie.apache.org/) [P, S].
- **"Ontology" is now used loosely.** NVIDIA's has concept, mapping, relationship, metric, lineage and certification — [README](https://github.com/NVIDIA/auto-ontology) [P]. Fabric IQ adds rules and actions — [Microsoft](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview) [P, S]. Neither is OWL.

### Inferences

| Artefact | Question it answers | Example | Typical form |
|---|---|---|---|
| Glossary | What do we call it? | "Active customer" | Pages, SKOS labels |
| Taxonomy | What kind is it? | Contract > MSA > SOW | SKOS |
| Schema | What shape must data have? | `invoice.amount` is decimal, required | DDL, JSON Schema, SHACL, GRAPH TYPE |
| Ontology | What does it mean and how does it relate? | An Invoice *settles* a PurchaseOrder | OWL/RDFS, Upper-like model |
| Semantic layer | How is it calculated? | Net revenue = ... | Ossie, dbt, metric views |
| Knowledge graph | What is true here? | INV-123 settles PO-9 | RDF or LPG instances |
| Context graph | What happened, why, on whose authority? | Agent approved INV-123 under policy P7 | Usually LPG/event data + PROV-style provenance |

- In the offering, name the artefacts precisely. "Ontology" alone will mean different things to Databricks, Microsoft, Palantir and semantic-web buyers.

### Gaps
- "Context graph" has no standard definition; that row is our working definition. Palantir primary documentation was not retrieved.

---

## 6. Reusable ontologies and the build / reuse / extend rule

### Takeaway
Reuse standards for **identity, codes, provenance, catalogue and telemetry**; borrow *modules* of industry ontologies; build only the thin layer that differentiates the business. Check licences first: they range from MIT to country-dependent fees.

### Cited Findings

| Domain | Ontology | Licence / access |
|---|---|---|
| Finance | FIBO (quarterly releases; 2026 Q3 tagged 20 Oct 2026) | MIT — [GitHub](https://github.com/edmcouncil/fibo) [P] |
| Upper, business | gist (v14.1.0, 17 Apr 2026) | CC BY 4.0 — [GitHub](https://github.com/semanticarts/gist) [P]. Owner asks users to keep gist terms in its namespace; commercial licence offered — [Semantic Arts](https://semanticarts.com/gist) [P, S] |
| Upper, formal | BFO (ISO/IEC 21838-2:2021) | Content CC BY 4.0, code BSD — [GitHub](https://github.com/BFO-ontology/BFO) [P, S] |
| Web, commerce | schema.org | CC BY-SA 3.0, **share-alike** — [terms](https://schema.org/docs/terms.html) [P] |
| Clinical terminology | SNOMED CT | No charge in member countries; annual fees for non-member use by World Bank income band; registration required — [SNOMED](https://snomed.org/licensing) [P, S] |
| Health exchange | HL7 FHIR R5 | [FHIR licence page](https://hl7.org/fhir/license.html) (believed CC0, BG; verify) |
| Documents | Dublin Core | DCMI documents CC BY 4.0 — [DCMI](https://www.dublincore.org/about/copyright/) [P] |
| Vocabularies / provenance / organisations / catalogue | SKOS, PROV-O, [ORG](https://www.w3.org/TR/vocab-org/) (Rec. 16 Jan 2014), DCAT 3 | W3C Recommendations; document licence applies [P] |
| Telemetry, agent traces | OpenTelemetry GenAI conventions | Apache-2.0 — [LICENSE](https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/LICENSE) [P]. **Still "Development", not stable** — [agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/index.md) [P, S]. Moved to a separate repo in June 2026 — [dev.to](https://dev.to/azena-ai/opentelemetrys-genai-semantic-conventions-are-not-stable-yet-heres-what-actually-shipped-in-2026-3mke) [S] |
| Biology / law | Gene Ontology, LKIF | Named in the Neo4j guide [S]; licences not checked |

- Importing whole ontologies backfires: a user reported full FIBO in Neo4j gave about 20,000 nodes, too many to render — [FIBO discussion](https://www.github.com/edmcouncil/fibo/discussions/1920) [S, anecdote].
- Netflix reuses SKOS internally but hides its terms — [syndicated post](https://noise.getoto.net/tag/rdf/) [P]. Internal partners wrote SKOS and DCAT versions in Upper — [Bertails](https://lists.w3.org/Archives/Public/public-shacl/2025Jun/0025.html) [P].

### Inferences

**Rule (ours; not from the unread Neo4j article). For each concept, in order:**
1. **Reuse as is** if a regulator, partner or industry body already defines it, or it is generic plumbing (time, provenance, organisation, dataset, trace).
2. **Reuse a module and align** if a standard covers much of it. Import only the classes your competency questions need, pin the version, and keep upstream IRIs.
3. **Extend** in *your* namespace by subclassing or mapping (`skos:exactMatch`/`closeMatch`). Never edit upstream terms.
4. **Build** only what is proprietary: policies, decision criteria, internal products, local definitions such as "active customer".
5. **Stop** if no competency question or agent task needs it.

- **Auto-derive from data, but do not let data define meaning.** Schemas and query logs show how systems *store* things. Use them to propose candidates and mappings; use standards and experts to settle meaning. This answers the brief's question "should we build ontologies from data ourselves?": draft yes, decide no.
- Starter pack for the offering: SKOS + PROV-O + DCAT + ORG + OTel GenAI, optionally gist as a light upper model, plus one industry module per client.
- Licence flags: schema.org share-alike needs legal review before shipping derivatives; SNOMED must not be bundled.

### Gaps
- GS1 Web Vocabulary licence could not be verified (site blocked). LKIF, OMOP, Gene Ontology licences were not checked.
- No controlled study was found comparing the cost of reuse with building from scratch.

---

## 7. Evidence on LLM-driven ontology learning

### Takeaway
LLMs are good drafters and weak authorities. Typing can exceed 0.9 F1 on some datasets, but relations and end-to-end extraction are often well below 0.6. Human approval is required, yet **badly designed approval makes people worse** when the model is wrong.

### Cited Findings

**Measured quality**
- **LLMs4OL 2025** (ISWC; best F1 per subtask, Table 3) — [overview paper](https://www.tib-op.org/ojs/index.php/ocp/article/view/2913) [I]:
  - A, terms and types from text: about 0.66-0.83
  - B, term typing: about 0.17-0.94 (two datasets above 0.92)
  - C, taxonomy discovery: about 0.05-0.66
  - D, non-taxonomic relations: about 0.01-0.63
  - Best *mean* across all subtasks was 0.37, depressed by teams skipping subtasks. Top teams used **hybrid** pipelines (LLM + embeddings + retrieval or clustering).
- **Versus novices**: o1-preview with the Ontogenia prompt "significantly outperformed" novice engineers, but with common mistakes and variable quality — [Lippolis et al., arXiv 2503.05388, Mar 2025](https://arxiv.org/abs/2503.05388) [I].
- **Multi-agent drafting from contracts** (2 synthetic insurance contracts, ~30B model): judged quality rose from 1.33 to 3.33 out of 5 on one contract, but **SPARQL competency-question coverage barely moved** (63.0% to 62.0%; 40.3% to 43.8% on the other). Gains came from up-front planning, not the repair loop. Failures: redundant classes, repair loops of up to 50 cycles — [arXiv 2604.23090, Apr 2026](https://arxiv.org/html/2604.23090v1) [I, single runs].

**Human approval**
- 19 ontology engineers verified competency questions with o1-preview suggestions. When the suggestion was right, accuracy rose from 70.5% to 83.2%. When wrong, it **fell from 71.9% to 43.9%**. No significant net gain — [arXiv 2507.14552](https://arxiv.org/html/2507.14552v1) [I].
- LLM-only verification accuracy on the small set: o1-preview 0.75, o3-mini 0.72, GPT-4o 0.55, random 0.50 — [same](https://arxiv.org/html/2507.14552v1) [I].

**Validation in the loop**
- **SHACL-in-the-Loop** (499 documents): inconsistent graphs fell from 24 to 5. Aggregate F1 was unchanged at 0.88. On 97 faulty graphs, precision rose from 0.79 to 0.87. Mean tokens rose from 16,855 to 79,684 per task (about 4.7x) — [CEUR Vol-4335, Oct 2026](https://ceur-ws.org/Vol-4335/paper3.pdf) [I].
- OntoKG reports 93.3% category coverage with tool-augmented LLM support *and human review* — [arXiv 2604.02618](https://arxiv.org/html/2604.02618v1) [I, S; coverage, not precision].

**NVIDIA auto-ontology (read at commit of 17 Dec 2026)** — [repo](https://github.com/NVIDIA/auto-ontology), [architecture doc](https://github.com/NVIDIA/auto-ontology/blob/main/docs/architecture.md) [P]
- *What it is:* drafts a semantic model from **structured** sources for text-to-SQL. **It is not RDF/OWL**: terms, column mappings, joins and SQL metrics live in Postgres + pgvector, with Ossie YAML import/export. A repo search found no RDF, SHACL or Neo4j implementation. Unstructured data is described as future work.
- *Pipeline:* catalogue ingest (schema, keys, views, query history; optional PII tagging), then per table (profile values by SQL; LLM proposes foreign keys, descriptions, terms, synonyms), then across tables (rules group duplicate schemas; embedding + LLM propose joins), then certification, then serving through MCP, REST and UI.
- *Best idea to copy:* **LLM proposes, SQL disposes.** An inferred join is stored only if value comparison and a real join return rows. Docs label every step as model, SQL or rule.
- *Also useful:* `check_answerable`, so agents ask or decline when no term covers a question; tagging rules replayed deterministically.
- *Limits stated in its own docs:* certification marks items as reviewed but **does not change retrieval**; compilation skips tables that already have a term, so drift is not re-modelled; query-history metrics take the first 10 expressions, not the most used; re-selected join defaults can override a user's choice; the ingestion service has no authentication of its own.
- *Maturity:* Apache-2.0; v1.5.0 in `pyproject`; created 27 Apr 2026; about 20,500 stars and 420 open issues/PRs (18 Dec 2026). Claims #1 on BIRD-Interact and BEAVER [V; not confirmed on the leaderboards].

### Inferences

**Recommended ontology pipeline**
1. Collect competency questions from real work. They are both scope and test suite.
2. Match to standards first; only the unmatched remainder is drafted.
3. Deterministic profiling (keys, value overlap, regex, code lists), then LLM proposals with evidence attached.
4. Automatic gates: SHACL, join/value tests, duplicate detection, competency questions on held-out cases. Use targeted repair only on graphs that fail, since loops cost about 5x tokens.
5. Route by risk: auto-accept low-impact, deterministically confirmed items; send new classes, merges, metrics and policy terms to a named owner.
6. Release as a versioned change with semantic diff, impact list and rollback. Monitor drift and rejected suggestions.

**Approval screen design (from the 43.9% finding)**
- Show evidence and counter-examples *before* the model's verdict. Never pre-tick "approve".
- Seed known-wrong suggestions to measure reviewer vigilance, and use two reviewers for high-impact terms.
- Track: acceptance rate, catch rate on seeded errors, competency-question pass rate, time per decision.
- Make certification **matter**: certified terms should outrank drafts in retrieval, and high-risk agent actions should require them. (NVIDIA's tool does not do this; Databricks' authority score is closer.)

**Failure modes to list in the report:** redundant classes, mirrored source schemas, wrong merges, plausible but false relations, synonyms treated as identical, repair loops, rubber-stamp approval, stale terms, and good "design scores" with no better answers.

### Gaps
- No longitudinal enterprise data on approval throughput, cost per approved term, or drift was found.
- No independent evaluation of auto-ontology was found. Most studies use public or synthetic data the models may have seen, so enterprise accuracy is probably lower.

---

## 8. Summary for the report writer

### Takeaway
Sell a **governed semantic control plane with pluggable stores**, not a graph database.

### Inferences
1. **Separate meaning from storage.** Netflix and SAP both treat models as modular, owned, versioned named graphs.
2. **RDF for exchange and governance, LPG for traversal and agent context, SQL for metrics.** Keep stable IRIs across all three.
3. **Do not bet on drafts.** RDF 1.2, SPARQL 1.2, SHACL 1.2, OTel GenAI and Ossie are all unfinished. Use adapters.
4. **Interchange is the differentiator.** Databricks (RDF/OWL) and NVIDIA (Ossie) now import and export models, so an offering should sit *across* platforms instead of competing with each ontology store.
5. **Reuse first, extend second, build last.** Draft with LLMs, verify with data and rules, approve with people.
6. **Prove lift.** Run the same agent with and without the ontology on the client's own questions.

**R&D backlog:** (a) SPARQL vs Cypher vs SQL agents on one dataset, ontology on/off; (b) projection compiler: SHACL to GRAPH TYPE, Ossie and JSON Schema; (c) approval-UX experiment with seeded errors; (d) drift detection for already-modelled tables; (e) ontology module matcher against FIBO/FHIR/gist.

**Claims to avoid:** "PostgreSQL 19 has graph queries" (reverted); "Kuzu is a safe embedded choice" (archived); "knowledge graphs triple accuracy" (2023 vendor result on GPT-4); "LPG has no schema" (GRAPH TYPE is GA in Neo4j 2026.06); any rule attributed to the unread Neo4j field guide.

### Gaps
- See each section. The largest: the Neo4j field guide was not read; no independent cost comparison; no public measured case of the recommended hybrid.

---
## 9. Update, 18 Dec 2026: the Neo4j field guide WAS read afterwards (built-in browser)
Supersedes the "not read" statements above. Source: https://medium.com/neo4j/the-ontologies-you-shouldnt-build-yourself-a-field-guide-for-knowledge-graph-builders-7088dab7c37c (Konrad Kaliciński, 2 Jul 2026). Paraphrase:
- Catalogue: SNOMED CT, ICD-11, MedDRA, RxNorm/UMLS, Gene Ontology (health); FIBO, about 2,446 classes (finance); GS1 EPCIS/CBV for events, SCOR for process, PROV for provenance (supply chain, no single dominant ontology); LKIF (law, patchy adoption); schema.org and Wikidata (general).
- Reuse when: regulated or interoperable domain; stable concepts; you want governance for free.
- Build or extend when: novel or narrow domain; concept truly absent from any standard (size alone is not a reason); closed system that must move fast.
- Usual answer is hybrid: take a curated slice, extend it, keep the standard's identifiers.
- Costs: slices go stale unless refreshed; mappings are ongoing work and a subtly wrong mapping is worse than none; loading OWL into a property graph drops the inference.
