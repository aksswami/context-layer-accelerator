# COA open-source / cloud-agnostic assessment

Research date: 2026-12-12. Upstream inspected at tag `v0.4.0` (commit `9318d98`, released 2026-12-08 08:32 SGT).

## Decisions so far (2026-12-12)

- **Project name: Context Layer Accelerator,** in the repo
  [github.com/aksswami/context-layer-accelerator](https://github.com/aksswami/context-layer-accelerator). The upstream
  it draws on is `aws/context-ontology-accelerator`; that name is used only when referring to upstream.
- **Parity with COA (latest decision; supersedes "capability, not code").** *Interpretation:* match COA's
  capabilities and interfaces, and reuse COA's Apache-2.0 code wherever it fills a gap. AWS services are swapped for
  open-source components. COA is vendored at v0.4.0 with selective cherry-picks; this is **not a tracking fork**,
  because upstream takes no PRs. The plan's **COA reuse map** marks every module as as-is, lift+swap, replace or drop.
  Because of this, TrustGraph, Wren and LibreChat were dropped in favor of COA's own document pipeline, serve tiers,
  MCP tools and web app.
- **Semantic engine: Cube Core** (user decision, over the earlier Wren recommendation).
  - Reasons: mature; Apache-2.0 including Cube Store and the Trino driver; governed metric model with
    pre-aggregations; BI-facing SQL and REST API.
  - Cube's missing open-source NL and MCP layer is filled by lifted COA code (Tier 1 matcher, NL-to-SQL and
    NL-to-SPARQL, routing and fall-through, MCP tools, REST and SPARQL APIs).
- **COA is the reference architecture** (user decision). The bank client is on-prem, which validates the need: no
  open-source equivalent to COA's ontology and governance architecture exists. The base is Cube + Trino + lifted COA.
  **NVIDIA Auto Ontology is a source of liftable pieces** (auto-discovery: query-history mining, FK inference, term
  extraction, PII detection, SQL attributes, answerability), not the base.
- **Scale target:** hundreds to about 1,000 QPS and up to 1M users. The plan has a Scale section mapping COA's AWS
  scaling to Kubernetes, with bottlenecks and a load-test gate. COA itself ships far below that by default (see the
  evidence check below).
- **Customer-level entitlement enforcement lives in this repo** (user decision).
- **Load model:**
  - 1M users with 20–30% concurrently active (200k–300k sessions).
  - QPS follows from think time; design point: 250k active, one question every 4 minutes ≈ 1,040 QPS (one per minute
    ≈ 4,200 QPS).
  - No latency targets until the baseline load test.
  - **Feasibility finding: LLM throughput is the gating constraint.** At ~1,040 QPS, even 90% deterministic (Tier 1
    fast path) answers need ~470 chat calls/s and ~93M tokens/min, several times a typical single hosted quota (order
    of ~170 calls/s and 2–30M tokens/min).
  - So the target needs ≥ ~96% deterministic answers on one typical quota, or ≥ ~80% with ~1k calls/s of provisioned
    or multi-deployment capacity.
  - Tables and the deterministic-coverage workstream are in the [plan](plan.md)'s Scale section.
- **Sources:** MySQL, MariaDB, Oracle and COA's Databricks connectors are not shipped. Sources are pluggable through a
  documented extension point:
  - a curated Trino image, extended by the implementer's plugin and catalog;
  - entry-point registries replacing COA's static source and engine adapter registries.

  Implementers bring their own driver under their own license. Implementer extensions are outside our CI license
  gate, with a report-only scan provided.
- **Licenses:** W3C, 0BSD and zlib count as BSD-equivalent (user decision), so COA's pySHACL code, which needs owlrl,
  is kept.
- **This is effectively a soft fork** of COA's serve, governance, ontology and metric code (same code and interfaces,
  AWS adapters swapped). Upstream releases come in by periodic per-module cherry-picks from release tags, with changes
  isolated in adapter modules (plan: "Upstream intake").
- **Access control** follows the user's bank requirements (an internal access-control comparison; not included in this repo):
  - COA's Cedar, namespace, table-allowlist, column-denylist and metric-allowlist controls are lifted.
  - Customer-level rows are excluded before aggregation on every path: Trino + OPA as the end user, including through
    Cube.
  - Documents and graph retrieval are ACL-filtered.
  - Entitlements come only from an authoritative source.
  - The requirements' section 8 tests are a POC acceptance gate.
  - Customer-level enforcement lives in this repo (decided).
- **Models: provider-neutral.** LiteLLM exposes one OpenAI-compatible endpoint that implementers point at any hosted
  or self-hosted model.
- **Implementer responsibilities (the repo takes no stance and ships no code for these):**
  - whether client data may be sent to hosted model APIs;
  - which provider and region to use;
  - PII masking, redaction and other egress controls.

  Presidio and all masking code were removed from the stack. The repo documents what each component sends to the
  model gateway so implementers can decide.
- **First federated sources (confirmed):** PostgreSQL and Iceberg on S3-compatible storage; SQL Server optional (MIT
  driver).
- **Federated queries across sources are required**, with Trino as the federation layer and OPA for row and column
  policy.
- **Runtime:** docker-compose first, with every service kept Kubernetes-deployable (Helm later).
- **MVP:** structured data plus documents, covering COA's unstructured pipeline: upload, preprocessing, OCR, entity
  extraction, embeddings, lexical graph, and Tier 3.
- **License policy: Apache-2.0, MIT or BSD,** so the stack is easy to recommend to clients.
  - GPL, LGPL, AGPL, SSPL, BSL and source-available are excluded, including bundled defaults.
  - ISC, the PostgreSQL License, W3C, 0BSD and zlib count as BSD-equivalent (user decision); EDL-1.0 is BSD-3 text.
  - PSF-licensed libraries are allowed.
  - Unmodified MPL-2.0 libraries (e.g. certifi) and language runtimes and OS (OpenJDK, CPython, base images) are out of
    scope.
  - So PostgreSQL, pgjdbc, rdflib, RDF4J and BSD/ISC/PSF transitive libraries are allowed. MySQL stays excluded because
    of its GPL driver.
