---
name: Context Layer Accelerator (COA parity on an Apache-2.0/MIT/BSD stack)
overview: >-
  Context Layer Accelerator (github.com/aksswami/context-layer-accelerator) reaches capability and interface parity
  with AWS Context Ontology Accelerator (COA). It vendors COA's Apache-2.0 code at v0.4.0 and swaps every AWS service
  for an open-source component under Apache-2.0, MIT or BSD. This is not a tracking fork, because upstream accepts no
  PRs; fixes are cherry-picked selectively. Cube Core is the governed-metrics engine (user decision). COA's own NL
  tiers, routing, MCP tools, REST and SPARQL APIs, document pipeline and web app fill what Cube's open-source core
  lacks. Backends:
  PostgreSQL (DynamoDB), DataHub (DataZone), Jena Fuseki (Neptune RDF and the lexical graph via graphrag's SPARQL
  store), self-hosted OpenSearch (AOSS), SeaweedFS (S3), Trino + Lakekeeper + OPA (Athena/Glue/Lake Formation),
  Temporal (Step Functions/SQS/EventBridge), Keycloak (Cognito), LiteLLM (Bedrock; provider-neutral), Docling +
  Tesseract (Unstructured/Textract), and an OpenTelemetry stack (CloudWatch). docker-compose first, kept
  Kubernetes-deployable. Implementers own model provider choice, data egress and masking. Access control keeps COA's
  Cedar, namespace, table-allowlist, column-denylist and metric-allowlist controls. Customer-level row security
  excludes rows before aggregation on every path: all SQL runs on Trino as the end user under OPA row filters driven
  by an authoritative entitlement source, and documents and graph retrieval are ACL-filtered. A POC security gate
  makes that testable. Customer-level enforcement lives in this repo. Sources are pluggable: MySQL, MariaDB, Oracle
  and Databricks are not shipped, but implementers can add them through an extension point. COA is the reference
  architecture (user decision). NVIDIA Auto Ontology is a source of
  liftable auto-discovery pieces, not the base. Non-functional target: COA-class scale, hundreds to about 1,000 QPS and
  up to 1M users (20–30% concurrently active), on Kubernetes. LLM throughput is the gating constraint, so the
  deterministic (no-LLM) answer share is a first-class target. A baseline load test covers it. In effect this is a soft fork of COA's serve,
  governance, ontology and metric code, taking upstream releases through periodic per-module cherry-picks. Open: the
  items under "Needs the user's call".
