# OriginChainDB

**SQL, vector search, full-text search, and graph relationships in one database.**

Build with the official OriginChainDB SDKs. Each SDK follows its language's
conventions and shares the same core operations, connection settings, and
examples.

[Website](https://originchaindb.com/) | [Documentation](https://originchaindb.com/docs/) | [MCP server](https://github.com/originchaindb/mcp-server) | [SDK support](https://github.com/originchaindb/.github/blob/main/SDK-SUPPORT.md)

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

**Published registry releases.** Python `1.0.1`, Go `v1.0.0-rc.1` and PHP `1.0.0-rc.1` are published:
`pip install "originchaindb==1.0.1"`,
`go get github.com/originchaindb/originchaindb-go@v1.0.0-rc.1` and
`composer require "originchain/originchaindb:1.0.0-rc.1"`. The other SDKs are not
yet published as 1.0 releases on their registries; install them from source using their README. Existing
older `0.1.x` packages on npm can have a different API, so follow the README installation instructions. Exact versions, released and verified commits, and CI results are in the
[support matrix](https://github.com/originchaindb/.github/blob/main/SDK-SUPPORT.md).

## Connect an AI assistant (MCP)

The [OriginChainDB MCP server](https://github.com/originchaindb/mcp-server) lets Claude, Cursor, VS Code
and other MCP clients query your database with SQL, read-only graph, vector and full-text tools.
Install it from npm as [`@originchain-db/mcp-server`](https://www.npmjs.com/package/@originchain-db/mcp-server),
or use the one-click Cursor and VS Code links in its README. It needs two values: `OC_URL` and an
access token in `OC_TOKEN`. Setup for each client: [MCP guide](https://originchaindb.com/docs/integrations/mcp).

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

| Integration | Repository |
| --- | --- |
| LangChain vector store | [langchain-originchain](https://github.com/originchaindb/langchain-originchain) |
| LlamaIndex vector store | [llama-index-vector-stores-originchain](https://github.com/originchaindb/llama-index-vector-stores-originchain) |
| MCP server for SQL, vector search, full-text search, and schema discovery | [mcp-server](https://github.com/originchaindb/mcp-server) |

The LangChain and LlamaIndex source candidates are verified with the rebuilt
Python SDK, including real-database add/search/delete checks. They retain their
proprietary licenses and have separate installation requirements. See the
[SDK support matrix](https://github.com/originchaindb/.github/blob/main/SDK-SUPPORT.md) for exact commits, CI coverage, and package
availability; follow each integration's README and license.

## Support and contributions

Use the relevant SDK repository's Issues tab for bugs and feature requests.
Include the SDK version, runtime, and a minimal reproduction with credentials
removed. Each repository includes contribution instructions, a changelog,
and a security policy for reporting vulnerabilities.