- Main consequences:

  | Change | Reason |
  |---|---|
  | Garage, Grafana and Loki → SeaweedFS, Perses and VictoriaLogs | AGPL |
  | MongoDB avoided (LibreChat dropped; COA's web app is used) | SSPL |
  | DataHub's MySQL → PostgreSQL; `cp-kafka` → apache/kafka | GPL; Confluent licensing |
  | owlready2, ROBOT and owlrl → Apache Jena SHACL and reasoners + ELK (pySHACL on rdflib is also allowed) | LGPL/AGPL inside owlready2 and ROBOT; owlrl's W3C license is outside the policy |
  | Langfuse dropped (with its Redis/Valkey and ClickHouse) | Tracing via LiteLLM OTel → Jaeger |
  | MySQL removed from the default federated sources | Its JDBC drivers are GPL/LGPL |
  | Graph store: Jena Fuseki for both the ontology and COA's lexical graph (graphrag's SPARQL store) | Neo4j, Memgraph and FalkorDB excluded; Apache AGE has no graphrag adapter |

- Open-core paid features are avoided:
  - Cube's Cloud-only AI API, agent and MCP: filled by lifted COA tiers and MCP tools.
  - LiteLLM SSO and audit: config/API admin plus router and OTel audit logs.
  - TrustGraph's paid KBAC/IAM: not needed; TrustGraph is dropped and COA's pipeline uses ACL-tagged chunks and nodes.
  - DataHub Cloud features: OSS features plus a ported enrichment job.
- **Docling model weights verified (2026-12-12):**
  - Heron layout and TableFormerV2: Apache-2.0. Figure classifier: MIT. Tesseract and EasyOCR: Apache-2.0.
  - Docling's *default* table model repo (`docling-models`) is tagged both CDLA-Permissive-2.0 and Apache-2.0, and
    CodeFormulaV2 is CDLA-Permissive-2.0. So the plan pins TableFormerV2, keeps code and formula enrichment off, and
    allow-lists the weights in CI.
