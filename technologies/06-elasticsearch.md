# Elasticsearch and OpenSearch (Complete Guide)

> **Who is this for?** Beginners who understand databases and want to know when, why, and how to add a dedicated search engine.
>
> **Related decision guide:** [How to Choose a Search Engine](../decision-guides/05-how-to-choose-a-search-engine.md)
>
> **Related problem:** [Search Autocomplete / Typeahead](../problems/04-search-autocomplete.md)
>
> **What you will learn:** What Elasticsearch is, the inverted index, documents and mappings, queries and relevance, aggregations, shards and replicas, indexing pipelines, operations, and when to use it, with easy examples and diagrams.

---

## Table of Contents

- [Elasticsearch and OpenSearch (Complete Guide)](#elasticsearch-and-opensearch-complete-guide)
  - [Table of Contents](#table-of-contents)
  - [1. What is Elasticsearch?](#1-what-is-elasticsearch)
    - [Real-life example](#real-life-example)
    - [One line to remember](#one-line-to-remember)
  - [2. Why Normal Databases Struggle with Search](#2-why-normal-databases-struggle-with-search)
  - [3. The Inverted Index](#3-the-inverted-index)
  - [4. Text Analysis (Analyzers)](#4-text-analysis-analyzers)
  - [5. Core Vocabulary (SQL vs Elasticsearch)](#5-core-vocabulary-sql-vs-elasticsearch)
  - [6. Documents and Mappings](#6-documents-and-mappings)
    - [A document](#a-document)
    - [A mapping (schema)](#a-mapping-schema)
    - [text vs keyword](#text-vs-keyword)
    - [Dynamic mapping danger](#dynamic-mapping-danger)
  - [7. Querying: Full-Text, Filters, and Bool](#7-querying-full-text-filters-and-bool)
    - [Full-text match with filters](#full-text-match-with-filters)
    - [Query context vs filter context](#query-context-vs-filter-context)
    - [Other useful queries](#other-useful-queries)
  - [8. Relevance Scoring](#8-relevance-scoring)
    - [Boosting](#boosting)
  - [9. Aggregations (Facets)](#9-aggregations-facets)
  - [10. Shards and Replicas](#10-shards-and-replicas)
    - [How a search runs (scatter and gather)](#how-a-search-runs-scatter-and-gather)
    - [Shard sizing](#shard-sizing)
  - [11. Near Real-Time Search](#11-near-real-time-search)
  - [12. Getting Data In (Indexing Pipelines)](#12-getting-data-in-indexing-pipelines)
    - [Never make Elasticsearch your only source of truth](#never-make-elasticsearch-your-only-source-of-truth)
    - [Sync patterns](#sync-patterns)
    - [Use the Bulk API](#use-the-bulk-api)
    - [Zero-downtime reindex with aliases](#zero-downtime-reindex-with-aliases)
  - [13. Index Lifecycle and Time-Based Indexes](#13-index-lifecycle-and-time-based-indexes)
  - [14. Elasticsearch vs OpenSearch](#14-elasticsearch-vs-opensearch)
  - [15. Common Use Cases](#15-common-use-cases)
  - [16. Operations Basics](#16-operations-basics)
    - [Node roles](#node-roles)
    - [Memory](#memory)
    - [Health](#health)
    - [Monitoring](#monitoring)
  - [17. Pros and Cons](#17-pros-and-cons)
    - [Pros](#pros)
    - [Cons](#cons)
  - [18. When to Use Elasticsearch](#18-when-to-use-elasticsearch)
    - [Use it when](#use-it-when)
    - [Avoid it (or keep it secondary) when](#avoid-it-or-keep-it-secondary-when)
  - [19. Common Mistakes](#19-common-mistakes)
  - [20. Putting It All Together](#20-putting-it-all-together)
    - [System design sentence](#system-design-sentence)
  - [21. Quick Recap](#21-quick-recap)
    - [Remember this sentence](#remember-this-sentence)
  - [22. Practice Questions](#22-practice-questions)

---

## 1. What is Elasticsearch?

**Elasticsearch** is a distributed **search and analytics engine**. It stores JSON documents and makes them searchable in milliseconds, even across billions of records. It is built on **Apache Lucene**, a library for full-text search.

> Elasticsearch is a librarian who has read every book, written a card for every word, and can find all books about "red running shoes" faster than you can flip through the shelves.

### Real-life example

Think of an online shoe store with 10 million products:

- A customer types `noise cancelling headphones` in the search box
- They expect typo tolerance (`headphnes` still works)
- They want filters for brand, price, and rating
- Results should be sorted by relevance, not only by ID

A normal SQL table is not designed for that. Elasticsearch is.

```mermaid
flowchart LR
    Shopper[Shopper types a search] --> API[Search API]
    API --> ES[(Elasticsearch)]
    ES --> Results[Ranked results + filter counts]
    Results --> Shopper
```

### One line to remember

**Elasticsearch = a search index that stores documents and answers "which documents match this text, and how well?" very fast.**

---

## 2. Why Normal Databases Struggle with Search

A typical SQL query for search looks like this:

```sql
SELECT * FROM products WHERE name LIKE '%headphones%';
```

Problems:

| Issue | Why it hurts |
|-------|--------------|
| Leading `%` cannot use a normal index | The database scans every row |
| No typo tolerance | `headphnes` returns nothing |
| No relevance ranking | Every match looks equally good |
| No stemming | `running` does not match `run` |
| Facets are slow | Counting brands and price ranges needs many passes |

PostgreSQL has full-text search that is good for many apps (see the [PostgreSQL guide](02-postgresql.md)). Elasticsearch is for when search is a core product feature and scale or ranking needs grow beyond that.

---

## 3. The Inverted Index

The core trick is the **inverted index**. Instead of "document to words", it stores "word to documents".

Three product titles:

```text
Doc 1: red running shoes
Doc 2: blue running jacket
Doc 3: red jacket
```

Inverted index:

```text
red      -> [1, 3]
running  -> [1, 2]
shoes    -> [1]
blue     -> [2]
jacket   -> [2, 3]
```

Search for `red jacket`:

- `red` gives documents 1 and 3
- `jacket` gives documents 2 and 3
- Documents that match both: **3**

```mermaid
flowchart LR
    T1[red] --> D13["Docs 1, 3"]
    T2[jacket] --> D23["Docs 2, 3"]
    D13 --> AND[Intersect for AND]
    D23 --> AND
    AND --> Result["Doc 3"]
```

**Real life:** The index at the back of a textbook. You look up "photosynthesis" and get a list of page numbers, instead of reading the whole book.

---

## 4. Text Analysis (Analyzers)

Before text goes into the index, it passes through an **analyzer**:

1. **Character filters** (for example, remove HTML tags)
2. **Tokenizer** (split into words)
3. **Token filters** (lowercase, remove stop words, stemming, synonyms)

Example with an English analyzer:

```text
Input:  "Running SHOES!"
Tokens: ["run", "shoe"]
```

- Lowercase: `Running` becomes `running`
- Stemming: `running` becomes `run`, `shoes` becomes `shoe`

Now a search for `shoe` finds "Running SHOES!". The same analyzer must be used at index time and query time, or matches fail.

---

## 5. Core Vocabulary (SQL vs Elasticsearch)

| SQL world | Elasticsearch world | Meaning |
|-----------|---------------------|---------|
| Database | Cluster | Group of nodes working together |
| Table | Index | Collection of similar documents |
| Row | Document | One JSON record |
| Column | Field | One property of a document |
| Schema | Mapping | How fields are typed and indexed |
| Partition | Shard | A slice of an index on one node |
| Copy for safety | Replica | A copy of a shard on another node |

Note: an index is not a database index in SQL. In Elasticsearch, the whole collection is "the index".

---

## 6. Documents and Mappings

### A document

```json
PUT /products/_doc/101
{
  "name": "Wireless Noise Cancelling Headphones",
  "brand": "Sonix",
  "category": "electronics",
  "price": 4999,
  "rating": 4.6,
  "in_stock": true
}
```

### A mapping (schema)

```json
PUT /products
{
  "mappings": {
    "properties": {
      "name":     { "type": "text" },
      "brand":    { "type": "keyword" },
      "category": { "type": "keyword" },
      "price":    { "type": "integer" },
      "rating":   { "type": "float" },
      "in_stock": { "type": "boolean" }
    }
  }
}
```

### text vs keyword

| Type | Used for | Example |
|------|----------|---------|
| `text` | Full-text search (analyzed, split into words) | Product name, description |
| `keyword` | Exact matches, filters, sorting, aggregations | Brand, category, SKU, status |

A common beginner mistake is searching `brand` as `text` and then wondering why `Sonix` matches `sonic` in odd ways. Brands and categories should be `keyword`.

### Dynamic mapping danger

If you do not define a mapping, Elasticsearch guesses field types from the first document. A field that first holds a number and later holds text can break indexing. Define mappings for production indexes.

---

## 7. Querying: Full-Text, Filters, and Bool

### Full-text match with filters

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "name": "noise cancelling headphones" } }
      ],
      "filter": [
        { "term":  { "brand": "Sonix" } },
        { "range": { "price": { "lte": 5000 } } },
        { "term":  { "in_stock": true } }
      ]
    }
  }
}
```

### Query context vs filter context

| Clause | Affects score? | Use for |
|--------|----------------|---------|
| `must` | Yes | Text that must match and should influence ranking |
| `should` | Yes (boosts) | Optional matches that improve ranking |
| `filter` | No (cached, faster) | Yes or no conditions: brand, price range, in stock |
| `must_not` | No | Exclusions |

**Rule of thumb:** Anything that is a yes or no condition belongs in `filter`. Only text relevance belongs in `must`.

### Other useful queries

| Query | Example use |
|-------|-------------|
| `match` | Analyzed full-text search |
| `match_phrase` | Words must appear together in order |
| `multi_match` | Search several fields at once |
| `fuzzy` | Typo tolerance (`headphnes` matches `headphones`) |
| `prefix` | Starts-with (use carefully, see autocomplete) |
| `range` | Price, date ranges |

---

## 8. Relevance Scoring

When several documents match, Elasticsearch sorts them by a relevance score. The default scoring method is **BM25**, which considers:

- **Term frequency:** a word that appears more often in a document scores higher (up to a point)
- **Inverse document frequency:** rare words matter more than common ones ("the" matters little, "gyroscope" matters a lot)
- **Field length:** a match in a short title counts more than the same match in a long description

### Boosting

You can tell the engine that some fields matter more:

```json
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "running shoes",
      "fields": ["name^3", "description"]
    }
  }
}
```

`name^3` means a match in the name is worth three times more than a match in the description.

---

## 9. Aggregations (Facets)

Facets are the counts on the left side of a shopping page ("Brand: Sonix (23)", "Under 2000 (40)"). Elasticsearch computes them in the same request.

```json
GET /products/_search
{
  "query": { "match": { "name": "headphones" } },
  "aggs": {
    "brands": {
      "terms": { "field": "brand" }
    },
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 2000 },
          { "from": 2000, "to": 5000 },
          { "from": 5000 }
        ]
      }
    }
  }
}
```

Facets are powerful, but they cost memory and CPU on large indexes. Use `keyword` fields for them, and keep the number of distinct values reasonable.

---

## 10. Shards and Replicas

An index is split into **primary shards**. Each shard is a complete, independent search index (a Lucene index) stored on one node.

- **Primary shards:** decided when the index is created. Changing the count later is hard, so plan it.
- **Replicas:** extra copies of each primary. They handle more read traffic and survive a node failure.

Example: 3 primary shards and 1 replica means **6 shard copies** in total.

### How a search runs (scatter and gather)

```mermaid
flowchart TB
    Client[Client] --> Coord[Coordinating node]
    Coord --> S1[Shard 1]
    Coord --> S2[Shard 2]
    Coord --> S3[Shard 3]
    S1 --> Merge[Merge top results]
    S2 --> Merge
    S3 --> Merge
    Merge --> Client
```

Every search goes to all shards (scatter), and the results are merged (gather). This is why too many tiny shards slows everything down: each shard adds overhead.

### Shard sizing

| Guideline | Why |
|-----------|-----|
| Aim for shards of roughly tens of GB | Too small wastes overhead, too big is slow to recover |
| Avoid thousands of tiny shards | Each shard uses heap memory and CPU |
| Use replicas for read capacity and safety | At least one replica in production |

---

## 11. Near Real-Time Search

Elasticsearch is **near real-time**, not instant.

1. A new document is written to an in-memory buffer and a translog (for safety).
2. Every **refresh** (default about 1 second), the buffer becomes a searchable segment.
3. Only after a refresh is the document visible to search.

```text
t = 0.0 s  document indexed
t = 0.8 s  not searchable yet
t = 1.0 s  refresh happens, now searchable
```

**Trade-off:** Shorter refresh intervals make new data visible faster but cost more resources. Bulk loads often set refresh to a longer interval and refresh once at the end.

---

## 12. Getting Data In (Indexing Pipelines)

### Never make Elasticsearch your only source of truth

Keep the primary data in PostgreSQL, MongoDB, or another database. Elasticsearch is a **copy optimized for search**.

### Sync patterns

| Pattern | How it works | Good for |
|---------|--------------|----------|
| Dual write from the app | App writes to DB, then to Elasticsearch | Simple, but can fall out of sync if the second write fails |
| Outbox plus worker | App writes to DB and an outbox table in one transaction; a worker reads the outbox and indexes | Reliable, common in production |
| CDC (Change Data Capture) | Tools like Debezium read the database log and publish changes to Kafka | Large systems, many consumers |
| Periodic full reindex | Rebuild everything on a schedule | Small data, or as a repair tool |

```mermaid
flowchart LR
    App[Product API] --> PG[(PostgreSQL<br/>source of truth)]
    PG --> CDC[CDC or outbox worker]
    CDC --> K[(Kafka)]
    K --> Idx[Indexer worker]
    Idx -->|bulk index| ES[(Elasticsearch)]
    Search[Search API] --> ES
```

### Use the Bulk API

Indexing one document per HTTP request is slow. The `_bulk` API sends thousands of documents in one request.

### Zero-downtime reindex with aliases

When the mapping must change:

1. Create `products_v2` with the new mapping
2. Fill it from the source of truth (or copy from v1)
3. Point the alias `products` to `products_v2` in one atomic step
4. Delete `products_v1`

Apps always query the alias `products`, so they never see downtime.

---

## 13. Index Lifecycle and Time-Based Indexes

Logs and events keep arriving forever. Storing them in one giant index is painful.

Use **time-based indexes** such as `logs-2026.12.10` and an alias such as `logs`.

| Phase | Storage | Typical use |
|-------|---------|-------------|
| Hot | Fast SSD, active writes | Last few days, live dashboards |
| Warm | Cheaper disks, read-mostly | Last few weeks |
| Cold | Cheapest, rarely searched | Months of history |
| Delete | Removed | After retention period |

Elasticsearch calls this **ILM** (Index Lifecycle Management). OpenSearch calls it **ISM** (Index State Management). The idea is the same.

---

## 14. Elasticsearch vs OpenSearch

| Point | Elasticsearch | OpenSearch |
|-------|---------------|------------|
| Origin | Created by Elastic | Fork of the last open-source Elasticsearch version, led by AWS and partners |
| License | Elastic License and SSPL, with AGPL added later | Apache 2.0 |
| APIs | Very similar | Very similar (most queries and mappings carry over) |
| Managed service | Elastic Cloud | Amazon OpenSearch Service |

In 2021 Elastic changed its license, and AWS and partners forked the last open-source release to create OpenSearch. For learning and interviews, the concepts are the same. Pick based on license, managed service, and team familiarity.

---

## 15. Common Use Cases

| Use case | What Elasticsearch does |
|----------|-------------------------|
| E-commerce product search | Typo tolerance, facets, relevance, synonyms |
| Site search (docs, blogs) | Full-text search with highlighting |
| Log analytics (ELK stack) | Ingest logs, search errors, dashboards |
| Application monitoring | Search traces and metrics by time range |
| Autocomplete | Prefix, edge n-gram, or completion suggester (see [Search Autocomplete](../problems/04-search-autocomplete.md)) |
| Hybrid search | Keyword matching plus vector (kNN) similarity for semantic search |

---

## 16. Operations Basics

### Node roles

- **Master-eligible nodes:** manage cluster state and elect a leader
- **Data nodes:** store shards and run searches
- **Coordinating nodes:** receive requests and merge results
- **Ingest nodes:** run pipelines that transform data before indexing

Small clusters often combine roles. Large clusters separate them.

### Memory

- JVM heap should be about **50% of RAM**, and usually no more than about **31 GB**
- The rest of RAM is used by the operating system file cache, which Lucene relies on heavily
- Watch heap pressure and garbage collection; they are the most common cause of slow clusters

### Health

Cluster health is green (all shards and replicas allocated), yellow (replicas missing), or red (primary shards missing, data unavailable for some queries).

### Monitoring

Track query latency, indexing rate, heap usage, disk watermarks, rejected thread pools, and shard count per node.

---

## 17. Pros and Cons

### Pros

- Very fast full-text search at large scale
- Relevance scoring out of the box (BM25)
- Typo tolerance, synonyms, stemming, and highlighting
- Fast facets and aggregations
- Near real-time indexing
- Horizontal scaling by adding nodes
- Rich ecosystem (Logstash, Beats, Kibana, OpenSearch Dashboards)

### Cons

- Operationally heavy: memory, shards, upgrades, and tuning need experience
- Not a primary database: weak transactions, no joins, eventual sync
- Near real-time, not instant
- Storage and RAM costs can be high for large indexes
- Dynamic mapping and shard mistakes are hard to undo
- Deep pagination is limited and expensive

---

## 18. When to Use Elasticsearch

### Use it when

- Users search free text across many fields
- You need typo tolerance, synonyms, or relevance ranking
- You need fast facets over millions of documents
- You analyze logs or events at scale
- Search is a core feature, and PostgreSQL full-text is no longer enough

### Avoid it (or keep it secondary) when

- You only need exact lookups by ID or email (use a normal database index)
- Data must be perfectly consistent the moment it is written
- The team cannot run and monitor a cluster
- The dataset is small and PostgreSQL full-text is fast enough

For the full decision, read [How to Choose a Search Engine](../decision-guides/05-how-to-choose-a-search-engine.md).

---

## 19. Common Mistakes

| Mistake | Why it hurts | Better approach |
|---------|--------------|-----------------|
| Using Elasticsearch as the only database | Weak transactions, risk of data loss | Keep the source of truth in a database |
| Dynamic mapping in production | Wrong field types, mapping explosion | Define explicit mappings |
| Thousands of tiny shards | Heap and CPU overhead | Right-size shards, use index lifecycle |
| Deep pagination with `from` and `size` | Slow, and capped at 10,000 results by default | Use `search_after` with a point in time |
| Leading wildcards (`*shoe`) | Cannot use the index efficiently | Use n-grams or edge n-grams |
| Writing directly from the app with no retry | Search drifts from the database | Outbox or CDC with retries |
| Ignoring heap pressure | Garbage collection pauses, timeouts | Monitor heap, size nodes correctly |
| Searching `keyword` fields as if they were analyzed text | Surprising misses | Use `match` on `text` fields, `term` on `keyword` |

---

## 20. Putting It All Together

```mermaid
flowchart TB
    Users[Shoppers] --> API[Search API]
    API --> ES[(Elasticsearch<br/>inverted index + facets)]
    Admin[Catalog admin] --> Core[Catalog Service]
    Core --> PG[(PostgreSQL<br/>source of truth)]
    PG --> CDC[CDC to Kafka]
    CDC --> Idx[Indexer]
    Idx --> ES
```

### System design sentence

> "Products live in PostgreSQL as the source of truth. Changes flow through CDC and Kafka to an indexer that updates an Elasticsearch index with explicit mappings. Shoppers search through the alias, get relevance-ranked results with facets, and accept a few seconds of delay for new products."

---

## 21. Quick Recap

| Concept | One-line takeaway |
|---------|-------------------|
| Inverted index | Maps each word to the documents that contain it |
| Analyzer | Turns text into searchable tokens |
| text vs keyword | Analyzed text for search, exact keywords for filters |
| Bool query | `must` for relevance, `filter` for yes or no |
| BM25 | Default relevance scoring |
| Shards and replicas | Split data for scale, copy it for safety and reads |
| Near real-time | Documents become searchable after a refresh |
| Sync pipeline | Keep a database as the source of truth |

### Remember this sentence

> **Elasticsearch is a fast, ranked search copy of your data, built on an inverted index, and it should almost never be the only place your data lives.**

---

## 22. Practice Questions

1. Why is `WHERE name LIKE '%shoes%'` slow in SQL, and how does an inverted index avoid the full scan?
2. Index `Running SHOES`. Which search terms match after analysis, and why must query-time analysis match index-time analysis?
3. When should a field be `keyword` instead of `text`? Give two examples from an online store.
4. Rewrite this idea as a bool query: "must match 'wireless headphones', price under 3000, and in stock".
5. Why does a 10,000-document search with `from: 50000` break, and what should you use instead?
6. You update a product price in PostgreSQL, but search still shows the old price for a minute. Is this a bug? How would you design around it?
7. Why do too many small shards hurt performance even if the data volume is small?

Write answers in your own words.
