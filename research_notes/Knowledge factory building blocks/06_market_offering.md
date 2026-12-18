# Commercial landscape for enterprise ontology / context layer / knowledge platforms, and where to differentiate (as of 18 December 2026)

**How to read the evidence tags**
- **[F]** = page fetched and read (through a summarising fetch tool; short quotes should be re-checked before publication). **[S]** = seen only in search-result extracts, page not opened. Treat [S] as lower confidence.
- **[V]** = vendor or self-reported claim. **[I]** = independent of the vendor concerned (analyst, academic, press, law firm). Surveys by vendors are tagged [V].
- Build/buy/partner calls, pricing structures and offer design are the researcher's inferences and are kept in "Inferences" blocks.

## 1. Which products exist, what layer do they cover, how mature and how open?

### Takeaway
By December 2026 every major data platform and hyperscaler ships, or is previewing, a native context/ontology layer. The *metadata, metrics and semantic-view* tier is largely GA; the *ontology* tier is mostly preview (Snowflake, Microsoft, AWS ontologies, Neo4j Context Engine), with Databricks (Ontology Manager GA, 16 Dec 2026) and Palantir furthest ahead. A services firm should not build a competing store or catalog.

### Cited Findings

**Summary table** (details and sources below)

| Vendor | Product | Layer covered | Status Dec 2026 | Openness / lock-in signal |
|---|---|---|---|---|
| Databricks | Unity Ontology (was Genie Ontology) | Learned + governed business context over lakehouse; search; MCP gateway | Ontology Manager GA; OSS version is a branch | RDF/OWL/OKF import-export; Ossie "coming soon"; any MCP agent |
| Snowflake | Horizon Context, Semantic Views, Business Ontology, Cortex Sense | Catalog + metrics + concepts | Semantic View Autopilot GA; Business Ontology phased public preview; Cortex Sense public preview 9 Dec | MCP; leads Ossie; context strongest for in-Snowflake data |
| Microsoft | Fabric IQ / Work IQ / Foundry IQ | Business entities / work signals / document retrieval | Fabric IQ workload GA but ontology item preview; Work IQ GA June; Foundry IQ mixed | Ontology MCP server; tied to Fabric capacity |
| AWS | AWS Context; Context Ontology Accelerator; AgentCore; Neptune | Auto-built context graph; OSS ontology; agent runtime and memory | AWS Context GA 1 Dec; ontologies preview | Free graph for AWS sources; Apache-2.0 accelerator; preview reads Unity Catalog and Horizon |
| Google | Knowledge Catalog (was Dataplex) | Metadata/context engine for agents | Core search/aggregation GA; context curation and enterprise connectivity preview (as of April) | Partner catalogs (Atlan, Collibra) |
| Palantir | Foundry Ontology / AIP | Objects, links, *actions*, permissions | Mature; Ontology MCP beta | MCP opens access, ontology still lives in Foundry |
| Salesforce | Data 360 + Informatica + MuleSoft + Agentforce | Customer data, MDM, catalog | Staggered GA through 2026 | Described as leaning open |
| ServiceNow | Context Engine, Workflow Data Fabric | IT/employee workflow context | Context Engine announced April, select-customer preview | Described as leaning open |
| SAP | Knowledge Graph, BDC, Joule | ERP semantics | Company-specific KG context planned Q1 2027 | API policy limits external autonomous agents |
| Glean | Enterprise Graph | Work/document search graph | Commercially available | Quote-only; proprietary |
| Atlan / Collibra | Context layer / AI control plane | Cross-platform metadata governance | Available | Cross-platform, MCP |
| Neo4j | Context Engine | Six-layer ontology, GraphRAG, memory | Private preview | LPG; announcement names no open standard |
| Stardog / Graphwise | Semantic layer on RDF | Virtualised KG, ontology | Available | W3C standards heritage |
| NVIDIA | Auto Ontology | Auto-generated ontology over structured data | Public OSS, no release tags seen | Apache-2.0; any OpenAI-compatible endpoint |
| OpenAI | Frontier | Shared business context + agent mgmt | Limited availability at Feb launch; GA not confirmed | Says it manages third-party agents |
| Anthropic | Claude enterprise, plugins/skills, partner network | Agent and procedural knowledge | Available / some research preview | Relies on MCP and partners |

**Databricks Unity Ontology**
- Announced 16 Dec 2026 as "the open, governed context layer for enterprise AI"; a renaming and opening-up of Genie Ontology, built into Unity Catalog. Combines automatically learned knowledge with governed Domains, Pages and Metric Views; OntoRank favours governed definitions. [F][V] — [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)
- Ontology Manager is "Generally Available"; the open-source version ships as a *branch* of Unity Catalog OSS; import/export covers RDF, OWL, OKF, with Ossie marked coming soon. No pricing, named customers or roadmap dates. [F][V] — [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)
- Agents can write back: `ontology_search`, `ontology_submit_feedback`, `ontology_create_page`, with a draft review queue, domain-delegated stewardship, and ontology-as-code through source control. This directly absorbs the "curator agent + approval UI" idea. [F][V] — [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)
- Benchmark built with Turing: Genie 91% correct vs 45% and 58% for two frontier agents, at under half the tokens. Vendor-run; methodology is not in this post. [F][V] — [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)