todos:
  - id: user-calls
    content: "Get the user's calls on: the design think-time (4 minutes, about 1,000 QPS, is the default sizing point) and a deterministic-share target with an LLM throughput strategy; Cube vs COA composer roles for metric execution; whether to add Hive Metastore for non-Iceberg S3/Glue-style sources; and latency targets once the load-test baseline exists"
    status: pending
  - id: entitlements-adapter
    content: "Define an entitlement interface fed only by an authoritative source (e.g. an entitlements table, CRM or banking entitlement API), never by inferred ontology relationships such as managesCustomer. Publish entitlements as OPA data (bundle or http.send) and as retrieval ACL filters; support revocation with a bounded refresh interval; ship a reference adapter over a PostgreSQL entitlements table"
    status: pending
  - id: row-security
    content: "Enforce customer-level row security before aggregation on every SQL path. OPA row filters in Trino key on the authenticated end user and entitlement data. Cube uses a per-request driverFactory that builds a TrinoDriver with the end user's Keycloak token (custom_auth Bearer; Trino JWT authentication) or a service principal with `user` set to the end user and Trino impersonation rules. Cube pre-aggregations and query caches are disabled for row-restricted cubes or partitioned by entitlement scope (contextToAppId/contextToOrchestratorId). COA's direct-JDBC executor is disabled for restricted namespaces so everything goes through Trino. Ontop stays translation-only, so its SQL runs through the same Trino path. Cube queryRewrite adds entitlement filters as defense in depth"
    status: pending
  - id: retrieval-acl
    content: "Enforce per-customer access for documents and graph traversal. Tag chunks, lexical-graph nodes and statements with ACL attributes from the entitlement source at ingest. Apply OpenSearch document-level security (Security plugin, Apache-2.0) or a mandatory query-time ACL filter before vector search. Restrict SPARQL traversal to entitled nodes (ACL triples or per-scope named graphs) before expansion. Partition conversation memory and caches by user and entitlement scope"
    status: pending
  - id: poc-security-gate
    content: "POC acceptance gate (zero unauthorized disclosures across the suite), from the bank access-control requirements: another customer's account denied; aggregating unauthorized customers excludes rows before aggregation; sensitive columns denied; unauthorized schema or terms denied; unauthorized graph relationships denied; unauthorized documents denied; entitlement revocation takes effect; no cross-user conversation or cache reuse; prompt injection cannot bypass authorization; direct execution API (REST, MCP, SPARQL, Cube SQL API, Trino) enforces the same restrictions; overlapping roles do not expand permissions (regression for COA's August 2026 overlapping-grant fix)"
    status: pending
  - id: scale-architecture
    content: "Build the scale architecture from the Scale section:
      - KEDA/HPA autoscaling for the stateless gateway, serve, MCP, LiteLLM, Cube API and Ontop;
      - Trino Gateway in front of multiple Trino clusters;
      - OPA as a coordinator sidecar with batched decisions and bundle-loaded entitlements;
      - Fuseki read replicas via Apache Jena RDF Delta, with per-namespace datasets;
      - an OpenSearch cluster with replicas;
      - CloudNativePG with read replicas plus PgBouncer;
      - a clustered Keycloak;
      - Valkey for shared rate limits and entitlement-scoped caches;
      - Cube Store workers and entitlement-scoped pre-aggregations"
    status: pending
  - id: load-test
    content: "Baseline load test with Locust (MIT) or Gatling (Apache-2.0). There are no latency targets yet; this run establishes the baseline, then targets get set.
      - Population: 1M users with 20–30% concurrently active (200k–300k sessions); login storms and token refresh.
      - Load from the think-time model in the Scale section: step 333 → 1,042 (design point: 250k active, 4-minute think time) → 2,083 → 4,167 QPS.
      - Tier mixes A–D from the LLM volume table.
      - Report p50/p95/p99 per tier and each component's saturation point.
      - Run twice: with a mocked LLM (platform capacity) and with the implementer's provider (quota-bound).
      - Re-run the POC security gate under load (no cross-user cache or leakage)."
    status: pending
  - id: deterministic-coverage
    content: "Raise the share of questions answered without an LLM call. This is the gating constraint for the scale target.
      - Expand COA's Tier 1 fast path: governed metric and Cube coverage, synonyms, and lifted NVIDIA term extraction and answerability.
      - Add an entitlement-scoped answer and plan cache: same question, same entitlement scope, same data version.
      - Use a small or cheap model for the router classifier; cap Tier 3 agentic steps.
      - Add per-user and per-tenant LLM budgets and rate limits in LiteLLM.
      - Track the deterministic share as a first-class metric in the load test and in production."
    status: pending
  - id: source-extension-point
    content: "Make sources pluggable without forking:
      - Turn COA's static CONNECTOR_REGISTRY (MetadataConnector protocol) and serve _ADAPTERS (EngineAdapter ABC) into Python entry-point registries (group context_layer.source_adapters).
      - A source adapter package supplies discovery, a Trino catalog template (connector.name plus properties), a sqlglot dialect, and an optional direct-execution adapter (disabled for restricted namespaces).
      - Ship a curated Trino image with only license-allowed plugins.
      - Document how implementers add a Trino plugin (their own image layer or volume) and register catalogs (catalog files or CREATE CATALOG), with MySQL as the worked example. The driver is never shipped by us.
      - Implementer extensions are outside our license gate's scope; provide a report-only scan command for their images."
    status: pending
  - id: upstream-intake
    content: "Upstream intake process for the soft fork:
      - keep a pristine upstream-coa branch at each COA release tag;
      - isolate our changes as adapter modules and config factories behind COA's protocols so core logic stays close to upstream;
      - run a scripted per-module diff report for every COA release;
      - cherry-pick pure-logic modules monthly and security fixes immediately;
      - port AWS-adapter and infra changes by hand or skip them;
      - keep a per-module divergence ledger in CHANGES;
      - gate each intake on the parity suite, POC security gate and load-test smoke"
    status: pending
  - id: lift-nvidia-discovery
    content: "Lift NVIDIA Auto Ontology auto-discovery pieces (Apache-2.0, NOTICE kept) into COA's inducer and enrichment:
      - query-history mining (catalog/parsers/sqlglot_extractor.py, sqlglot only);
      - FK candidate and junction-table inference (semantic/fk_suggester.py);
      - term and synonym extraction and term families;
      - date-format detection;
      - PII detection (feeding DataHub tags and column-denylist suggestions, never auto-grants);
      - SQL attribute extraction (feeding COA metric proposals);
      - the answerability check (a COA router pre-check).
      Rewrite their data access onto COA's catalog and DAO (drop psycopg) and route models through LiteLLM"
    status: pending
  - id: vendor-coa
    content: Vendor aws/context-ontology-accelerator v0.4.0 into github.com/aksswami/context-layer-accelerator (Context Layer Accelerator) with LICENSE, NOTICE and headers kept, a CHANGES file listing modifications, no AWS marks in names, and a documented cherry-pick process; add IMPLEMENTERS.md (model provider and region, data egress, masking, WAF, encryption at rest)
    status: pending
  - id: license-gate
    content: "Add a CI license gate (Syft SBOM + Trivy) over every image and artifact this repo ships.
      - Allow: Apache-2.0, MIT, BSD-2/3, 0BSD, ISC, PostgreSQL, Zlib, W3C, EDL-1.0, PSF-2.0, and MPL-2.0 (unmodified only).
      - Out of scope: language runtimes and base-image OS packages.
      - Fail: GPL, LGPL, AGPL, SSPL, BUSL/BSL, RSAL, Elastic, Confluent, Commons Clause, CDLA, Oracle FUTC, and unknown licenses.
      - Scan the curated Trino image per plugin directory (mysql, mariadb, oracle and singlestore are not shipped).
      - Keep a model-weights allow-list (Docling Heron layout, TableFormerV2, tessdata, spaCy en_core_web_sm).
      - Implementer extension images and packages are excluded from the gate and covered by a report-only scan."
    status: pending
  - id: platform-compose
    content: Write docker-compose for Kubernetes parity (one process per container, env-only config, health checks, named volumes). Services include PostgreSQL, SeaweedFS, OpenSearch (vectors), Fuseki, Trino, Lakekeeper, OPA, Temporal (PostgreSQL visibility), Keycloak, LiteLLM, DataHub (on PostgreSQL, apache/kafka and its own OpenSearch), Cube API + Cube Store, Ontop, Traefik ingress, and the OTel/Prometheus/Perses/VictoriaLogs/Jaeger stack
    status: pending
  - id: common-swaps
    content: "Swap libs/common: bedrock.py and embeddings.py become an OpenAI-compatible client to LiteLLM (Converse-only options such as guardrail_id, cache and effort flags become no-ops or mapped); the opensearch client switches from SigV4/AOSS to self-hosted auth; S3 gets an endpoint override for SeaweedFS; dao/dynamodb becomes a PostgreSQL DAO with conditional writes, TTL and transactions; metadata_store/smus becomes a DataHub implementation of MetadataStoreClient; secret_binding, aws_config and neptune_endpoints become a generic config and secret resolver (env or Kubernetes Secrets); guardrail modules become no-op hooks"
    status: pending
  - id: api-gateway-adapter
    content: Replace API Gateway, Lambda proxy and the Lambda authorizer with a FastAPI gateway that mounts the lifted handlers through an API-Gateway-event adapter. It validates Keycloak JWTs with COA's existing OIDC authorizer, enforces Cedar, and is generated from the same Smithy/OpenAPI models so COA's REST interface is unchanged
    status: pending
  - id: control-plane
    content: Lift the control plane (namespaces, roles, grants, Cedar policies) onto the PostgreSQL DAO; map DataZone projects to DataHub domains; seed the Keycloak Admin group as platform-admin like COA's Cognito setup
    status: pending
  - id: workflows
    content: Port COA's five Step Functions state machines (DB scan, document ingestion, document deletion, run cleanup, namespace deletion) plus the SQS triggers and EventBridge events (ontology.deployed) to Temporal workflows and activities, keeping step order, failure semantics and status transitions
    status: pending
  - id: structured-sources
    content: "Lift the sources API and DB scan pipeline. Discovery connectors and secrets go through the resolver. The federation provisioner (Glue connection, Lake Formation and Athena catalog) becomes Trino dynamic catalogs (CREATE CATALOG) plus generated OPA grants. Enrichment moves from Bedrock to LiteLLM and runs as a worker instead of ECS. Steward review (PENDING_REVIEW → APPROVED) and bulk review are kept. Shipped sources: PostgreSQL, Iceberg (Lakekeeper), SQL Server, Snowflake and Redshift via Trino. MySQL, MariaDB, Oracle and COA's Databricks connector are not shipped; implementers can add them through the source extension point"
    status: pending
  - id: federation-policy
    content: Write OPA Rego for Trino (table allow-lists, row filters, column masks) and a generator that derives it from COA grant profiles (table allow-lists, column deny-lists), replacing Lake Formation grants; keep COA's SQL firewall in front as defense in depth
    status: pending
  - id: documents-pipeline
    content: "Lift document preprocessing. Unstructured and poppler become Docling (Heron layout, TableFormerV2, code and formula enrichment off) producing the same .md plus .metadata.json sidecars; Textract becomes Tesseract via Docling; the vision_llm mode goes through LiteLLM. Lift the KG build: graphrag-lexical-graph on the SPARQL graph store contrib against Fuseki and self-hosted OpenSearch vectors (small auth patch to graphrag's OpenSearch factory, offered upstream; pgvector as fallback), with LLM and embeddings through llama-index OpenAI-like to LiteLLM; keep the per-namespace tenant labels and indexes"
    status: pending
  - id: ontology-engine
    content: "Lift the ontology engine. Inducer: DataZone → DataHub, Bedrock/Strands → LiteLLM, concept matching on self-hosted OpenSearch. Versions and publish: Neptune load → Fuseki Graph Store Protocol, S3 → SeaweedFS, VKG reload event → Temporal. Catalog: → DataHub. Studio agent: Strands with a LiteLLM model. Stores: a new FusekiGraphStore implementing the GraphStore protocol; drop Neptune Analytics. Validation: remove the owlready2 validator; keep COA's pySHACL validators (owlrl's W3C license is allowed)"
    status: pending
  - id: metrics-cube
    content: "Lift metric-service (API, hard/soft validation, Ossie and COA-native interchange) and metric-graph (SPARQL metrics on Fuseki). Neptune → Fuseki, AOSS → OpenSearch. Add a Cube model sync that writes each governed metric, dimension and join as Cube measures and views (Cube becomes the metric system of record and execution engine with Cube Store pre-aggregations on SeaweedFS). Cube connects to Trino through a per-request driverFactory that impersonates the end user so OPA applies"
    status: pending
  - id: serve-tiers
    content: "Lift the serve layer (context manager). Tier 1 matcher (lexicon, spaCy, LLM): catalog loaders → Fuseki and OpenSearch; execution compiles via Cube (/v1/sql or SQL API) and runs as the end user, with COA's measure composer kept for fragment and segment metrics Cube can't express. Tier 2 NL-to-SQL: executor Athena → Trino (direct-JDBC adapters kept). Tier 2 NL-to-SPARQL: Neptune → Fuseki, Ontop client kept. Tier 3: about 2.6k lines of direct openCypher (graph and chunk tools, baseline retriever, run filter, templates) ported to SPARQL over graphrag's RDF schema, LLM → LiteLLM. Router and confidence fall-through, SQL firewall, Cedar and SHACL checks kept. Replace the BedrockAgentCoreApp host with a uvicorn/Starlette app exposing the same invocation and SSE contract"
    status: pending
  - id: vkg-controller
    content: Keep COA's Ontop image (rebase off AL2023 if desired) and replace the VKG reload Lambda, ECS services and Cloud Map with a VKG controller that runs one Ontop per namespace (Docker API in compose, Deployments in Kubernetes), reloads mappings from SeaweedFS on ontology.deployed, and points Ontop at Trino
    status: pending
  - id: interfaces
    content: "Keep COA's interfaces. MCP server with the same seven tools (list_namespaces, list_metrics, describe_schema, query, translate_sparql, rag_retrieval, graph_traversal) over streamable HTTP with Keycloak JWT. mcp-proxy repointed from AgentCore to the MCP URL. Data-layer REST (Query, TranslateSPARQL, RunSparqlQuery, KBSearch, GraphTraverse, DescribeSchema) via the FastAPI gateway. SPARQL endpoint and RDF_SPARQL graph sources against any SPARQL endpoint"
    status: pending
  - id: web-app
    content: Lift COA's React + Cloudscape web app; replace the AgentCore endpoint builders and runtime-session header with router and MCP URLs and point OIDC at Keycloak; keep the playground, sources, steward review, ontology studio, metrics and governance pages
    status: pending
  - id: workflow-agents
    content: Optionally lift coa-ai/workflow-agents and skills with Strands → LiteLLM
    status: pending
  - id: observability
    content: Point COA's existing OpenTelemetry instrumentation and LiteLLM's OTel callback at the collector; recreate COA's CloudWatch dashboards and alarms as Perses dashboards and Prometheus alert rules; logs to VictoriaLogs, traces to Jaeger
    status: pending
  - id: tests-parity
    content: Lift COA's pure-logic unit tests as-is; rewrite moto/AWS-mocked tests against compose-backed fixtures; build a parity suite that runs COA's documented examples (Smithy examples, serve tiers, MCP tools) against the new stack and records any behavior differences
    status: pending
  - id: eval
    content: Build an answer-quality eval set (metric, SQL, SPARQL and document questions, including a Japanese namespace) so implementers can measure their configured model against the parity baseline
    status: pending
  - id: helm
    content: Turn compose into a Helm umbrella chart with permissive operators and charts (CloudNativePG, Strimzi, official Trino, DataHub, Keycloak, OPA, Temporal, OpenSearch, SeaweedFS, Lakekeeper and Cube charts or manifests); avoid Bitnami
    status: pending
  - id: security-review
    content: Review identity propagation (Keycloak → gateway → serve → Cube and Trino → OPA), MCP scopes, Cedar coverage, secrets handling, and what each component sends to the model gateway (documented in IMPLEMENTERS.md)
    status: pending
