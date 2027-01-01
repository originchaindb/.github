# OriginChainDB

**SQL, vector search, full-text search, and graph relationships in one database.**

Build with the official OriginChainDB SDKs. Each SDK follows its language's
conventions and shares the same core operations, connection settings, and
examples.

[Website](https://originchaindb.com/) | [Documentation](https://originchaindb.com/docs/) | [Interactive Playground](https://originchaindb.com/playground/) | [MCP server](https://github.com/originchaindb/mcp-server) | [Agent skills](https://github.com/originchaindb/agent-skills) | [4-in-1 GraphRAG Showcase](https://github.com/originchaindb/hybrid-graphrag-copilot) | [SDK support](https://github.com/originchaindb/.github/blob/main/SDK-SUPPORT.md)

## Scaffold a multi-modal app in one command

Generate a ready-to-run starter combining SQL, HNSW vector search, Elasticsearch-compatible BM25 search, openCypher graph queries, CDC streaming, or MCP agent workflows:

```sh
npx --yes github:originchaindb/create-originchaindb my-app
# or from npm:
npx create-originchaindb@latest my-app
```

Explore the flagship **"4 Databases Replaced by 1 Engine"** reference architecture in [hybrid-graphrag-copilot](https://github.com/originchaindb/hybrid-graphrag-copilot) (replacing PostgreSQL + Elasticsearch + Vector DB + Neo4j in a single ACID OriginChainDB instance).

## Try multimodal search

Explore [text-to-image search in OriginChainDB](https://github.com/originchaindb/multimodal-retrieval-lab).
CLIP produces the embeddings. OriginChainDB searches the supplied vectors and filters by collection.
The [offline demo](https://github.com/originchaindb/multimodal-retrieval-lab/releases/latest)
shows what happens when the object is missing or when an application filters too few results.
Follow the [Academy lesson](https://originchaindb.com/academy/#3502)
or [check the recorded results](https://github.com/originchaindb/multimodal-retrieval-lab/blob/main/verification/local-result.json).

## Choose your SDK

Every README includes installation, a first query, error handling, and a complete
product catalog example covering SQL, rows, vectors, full-text search, and graph
relationships. Bulk-write and paginated-read guides explain bounded processing,
checkpoints, cancellation, and recovery in each language.

| Language | Installation and guide |
| --- | --- |
| Python | [Python SDK](https://github.com/originchaindb/originchaindb-python#installation) |
| TypeScript / JavaScript | [TypeScript SDK](https://github.com/originchaindb/originchaindb#installation) |
| Go | [Go SDK](https://github.com/originchaindb/originchaindb-go#installation) |
| Rust | [Rust SDK](https://github.com/originchaindb/originchaindb-rust#installation) |
| Java | [Java SDK](https://github.com/originchaindb/originchaindb-java#installation) |
| C# / .NET | [.NET SDK](https://github.com/originchaindb/originchaindb-csharp#installation) |
| PHP | [PHP SDK](https://github.com/originchaindb/originchaindb-php#installation) |
| Ruby | [Ruby SDK](https://github.com/originchaindb/originchaindb-ruby#installation) |

**Published registry releases.** Python `1.0.1`, TypeScript/JavaScript `@originchain-db/sdk` `1.0.0`, Go `v1.0.0-rc.1` and PHP `1.0.0-rc.1` are published:
`pip install "originchaindb==1.0.1"`,
`npm install @originchain-db/sdk@1.0.0` (or `npm install github:originchaindb/originchaindb`),
`go get github.com/originchaindb/originchaindb-go@v1.0.0-rc.1` and
`composer require "originchain/originchaindb:1.0.0-rc.1"`. The other SDKs can be installed from source using their README. Exact versions, released and verified commits, and CI results are in the
[support matrix](https://github.com/originchaindb/.github/blob/main/SDK-SUPPORT.md).

## Connect an AI assistant (MCP)

The [OriginChainDB MCP server](https://github.com/originchaindb/mcp-server) lets Claude, Cursor, VS Code
and other MCP clients query your database with SQL, read-only graph, vector and full-text tools, plus
zero-credential live documentation and `llms-*.txt` corpus tools (`oc_docs_search` and `oc_docs_read`).
Install it from npm as [`@originchain-db/mcp-server`](https://www.npmjs.com/package/@originchain-db/mcp-server),
or use the one-click Cursor and VS Code links in its README. Database tools need two values: `OC_URL` and an
access token in `OC_TOKEN` (omit both for zero-credential documentation mode). Setup for each client: [MCP guide](https://originchaindb.com/docs/integrations/mcp).

## Connect and run a query

1. Install the SDK for your language using its guide above.
2. Copy the complete HTTPS database address from **Connect** into `OC_URL` and
   your database access token into `OC_TOKEN`. Use the address exactly as supplied.
3. Run the first-query example in your SDK's README.

For example, after installing the Python SDK and setting those environment variables:

```python
from originchain import Client

with Client.from_env() as db:
    result = db.sql.run("SELECT $1 AS value", [7])
    print(result.rows)
```

This query needs no tables and returns a row with `value` equal to `7`.
Keep credentials in environment variables or your application's secret manager.

## Explore the examples

The catalog examples use the same small dataset and schema in all eight
languages. They create data, so run them against a development database with
permission to register schemas and read/write the example data.

| Operation | What the example demonstrates | Walkthrough |
| --- | --- | --- |
| SQL | Bind parameters and read query results | [SQL example](https://github.com/originchaindb/originchaindb-python#query-with-sql) |
| Vector search | Store an embedding and find similar records | [Vector example](https://github.com/originchaindb/originchaindb-python#search-by-vector-similarity) |
| Full-text search | Index product descriptions and retrieve BM25 matches | [FTS example](https://github.com/originchaindb/originchaindb-python#search-text) |
| Graph relationships | Define a relation and traverse neighboring products | [Graph example](https://github.com/originchaindb/originchaindb-python#follow-graph-relationships) |
| Bulk writes | Consume rows in bounded batches and handle partial progress | [Bulk guide](https://github.com/originchaindb/originchaindb-python/blob/main/docs/bulk-and-pagination.md#write-a-producer-without-loading-it-all) |
| Paginated reads | Iterate rows lazily and resume from a processed page | [Pagination guide](https://github.com/originchaindb/originchaindb-python/blob/main/docs/bulk-and-pagination.md#read-one-page-at-a-time) |

These walkthrough links use Python; the SDK guides above contain the equivalent
examples in every language, including schema setup and expected result fields.

## Integrations and tools

| Integration | Install / Package | Repository |
| --- | --- | --- |
| Cross-platform CLI (`oc` — SQL, Cypher, Vector, FTS, ES, Schema, CDC & Docs) | `npx @originchain-db/cli` / `npm i -g @originchain-db/cli` | [cli](https://github.com/originchaindb/cli) |
| Official GitHub Action for CI/CD workflows | `uses: originchaindb/setup-cli@v1` | [setup-cli](https://github.com/originchaindb/setup-cli) |
| 1-command project scaffolder (Next.js Hybrid RAG, FastAPI Multi-Modal, TypeScript CDC + Graph, MCP Agent) | `npx create-originchaindb@latest` | [create-originchaindb](https://github.com/originchaindb/create-originchaindb) |
| Vercel AI SDK tools & Hybrid GraphRAG retriever (TypeScript) | `npm install @originchain-db/vercel-ai` | [vercel-ai-originchaindb](https://github.com/originchaindb/vercel-ai-originchaindb) |
| LangChain unified integration (`VectorStore`, `GraphStore`, `ChatMessageHistory`, `HybridRetriever`) | `pip install langchain-originchaindb` | [langchain-originchaindb](https://github.com/originchaindb/langchain-originchaindb) |
| LlamaIndex unified integration (`VectorStore` + `HYBRID` RRF + `PropertyGraphStore`) | `pip install llama-index-originchaindb` | [llama-index-originchaindb](https://github.com/originchaindb/llama-index-originchaindb) |
| MCP server (Official MCP Registry `io.github.originchaindb/mcp-server`, SQL, Graph, Vector, FTS & zero-credential Docs) | `npx @originchain-db/mcp-server@0.5.0` | [mcp-server](https://github.com/originchaindb/mcp-server) |
| Official AI coding agent skills (`SKILL.md`, `AGENTS.md` & Cursor rules for SQL, HNSW, BM25, OpenCypher & MCP) | `git clone` / `curl` | [agent-skills](https://github.com/originchaindb/agent-skills) |
| Flagship 4-in-1 Hybrid GraphRAG reference app (SQL + BM25 + HNSW + Cypher + CDC) | `git clone` (`npm run demo`) | [hybrid-graphrag-copilot](https://github.com/originchaindb/hybrid-graphrag-copilot) |
| ORM Compatibility Kit (Drizzle ORM, Prisma, SQLAlchemy 2.0, Django 5.2) | `git clone` (`npm test` & `pytest`) | [orm-compatibility-kit](https://github.com/originchaindb/orm-compatibility-kit) |
| 4-Databases-to-1 Migration & ACID Parity Verifier | `git clone` (`npm run migrate:demo`) | [migrate-4-databases-to-1](https://github.com/originchaindb/migrate-4-databases-to-1) |

## Architecture guides and interactive simulators

Explore production architecture guides, interactive sizing calculators, and zero-signup sandboxes on the **[OriginChainDB Journal](https://blogs.originchaindb.com/guides-and-simulators/)**:

| Guide or Interactive Tool | Focus | Open |
| --- | --- | --- |
| **Interactive 4-DB vs. Unified Simulator** | 60-record pre-filter vs. post-filter vector recall grid + CDC sync-drift calculator | [Launch simulator](https://blogs.originchaindb.com/four-databases-vs-unified-multimodal-simulator/) |
| **Interactive Multimodal Token & Latency Calculator** | Vision Transformer patch tokens, KV-cache memory, 150-DPI legibility & database caching | [Launch calculator](https://blogs.originchaindb.com/multimodal-token-and-storage-calculator/) |
| **Multi-Modal Browser Playground** | Zero-signup interactive SQL, Search DSL, HNSW vector, and OpenCypher sandbox | [Open playground](https://originchaindb.com/playground/?preset=multimodal-rag&src=github-org-profile) |
| **AI, Hybrid RAG & Multi-Model Database Glossary** | 25 technical definitions, formulas (RRF, HNSW, BM25, OpenCypher), and runnable lookups | [Browse glossary](https://originchaindb.com/glossary) |
| **What is Multimodal AI, and Why Is It Essential?** | Plain-English intuition, sensory encoders, cross-attention, and database architecture | [Read pillar](https://blogs.originchaindb.com/what-is-multimodal-ai/) |
| **Why AI Teams Replace Four Databases With One Engine** | Eliminating synchronization lag, post-filter drops, and duplicated access rules | [Read guide](https://blogs.originchaindb.com/replace-four-databases-with-one-multimodal-engine/) |
| **Architecting Hybrid RAG (BM25 + HNSW + SQL + Cypher)** | Reciprocal Rank Fusion, pre-filtered eligibility, and multi-hop citation lineage | [Read guide](https://blogs.originchaindb.com/hybrid-bm25-vector-sql-and-graph-rag-architecture/) |
| **MCP Database Architecture for AI Agents** | Scoped SQL, search, vector, and graph tools via `@originchain-db/mcp-server` | [Read guide](https://blogs.originchaindb.com/mcp-database-architecture-for-ai-agents/) |
| **VLM Token & Hybrid Retrieval Benchmark Suite** | Zero-dependency Python sizing & recall simulation scripts (`unittest` verified) | [multimodal-token-and-retrieval-benchmarks](https://github.com/originchaindb/multimodal-token-and-retrieval-benchmarks) |

## Support and contributions

Use the relevant SDK repository's Issues tab for bugs and feature requests.
Include the SDK version, runtime, and a minimal reproduction with credentials
removed. Each repository includes contribution instructions, a changelog,
and a security policy for reporting vulnerabilities.