**NVIDIA Auto Ontology (commercial signal)**
- Apache-2.0 Python library; Generate → Certify → Answer pipeline over tables, keys, views and query history; experts certify terms; Ossie YAML import/export; read-only MCP server. [F][V] — [GitHub](https://github.com/NVIDIA/auto-ontology)
- Structured data only today; unstructured planned. States that expert edits and certification "remain essential". Also advises that with one well-modelled source and fixed questions, direct SQL may be enough. [F][V] — [GitHub](https://github.com/NVIDIA/auto-ontology)
- Defaults to NVIDIA NIM endpoints but accepts any OpenAI-compatible endpoint; no release tags visible; ingestion endpoints have no authentication of their own. [F] — [GitHub](https://github.com/NVIDIA/auto-ontology)

**Neo4j Context Engine**
- Announced 19 Oct 2026; **private preview**, seeking design partners. "Interconnected six-layer business ontology" (business processes/organisation, domain concepts, data products, physical systems, tools/integration, runtime knowledge) + context build/runtime + short-term, long-term and reasoning memory + Context Studio UI. No pricing, customers, metrics or named standards. [F][V] — [Neo4j](https://neo4j.com/blog/news/neo4j-context-engine/)

**Snowflake**
- Business Ontology launched 3 Nov 2026 as part of Horizon Context; docs say public preview is rolling out in phases and may not be in every account/region. [S][V] — [Snowflake docs](https://docs.snowflake.com/user-guide/snowflake-horizon/business-ontology); [Snowflake blog](https://snowflake.com/en/blog/business-ontology-context)
- Cortex Sense went to public preview in the 9 Dec 2026 release entry. [S][V] — [Snowflake release notes](https://docs.snowflake.com/release-notes/all-release-notes)
- Horizon Context stages: Collect, Enrich, Activate. Connectors for PostgreSQL, SQL Server, Tableau, Power BI and dbt metadata are preview; external lineage uses OpenLineage. [F][V] — [Snowflake docs](https://docs.snowflake.com/en/user-guide/snowflake-horizon/horizon-context)

**Microsoft**
- Fabric IQ workload listed GA June 2026 (Fabric Graph and Operations agent GA June, Plan GA July), but the **ontology item remains preview as of Oct 2026**; the independent analyst argues the whole service should be treated as preview. Note the same page also gives a September GA date, so dates are inconsistent. [F][I] — [Directions on Microsoft](https://www.directionsonmicrosoft.com/roadmaps/ref/fabric-iq-roadmap/)
- Microsoft's own page (updated 15 Oct 2026) labels the new ontology experience preview. Billing meters: Ontology Discovery 1,000 CU-seconds/call (currently non-billable), AI Reasoning dynamic (currently non-billable), child graph/eventhouse usage billable. Example: drafting an ontology ~20 CU-hours. Suggested start: F8. [F][V] — [Microsoft Learn](https://learn.microsoft.com/en-us/fabric/iq/ontology/resources-capacity-usage)
- Work IQ CLI docs give GA 16 June 2026; Foundry IQ is GA/preview by feature. [S] — [Atlan](https://atlan.com/know/microsoft-fabric/fabric-iq-vs-work-iq-vs-foundry-iq/)

**AWS**
- AWS Context GA 1 Dec 2026. Creating and storing context graphs is **free** for Aurora, RDS, DynamoDB, Athena, Redshift, S3 Tables. Ontologies, Snowflake/Databricks sources and automatic lineage discovery (including from Unity Catalog and Horizon) are preview; code context due early 2027. Resolves earlier conflicting preview/GA reports. [F][V] — [AWS news](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation)
- Context Ontology Accelerator: Apache-2.0, Scan → Model → Serve, SPARQL federation via Ontop, HermiT/ELK reasoning, MCP tools; read-only mirror, no PRs accepted; the README gives no explicit human-approval workflow. [F] — [GitHub](https://github.com/aws/context-ontology-accelerator)
- AgentCore list prices: long-term memory $0.75 per 1,000 records/month (built-in) or $0.25 (self-managed); retrieval $0.50 per 1,000; gateway $0.005 per 1,000 invocations; x86 runtime $0.1505/vCPU-hour. Agent memory and tool gateway are now cheap utilities. [F][V] — [AWS pricing](https://aws.amazon.com/bedrock/agentcore/pricing/)

**Google**
- Dataplex renamed Knowledge Catalog (blog 22 Apr 2026), positioned as a context engine; metadata aggregation and semantic search GA; enterprise connectivity and automated context curation preview at that date; Atlan and Collibra are partner catalogs. [S][V] — [Google Cloud](https://cloud.google.com/blog/products/data-analytics/introducing-the-google-cloud-knowledge-catalog?hl=en)

**Palantir**
- Q3 2026: total revenue $2.313bn (+96% YoY); US commercial $984m (+148% YoY), the first time above US government. Demand proof for ontology-plus-engineers. [S][V, SEC filing] — [SEC 8-K](https://www.sec.gov/Archives/edgar/data/0001321655/000132165526000045/a2026q3ex991pressrelease.htm)
- Caution: US commercial TCV bookings grew only 11% YoY, customer-count growth slowed to 5% sequentially; management credited growth to "Sovereign AI" (post-training open-weight models), not solely the ontology. [S][I] — [Futurum](https://futurumgroup.com/insights/palantir-q3-fy-2026-earnings-us-commercial-revenue-overtakes-us-government/)
- Ontology MCP (beta) lets external agents read objects and execute actions; docs warn that this makes data available to an external client. [S][V] — [Palantir docs](https://palantir.com/docs/foundry/ontology-mcp/overview/)

**Salesforce / ServiceNow / SAP**
- Salesforce-Informatica (20 May 2026): Data 360 connector, Agent Fabric Context Catalog slated Spring 2026; MDM integration Q3; agentic MDM/data-steward agents Q4. Shipping not confirmed. [S][V] — [Salesforce](https://www.salesforce.com/news/press-releases/2026/05/20/informatica-delivers-trusted-data-foundation/)
- ServiceNow Context Engine announced 9 Apr 2026, preview with select customers; no GA found. [S][V] — [ServiceNow](https://investor.servicenow.com/news/news-details/2026/ServiceNow-moves-beyond-the-sidecar-AI-era-giving-customers-a-complete-AI-native-experience-across-all-products-and-packages/default.aspx)
- SAP: company-specific Knowledge Graph context for Joule planned Q1 2027; bidirectional A2A for third-party agents planned Q4 2026. [S][V] — [SAP Sapphire guide](https://www.sap.com/topics/events/sapphire/innovation-news-guide-2026)

**Independents**
- Glean: a Gartner item (April 2026) calls it the front-runner in the enterprise context graph race. [S][I] — [Gartner abstract](https://www.gartner.com/en/documents/7773753). No public seat price; Enterprise Graph included in seat fee and premium AI metered in FlexCredits. [S][V] — [Glean docs](https://docs.glean.com/glean-core-suite-pricing). Third-party price estimates range from ~$10 to ~$75/user/month and are unreliable. [S] — [eesel](https://www.eesel.ai/blog/glean-pricing)
- Atlan sells a cross-platform context layer, exposed by MCP to other tools, and cites Workday, CME Group and Mastercard. Connector counts differ across its own pages (80+, 108, 150+). [S][V] — [Atlan](https://atlan.com/know/what-is-the-enterprise-context-layer/)
- Collibra: "Enterprise AI Control Plane", Semantic Model Generation and Semantic Mapping agents, MCP server. [S][V] — [Collibra](https://www.collibra.com/blog/let-ai-do-the-mapping-introducing-collibra-s-semantic-agents)
- Graphwise (Ontotext + Semantic Web Company) received a majority investment from Oakley Capital, August 2026. [S][I] — [SiliconANGLE](https://siliconangle.com/?p=816924)
- Stardog is documented by AWS as a semantic layer with AgentCore (July 2026). [S][V] — [AWS blog](https://aws.amazon.com/blogs/machine-learning/build-a-semantic-layer-for-agentic-ai-on-aws-with-stardog-and-amazon-bedrock-agentcore/)

**Model labs**
- OpenAI Frontier (5 Feb 2026) is pitched as a "semantic layer for the enterprise" with shared context, governance and management of third-party agents; limited availability at launch. [S][V/I] — [OpenAI](https://openai.com/index/introducing-openai-frontier/); [Fortune](https://fortune.com/2026/02/23/openai-partners-with-mckinsey-bcg-accenture-and-capgemini-to-push-its-frontier-ai-agent-platform/)
- Anthropic: enterprise agent programme with private plugin marketplaces and admin controls (Feb 2026), i.e. it distributes *procedural* knowledge rather than selling an ontology. [S][I] — [TechCrunch](https://techcrunch.com/2026/02/24/anthropic-launches-new-push-for-enterprise-agents-with-plugins-for-finance-engineering-and-design/)

### Inferences
- **Maturity trap:** "GA" announcements often cover the wrapper (Fabric IQ, AWS Context, Unity Ontology) while the ontology feature itself is preview or only partly open. Any bid should contain a dated status check.
- **Three competing centres of gravity:** data platforms (tables and metrics), application vendors (process and object semantics), model labs (agent runtime and work context). No one vendor credibly owns all three; enterprises will have several.
- **Neo4j Context Engine is the nearest product to the whole "knowledge factory" idea, but is private preview:** a design-partner opportunity, not a dependency to bet client delivery on.
- **NVIDIA and AWS open-sourcing ontology generators** signals that *generation* has strategic value as a pull-through for compute, so its standalone price tends to zero.

### Gaps
- Snowflake blog pages returned 403; Snowflake facts are from docs plus search extracts.
- GA dates for ServiceNow Context Engine, Salesforce Q3/Q4 items and OpenAI Frontier could not be confirmed.
- No public pricing found for Unity Ontology, Neo4j Context Engine, Snowflake Business Ontology, Frontier, Atlan, Collibra or Stardog.

## 2. What is converging, what is commoditising, and what gaps remain (with evidence)?

### Takeaway
Access (MCP) and metric-model exchange (Apache Ossie) are converging; auto-generated ontologies, agent memory and graph storage are commoditising. The evidenced gaps are cross-platform reconciliation, human certification, unstructured data, evaluation, and permission to act inside closed application estates. Having a semantic layer does not by itself prevent wrong answers.

### Cited Findings

**Converging**
- Open Semantic Interchange entered the Apache Incubator as **Apache Ossie (incubating)** in July 2026; 50+ organisations claimed. The published spec is early (v0.1 cited); no v1 found. [S][V] — [Apache Ossie](https://ossie.apache.org/); [Tableau, 20 Aug 2026](https://www.tableau.com/blog/alliance-to-apache-next-chapter-for-open-semantics)
- Ontology in Ossie is a roadmap/discussion topic, not a finished part of the spec. [S] — [Ossie April 2026 update](https://ossie.apache.org/updates/osi-april-2026-community-update/)
- MCP is offered as the agent interface by Databricks, NVIDIA, AWS, Microsoft ([Fabric ontology MCP server](https://learn.microsoft.com/en-us/fabric/iq/ontology/resources-capacity-usage)), [Palantir](https://palantir.com/docs/foundry/ontology-mcp/overview/) and Collibra (sources in section 1).
- RDF/OWL survive as *interchange*: Databricks imports/exports RDF and OWL; the AWS accelerator uses SPARQL federation and OWL reasoners. [F] — [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai); [AWS GitHub](https://github.com/aws/context-ontology-accelerator)

**Commoditising**
- Context graph creation/storage free on AWS for its own sources. [F][V] — [AWS](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation)
- Ontology generation available under Apache-2.0 from both NVIDIA and AWS. [F] — [NVIDIA](https://github.com/NVIDIA/auto-ontology); [AWS](https://github.com/aws/context-ontology-accelerator)
- Retrieval is consolidating into model/cloud vendors: OpenAI or Google retrieval in production at 80% of respondents (66% in August); standalone tools fell from 60% to 40% (n=111, self-selected). [F][I] — [VB Pulse, Sept 2026](https://venturebeat.com/vb-pulse-agentic-context-layers-report-september-2026)

**Gaps, with evidence**
1. *Cross-platform meaning.* Platform ontologies are strongest inside their own boundary; reconciling conflicting definitions needs human governance; no native FIBO/ACORD mapping; harvesting can encode existing inconsistencies. [F][I, but a services firm with an interest] — [Synechron](https://www.synechron.com/insight/the-ontology-goes-native-what-the-2026-platform-shift-really-means)
2. *Unstructured knowledge.* NVIDIA Auto Ontology does not support it yet. [F] — [GitHub](https://github.com/NVIDIA/auto-ontology)
3. *Context failures are common.* 69% of enterprises running agents traced at least one wrong answer to bad business context in six months (n=109); 39% had a high-impact failure. For in-house respondents only: 63% and 26%. Sample is self-selected and 39% consultants. [F][I] — [VB Pulse](https://venturebeat.com/vb-pulse-agentic-context-layers-report-september-2026)
4. *Adoption is not effect.* 27% have a semantic layer in production; only 23% of those use it as the agents' primary context source (7 of 31). Repeated failures were *higher* among those running/piloting/building one (51%) than those not (24%). Correlation only; more mature users may detect more. [F][I] — [VB Pulse](https://venturebeat.com/vb-pulse-agentic-context-layers-report-september-2026)
5. *Few want to build alone.* Only 5% plan to build and own the context layer in-house; 39% will keep best-of-breed alongside the model, 33% mix, 21% consolidate on one model provider. 63% plan to adopt a new/additional platform within 12 months. [F][I] — [VB Pulse](https://venturebeat.com/vb-pulse-agentic-context-layers-report-september-2026)
6. *Data descriptions are thin.* 77% of executives say 20% or less of enterprise data is sufficiently described for agents (Wakefield for Teradata, 1,000 leaders). [S][V] — [Teradata](https://www.teradata.com/insights/ai-and-machine-learning/why-enterprise-ai-stalls-before-it-scales)
7. *Scaling past pilots.* 76% struggle to scale agents past pilot, attributed to fragmented architecture and ungoverned context (Harris Poll for Collibra, n=306). [S][V] — [Collibra](https://www.collibra.com/resources/the-context-and-control-gap-2026-enterprise-ai-benchmark)
8. *Closed application estates.* SAP API Policy v.4.2026a, §2.2.2, prohibits API use for integration with "(semi-) autonomous or generative AI systems" that plan or execute API call sequences, and for large-scale extraction, *except* through SAP-endorsed architectures; §3 bars circumvention through gateways or proxies. Read directly from the PDF. [F, primary] — [SAP API Policy](https://help.sap.com/doc/sap-api-policy/latest/en-US/API_Policy_latest.pdf). Forrester urges CIOs to push back. [S][I] — [Forrester](https://www.forrester.com/blogs/sap-is-attempting-to-become-the-gatekeeper-of-enterprise-ai-cios-should-push-back/)
9. *Analyst support.* Gartner (11 May 2026) says neglecting semantics makes agents inaccurate and inefficient and advises establishing a context layer. [S][I] — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-11-gartner-says-lack-of-semantics-causes-inaccurate-artificial-intelligence-agents-and-wasted-spending)

### Inferences

**Build / buy / partner per building block**

| Block | Call | Why | Watch |
|---|---|---|---|
| Connectors / ingestion | Buy | Every platform and Informatica/MuleSoft-type tools supply them | SAP §2.2.2: use endorsed routes |
| Deterministic-first extraction and entropy-reduction pipeline for messy documents/logs | **Build** (as reusable accelerator on commodity models) | Platform generators are structured-first | Platforms will extend to unstructured |
| Entity resolution / MDM | Buy or partner | Mature category; customer often owns an MDM | Cross-system matching rules are client assets |
| Ontology generation | Adopt OSS / platform-native | NVIDIA, AWS, Databricks make it free or bundled | Do not price on it |
| Ontology reconciliation and certification across platforms | **Build** (core IP) | Best-evidenced gap (1, 4) | Databricks review queue covers the single-platform case |
| Industry ontology packs | Build thin; reuse FIBO, ACORD, schema.org etc. | No native mapping reported | Licensing of standards |
| Catalog / metrics / semantic layer | Buy (client's incumbent) | Commodity, politically owned by data team | Export to Ossie/RDF |
| Graph store | Buy/partner; support one RDF and one LPG route | Commodity; client choice | Avoid engine-specific logic |
| Vector / document retrieval | Buy | Consolidating into model/cloud vendors | Permission trimming |
| Agent memory | Buy substrate; **build** the promotion policy (trace → candidate → certified knowledge) | Storage is cheap; curation rules are not supplied | Exportability |
| Agent runtime, gateway, identity | Buy | Hyperscaler utility pricing | A2A/MCP only |
| Curator agent / flywheel | **Build** on platform feedback APIs | Databricks exposes submit-feedback/create-page tools | Must be portable across estates |
| Evaluation, acceptance tests, context-quality SLOs | **Build** (core IP) | Nobody neutral supplies it; needed for pricing and contracts | Keep client-owned test sets |
| Skills / process playbooks | Build with client | Domain knowledge, portable as files | IP ownership |

- **Defensible position:** a vendor-neutral "reconcile, certify, evaluate, keep fresh" layer that writes *into* native ontologies rather than replacing them.
- Canonical form should be plain files in version control with RDF/OWL and Ossie exports, so that a client can change platform.

### Gaps
- No independent measurement found that a cross-platform ontology layer reduces agent error versus a single native one. This is the key claim the offering must prove itself.
- GQL, SHACL, Iceberg and A2A adoption by these products was not verified; left to adjacent research.

## 3. What do consultancies and lab-owned services firms offer, and how do they package it?

### Takeaway
Consulting competition has shifted: large integrators package industry context as a maintained asset on a partner platform, while OpenAI and Anthropic have created their own engineer-led deployment companies. A smaller firm should compete on domain depth, neutrality and measured acceptance, not scale.

### Cited Findings
- **Accenture**: "Context Graph", an industry-aware decision layer, delivered *and maintained* through its Reinvention.AI platform and sitting beside Snowflake's governed data (post dated 18 June 2026 in localized versions). No named deployment found. [S][V] — [Snowflake/Accenture](https://www.snowflake.com/en/blog/agentic-enterprise-snowflake-accenture/)
- **Deloitte**: Deloitte Japan reportedly launched an organisation-specific ontology consulting service, 25 Aug 2026 (single Japanese trade source). [S][I] — [IT Impress](https://it.impress.co.jp/articles/-/29714). Deloitte also sells Zora AI plus "Operate" run services (AP case in section 4).
- **Cognizant**: two-part 2026 series on an "engineered context layer". [S][V] — [Cognizant](https://www.cognizant.com/us/en/insights/insights-blog/how-to-build-engineered-context-layer-for-enterprise-agentic-ai). **Fractal**: Cogentiq Context Layer product. [S][V] — [Fractal](https://fractal.ai/whitepaper/enterprise-context-ontology-trusted-ai-cogentiq/)
- **Synechron**: recommends a layered design using the least complex option, with bounded domain ontologies and an enterprise layer only where domains overlap. [F][V] — [Synechron](https://www.synechron.com/insight/the-ontology-goes-native-what-the-2026-platform-shift-really-means)
- **Thoughtworks**: publishes ontology + LLM for legacy/data modernisation; no named context product found. [S][V] — [Thoughtworks](https://www.thoughtworks.com/insights/blog/legacy-modernization/an-ontology-LLM-approach-to-data-modernization)
- **EPAM**: no ontology/context offering found; an October 2026 launch concerned frontier-model data and evaluation services. [S] — [release via Webull](https://www.webull.com/news/15695522116355072)
- **OpenAI**: Frontier Alliances with McKinsey, BCG, Accenture, Capgemini (23 Feb 2026). [S][I] — [Fortune](https://fortune.com/2026/02/23/openai-partners-with-mckinsey-bcg-accenture-and-capgemini-to-push-its-frontier-ai-agent-platform/). Then the OpenAI Deployment Company, acquiring Tomoro for ~150 forward-deployed engineers; valuation reports differ (~$10bn vs ~$14bn). [S][I] — [Constellation](https://www.constellationr.com/index%2ephp/insights/news/openai-launches-openai-deployment-company-acquires-tomoro); [TechCrunch](https://techcrunch.com/2026/05/04/anthropic-and-openai-are-both-launching-joint-ventures-for-enterprise-AI-services/)
- **Anthropic**: a services company backed by Blackstone, Hellman & Friedman and Goldman Sachs (reported at $1.5bn), aimed at mid-sized businesses. [S] — [Anthropic](https://anthropic.com/news/enterprise-ai-services-company); [TechCrunch](https://techcrunch.com/2026/05/04/anthropic-and-openai-are-both-launching-joint-ventures-for-enterprise-AI-services/)
- **Palantir bootcamp** as packaging pattern: ~5-day working session on customer data. Conversion claims conflict: ~75% (company-reported, unverified) vs ~38% within 90 days. Low-quality secondary sources; do not quote as fact. [S] — [Vaasblock](https://www.vaasblock.com/ai/palantir-aip-revenue-q1-2026/); [FinancialContent](https://markets.financialcontent.com/stocks/article/marketminute-2026-3-6-palantir-shares-surge-as-aip-bootcamp-strategy-cementing-dominance-in-enterprise-ai)

### Inferences
- Four packaging patterns: (a) maintained industry graph on a partner platform (Accenture); (b) outcome plus run service (Deloitte Zora/Operate); (c) engineer-led build tied to a model lab; (d) short bootcamp feeding a platform subscription (Palantir).
- The open lane: model- and platform-neutral, domain-specific, with client-owned ontology and published acceptance metrics. Lab-owned firms cannot easily claim neutrality.

### Gaps
- No rate cards, team shapes or public fixed-price ontology/context pilots found. Absence in search is not proof that none exist.

## 4. Which first use cases have measurable ROI?

### Takeaway
Invoice exceptions have the most consistent quantified evidence and a clean outcome measure; contract review and support are next. Almost all figures are self-reported, few disclose error rates, and most do **not** show that a knowledge graph caused the gain.

### Cited Findings
**All figures self-reported unless stated.**

| Use case | Result | Caveat | Source |
|---|---|---|---|
| Invoice exceptions: Asurion | Touchless <20% → 55% in week one → >70% (Americas); working proof in ~1 week; ~30k direct PO invoices/yr, ~90% had an exception | Baseline scope inconsistent ("two vendors"); no error rate. Uses *deterministic* rules on the error queue, no graph | [F] [independent analysis of Microsoft story, 14 Oct 2026](https://www.beri.net/article/asurion-copilot-studio-invoice-exception-agent-touchless-ap-20-to-70-percent-dynamics-365-finance) |
| AP: global consumer products company (Deloitte Zora) | 92% touchless; processing time down 50–75%; AP FTEs down 50% | No starting touchless rate; client unnamed; humans review | [F] [Deloitte, 2026](https://www.deloitte.com/us/en/what-we-do/case-studies/hands-off-the-task-eyes-on-the-outcome.html) |
| AP: Genpact clients | 65% and 80% touchless | Unnamed clients | [S] [Genpact 65%](https://genpact.com/case-studies/powering-65-percent-touchless-accounts-payable-with-agentic-ai), [80%](https://www.genpact.com/case-studies/from-manual-to-80-percent-touchless-accounts-payable-at-enterprise-scale) |
| Loan default risk: BBVA on AWS Context | Agent accuracy 54% → 89%, up to 97% after corrections | Early testing; **best direct evidence for a context graph**; sample size not given | [F] [AWS, 1 Dec 2026](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation) |
| Sales-order questions: 3M on AWS Context | Accuracy doubled on top questions | Preview; absolute values not given | [F] [AWS](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation) |
| Contract review: Snowflake internal | Review time down 70% | Vendor on own product | [S] [Snowflake](https://www.snowflake.com/en/blog/agentic-intelligence-contract-review-snowflake) |
| Claims: dental (Deloitte India) | ~80% automation of one claims category; 30% cost reduction | Unnamed | [S] [Deloitte](https://www.deloitte.com/in/en/what-we-do/case-studies-collection/driving-operational-excellence-with-the-power-of-ai-agents.html) |
| KYC: bank wealth unit (Accenture) | Party identification time down 50% | Unnamed | [S] [Accenture](https://bankingblog.accenture.com/?p=27775) |
| Incident response: Atomicwork / Grafana | MTTR 8x better / root cause 3.5x faster | Single-team or single-incident; Atomicwork credits removed handoffs | [S] [Atomicwork](https://www.atomicwork.com/notes/how-an-ai-sre-cut-incident-mttr-by-8x); [Grafana](https://grafana.com/blog/a-tale-of-two-incident-responses-how-our-ai-assist-helped-us-find-the-cause-3-5x-faster/) |

### Inferences
**Ranked for a first domain** (judgement)
1. **Invoice / PO / contract matching exceptions**: high volume, clear right answer, crosses ERP + contracts + email, so it shows why linked context matters. But Asurion shows simple rules fix many cases; target the *residual* exceptions (contract terms, vendor identity, price disputes) and compare with a rules-only baseline.
2. **Contract obligations and procurement compliance**: unstructured-heavy, reuses the same supplier/contract/PO ontology. Natural second domain.
3. **IT operations / incident response**: dependencies are graph-shaped and traces are plentiful; but crowded by observability vendors.
4. **Customer support**: easiest for outcome pricing; most crowded, least differentiated.
5. **KYC / claims / credit**: strongest multi-hop fit and high value; slower due to regulation. Choose first only with an existing regulated client.

### Gaps
- No independently audited ROI for a knowledge-graph-grounded agent was found. No strong named support or procurement case surfaced in this research.

## 5. How to select a domain, shape the pilot, measure it, price it, and why do these fail?

### Takeaway
Sell a short, fixed-price, evaluation-led pilot on one exception queue; convert to a build with a recurring stewardship subscription; reserve outcome pricing for observable, attributable results.

### Cited Findings
**Pricing**
- Outcome pricing needs the outcome to be observable, uniquely attributable to the AI, and contractible; support fits best. Among firms with a hybrid AI meter (~200 B2B SaaS companies, June 2026): ~55% output-based, 35% effort-based, 10% outcome-based. [F][I] — [Bain, 10 Aug 2026](https://www.bain.com/insights/ai-pricing-a-reality-check-on-effort-usage-and-outcomes/)
- Futurum 1H 2026: 43% of buyers prefer consumption-based, 27% outcome-based. [S][I] — [Futurum](https://futurumgroup.com/press-release/are-outcome-based-and-hybrid-ai-pricing-models-rewriting-the-vendor-playbook/). Orb (80 agent companies): 95% hybrid, 3.8% outcome-based. [S][V] — [Orb](https://www.withorb.com/blog/outcome-based-pricing-statistics)
- Deal shapes described by Mayer Brown: *assist* = time and materials; *deliver* = fixed fee/milestones; *shared* = metric-tied bonuses needing a baseline, measurement period, re-baselining triggers and audit rights. [F][I] — [Mayer Brown, 16 June 2026](https://www.mayerbrown.com/en/insights/publications/2026/06/key-contract-issues-in-agentic-ai-implementation-and-integration-deals)

**Acceptance and success metrics**
- One passing test is insufficient for non-deterministic agents: use statistical acceptance against an agreed evaluation set with accuracy and latency thresholds, and test business outcomes in operation. [F][I] — [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2026/06/key-contract-issues-in-agentic-ai-implementation-and-integration-deals)
- NVIDIA recommends measuring accuracy, tool calls and tokens *with and without* the ontology on expert-verified questions. [F][V] — [GitHub](https://github.com/NVIDIA/auto-ontology)

**Pilot shape signals**
- A Fabric IQ practitioner describes a contained pilot of about four weeks, one model in and one governed ontology out, better only on the questions covered. [S][I] — [Towards AI](https://pub.towardsai.net/fabric-iq-is-ga-mostly-46bedac669d8)
- Gartner frames a "minimum viable ontology" for the context layer (title/abstract only). [S][I] — [Gartner](https://www.gartner.com/en/documents/8304653)
- Atlan suggests measuring expert review time in the POC and pricing year-one set-up separately from year-two maintenance. [S][V] — [Atlan](https://atlan.com/know/ai-agent/ontology/ontology-vendor-evaluation-questions/)

**Failure reasons**
- Gartner (25 June 2025, a *forecast*): over 40% of agentic AI projects cancelled by end-2027, due to escalating cost, unclear value or inadequate risk controls. [S][I] — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)
- Atlan cites a synthesis that under 15% of enterprise knowledge graph projects pass pilot; causes include sponsorship, drift and ontology design cost. Underlying source not verified; do not headline it. [S][V] — [Atlan](https://atlan.com/know/ai-agent/knowledge-graph/enterprise-knowledge-graph-pitfalls.md)
- Data quality/trust is a top-three barrier for 75.9%, against 63.5% for missing context/lineage. [S][V] — [Modern Data Company via HPCwire](https://www.hpcwire.com/bigdatawire/this-just-in/the-modern-data-company-finds-data-quality-is-top-barrier-to-production-ai-agents/)

### Inferences
**Domain selection scorecard** (score 1–5; proposed)
- Measurable unit outcome and existing baseline; weekly volume high enough for statistics; crosses at least 3 systems including documents; named business owner with time to approve definitions; permitted API access (check SAP/other terms); errors reversible; reusable entities for the next domain. Reject if one clean source and fixed questions: use plain SQL or a semantic view.

**Offer ladder** (proposal; durations are judgement, not benchmarks)

| Stage | Duration | Deliverable | Commercial form |
|---|---|---|---|
| 0. Context readiness diagnostic | 2 weeks | Estate map, platform status check, API-rights check, 50–100 expert-verified questions, baseline score | Low fixed fee, credited to pilot |
| 1. Exception-queue pilot | 6–8 weeks | Minimum viable ontology, certified by business; agent in shadow then supervised mode; A/B/C results | Fixed price, milestone and evaluation gated |
| 2. Production domain | 3–4 months | Live agent, curator loop, monitoring, runbook, hand-over | Fixed fee or capacity; optional capped bonus |
| 3. Context stewardship | Ongoing | Freshness, drift, change review, evaluation regression, new sources | Subscription per domain (not per seat or node) |
| 4. Next domain | 6–10 weeks each | Reuse of shared entities | Fixed price, falling with reuse |

- **Pilot must run three arms:** (A) current process/rules, (B) strong model + agentic search over the same data, (C) the same + certified ontology/graph. Proceed only if C beats B by an agreed margin. This answers the contrarian case and is itself a differentiator.
- **Metrics:** correct-resolution rate; wrong-but-confident rate; escalation rate; cycle time; cost per resolved case including tokens; expert minutes per certified concept; time from source change to updated knowledge; share of concepts reused in domain two.
- **Pricing guidance:** lead with fixed pilot + domain subscription; pass platform/model consumption through transparently; offer an outcome bonus only on stage 2 with a re-baselining clause. Do not bill per ontology object, since generation is nearly free.

### Gaps
- No trustworthy market benchmark for pilot price or ontology maintenance cost was found; the writer should not state price points as researched facts.

## 6. What are the main risks, and how should they be handled?

### Takeaway
The largest risk is platform absorption, already happening. The second is being denied agent access to systems of record. Both argue for owning portable content, evaluation and process, rather than infrastructure.

### Cited Findings
- **Absorption:** within about six weeks (3 Nov – 16 Dec 2026) Snowflake launched Business Ontology, AWS made Context GA with free graphs, and Databricks released Unity Ontology with review queues and agent feedback. Sources in section 1: [Snowflake](https://snowflake.com/en/blog/business-ontology-context), [AWS](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation), [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)
- **Access control by application vendors:** SAP §2.2.2 as quoted above; SAP may throttle or suspend non-compliant use. [F] — [SAP](https://help.sap.com/doc/sap-api-policy/latest/en-US/API_Policy_latest.pdf). SAP reportedly directs agentic use to A2A via Joule. [S][I] — [Techzine](https://www.techzine.eu/blogs/applications/141323/sap-blocks-external-ai-agents-salesforce-and-servicenow-dont/)
- **EU regulation:** Digital Omnibus on AI adopted as Regulation (EU) 2026/1744 of 8 July 2026. Stand-alone Annex III high-risk duties moved from 2 Aug 2026 to **2 Dec 2027**; Annex I embedded systems to 2 Aug 2028. Credit and some HR uses should be checked against Annex III. [S][I] — [European Parliament](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai); [Orrick](https://www.orrick.com/fr-FR/Insights/2026/05/EUs-Digital-Omnibus-on-AI-7-Key-Changes-You-Need-to-Know)
- **IP ownership:** rights in prompts, configurations, evaluation sets and fine-tuned weights should be expressly allocated; rights in purely AI-generated output may be weak, so a standard assignment may convey less than expected. State whether prompts, logs and embeddings may train models. [F][I] — [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2026/06/key-contract-issues-in-agentic-ai-implementation-and-integration-deals)
- **Exit:** agree hand-over of prompts, orchestration logic, evaluation sets and log exports at signing. [F][I] — [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2026/06/key-contract-issues-in-agentic-ai-implementation-and-integration-deals)
- **Data leaving the boundary:** Palantir warns that Ontology MCP exposes data to external clients. [S] — [Palantir](https://palantir.com/docs/foundry/ontology-mcp/overview/). NVIDIA advises a data review because optional predictions send rows to an external endpoint. [F] — [GitHub](https://github.com/NVIDIA/auto-ontology)

### Inferences

| Risk | Mitigation in the offer |
|---|---|
| Absorption by platforms | Write into native ontologies; keep canonical definitions as versioned files; re-run a quarterly build/buy review; never charge for storage or generation |
| Blocked or costly API access | API-rights check in stage 0; use A2A/endorsed data products; put it in assumptions |
| Data residency | Deploy in client tenant; model choice per region; metadata-only graph where content cannot move |
| Customer IP | Client owns its ontology, mappings, evaluation set and traces; firm keeps tooling, templates and generic patterns; no cross-client learning without written consent |
| Regulated decisions | Start with recommend-only exception handling, log evidence and approver |
| Preview dependency | No production commitment on preview features; fallback route named |
| Wrong context scaled quickly | Certification tiers, expiry dates, regression tests, rollback |

- The main tension: reusable industry ontology is the firm's route to margin, but client-specific meaning is the client's IP. Split "public-standard / firm template / client extension" namespaces from day one.

### Gaps
- EU Data Act switching rules, UK/US sector rules and data-residency terms of each product were not researched in depth. Not legal advice.

## 7. Contrarian view: is a context graph or ontology unnecessary?

### Takeaway
The sceptics are partly right. Stronger models with file or agentic search close much of the gap on simple and well-modelled questions, so a graph is not a default. It earns its cost on repeated multi-hop questions, on governed metrics where silent error is unacceptable, and where actions need permissions and audit.

### Cited Findings
**Evidence against needing one**
- Text-to-SQL accuracy with no semantic layer nearly doubled between 2023 (32.7%, GPT-4) and 2026 (64.5%, all questions). With light modelling, plain text-to-SQL reached 90.0% (Sonnet 4.6) and 84.1% (GPT-5.3 Codex). 11 questions, 20 runs each; author sells a semantic layer. [F][V] — [dbt Labs, 7 Apr 2026](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- File-based context retrieval improved frontier-model accuracy (+2.7%, p=0.029) and scaled to 10,000 tables through domain partitioning; it hurt open-source models (−7.7%). The frontier/open-source gap (21 points) exceeded any format or architecture effect. 9,649 experiments. [S][I, preprint] — [McMillan, arXiv 2602.05447](https://arxiv.org/abs/2602.05447v1)
- Agentic search substantially improves plain RAG and narrows GraphRAG's lead. [F][I, preprint] — [arXiv 2604.09666](https://arxiv.org/abs/2604.09666)
- Better retrieval does not translate proportionally into better answers (a "retrieval-generation gap"), so retrieval metrics can overstate graph benefits. [F][I, workshop paper] — [arXiv 2606.25656](https://arxiv.org/abs/2606.25656)
- Moor Insights' Mike Leone: "Most vendors selling a drop-in fix are overpromising." [F][I, opinion] — [VentureBeat, 2 June 2026](https://venturebeat.com/data/ai-agents-keep-giving-confident-wrong-answers-the-context-layer-is-enterprise-ais-next-production-problem)
- Semantic-layer users did not report fewer failures (section 2, point 4). [F][I] — [VB Pulse](https://venturebeat.com/vb-pulse-agentic-context-layers-report-september-2026)
- Asurion's invoice result came from rules on an error queue, with no ontology reported. [F] — [analysis](https://www.beri.net/article/asurion-copilot-studio-invoice-exception-agent-touchless-ap-20-to-70-percent-dynamics-365-finance)

**Evidence for one**
- Same dbt benchmark: semantic layer 98.2% and 100%, and it *fails loudly* when out of scope, whereas text-to-SQL can return a plausible wrong number. [F][V] — [dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- GraphRAG retains an advantage on complex multi-hop reasoning and is more stable, *if* its offline build cost is amortised over many queries. [F][I] — [arXiv 2604.09666](https://arxiv.org/abs/2604.09666)
- BBVA 54% → 89% (early testing) and Databricks 91% vs 45%/58%. [F][V] — [AWS](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation); [Databricks](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)

### Inferences
**Escalation rule ("least semantics that works")**
1. One clean source, fixed questions → SQL or API.
2. Many documents, mostly single-hop → agentic search with permissions and good metadata.
3. Shared KPIs, audit exposure → semantic/metrics layer.
4. Repeated multi-hop questions across systems, entity ambiguity → bounded domain graph/ontology.
5. Agents taking actions across domains → ontology with actions, policy, provenance and decision traces.

- The durable value is *agreed meaning, authority, provenance and evaluation*. These remain necessary with better models, because a model cannot infer which of three valid "active customer" definitions the board approved. The graph database itself is optional.
- Models improving raises the bar yearly, so the with/without test should be re-run at each major model change and unneeded structure removed.

### Gaps
- No independent, peer-reviewed enterprise-scale head-to-head of "frontier model + search" vs "frontier model + ontology" on real multi-system data was found. The strongest pro-ontology numbers are all vendor-reported; the academic ones use public QA datasets.