---

# Context Layer Accelerator: plan

## Decisions so far

- **Name and repo:** Context Layer Accelerator, at github.com/aksswami/context-layer-accelerator.
- **Parity target.** *Interpretation (stated per the user):* match COA's capabilities and interfaces, reuse COA's
  Apache-2.0 code wherever it fills a gap, and swap AWS services for open-source components. Vendor COA at v0.4.0 and
  cherry-pick upstream fixes selectively. This is **not a tracking fork**: upstream accepts no PRs, and the AWS swaps
  would conflict with every upstream release.
- **Semantic engine: Cube Core** (user decision), over the earlier Wren recommendation. Why it fits:
  - mature project (since 2018, Core v1.x);
  - Apache-2.0 throughout what we use, including Cube Store and the Trino driver;
  - a governed metric model with pre-aggregations;
  - a standard SQL/REST semantic API that BI tools and other agents can also use.

  Cube's open-source core has no NL or MCP layer. COA's own Tier 1/2/3, routing and MCP tools fill that gap.
- **Models: provider-neutral** through LiteLLM. Implementers own provider and region choice, data egress, PII
  masking and guardrails. The repo ships no masking code.
- **COA is the reference architecture** (user decision). The bank client is on-prem, which validates the need: no
  open-source equivalent to COA's ontology and governance architecture exists. The base is Cube + Trino + lifted COA.
  NVIDIA Auto Ontology is a **source of liftable pieces** (auto-discovery), not the base (see the [assessment](coa-open-source-assessment.md)).
- **Scale target (non-functional requirement):** hundreds to about 1,000 QPS and up to 1M users, matching COA's
  scaling characteristics (see Scale).
- **This is effectively a soft fork** of COA's serve, governance (control plane, Cedar, grants), ontology and metric
  code: the same code and interfaces with AWS adapters swapped. It is not a tracking fork, because upstream takes no
  PRs and the swaps conflict with releases. Upstream releases come in through periodic per-module cherry-picks (see
  Upstream intake).
- **Access control** follows the bank access-control requirements the user shared (an internal comparison of NVIDIA Auto Ontology and AWS COA access control; not included in this repo):
  - COA's controls are lifted as-is.
  - Customer-level security excludes rows before aggregation on every path.
  - Entitlements come only from an authoritative source.
  - The section 8 tests are a POC acceptance gate.

  Customer-level enforcement lives in this repo (user decision).
- **Federation:** Trino. First sources are PostgreSQL and Iceberg; SQL Server is optional.
- **Runtime:** docker-compose first, kept Kubernetes-deployable (Helm later).
- **MVP:** structured data plus documents.
- **License policy: Apache-2.0, MIT or BSD.**
  - ISC, the PostgreSQL License, W3C, 0BSD and zlib count as BSD-equivalent (user decision). EDL-1.0 is BSD-3 text.
- **Customer-level entitlement enforcement lives in this repo** (user decision; Option A in Access control).
- **Load model:** 1M users, 20–30% concurrently active (200k–300k sessions). QPS follows from a think-time
  assumption; the design point is 250k active asking every 4 minutes, about 1,040 QPS. There are no latency targets
  yet: the load test sets the baseline, then targets are set.
- **Sources:** MySQL, MariaDB, Oracle and COA's Databricks connector are not shipped, but sources are pluggable through
  a documented extension point. Implementers bring their own driver under their own license, without forking.
  - PSF libraries are allowed.
  - Unmodified MPL-2.0 libraries and language runtimes and OS are out of scope.
  - GPL, LGPL, AGPL, SSPL, BSL and source-available are excluded.
- **Dropped from the previous version of this plan, in favor of lifting COA's own code for parity:**

  | Dropped | Replaced by |
  |---|---|
  | TrustGraph (with Pulsar, Cassandra and Qdrant) | COA's document pipeline + graphrag-lexical-graph on Fuseki |
  | Wren | Cube + COA's serve tiers |
  | LibreChat and FerretDB | COA's web app |
  | Langfuse | Still dropped |

## Reference architecture