- The full license tables are in the plan.
- **Still open:**
  - the design think-time and deterministic-share target (with the implementer's LLM throughput strategy);
  - Cube vs COA composer roles;
  - Hive Metastore;
  - latency targets after the baseline.
- The reference architecture, license tables, coverage matrix and open decisions are in
  [plan.md](plan.md). Sections 1–7 below are the original assessment, kept for context. Its section 7
  decisions are all resolved or superseded.

## Semantic engine: Wren vs Cube Core (for this stack)

**Outcome: the user chose Cube Core.** The comparison below is kept for the record.

Verified 2026-12-12 from both repositories and their docs. Wren is `Canner/WrenAI` `core/`, wrenai v0.18.1. Cube is
`cube-js/cube`, Cube Core.

| | **Wren AI engine (`core/`)** | **Cube Core** |
|---|---|---|
| **License of the parts we'd use** | `core/**` Apache-2.0: the `wrenai` CLI, `wren-core` Rust engine (DataFusion), `wren-core-py`, MCP server (`mcp` extra) and Trino connector (`trino` extra, trino-python-client Apache-2.0). The repo LICENSE **reserves future AGPL-3.0-only modules**; none exist today. Pin the version and gate it in CI | Repo default Apache-2.0, some packages MIT. API server, `@cubejs-backend/trino-driver` (Apache-2.0) and **Cube Store** (Rust, Apache-2.0; bundles RocksDB, dual GPL-2.0/Apache-2.0, used under Apache) |
| **MCP server** | **Included in OSS** (`wren serve mcp`) | **Cube Cloud only** (hosted endpoint); the router would need its own MCP tools over Cube's APIs |
| **Paid features we'd otherwise need** | Row/column security, GenBI UI, agentic mode. Not needed: OPA in Trino enforces rows and columns, and the router supplies the UI and agent | AI API, conversational agent, MCP server and Analytics Chat are all Cloud-only. Row-level security via `queryRewrite` is OSS, but OPA covers it anyway |
| **Trino support** | Yes (`trino` extra; plans and transpiles to Trino SQL) | Yes (Trino driver; also a Presto driver) |
| **Fit with the context router** | **NL-to-SQL.** The router's LLM writes SQL against the semantic model (MDL), using Wren's context and memory tools. Wren checks read-only and strict policy (MDL-only tables, denied functions), plans and transpiles to Trino SQL. The router runs it on Trino as the end user. Native Apache Ossie ⇄ MDL converter | **Metric API.** Strong deterministic Tier 1 (measures and dimensions via SQL API or REST), but no OSS NL layer: the router must build NL → Cube query mapping and its own MCP tools. Pre-aggregations (Cube Store) give fast repeated metric queries |
| **Optional extras to watch** | The `memory` extra downloads a local embedding model (`paraphrase-multilingual-MiniLM-L12-v2`, Apache-2.0) and LanceDB; keep it off or allow-list it. Don't install `postgres` (psycopg, LGPL) or `mysql` | None needed beyond the Trino driver |
| **Maturity** | About 18.5k stars; **pre-1.0** (v0.18.x); restructured in 2026 (the standalone `wren-engine` repo was archived and merged into `core/`); fast release cadence | About 21k stars; since 2018; Cube Core v1.x with a stated open-source commitment (May 2026); SQL API is its primary API going forward |

**Recommendation under the Apache/MIT/BSD policy: Wren.**

- **Main reason:** the open-source part of Wren already does what the router's Tier 1/2 needs. It provides governed
  SQL planning and transpiling against a semantic model, read-only and strict SQL policy, an MCP server, Ossie
  interchange, and Trino support, all Apache-2.0 and none of it behind a paywall. Cube Core's natural-language,
  agent and MCP layers are Cloud-only, so choosing Cube means building that layer ourselves.
- **Costs to accept:** Wren is pre-1.0 and churning, and it reserves future AGPL modules. Pin the version, keep the
  license gate on, and keep the router's Wren adapter thin so Cube can be swapped in.
- **When to pick Cube instead:** heavy repeated metric workloads that need pre-aggregation caching, or clients that
  already run Cube.

## NVIDIA Auto Ontology: evaluated as a base, used as a source of liftable pieces

Verified 2026-12-12 from [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) at v1.4.0 (cloned and
inspected) and the user's access-control comparison. **Role decided by the user:** a source of liftable
auto-discovery pieces, not the base. The plan lists the pieces, their sizes and dependencies.

**Evidence check on the user's view:**

| User's view | Evidence | Verdict |
|---|---|---|
| Strong at auto-discovery | Schema, key and query-history ingest; LLM FK inference; term and synonym extraction; term families; PII detection; certification loop; claims #1 on BEAVER and BIRD-Interact | **Agree** |
| No clear architecture for rules and governance | Two roles (admin, viewer), zones, certification and tagging rules. No policy engine (no Cedar/OPA), no SHACL or constraint layer, no metric validation, no column or metric restrictions | **Agree.** It has curation governance (certification), not policy governance |
| Lacks the stack to scale | Helm chart runs **1 replica per service** with no autoscaling and a single in-cluster PostgreSQL holding all app data, catalog, ontology and pgvector embeddings. The ingestion service has no authentication. Its FastAPI services are stateless and could be scaled, but nothing is designed or shipped for it | **Agree, with nuance** |
| COA handles 100s–1,000 QPS and 1M users well | COA's *architecture* is built from scalable managed services (AgentCore, Lambda, DynamoDB on-demand, OpenSearch Serverless up to 96 OCU). **As shipped it is sized far below that, and the repo has no load tests or QPS targets.** See the next row | **Partly contradicted** |
| (COA shipped defaults) | API Gateway throttle 50 rps (burst 100), expensive operations 5 rps, WAF 50 rps per IP. A single Neptune `db.r8g.large` with no replica, which COA's docs say serves **four concurrent SPARQL queries**. ≤3 Ontop tasks per namespace. 2 concurrent document ingestions. Athena and Bedrock quotas apply on top | Reaching 1k QPS on AWS needs reconfiguration (throttles, quotas, Neptune replicas and sizing) and load testing. It is achievable, not demonstrated. Our plan needs its own load-test gate either way |

**Facts:**

| Item | Value |
|---|---|
| License | Apache-2.0 |
| Popularity and activity | About 20k stars, 1.8k forks; created 2026-04-27; v1.4.0 released 2026-12-09; roughly biweekly releases; 347 open issues |
| Outside contributions | **Accepted**: 6 of the last 24 merged PRs came from outside contributors |
| Size | About 108k lines of Python plus 55k of TypeScript (Next.js) |
| Services | FastAPI backend, ingestion and compilation service, Next.js web app with Better Auth, a separate FastMCP server, PostgreSQL + pgvector. Optional Vault and KumoRFM |

**Capabilities against COA:**

| COA capability | NVIDIA Auto Ontology |
|---|---|
| Ontology induction from catalogs | **Yes, differently.** LLM term extraction, FK inference and query-history mining into a Postgres term model, with certification and Ossie import/export. **No OWL, RDF, SHACL or R2RML** (none in the code) |
| Governed metrics | **Partly.** Certified "SQL attributes" under terms. No metric API with hard/soft validation, multi-dialect metrics or metric allowlist |
| NL-to-SQL | **Strong** (claims #1 on BEAVER and BIRD-Interact); answers return SQL and steps; answerability check |
| NL-to-SPARQL / virtual knowledge graph | **No** |
| Documents, lexical graph, Tier 3 GraphRAG | **No** ("will expand to unstructured data") |
| MCP | **Yes**: curated read-only tools plus `ask_question`, as the signed-in user |
| Federation | 11 connectors, including Trino, Snowflake, Databricks, BigQuery and Postgres. Each uses a **stored connection user**; no end-user identity passthrough |
| Access control | Better Auth (SSO, OAuth, API tokens); roles **admin and viewer only**; zones scope catalog assets. No column denylist, metric allowlist or customer-level row security (matching the user's comparison). Credentials stored in Postgres unless Vault is used |

**License issues under the Apache/MIT/BSD policy:**

| Dependency | License | Status |
|---|---|---|
| `psycopg` / `psycopg-pool` (core DAL; also needed by `langchain-postgres`) | **LGPL-3.0** | Must be replaced (e.g. asyncpg or pg8000); pervasive |
| `mysql-connector-python` | **GPL-2.0** + FOSS exception | Must be dropped |
| HashiCorp Vault (optional) | **BUSL** | Excluded |
| Kumo vendored wheels | Apache-2.0 per wheel metadata | KumoRFM itself is a commercial service; optional |
| Everything else checked (frontend: Next.js MIT, Better Auth MIT, Prisma Apache-2.0, `@nvidia/foundations-react-core` Apache-2.0; backend: duckdb, langchain, trino, snowflake and databricks clients) | Permissive | OK |

**NVIDIA lock-in:**

- Defaults point at NVIDIA's API catalog (Nemotron reasoning, embedding and rerank), but chat and embedding endpoints
  are OpenAI-compatible and configurable, so it works with LiteLLM.
- Rerank uses NVIDIA's retrieval API format and is used only during compilation.
- No GPU is required unless implementers self-host NIM.
- HeavyDB (a GPU database) and Kumo are optional.

### Side-by-side: two candidate bases for COA parity

| COA capability / requirement | **A. Cube + Trino + lifted COA** (current plan) | **B. Extend NVIDIA Auto Ontology + lift COA pieces** |
|---|---|---|
| OWL ontology induction, SHACL, versions, steward approval | COA code (lift+swap) | Must lift COA's ontology engine **beside** NVIDIA's term model, so two ontology models must be reconciled (XL) |
| R2RML + Ontop VKG + NL-to-SPARQL | COA code + Ontop | Lift from COA (L) |
| Governed metrics, validation, metric allowlist | COA metric service + Cube | NVIDIA SQL attributes, plus lifted COA metric service and allowlist (L) |
| NL-to-SQL quality | COA Tier 2 | **NVIDIA's agent (stronger on benchmarks)** |
| Tier routing and fall-through | COA router | Must merge COA tiers with NVIDIA's agent (L) |
| Documents, lexical graph, Tier 3 | COA pipeline + graphrag on Fuseki | Lift from COA (L) |
| MCP and REST interfaces matching COA | COA's (same tools and operations) | NVIDIA's tools differ; add COA's tools for parity (M) |
| Cedar, six roles, table/column/metric restrictions | COA's (as-is) | Lift Cedar and grant profiles into NVIDIA's auth (admin/viewer + zones) (L) |
| Customer-level row security | New: Trino + OPA as the end user, Cube per-user driver, retrieval ACLs | Same new work, **plus** replacing stored connection users with per-user identity in NVIDIA's connectors (M–L) |
| License clean-up | Swap a few COA deps (owlready2, Unstructured extras) | Replace psycopg across the DAL and langchain-postgres; drop the MySQL connector (L) |
| Footprint | Many services (Trino, Cube, DataHub, Fuseki, OpenSearch, Temporal, Keycloak, …) | Small core (Postgres + 3 services), but it grows to similar size once COA pieces are added |
| Upstream | None (COA takes no PRs; we vendor) | **Active upstream that accepts PRs**, though large COA-derived features may not be accepted |
| Parity reached | **High**: COA's own code and interfaces | **Medium**: NVIDIA's behavior plus grafted COA parts; interfaces differ unless COA's are added |

**Recommendation (now also the user's decision): A, Cube + Trino + lifted COA, with NVIDIA auto-discovery pieces
lifted into COA's inducer.**

- **Main reason:** NVIDIA Auto Ontology lacks about half of COA (OWL/SHACL/R2RML, virtual knowledge graph and
  NL-to-SPARQL, documents and graph RAG, Cedar-level grants, metric governance). Grafting COA's ontology engine onto
  its different term model means maintaining two ontology models. It also needs an LGPL psycopg removal across its
  data layer.
- **Where B wins:** text-to-SQL quality, a smaller core, and an upstream that accepts PRs.
- **When to reconsider:** if the user relaxes parity to "structured text-to-SQL first". Then B (with psycopg
  replaced) is faster to value and easier to maintain. NVIDIA Auto Ontology is also useful under A as an NL-to-SQL
  benchmark, and its evaluation approach is worth reusing.

## 1. Summary and verdict

**What "COA" actually is.** The upstream is the **AWS Context *Ontology* Accelerator** (not "Context Layer"), at
[github.com/aws/context-ontology-accelerator](https://github.com/aws/context-ontology-accelerator) with docs at
[aws.github.io/context-ontology-accelerator](https://aws.github.io/context-ontology-accelerator/). Confidence is high:
it is the only AWS project matching the name, it is abbreviated "COA" throughout its own code and docs, and nothing
called "Context Layer Accelerator" exists on GitHub or AWS. It is a governed semantic layer for agents: it scans data,
induces an OWL ontology with human review, defines governed metrics, and serves answers over MCP, REST and SPARQL.

**Verdict: don't do a hard fork or a wholesale port. Do one of two things, depending on what the user is really after
(the first open decision below):**

1. **If the user needs COA's specific capabilities** (OWL ontology induction from catalogs, R2RML virtual knowledge graph
   over SQL, governed metrics, tiered NL→metric/SQL/SPARQL resolution, Cedar + SQL firewall): build a
   **pluggable-provider soft fork** that keeps AWS as one backend and adds a "portable" profile. Track upstream
   releases instead of freezing a copy. Start with a serve-path spike, because that path is the most valuable and
   already sits behind Python `Protocol` interfaces.
2. **If the user needs "ontology-grounded context for agents, on-prem"** and isn't tied to COA: **compose existing OSS**
   instead. Use TrustGraph (Apache 2.0) for ontology-guided knowledge graphs, GraphRAG and MCP, plus Wren AI engine or
   Cube Core for governed metrics and NL-to-SQL, plus Ontop if a virtual knowledge graph over SQL is needed. This is far
   less code to own, but no single project matches COA's combination of features.

**Why not a straight port:**

- **Size.** About 270k lines of non-test Python, a 160k-line React app, 22k lines of CDK, 8k lines of Java connectors,
  and 426k lines of tests.
- **Very fast upstream churn.** Releases ship about weekly and are pre-1.0. From `v0.3.11` to `v0.4.0` (18 days),
  2,375 files changed with 468k insertions.
- **Upstream won't take PRs.** The repo is a read-only mirror, so portability seams can't be upstreamed and a fork pays
  the full merge cost on every release.
- **Hard dependencies run through the data plane, not only the edges.** These are Athena/Glue/Lake Formation federation,
  Neptune used as both an RDF store and an openCypher store, Step Functions/Lambda/ECS orchestration, and the DataZone
  catalog.

**Why the pluggable route is still viable:**

- The code already has provider seams: `LLMClient`, `VectorClient`, `GraphClient`, `SparqlEndpointClient` (serve),
  `VectorStore`/`GraphStore`/`LexicalGraphStore` (ontology engine), `MetadataStoreClient` (catalog), and a DAO base for
  DynamoDB. Only AWS implementations exist today.
- Much of the core is open already: Ontop (VKG), Cedar (`cedarpy`), pySHACL, rdflib, owlready2, sqlglot, spaCy, the MCP
  SDK, Strands Agents, Cloudscape, and plain OIDC auth.
- The document-graph library COA uses (`graphrag-lexical-graph`, awslabs) already supports Neo4j, pgvector and RDF
  stores.
- `bedrock-agentcore`'s `BedrockAgentCoreApp` is a plain HTTP app, so the serve container can run on Kubernetes.

**Top risks:**

1. **Answer quality drops off Bedrock/Claude.** Prompts, effort/thinking flags, prompt caching, Bedrock Guardrails and
   Cohere Embed v4 are tuned together. Swapping models needs an eval harness and a re-index.
2. **Replacing Athena federation (Trino plus a catalog plus access control) is the biggest single item.** The Java
   Athena Federation connectors (Databricks and custom) don't carry over.
3. **Fork drift.** Without upstream cooperation, every release is a rebase over a large, fast-moving tree.
4. **Rewriting the IaC.** CDK becomes Helm/compose, and the event-driven glue (SQS → Step Functions → Lambda/ECS,
   EventBridge-driven per-namespace VKG services) must be re-architected rather than translated.
5. **Licensing traps in replacements.** MinIO CE was archived in April 2026, Neo4j Community is GPLv3, FalkorDB uses
   SSPL, Memgraph uses BSL, and the OpenMetadata UI and MCP use the Collate license. Pick Apache/MIT components
   deliberately.

## 2. Upstream facts

| Item | Value |
|---|---|
| Repo | [aws/context-ontology-accelerator](https://github.com/aws/context-ontology-accelerator) (created 2026-07-28) |
| License | **Apache-2.0**. NOTICE lists third-party deps; one LGPL-3.0 runtime dep (`owlready2`) |
| Activity | about 1.5k stars, 176 forks, 73 open issues; tags `v0.3.2`…`v0.4.0`, roughly weekly releases; commits are "Mirror sync" from an internal repo |
| Contributions | **No PRs accepted** (CONTRIBUTING.md); issues only |
| Fork/redistribute | **Allowed** under Apache 2.0: modify, redistribute and use commercially, keep LICENSE and NOTICE, and state changes. **No trademark grant** (§6), so don't name the product "AWS …" or "Amazon …" |
| Existing non-AWS ports | None found. The forks are mirrors, and there are no upstream issues about Azure, GCP, on-prem, Kubernetes, Ollama or Neo4j. One open issue ([#141](https://github.com/aws/context-ontology-accelerator/issues/141)) asks for a third-party LLM router |
| Deploy region | Defaults to `us-east-1`; needs AgentCore Runtime and DataZone in the region |

## 3. What COA does (inventory)

**Stages:** Scan → Model → Metrics → Serve, all scoped by namespace and governed by Cedar roles (`namespace-owner`,
`maintainer`, `data-steward`, `data-analyst`, `platform-admin`, `platform-viewer`).

- **Scan, structured.** You register a source (Glue, JDBC: Postgres, MySQL, SQL Server, Redshift, Snowflake, …;
  Databricks; or a custom Athena connector). An SQS message starts a Step Functions pipeline. A Discovery Lambda writes
  schema to DataZone. A Federation Lambda creates a Glue connection, registers it with Lake Formation and sets up an
  Athena federated catalog. An ECS enrichment task uses Bedrock to write descriptions, synonyms and tags. Stewards
  then approve or reject.
- **Scan, unstructured.** Documents go into S3. SQS starts Step Functions, which runs Fargate preprocessing (Unstructured
  library, Textract OCR, or a Bedrock vision model), then a Fargate KG build using awslabs GraphRAG. Bedrock extracts
  entities. Cohere Embed v4 creates embeddings. The lexical graph goes to Neptune over openCypher and the vectors go to
  OpenSearch Serverless.
- **Model.** Ontology induction reads approved catalog metadata, matches concepts against foundational ontologies by
  embedding search, and emits an OWL 2 proposal plus R2RML mappings. Proposals live in DynamoDB and S3. A steward
  accepts, which publishes an immutable version. Deploying it loads Neptune (RDF named graph per namespace), re-indexes
  OpenSearch and reloads Ontop. HermiT/ELK reasoning and SHACL validation also run here.
- **Metrics.** Governed metrics with multi-dialect SQL go through validation, are published to Neptune as OWL classes
  and embedded in OpenSearch. Ossie (Apache Ossie, formerly OSI) and a COA-native format handle import and export.
  `metric-graph` adds parameterized SPARQL metrics.
- **Serve.** The Context Manager runs on Bedrock AgentCore Runtime and resolves questions in tiers:
  - **Tier 1:** a metric matcher using spaCy, with no LLM call.
  - **Tier 2:** NL-to-SQL from the ontology, with NL-to-SPARQL through Ontop as a fallback.
  - **Tier 3:** vector search plus graph traversal, with Bedrock synthesizing the answer.

  Every query passes a Cedar check and a SQL firewall (sqlglot), then runs over direct JDBC or Athena. It is reachable
  from a Playground (SSE), REST (API Gateway → Lambda → AgentCore) and an MCP server on AgentCore, plus a local stdio
  `mcp-proxy`.
- **UI:** React plus Cloudscape, using `oidc-client-ts`, served via CloudFront.
- **Languages and tooling:** Python 3.12 (uv), TypeScript (pnpm, Nx), Java 17–24 (Smithy codegen and Athena connectors).
  API contracts are Smithy → OpenAPI. IaC is AWS CDK v2 (TypeScript) with foundation stacks (network, auth, authnz,
  storage, web, WAF, guardrail) and service stacks (api, namespace, sources, ontology, serve, metric, vkg, mcp,
  data-layer). Deployment is `make deploy-dev` (preflight → build → synth → `cdk deploy`); teardown has many
  workarounds for resources CloudFormation doesn't own (AgentCore ENIs, DataZone, ECS services created at runtime,
  Glue connections).

**Package sizes (non-test lines of code):**

| Package | Lines |
|---|---|
| context-manager (serve) | 87k |
| ontology-engine | 61k |
| sources | 30k |
| libs/common | 25k |
| metric-service | 23k |
| workflow-agents | 14k |
| metric-graph | 9k |
| control-plane | 5k |
| mcp-server | 4k |
| web-app (TypeScript) | 162k |

141 non-test Python files import boto3.

## 4. AWS dependency map

How coupling is measured: files touching the service in non-test Python, and whether a provider seam already exists.
Effort sizes are relative:

- **S:** one client module plus config.
- **M:** several modules, behind an existing seam.
- **L:** cross-package work with different semantics; needs new adapters and tests.
- **XL:** re-architecture plus an IaC rewrite.

| AWS service | Used for | Coupling (evidence) | OSS replacements (tradeoffs) | Effort |
|---|---|---|---|---|
| **Bedrock (Converse, vision) + Strands `BedrockModel` + llama-index Bedrock** ⚠️ | Enrichment, induction, NL→SQL/SPARQL, Tier 3 synthesis, agents, PDF vision | 117 files mention Bedrock; 27 direct `converse`/`invoke_model` calls; `LLMClient` Protocol in serve; `coa_common.bedrock` wrapper | **LiteLLM** proxy (MIT, OpenAI-compatible, keeps Bedrock/Azure/Vertex as backends); **vLLM**/**Ollama** for self-hosted open weights; Strands and llama-index both have LiteLLM/OpenAI providers. Tradeoff: prompts are tuned to Claude (effort, thinking, cache flags) and quality must be re-proven | **L** |
| **Bedrock embeddings (Cohere Embed v4, 1024-d)** ⚠️ | Concept, metric and chunk vectors | `coa_common/embeddings.py` has Cohere/Titan-specific request bodies; `EmbedClient` Protocols | **HF TEI** serving BGE-M3 / Qwen3-Embedding / nomic, or an OpenAI-compatible API. Requires a full re-index; dimension and multilingual quality differ (COA supports Japanese namespaces) | **M** |
| **Bedrock Guardrails** ⚠️ | Prompt-injection and content screening, metrics | 56 files mention guardrails; `guardrail_id` is threaded through `LLMClient` | **NeMo Guardrails** (Apache 2.0), **Llama Guard**, **LLM Guard** (MIT). Semantics differ; needs a no-op default plus an adapter | **M** |
| **Neptune (RDF/SPARQL)** ⚠️ | Ontologies and metrics as RDF, one named graph per namespace; graph sources | 188 files mention SPARQL; `GraphStore` Protocol; SigV4 auth; Neptune loader references in about 10 files | **Apache Jena Fuseki** (Apache 2.0, mature), **Oxigraph** (MIT/Apache, fast, simpler), Virtuoso OSE (GPLv2), GraphDB Free (proprietary). Need to remove Neptune-specific loader and IAM paths | **L** |
| **Neptune (openCypher lexical graph)** ⚠️ | Document entities, topics and statements for Tier 3 | 19 files; mostly via `graphrag-lexical-graph` (`neptune-db://` URIs) | **Neo4j** (supported by graphrag; Community is GPLv3), **Apache AGE** (Apache 2.0, no graphrag adapter), FalkorDB (SSPL; graphrag contrib supports semantic search only). graphrag also lists RDF/SPARQL stores, which could collapse two stores into one; needs a spike | **M** |
| **OpenSearch Serverless** | Vector indexes per namespace | 52 files; shared `coa_common.opensearch` client; `VectorStore`/`VectorClient` Protocols | **OpenSearch** self-hosted (Apache 2.0; mostly removes SigV4 and AOSS collection APIs). **pgvector** (graphrag supports it; fewer moving parts). Qdrant (Apache 2.0) | **S–M** |
| **DynamoDB** | Namespaces, sources, roles/grants, ontology registry, proposals, idempotency | 46 files; `coa_common/dao` base plus a DynamoDB implementation | **PostgreSQL** (JSONB plus row-level transactions; recommended). ScyllaDB Alternator speaks the DynamoDB API but ScyllaDB moved to a source-available license (verify). Conditional writes, TTL and streams need equivalents | **M–L** |
| **DataZone / SageMaker Unified Studio** ⚠️ | Metadata catalog: assets, custom form types, review status | 49 files; `MetadataStoreClient` ABC with only `SMUSClient` | **Postgres tables** (simplest, fully owned), **DataHub** (Apache 2.0, MCP, glossary), **OpenMetadata** (core Apache 2.0; UI, ingestion and MCP under the Collate Community License). The review workflow and forms must be re-modeled | **L** |
| **Athena + Glue Catalog + Lake Formation + Athena Federation connectors** ⚠️⚠️ | Cross-source SQL, Glue/S3 sources, query-time grants | 71 files mention Athena; Federation Lambda; Java connectors (Databricks, example, toolkit); direct-JDBC adapters already exist for Postgres, MySQL and SQL Server | **Trino** (Apache 2.0; Athena is Trino-derived, so the dialect is close). Catalog: **Iceberg REST** (Apache Polaris, Lakekeeper) or Hive Metastore. Grants: Trino access control via **OPA** or **Apache Ranger**. Databricks goes through Trino's Delta/Unity paths or direct JDBC. MVP option: direct JDBC only, no federation | **XL** |
| **Step Functions + SQS + EventBridge + Scheduler** ⚠️ | Scan, ingest, deletion and cleanup pipelines (5 state machines, about 175 `sfn` refs in CDK); `ontology.deployed` events | 68 Python files reference them; mostly the CDK sources stack | **Temporal** (MIT; durable workflows in Python), **Argo Workflows** (Apache 2.0; Kubernetes-native), Hatchet/Prefect. Queue: **NATS JetStream** (Apache 2.0) or RabbitMQ. Cron: Kubernetes CronJob | **L–XL** |
| **Lambda (36 functions) + API Gateway + Lambda authorizer** | REST control plane, authorizer, triggers | Handlers take API Gateway proxy events; Smithy → OpenAPI → Lambda wiring | **FastAPI/Starlette** containers behind **Envoy/Traefik/Kong** ingress; JWT validation in middleware. Handlers need an event-shape adapter | **M** |
| **Bedrock AgentCore Runtime** | Hosts serve and MCP | 8 files; `BedrockAgentCoreApp` (plain HTTP app) | Run the same container as a Kubernetes Deployment, or use Knative for scale-to-zero. Session reuse is lost (see [#263](https://github.com/aws/context-ontology-accelerator/issues/263)) | **S** |
| **ECS/Fargate + Cloud Map + ECR** | Enrichment, preprocessing, KG build tasks; per-namespace Ontop services created at runtime | VKG reload Lambda creates ECS services and Cloud Map entries | **Kubernetes** Jobs and Deployments; a small controller (or the Kubernetes API) for per-namespace VKG; cluster DNS; any OCI registry | **M–L** |
| **Cognito** | Default IdP | 3 Python files; CDK auth stack. **Direct OIDC is already supported** | **Keycloak** (Apache 2.0), Zitadel, Authentik. Cedar authorization is already portable | **S** |
| **S3** | Documents, staging, proposal artifacts, R2RML, presigned uploads | 13 boto3 clients; `coa_common/s3.py` | **SeaweedFS** (Apache 2.0), **Ceph RGW** (LGPL, heavy ops), RustFS (Apache 2.0, newer). Avoid MinIO CE (archived April 2026). boto3 works with `endpoint_url`; check event notifications | **S** |
| **Secrets Manager, SSM Parameter Store, KMS** | JDBC credentials, runtime config, encryption | 10 + 15 boto3 clients; `secret_binding.py` | **OpenBao/Vault**, or Kubernetes Secrets plus External Secrets Operator; config via env or ConfigMap | **S–M** |
| **STS/IAM (assume-role, cross-account)** | Cross-account sources, scoped roles | 15 STS clients | Credential profiles per source; drop cross-account mode in the portable profile | **S–M** |
| **Textract** | OCR for scanned PDFs | 2 files | **Docling** (MIT), Tesseract, PaddleOCR; the vision-LLM path already exists | **S** |
| **CloudWatch / Logs** | Metrics, alarms, dashboards | 4 + 2 clients; OpenTelemetry already a dependency | **OpenTelemetry → Prometheus/Grafana/Loki** | **S–M** |
| **CloudFront, WAF, Route 53, ACM** | Web hosting and edge | CDK only | Ingress with cert-manager; static hosting on nginx; ModSecurity/Coraza for WAF | **S** |
| **AWS CDK (IaC)** ⚠️ | Everything | 22k lines of TypeScript across 18 stacks | **Helm chart** (Kubernetes) plus **docker-compose** (dev); OpenTofu for optional cloud resources. Full rewrite; keep CDK for the AWS profile | **XL** |

⚠️ marks the hard ones. Ranked by difficulty: **(1)** Athena federation and its connectors, **(2)** orchestration plus
the IaC rewrite, **(3)** Neptune's dual RDF/openCypher role, **(4)** the Bedrock model, embedding and guardrail
quality, **(5)** the DataZone catalog and review workflow. Auth is *not* hard, because OIDC and Cedar are already
portable.

**Suggested portable reference stack (Apache/MIT-leaning):**

| Role | Choice |
|---|---|
| Runtime | Kubernetes + Helm; docker-compose for dev |
| LLM | LiteLLM in front of vLLM/Ollama or hosted APIs |
| Embeddings | TEI |
| Vectors | OpenSearch, or pgvector |
| RDF | Fuseki or Oxigraph |
| Lexical graph | Neo4j or Apache AGE (decision) |
| State and catalog | PostgreSQL |
| Federation | Trino + Iceberg REST catalog + OPA |
| Workflows | Temporal + NATS |
| Object storage | SeaweedFS |
| Identity | Keycloak |
| Secrets | OpenBao |
| OCR | Docling |
| Observability | OpenTelemetry + Prometheus/Grafana |

## 5. Existing open-source alternatives

| Project | License | Maturity | Overlap with COA | Adopt or extend instead of porting? |
|---|---|---|---|---|
| **NVIDIA Auto Ontology** ([repo](https://github.com/NVIDIA/auto-ontology)) *(added 2026-12-12; missed in the first survey)* | Apache-2.0 (but core deps include LGPL psycopg and the GPL MySQL connector) | v1.4.0 (Dec 2026); about 20k stars; accepts outside PRs | Ontology drafting from schemas and query history (term model, not OWL), certification, strong text-to-SQL, MCP, Ossie, 11 connectors, on-prem | **Strong for structured text-to-SQL; not chosen as the base for COA parity.** No OWL/SPARQL/VKG, documents or fine-grained grants. See "NVIDIA Auto Ontology as an alternative base" |
| **TrustGraph** ([repo](https://github.com/trustgraph-ai/trustgraph)) | Apache 2.0 core (enterprise add-ons commercial) | v3.0 (Nov 2026), active | Ontology-guided KG extraction (OWL/RDFS, BYO ontology), RDF-star, SHACL, SPARQL, GraphRAG, MCP, multi-LLM, on-prem native | **Best fit for the unstructured and ontology half.** Lacks catalog scanning, R2RML/VKG over SQL, governed metrics, NL→SQL with a SQL firewall, and the steward workflow |
| **Wren AI engine** ([repo](https://github.com/Canner/WrenAI)) | Apache 2.0 engine; row/column security and UI are commercial | Active | Governed semantic layer (MDL), text-to-SQL, MCP server, 22+ connectors | **Good for Tier 1/2 structured Q&A.** No OWL or KG; access control is in the paid tier |
| **Cube Core** | Apache 2.0 | Mature | Semantic layer serving SQL, REST, GraphQL, MCP; access policies; pre-aggregations | Good governed-metrics engine; no ontology, KG or NL layer |
| **dbt MetricFlow** | Apache 2.0 (from v0.209) | Mature | Metric compiler | Only if the user is dbt-centric; hosted APIs are paid |
| **Apache Ossie** (incubating) | Apache 2.0 spec | Spec plus converters | Metrics and ontology interchange; COA already speaks it | Use as the interchange format; no engine |
| **Ontop** | Apache 2.0 | Mature | COA's VKG engine (SPARQL → SQL via R2RML) | Reuse directly in any option |
| **DataHub** | Apache 2.0 | Mature | Catalog, glossary, lineage, MCP server | Replacement for DataZone, not for COA |
| **OpenMetadata** | Mixed (core Apache 2.0; UI, ingestion and MCP under the Collate license) | Mature | Catalog, glossary, MCP | Same role as DataHub; check the license |
| **awslabs graphrag-toolkit** | Apache 2.0 | Active; already inside COA | Lexical graph; Neo4j, pgvector, RDF stores | Keep; it lowers Tier 3 porting cost |
| **Graphiti** (Zep) | Apache 2.0 | Active | Temporal KG for agent memory | Tier 3 or memory alternative only |
| **Cognee** | Apache 2.0 core | Active | KG plus vector memory, ontology-constrained | Tier 3 alternative; its OSS Postgres graph backend is a demo |
| **LightRAG** | MIT | Active | Document GraphRAG with many backends | Tier 3 alternative; no auth or MCP built in |
| **Neo4j GraphRAG (Python)** | Apache 2.0 (Neo4j DB itself is GPL/commercial) | Vendor-supported | GraphRAG on Neo4j | Only if Neo4j is chosen |
| **Microsoft GraphRAG** | MIT | Maintenance mode | Global summarization GraphRAG | No |

**Takeaway:** nothing open source reproduces COA's end-to-end loop: catalog → steward-reviewed OWL induction →
R2RML VKG → governed metrics → tiered, Cedar-guarded, SQL-firewalled answers over MCP. The closest composition is
TrustGraph + Wren/Cube + Ontop + DataHub, but the glue (induction from catalog metadata, unified tier routing, the
two-layer authorization) would be new code. That glue is exactly COA's value.

## 6. Options and rough effort

| Option | What it is | Relative effort | Pros | Cons |
|---|---|---|---|---|
| **A. Hard fork, AWS removed** | Freeze at `v0.4.0` and replace every AWS service | Largest: every row in §4, including three XL items | Full control | Diverges from upstream immediately; you inherit 270k lines of code alone; loses AWS users |
| **B. Pluggable soft fork (recommended if COA itself is the goal)** | Add a provider layer and a "portable" profile; keep AWS implementations; rebase per upstream release | Large but staged. Serve-only MVP: LLM (L), embeddings (M), vector (S–M), RDF (L), state store (M–L), AgentCore (S), auth (S), compose/Helm for serve (M). Full parity adds catalog (L), orchestration (L–XL), federation (XL), IaC (XL) | Keeps upstream features flowing; AWS stays a backend; MVP can ship before the XL items | Permanent rebase cost; seams can't be upstreamed today |
| **C. Compose existing OSS** | TrustGraph + Wren/Cube + Ontop + DataHub + thin router and MCP facade | Medium: glue code plus deployment; no inherited code base | Smallest owned surface; mature, independently maintained parts | Not COA; induction from catalog and the unified tier and authorization model must be rebuilt or dropped |
| **D. Clean-room portable layer inspired by COA** | New codebase with COA's architecture, reusing Ontop, Cedar, graphrag and Ossie | Large: rebuilds the serve tiers, induction and metrics | Clean design, no drift | Most new code; slowest path to parity |

## 7. Open decisions for the user

1. **Goal:** is COA's codebase and feature set required, or is "on-prem ontology-grounded context for agents" the real
   goal? This decides B versus C.
2. **Fork model:** soft fork tracking upstream releases (B), hard fork (A), or clean room (D)? Who owns the rebases?
3. **Keep AWS as a supported backend,** or go AWS-free only?
4. **Target runtime:** Kubernetes (which distro), single-node docker-compose, air-gapped? Which non-AWS clouds first
   (Azure, GCP, OCI)?
5. **LLM strategy:** self-hosted open weights (GPU budget, which models) or hosted APIs through LiteLLM? What quality
   drop versus Claude is acceptable, and how will it be measured (eval set)?
6. **MVP scope:** Serve only over an imported ontology? Structured scan? Unstructured documents? Metrics? Web UI?
   Databricks and custom connectors?
7. **Federation:** is cross-source SQL (Trino) needed for MVP, or is direct JDBC to Postgres, MySQL and SQL Server
   enough?
8. **Graph stores and licenses:** Neo4j (GPL/commercial) or Apache AGE for the lexical graph; Fuseki or Oxigraph for RDF;
   or try a single RDF store for both.
9. **Copyleft tolerance:** AGPL, GPL, SSPL and BSL components (Garage, Neo4j, FalkorDB, Memgraph); LGPL `owlready2` is
   already present.
10. **Catalog:** built-in Postgres tables or integrate DataHub/OpenMetadata?
11. **Branding and license:** a project name without AWS/Amazon marks; license for new code (Apache 2.0 recommended for
    compatibility).
12. **Upstream engagement:** open issues asking AWS to accept provider seams, which would cut the long-term rebase cost?

## Sources

- Upstream repo, README, CONTRIBUTING, NOTICE, `external-docs/content/architecture.md`, `authentication-setup.md`,
  `infra/README.md`, and code inspected locally at `v0.4.0`.
- [COA docs site](https://aws.github.io/context-ontology-accelerator/);
  [graphrag-toolkit storage model](https://awslabs.github.io/graphrag-toolkit/lexical-graph/storage-model/);
  [Apache Ossie](https://ossie.apache.org/); [TrustGraph](https://github.com/trustgraph-ai/trustgraph);
  [Wren AI](https://github.com/Canner/WrenAI); [Cube on OSS semantic layers](https://cube.dev/articles/open-source-semantic-layer);
  [DataHub MCP](https://docs.datahub.com/docs/features/feature-guides/mcp);
  [OpenMetadata vs DataHub licensing](https://open-metadata.org/learning-center/openmetadata-vs-datahub);
  [MinIO alternatives 2026](https://ossalt.com/guides/aws-s3-minio-garage-seaweedfs-2026);
  [GraphRAG frameworks 2026](https://andrew.ooo/answers/best-graphrag-frameworks-2026/).
- License claims for FalkorDB (SSPL), Memgraph (BSL) and ScyllaDB (source-available) are from prior knowledge; verify
  before relying on them.