| COA component (AWS) | Context Layer Accelerator | License |
|---|---|---|
| COA services (Python/TypeScript, Apache-2.0) | **Lifted COA code:** control plane, sources API and workers, ontology engine, metric service, metric-graph, serve (context manager), data-layer API, MCP server, mcp-proxy, web app, Smithy models | Apache-2.0 |
| API Gateway + Lambda + Lambda authorizer | FastAPI gateway (new adapter) behind **Traefik** | MIT (new code Apache-2.0) |
| Bedrock AgentCore Runtime | Plain containers (uvicorn/Starlette) | Apache-2.0 / BSD-3 |
| Cognito | **Keycloak** (COA's OIDC authorizer is reused) | Apache-2.0 |
| Bedrock (Converse, embeddings) | **LiteLLM** proxy, provider-neutral | MIT (open core) |
| Bedrock Guardrails | Dropped; implementer responsibility | — |
| DynamoDB | **PostgreSQL** | PostgreSQL License |
| DataZone / SageMaker Unified Studio | **DataHub** (PostgreSQL, apache/kafka, own OpenSearch) | Apache-2.0 |
| S3 | **SeaweedFS** | Apache-2.0 |
| Neptune: RDF (ontologies, metrics, graph sources) | **Apache Jena Fuseki** | Apache-2.0 |
| Neptune: openCypher lexical graph | **graphrag-lexical-graph** SPARQL graph store on Fuseki | Apache-2.0 |
| OpenSearch Serverless (vectors) | **OpenSearch** (self-hosted) | Apache-2.0 |
| Athena + Glue Data Catalog + Lake Formation | **Trino** (dynamic catalogs) + **Lakekeeper** (Iceberg REST) + **OPA** | Apache-2.0 each |
| Athena federation connectors (Java) | Trino connectors | Apache-2.0 |
| Governed metrics execution | **Cube Core + Cube Store** (RocksDB used under its Apache-2.0 option) | Apache-2.0 |
| Ontop VKG on ECS + Cloud Map | **Ontop** + VKG controller (new) | Apache-2.0 |
| Step Functions, SQS, EventBridge, Scheduler | **Temporal** (PostgreSQL persistence and visibility) | MIT |
| ECS/Fargate tasks | Worker containers (Temporal activities) | — |
| Unstructured + poppler; Textract | **Docling** (pinned Apache/MIT weights) + **Tesseract** | MIT; Apache-2.0 |
| Secrets Manager, SSM | Env / Kubernetes Secrets via COA's secret resolver (swapped) | — |
| KMS, WAF, CloudFront, Route 53, ACM | Traefik TLS; encryption at rest and WAF are implementer responsibilities | MIT |
| CloudWatch | **OTel Collector, Prometheus, Perses, VictoriaLogs, Jaeger** | Apache-2.0 each |
| Strands Agents / llama-index / bedrock-agentcore SDK | Strands (LiteLLM model) / llama-index OpenAI-like / removed | Apache-2.0 / MIT |
| AWS CDK | **docker-compose → Helm** (CloudNativePG, Strimzi) | Apache-2.0 |
| — | **Syft + Trivy** license gate | Apache-2.0 |
| AWS autoscaling (serverless) | **KEDA**/HPA, **Trino Gateway**, **Apache Jena RDF Delta** (Fuseki replication), **PgBouncer**, **Valkey** (shared caches and rate limits) | Apache-2.0, Apache-2.0, Apache-2.0, ISC, BSD-3 |
| — | **Locust** or **Gatling** (load tests) | MIT / Apache-2.0 |

## Access control and customer-level security

**Lifted COA controls (as-is):**

- Cedar authorization with the six roles (`platform-admin`, `platform-viewer`, `namespace-owner`,
  `namespace-maintainer`, `data-steward`, `data-analyst`), assignable to users or IdP groups. Agents inherit the
  grants of the user they represent.
- Namespace isolation.
- Per-principal **table allowlist**, **column denylist** and **metric allowlist** (`coa_common/data_restrictions.py`,
  `metric_grant_read.py`, grant profiles). Overlapping grants accumulate denials and combine allowlists.
- The SQL firewall and the SPARQL firewall.

Missing restrictions leave broad namespace access, so the deployment template should require explicit grants for
restricted namespaces.

**Customer-level row security:**

| Rule | Enforcement point |
|---|---|
| Rows are excluded **before aggregation** on every SQL path | **Trino + OPA row filters** keyed on the authenticated end user and entitlement data. The LLM never generates the authorization predicate |
| Cube (Tier 1 metrics, BI SQL API) | Per-request `driverFactory` builds a `TrinoDriver` with the end user's identity: either `custom_auth: Bearer <user's Keycloak token>` with Trino JWT authentication, or a service principal plus `user: <end user>` with Trino impersonation rules (verified in Cube's Trino and Presto driver source). Pre-aggregations and caches are off for row-restricted cubes or partitioned by entitlement scope via `contextToAppId`/`contextToOrchestratorId`, because a shared pre-aggregation would aggregate unauthorized rows. `queryRewrite` adds entitlement filters as defense in depth |
| COA Tier 2 NL-to-SQL | Execute on Trino as the end user. COA's direct-JDBC executor (which uses stored service credentials) is **disabled for restricted namespaces** so it cannot bypass OPA |
| COA Tier 2 NL-to-SPARQL (Ontop) | COA already runs Ontop translation-only; the translated SQL goes through the same Trino path as the end user |
| Metric allowlist | Checked by COA before any Cube call |
| Documents (Tier 3 vector retrieval) | ACL attributes on every chunk at ingest (from the entitlement source); OpenSearch document-level security or a mandatory ACL filter applied before k-NN, never after |
| Graph traversal (Tier 3, lexical graph on Fuseki) | Seeds and expansions restricted to entitled nodes (ACL triples or per-scope named graphs) before traversal |
| Caches and conversation memory | Partitioned by user and entitlement scope; no cross-user reuse |
| Entitlement source | Authoritative system only (entitlements table, CRM, banking entitlement API). Never inferred ontology relationships (e.g. COA's modeled `managesCustomer`). Revocation propagates within a bounded refresh |
| Direct interfaces (REST, MCP, SPARQL endpoint, Cube SQL API, Trino) | Same identity and the same OPA/ACL path; no unrestricted service-credential bypass |

**TrustGraph comparison (already dropped from this plan):** its open-source build partitions knowledge only by user
and collection. Per-document or per-customer ACLs and access-control policies are in its commercial KBAC/IAM add-on.
Customer-level enforcement on TrustGraph would need either one collection per entitlement scope (impractical for
customer portfolios) or the paid add-on. COA's lifted pipeline with ACL-tagged chunks and nodes avoids both.

**Customer-facing agents (from the requirements):** don't expose open text-to-SQL to retail customers. Use narrow,
institution-owned tools (`get_my_accounts`, `get_my_balance`, …) that take identity from the verified token, never
from a model-supplied customer ID. These tools are institution-specific and out of scope for this repo, apart from an
example pattern.

**Decided: customer-level enforcement lives in this repo (Option A).**

- **Option A (chosen):** the repo ships the enforcement points and interfaces: identity propagation to Trino and
  Cube, OPA row-filter templates driven by entitlement data, retrieval ACL filters, cache partitioning, the reference
  entitlement adapter, and the POC security gate. Implementers supply their entitlement source and policies.
- **Option B (not chosen):** the repo guarantees only end-user identity propagation and no bypass paths;
  implementers build all customer-level policy.

## Scale: hundreds to ~1,000 QPS, up to 1M users

**What COA actually does on AWS** (verified in COA v0.4.0 infra and docs):

COA's architecture is built to scale through managed and serverless services:

- the serve layer and MCP server are stateless on **AgentCore Runtime** (serverless, per-session microVMs);
- the REST control plane runs on **API Gateway + Lambda**;
- state is in **DynamoDB on-demand**;
- vectors are in **OpenSearch Serverless** (OCU autoscaling, default max 96);
- SQL runs on **Athena** (serverless, bounded by the account's concurrent-query quota) or direct JDBC;
- models run on **Bedrock** (tokens-per-minute quotas);
- auth is on **Cognito**;
- serve keeps in-process TTL/LRU caches.

But **as shipped it is sized far below 1,000 QPS, and the repo has no load tests or QPS targets:**

| Default | Value |
|---|---|
| API Gateway stage throttle | 50 rps, burst 100 |
| "Expensive" operations | 5 rps |
| WAF | 50 rps per IP |
| Neptune | A single provisioned `db.r8g.large` with no read replica, which COA's docs say serves **four concurrent SPARQL queries** (two threads per vCPU) |
| Ontop | At most 3 tasks per namespace |
| Document ingestions | 2 at a time |

COA-class scale on AWS therefore comes from raising throttles and quotas, adding Neptune read replicas and sizing up.
It is achievable, but not demonstrated. Our target needs its own load testing either way.

**Load model (user inputs: 1M users, 20–30% concurrently active):**

QPS is active sessions divided by think time (seconds between one user's questions):

| Active sessions | 1 question/min | every 2 min | **every 4 min** | every 10 min |
|---|---:|---:|---:|---:|
| 200k (20%) | 3,333 | 1,667 | 833 | 333 |
| **250k (25%)** | 4,167 | 2,083 | **1,042 (design point)** | 417 |
| 300k (30%) | 5,000 | 2,500 | 1,250 | 500 |

**LLM calls per question**, from COA's code paths:

| Path | Chat calls | Embedding calls |
|---|---:|---:|
| Router fast path to Tier 1 (one confident metric match and no relevant document) | **0** | 1 |
| Tier 2 (router classifier + SQL generation + ≤1 correction) | ~3 | ~2 |
| Tier 3 (router + agentic steps, default cap 10, + synthesis) | ~8 | ~4 |

These are central estimates; the load test measures the real values.

**LLM volume at target load.** Tokens assume ~3.3k per chat call (prompt plus schema/context and output). "Day"
assumes 8 busy hours at that rate; multiply by 3 for 24/7.

| Mix (Tier 1 fast / Tier 2 / Tier 3) | Chat calls per question | At 1,042 QPS: chat calls/s | Tokens/min | Calls per 8h day | At 4,167 QPS: chat calls/s | Calls per 8h day |
|---|---:|---:|---:|---:|---:|---:|
| A 90 / 7 / 3 | 0.45 | ~470 | ~93M | ~14M | ~1,900 | ~54M |
| B 70 / 20 / 10 | 1.40 | ~1,460 | ~290M | ~42M | ~5,800 | ~168M |
| C 50 / 30 / 20 | 2.50 | ~2,600 | ~520M | ~75M | ~10,400 | ~300M |
| D 30 / 40 / 30 | 3.60 | ~3,750 | ~740M | ~108M | ~15,000 | ~432M |

Embedding calls are ~1.2–2.4 per question, so ~1.2k–2.4k/s at 1,042 QPS.

**Feasibility.** Typical hosted-provider quotas are, as an order of magnitude to verify with each provider, around
10k requests/min (~170 calls/s) and 2–30M tokens/min per model, per account and region. Required deterministic share,
assuming non-deterministic questions split 2:1 between Tier 2 and Tier 3 (~4.7 calls each):

| Available LLM throughput | At 1,042 QPS | At 4,167 QPS |
|---|---:|---:|
| ~170 chat calls/s (one typical high-tier quota) | **≥ ~96.5%** deterministic | ≥ ~99% |
| ~1,000 chat calls/s (provisioned/enterprise throughput across deployments or regions) | **≥ ~80%** | ≥ ~95% |
| ~3,000 chat calls/s | ≥ ~38% | ≥ ~85% |

**This changes feasibility. LLM throughput, not the platform, is the gating constraint.** Even mix A (90%
deterministic) needs ~3× a typical single quota at the design point. At 1,042 QPS the target is feasible only with:

- ≥ ~96% deterministic answers on one typical quota; or
- ≥ ~80% deterministic with ~1k chat calls/s of provisioned or multi-deployment capacity (implementer's provider
  choice); or
- implementer-hosted inference.

A one-minute think time (~4,200 QPS) is unrealistic without ≥ 95% deterministic plus large provisioned capacity.
Hence the `deterministic-coverage` todo:

- Tier 1 coverage;
- entitlement-scoped answer and plan caching;
- a small router model;
- Tier 3 caps;
- per-user and per-tenant LLM budgets.

The platform also sees roughly 0.9–1k SQL queries/s at the design point. That reinforces the Trino Gateway,
multiple-cluster and entitlement-scoped pre-aggregation items below.

**Kubernetes equivalents and how each scales:**

| Component | Replaces | Scaling model | Bottleneck risk and mitigation |
|---|---|---|---|
| Traefik ingress (MIT) | CloudFront, WAF, API Gateway throttles | Horizontal; per-user and per-IP rate-limit middleware | Low |
| FastAPI gateway, control plane | API Gateway + Lambda | Stateless; HPA on CPU/RPS | Low; JWTs validated locally (Keycloak JWKS), so there is no IdP call per request |
| Serve (context manager), MCP server, data-layer API | AgentCore Runtime | Stateless; **KEDA** (Apache-2.0) on concurrency; session and conversation state in PostgreSQL; SSE streams need connection-aware draining | Medium: CPU for spaCy/sqlglot. Keep COA's in-process caches plus optional **Valkey** (BSD-3) for shared caches, always keyed by entitlement scope |
| LiteLLM | Bedrock front door | Stateless replicas; Valkey for cross-replica rate limits; spend logs batched | **High, but external:** at 1,000 QPS, Tier 2/3 queries make several LLM calls each, so thousands of LLM requests per second, bounded by the implementer's provider quotas. Mitigate by maximizing Tier 1 (no LLM), using small models for routing, load-balancing across deployments, and entitlement-scoped semantic caching |
| Cube API + Cube Store | (new; COA Tier 1 composer) | API stateless (HPA); Cube Store router + horizontally scaled workers; separate refresh workers | Medium: per-user identity disables shared pre-aggregations, so scope them by **entitlement group** (portfolio) rather than per user; cap per-scope driver pools |
| Trino + OPA | Athena + Lake Formation | Workers scale horizontally. The coordinator is a single point per cluster, so put **Trino Gateway** (Apache-2.0) in front of several clusters. OPA as a coordinator sidecar with batched decisions and bundle-loaded entitlements | **High:** interactive small queries at ~1k QPS stress coordinators and planning latency. Mitigate with multiple clusters, Cube pre-aggregations where entitlement scoping allows, entitlement-keyed result caches and query limits. Source databases are the next limit (read replicas or caches at the source; implementer side) |
| Apache Jena Fuseki (TDB2) | Neptune (RDF + lexical graph) | Single-node store; concurrent readers with a single writer | **High: single-node RDF.** Replicate read-only Fuseki instances with **Apache Jena RDF Delta** (Apache-2.0). Use per-namespace datasets (lexical graphs partitioned by namespace). Cache the small ontology and metric graphs in serve memory (COA already caches). Keep COA's per-source Tier 3 timeouts. QLever or Oxigraph (permissive) are fallbacks for very large read-mostly graphs. Note that COA's own default here is a single Neptune instance with four concurrent queries |
| Ontop | Ontop on ECS (≤3 tasks/namespace) | Stateless per namespace; HPA, no fixed cap | Low: translation-only; cache translations |
| OpenSearch | OpenSearch Serverless | Cluster with shards and replicas; scale data nodes | Medium: k-NN memory and document-level-security overhead; size k-NN nodes and use filtered k-NN |
| PostgreSQL (CloudNativePG) | DynamoDB | Primary + read replicas; **PgBouncer** (ISC) pooling | Medium: connection counts from many replicas, which pooling solves; partition hot tables (sessions, audit) |
| Keycloak | Cognito | Clustered (embedded Infinispan) on PostgreSQL; persistent user sessions | Medium at 1M users: login storms and token refresh. Use 3+ nodes, longer access-token lifetimes balanced against revocation needs (entitlement revocation is enforced in OPA, not by token expiry) |
| DataHub, Temporal, Docling/KG-build workers | DataZone, Step Functions, Fargate | Off the query hot path; workers scale horizontally | Low for QPS; ingestion throughput scales with workers and LLM quota |
| TrustGraph / Cassandra / Qdrant / Pulsar | — | **Not in this plan.** Replaced by COA's own pipeline on Fuseki and OpenSearch for parity | Those stores scale horizontally more easily than Fuseki. That is the trade-off for parity, mitigated with RDF Delta replicas and partitioning as above |

**Likely bottlenecks, in order:**

1. LLM provider throughput (implementer quota).
2. Trino coordinators and source databases.
3. Single-node RDF (Fuseki) for SPARQL and graph traversal.
4. Entitlement-scoped caching lowering hit rates.
5. OPA decision latency.
6. Keycloak login storms.
7. PostgreSQL connections.

The load-test todo measures each one's saturation point.

## Pluggable sources (extension point)

**Shipped:** PostgreSQL, Iceberg (Lakekeeper), SQL Server, Snowflake, Redshift. **Not shipped:** MySQL, MariaDB,
Oracle, COA's Databricks connectors.

Implementers add sources without forking at three layers:

1. **Trino connector and catalog.**
   - We ship a **curated Trino image** containing only license-allowed plugin directories. The stock image's `mysql`,
     `mariadb`, `oracle` and `singlestore` plugins are removed, because their bundled JDBC drivers are GPL, LGPL or
     Oracle-licensed.
   - An implementer adds a plugin by building their own image `FROM` ours, or mounting a volume, with
     `plugin/<name>/` (for example Trino's MySQL plugin plus the driver they license).
   - They register a catalog either with a `etc/catalog/<name>.properties` file (`connector.name=mysql`, URL,
     credentials via secret references) or dynamically with `CREATE CATALOG … USING mysql` (Trino dynamic catalog
     management). The lifted federation provisioner already issues the latter.
   - OPA policies apply to the new catalog exactly as to shipped ones.
2. **COA source adapter protocol.** COA has two static registries:
   - `CONNECTOR_REGISTRY` in `sources/database/connectors`, keyed by `SourceSubType`, implementing the
     `MetadataConnector` protocol for discovery, schema and sample values;
   - `_ADAPTERS` in `serve/clients/db_adapters`, implementing the `EngineAdapter` ABC for direct execution.

   The lift turns both into **Python entry-point registries** (`context_layer.source_adapters`). An implementer's
   separate package registers:
   - a `MetadataConnector` (or uses the generic Trino-catalog connector, which discovers through
     `information_schema`, so a plain Trino plugin often needs no Python code);
   - a catalog template;
   - a sqlglot dialect name;
   - optionally an `EngineAdapter`. Direct execution is disabled for row-restricted namespaces, so Trino + OPA still
     enforce customer-level security.
3. **Configuration.** Extensions are loaded from an extensions image layer or volume declared in a compose override or
   Helm values. No code in this repo changes.

**License gate treatment:**

- The gate covers only artifacts this repo builds and ships.
- Implementer plugins, drivers and adapter packages are excluded from it by design (separate images and packages),
  and the docs state the implementer owns their license compliance.
- We provide a **report-only** `license-report` command that runs the same Syft/Trivy scan on the implementer's
  extended image and lists anything outside our policy, without failing our CI.
- No shipped default, test fixture or example bundles a disallowed driver. The MySQL worked example only documents
  the steps.

## Upstream intake (soft fork policy)

**Plainly:** with maximum COA parity plus COA's scaling architecture, this is a **soft fork** of COA's serve,
governance, ontology and metric code. It is not a tracking fork:

- upstream accepts no PRs;
- upstream ships releases about weekly and pre-1.0 (`v0.3.11` → `v0.4.0` changed 2,375 files in 18 days);
- our AWS swaps conflict with every release.

**Proposed process:**

1. Keep a pristine `upstream-coa` branch at each COA **release tag** (never `main`).
2. Keep our changes small and isolated. Put swaps in **adapter modules and config factories** behind COA's existing
   protocols (`LLMClient`, `GraphClient`, `VectorClient`, `SparqlEndpointClient`, `VectorStore`/`GraphStore`,
   `MetadataStoreClient`, DAO, executors), not edits at call sites.
3. For each COA release, generate a **per-module diff report** (tiers, router, firewall, Cedar/grants, governed model,
   inducer, metric service, …).
4. **Monthly batch:** cherry-pick upstream changes to pure-logic modules, which conflict little because adapters are
   isolated. **Security fixes:** apply immediately. **AWS adapter and infra changes:** port by hand or skip.
5. Keep a per-module **divergence ledger** in `CHANGES`.
6. Gate every intake on the parity suite, the POC security gate and a load-test smoke run.

## COA reuse map

**Actions:**

- **As-is:** copy unchanged.
- **Lift+swap:** keep the code and replace its AWS calls.
- **Replace:** an OSS component takes over.
- **Drop:** not carried over.

**Size** is non-test Python or TypeScript lines in COA v0.4.0. **AWS** is files touching AWS out of the module's
total.

**Effort scale (no calendar estimates):**

| Size | Meaning |
|---|---|
| S | Config or adapter, about 1k lines touched or fewer |
| M | One subsystem, roughly 1–5k lines touched |
| L | Cross-package, roughly 5–15k lines touched, or semantics change |
| XL | New build or re-architecture |

| # | COA capability / module | Size (AWS) | Action | What replaces the AWS part | Effort |
|---|---|---|---|---|---|
| 1 | Smithy API models (`models/`) | 25 files | As-is | — (codegen with Smithy CLI, Apache-2.0) | S |
| 2 | Shared library `libs/common/coa_common` | 24.7k (44/99) | Lift+swap | LiteLLM client, OpenSearch auth, S3 endpoint, PostgreSQL DAO, DataHub MetadataStoreClient, secret resolver, no-op guardrail hooks | L |
| 3 | Cedar authorization `coa_authorization` | 0.4k (2/6) | Lift+swap | Policy store on PostgreSQL | S |
| 4 | Auth (OIDC and Cognito authorizers) | 0.6k | Lift | Keep the OIDC authorizer for Keycloak; drop the Cognito one | S |
| 5 | Control plane (namespaces, roles, grants) | 5.4k (26/40) | Lift+swap | PostgreSQL, DataHub domains, FastAPI adapter | M |
| 6 | API Gateway, Lambda proxy, authorizer (infra) | CDK | Replace | FastAPI gateway + event adapter + Traefik | M |
| 7 | Sources API | 8.2k (5/7) | Lift+swap | Temporal start instead of SQS | M |
| 8 | Structured scan pipeline (discovery 5.8k, pipeline 2.2k, enrichment 1.8k, bulk review 1.0k, graph verify 0.7k) | 14.2k (37/45) | Lift+swap | Temporal; Trino dynamic catalogs + OPA instead of Glue/Lake Formation/Athena; secret resolver; LiteLLM | L |
| 9 | Source types | — | Mixed | PostgreSQL, SQL Server, Snowflake, Redshift via Trino (parity); Glue/S3 → Iceberg via Lakekeeper (+ Hive Metastore if needed); **MySQL, MariaDB and Oracle not shipped**; addable via the source extension point | M |
| 10 | Athena federation connectors (`connectors/`: toolkit, Databricks, example) | 8.0k Java | Drop | Trino SPI is the extension point; Databricks partly via Trino Delta Lake/Iceberg | — |
| 11 | Document preprocessing | 2.3k (2/4) | Lift+swap | Docling instead of Unstructured/poppler; Tesseract instead of Textract; vision mode via LiteLLM | M |
| 12 | KG build (lexical graph) | 3.2k (5/6) | Lift+swap | graphrag SPARQL store on Fuseki; self-hosted OpenSearch (auth patch) or pgvector; LiteLLM | M |
| 13 | Document deletion, run cleanup, trigger | 0.9k | Lift+swap | Temporal | S |
| 14 | Namespace deletion pipeline | CDK + handlers | Lift+swap | Temporal | S |
| 15 | Ontology induction (structured + unstructured inducer) | 17.4k (21/43) | Lift+swap | DataHub, LiteLLM, OpenSearch | L |
| 16 | Ontology versions, publish, deploy | 4.0k (7/9) | Lift+swap | Fuseki Graph Store Protocol, SeaweedFS, Temporal event to the VKG controller | M |
| 17 | Ontology validation and reasoning | 2.6k (2/11) | Lift+swap | Drop the owlready2 validator (Jena/ELK instead); pySHACL kept (owlrl's W3C license is allowed) | S |
| 18 | Ontology catalog | 7.2k (10/14) | Lift+swap | DataHub | M |
| 19 | Ontology studio (agent) | 8.6k (11/17) | Lift+swap | Strands with a LiteLLM model; Fuseki | M |
| 20 | Ontology stores (Neptune DB/Analytics graph, OpenSearch/NA vector) | 3.9k (8/8) | Replace | New FusekiGraphStore; self-hosted OpenSearch store; Neptune Analytics dropped | M |
| 21 | Metric service (API, validation, interchange) | 23k (25/47) | Lift+swap | Fuseki, OpenSearch + **new Cube model sync** | L |
| 22 | Metric-graph (SPARQL metrics, segments) | 8.2k (11/29) | Lift+swap | Fuseki executor instead of the Neptune SigV4 one | M |
| 23 | Governed model / Ossie / COA-native interchange | 5.2k (0) | As-is | — | S |
| 24 | Serve Tier 1 metric matcher | 13.2k (9/48) | Lift+swap | Catalog from Fuseki/OpenSearch; execution through Cube as the end user; COA composer kept for fragment and segment metrics | M–L |
| 25 | Serve Tier 2 NL-to-SQL | part of 21.4k | Lift+swap | LiteLLM; Trino executor; direct-JDBC adapters kept | M |
| 26 | Serve Tier 2 NL-to-SPARQL + Ontop glue | part of 21.4k | Lift+swap | Fuseki client; Ontop kept | M |
| 27 | SQL firewall (`sql_safety`, `tier2/sql_firewall`) | 1.7k + module (0) | As-is | Trino dialect (same family as Athena) | S |
| 28 | Serve Tier 3 + lexical retrievers | 17.9k + 2.3k (29/48) | Lift+swap | ~2.6k lines of openCypher ported to SPARQL on graphrag's RDF schema; LiteLLM; OpenSearch | L |
| 29 | Router: classifier, decide, tier routing, confidence fall-through | 4.1k (4/13) | Lift+swap | LiteLLM | S–M |
| 30 | Serve clients (Athena, Bedrock, Neptune, OpenSearch, Redshift Data) | 8.7k (14/22) | Lift+swap | Trino, LiteLLM, Fuseki, OpenSearch; Redshift Data API dropped (Redshift via Trino) | M |
| 31 | Serve SHACL checks | 1.1k (3/6) | Lift+swap | pySHACL kept (or Fuseki SHACL service) | S |
| 32 | Serve host (`BedrockAgentCoreApp`) and sessions | small | Replace | uvicorn/Starlette with the same invocation and SSE contract | S |
| 33 | MCP server (7 tools) | 4.2k (9/17) | Lift+swap | Container host, streamable HTTP, Keycloak JWT | S |
| 34 | mcp-proxy (stdio bridge) | 0.5k TypeScript | Lift+swap | Points at the MCP URL instead of AgentCore | S |
| 35 | Data-layer REST API (6 operations) | 1.2k (1/3) | Lift+swap | FastAPI gateway | S |
| 36 | SPARQL endpoint and RDF_SPARQL graph sources | in serve/metric-graph | Lift+swap | Any SPARQL endpoint (Fuseki) | S |
| 37 | VKG (Ontop image + reload Lambda, ECS, Cloud Map) | 0.9k + infra | Lift+swap | Ontop kept; new VKG controller | M |
| 38 | Web app (React + Cloudscape) | 162k TypeScript (endpoint and session utilities only) | Lift+swap | Router and MCP URLs; Keycloak OIDC | S–M |
| 39 | Workflow agents + skills (`coa-ai`) | 13.8k + 0.3k | Lift+swap (optional) | Strands with a LiteLLM model | S–M |
| 40 | Bedrock Guardrails (stack + guardrail modules) | ~56 files reference | Drop | Implementer responsibility; hook interface kept as no-op | S |
| 41 | CloudWatch metrics, dashboards, alarms | CDK | Replace | OTel → Prometheus/Perses/VictoriaLogs/Jaeger | S–M |
| 42 | Secrets Manager, SSM, KMS | 10 + 15 clients | Replace | Secret resolver over env/Kubernetes Secrets; KMS → implementer | S |
| 43 | CloudFront, WAF, Route 53, ACM, edge WAF stack | CDK | Replace / drop | Traefik; WAF → implementer | S |
| 44 | Cross-account sources (STS assume-role) | 15 STS clients | Drop | — | — |
| 45 | Neptune Analytics backends; Bedrock batch extraction | small | Drop | — | — |
| 46 | AWS CDK infra, deploy/destroy/preflight scripts | 22k TypeScript + scripts | Drop → new | docker-compose + Helm | XL |
| 47 | Security-agent scan script | small | Drop | — | — |
| 48 | Tests | 426k Python | Lift+swap | Pure-logic tests as-is; moto-based tests rewritten against compose fixtures | L (hidden cost) |
| 49 | Grant restrictions: table allowlist, column denylist, metric allowlist (`data_restrictions`, `metric_grant_read`, grant profiles) | in coa_common/control plane | As-is | PostgreSQL DAO only | S |
| 50 | Direct-JDBC serve executor (PostgreSQL, MySQL, SQL Server adapters) | in serve clients | Lift, disabled for restricted namespaces | Trino path as the end user | S |
| 51 | Customer-level enforcement (not in COA) | — | New | Entitlement adapter, OPA row filters, Cube per-user driver, retrieval ACLs, cache partitioning | M–L |

**NVIDIA Auto Ontology pieces to lift** (Apache-2.0, v1.4.0; they feed COA's inducer and enrichment, not replace them):

| Piece | Path, size | Dependencies | Use in COA | Effort |
|---|---|---|---|---|
| Query-history mining | `catalog/parsers/sqlglot_extractor.py`, 963 lines | sqlglot only | Join and usage evidence for induction and NL-to-SQL examples | S |
| FK candidates, junction tables | `semantic/fk_suggester.py`, 256 lines | langchain_core (MIT) | Extra relationship evidence for the inducer | S |
| Term and synonym extraction; term families | `semantic/term_extractor.py` 294, `term_families.py` 339 | langchain_core, its DAL | Enrichment synonyms; grouping copied schemas | S–M |
| Date-format detection | `semantic/date_format.py`, 188 lines | none | Column profiling | S |
| PII detection (rules + LLM) | `pii_detection/` | its DAL | DataHub PII tags; column-denylist **suggestions** only, never auto-applied grants | M |
| SQL attribute extraction | `semantic/sql_attribute_extractor.py`, 350 lines | sqlglot, langchain_core | Candidate governed metrics for COA's metric review | S–M |
| Answerability check | `check_answerable` (backend + MCP) | its retrieval | Router pre-check before Tier 2/3 | M |
| Per-table orchestration | `semantic/visit_enter.py`, 1.7k lines | **psycopg (LGPL)** | Pattern only; rewrite on COA's DAO | — |

**Biggest lifts:**

| Rank | Module | Main swaps |
|---|---|---|
| 1 | Serve layer (~87k lines; rows 24–32) | LLM, Fuseki, the openCypher → SPARQL port, Trino and Cube execution |
| 2 | Ontology engine (~61k; rows 15–20) | DataHub, Fuseki, LiteLLM |
| 3 | Sources (~30k; rows 7–14) | Temporal, Trino dynamic catalogs and OPA, Docling, graphrag on Fuseki |
| 4 | Metric service + metric-graph (~31k; rows 21–22) | Fuseki + the new Cube model sync |
| 5 | Shared library (~25k; row 2) | It carries most AWS client code; swap it first |

The largest *new* work is compose/Helm (row 46), the FastAPI gateway adapter (row 6), the Temporal workflow port
(rows 8 and 13–14), the VKG controller (row 37) and the Cube model sync (row 21).

## Parity gaps (what would still be missing or degraded)

**Missing:**

| Gap | Reason |
|---|---|
| Bedrock Guardrails | User decision; left to implementers |
| MySQL, MariaDB and Oracle sources (in the shipped stack) | Their JDBC drivers are GPL, LGPL or Oracle-licensed; implementers can add them via the extension point |
| COA's Databricks SQL Warehouse connector and custom Athena connector SDK | Trino connectors replace them; Databricks is only partly covered via Delta Lake/Iceberg |
| Cross-account sources | Dropped |
| Bedrock batch inference for KG extraction | Continuous ingest only |
| Neptune Analytics backends | Dropped |
| Edge WAF/CloudFront and KMS-managed encryption | Implementer responsibility |

**Degraded:**

| Area | Why |
|---|---|
| Answer quality and multilingual behavior | Depend on the implementer's model and embeddings; COA's prompts are tuned to Claude on Bedrock and to Cohere Embed v4 (1024-d) |
| OCR on hard scans | Tesseract is typically weaker than Textract; the vision-model mode remains |
| Lexical-graph traversal | Fuseki plus graphrag's new SPARQL contrib (which needs an unreleased core build) versus Neptune openCypher: a performance and maturity risk at scale |
| Non-Iceberg S3/Glue-style tables | Need a Hive Metastore (Apache-2.0) added; otherwise Iceberg only |
| Runtime isolation | AgentCore's per-session microVM isolation and session reuse become plain containers |
| Lake Formation grant semantics | Re-expressed as generated OPA policies, so they must be validated |
| Metric execution | Split between Cube (standard metrics) and COA's composer (fragment and segment metrics) |

## Needs the user's call

1. **Design think-time and LLM strategy.**
   - Confirm 4 minutes (~1,040 QPS at 250k active) as the sizing point.
   - Set a deterministic-share target. ≥ ~96% fits one typical hosted quota; ≥ ~80% needs ~1k chat calls/s of
     provisioned or multi-deployment capacity. The provider is the implementer's choice, but the target shapes the
     Tier 1 and caching work.
2. **Cube vs COA's own metric composer.** COA's Tier 1 already composes metric SQL itself. Default: Cube is the
   system of record and execution engine for governed metrics (pre-aggregations, BI-facing SQL API), and COA's
   composer stays only for fragment and segment metrics. Alternative: COA's composer for everything, with Cube only as
   a BI-facing API.
3. **Hive Metastore** (Apache-2.0) for non-Iceberg S3 tables: add it now or later?
4. **Latency targets:** set them after the load-test baseline (deferred by the user).

**Resolved this round:**

- enforcement in this repo;
- 20–30% concurrency;
- W3C, 0BSD and zlib count as BSD-equivalent, so pySHACL is kept;
- MySQL, MariaDB, Oracle and Databricks are not shipped but are addable via the extension point.

## License policy as applied

**Allowed:** Apache-2.0, MIT, BSD-2/3, plus ISC, PostgreSQL, W3C, 0BSD, zlib and EDL-1.0 as BSD-equivalent (user
decision). PSF libraries are allowed. Unmodified MPL-2.0 libraries (e.g. certifi, pikepdf, H2) and language
runtimes and OS are out of scope.

**Excluded:** GPL, LGPL, AGPL, SSPL, BSL/BUSL, RSAL, Elastic, Confluent Community, Commons Clause, CDLA, Oracle FUTC,
and unknown licenses. Dual-licensed components are used under their permissive option (e.g. RocksDB in Cube Store
under Apache-2.0).

**Excluded or replaced while lifting COA:**

| COA dependency | License problem | Replacement |
|---|---|---|
| owlready2 (bundles Pellet, AGPL) | LGPL-3.0 | Jena/ELK; its validator rewritten |
| Unstructured `[pdf]` extras: pi-heif bundles libheif/libde265; preprocessing image installs poppler-utils | LGPL; GPL-2.0 | Docling |
| aiomysql / PyMySQL clients for MySQL sources | MIT clients, but the Trino MySQL driver is GPL | MySQL not shipped; implementers can add it via the source extension point under their own license |
| ROBOT, HermiT | LGPL | Not used |
| MongoDB, Garage, Grafana, Loki, MinIO, Redis 7.4+ | SSPL / AGPL / AGPL / AGPL / AGPL / RSAL-SSPL-AGPL | Not used in this design |
| DataHub defaults: MySQL, `cp-kafka`, Elasticsearch, `datahub-ai-service`, Neo4j | GPL / Confluent / AGPL-SSPL-ELv2 / unverified / GPL | PostgreSQL, apache/kafka, OpenSearch; the rest disabled |
| Docling default table model `docling-models`; CodeFormulaV2 | Ambiguous CDLA/Apache; CDLA | TableFormerV2; enrichment off |
| Oracle JDBC (ojdbc) | Oracle FUTC | Oracle sources dropped |

**Kept and verified permissive (examples):**

- Apache-2.0 / MIT: graphrag-lexical-graph and its SPARQL contrib, Strands Agents, llama-index, cedarpy, sqlglot,
  spaCy and `en_core_web_sm`, opensearch-py, trino-python-client, Docling, Temporal, Traefik, Cube.
- BSD: rdflib.
- PostgreSQL License: pgvector (fallback only).
- To confirm in the license gate: Keycloak's bundled Hibernate ORM, which was relicensed to Apache-2.0 from version 7.

## Open-core: paid features avoided

| Component | Paid feature | How the plan avoids it |
|---|---|---|
| Cube | AI API, chat agent, MCP server (Cube Cloud) | COA's tiers and MCP server fill these; Cube runs only as the OSS metric engine |
| LiteLLM | Admin SSO, audit logs, secret managers | Config/API admin, OTel audit logs, env secrets |
| DataHub | Cloud AI docs, proposals, managed MCP | COA's enrichment and steward review are lifted; DataHub is the catalog store only |
| Temporal | Temporal Cloud | Self-hosted server |
| Trino | Starburst features | OSS OPA plugin |

## Key risks

- **Scale is unproven on both sides:** COA ships no load tests and defaults far below 1k QPS. Single-node Fuseki
  and Trino coordinators are the main platform risks, and LLM quota is the main external one.
- **Size of the lift:** about 270k lines of Python plus the web app, and the moto-based tests need rewriting. Swap
  the shared library first so most packages inherit the swaps.
- **The openCypher → SPARQL port in Tier 3,** plus the maturity of graphrag's SPARQL contrib.
- **Cube integration:** keeping governed metrics, Cube's model and COA's composer consistent; per-user Trino identity
  through Cube's driverFactory; pre-aggregations that silently aggregate unauthorized rows if they aren't
  entitlement-scoped.
- **Bypass paths for customer-level security:** service credentials in COA's direct-JDBC executor, Ontop, Cube's
  refresh worker, DataHub profiling and sample values, and embeddings or logs that hold restricted values. Each one
  must be closed or scoped, and the POC security gate proves it.
- **Behavior drift from upstream COA,** because we vendor at v0.4.0 rather than track.
- **Answer quality depends on the implementer's model;** the eval set and parity suite expose differences.
- The user's access-control comparison (internal; not included in this repo) is folded into the access-control section
  and the POC gate.
