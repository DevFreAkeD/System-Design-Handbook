# How to Choose a Search Engine

> **Who is this for?** Anyone preparing for system design interviews who gets asked: *"How will search work here? Why Elasticsearch instead of PostgreSQL? When do you even need a separate search engine?"*
>
> **What you will learn:** Why normal databases struggle with full-text search, how inverted indexes work, when PostgreSQL full-text search is enough vs when to add Elasticsearch / OpenSearch / Algolia / Meilisearch / Vector search, how to sync data safely, interview templates, and examples.
>
> **Related:** [Databases (SQL vs NoSQL)](../fundamentals/03-databases-sql-vs-nosql.md) · [PostgreSQL](../technologies/02-postgresql.md) · [Kafka](../technologies/04-kafka.md) · [Search Autocomplete](../problems/04-search-autocomplete.md) · [How to Choose a Database](./01-how-to-choose-a-database.md)

---

## Table of Contents

1. [The Interview Question Behind Every Search Choice](#1-the-interview-question-behind-every-search-choice)
2. [Clarify Requirements First](#2-clarify-requirements-first)
3. [Why Normal Databases Struggle With Search](#3-why-normal-databases-struggle-with-search)
4. [How a Search Engine Works (Inverted Index in 1 Minute)](#4-how-a-search-engine-works-inverted-index-in-1-minute)
5. [The Search Options Map](#5-the-search-options-map)
6. [The Decision Checklist](#6-the-decision-checklist)
7. [Decision Flow](#7-decision-flow)
8. [PostgreSQL Full-Text vs Elasticsearch vs Managed Search](#8-postgresql-full-text-vs-elasticsearch-vs-managed-search)
9. [Where Vector / Semantic Search Fits](#9-where-vector--semantic-search-fits)
10. [How to Keep Search in Sync With Your Primary DB](#10-how-to-keep-search-in-sync-with-your-primary-db)
11. [Interview Answer Template](#11-interview-answer-template)
12. [Example 1: Small SaaS Admin Search](#12-example-1-small-saas-admin-search)
13. [Example 2: Ecommerce Product Search (Filters + Typos + Ranking)](#13-example-2-ecommerce-product-search-filters--typos--ranking)
14. [Example 3: Log Search & Observability](#14-example-3-log-search--observability)
15. [Anti-Patterns Interviewers Catch](#15-anti-patterns-interviewers-catch)
16. [One-Page Cheat Sheet](#16-one-page-cheat-sheet)
17. [Practice Questions](#17-practice-questions)
18. [Quick Recap](#18-quick-recap)

---

## 1. The Interview Question Behind Every Search Choice

Many beginners add Elasticsearch to every system design diagram automatically. Interviewers notice that right away. They want to hear:

> Do you actually **need** a dedicated search engine, or is your primary database enough? And if you add one, how do you keep it in sync?

Bad answer:

> "We need search, so I'll add Elasticsearch."

Good answer:

> "For a small admin table with exact ID or email lookups, PostgreSQL indexes or built-in full-text search are enough without adding sync complexity. For an ecommerce catalog needing typo tolerance, faceted filters, synonyms, and relevance ranking at high QPS, I will add Elasticsearch/OpenSearch synced asynchronously from PostgreSQL via Kafka/CDC."

Same interview. Much stronger signal.

```mermaid
flowchart LR
    Q[How to do search?] --> A[Exact match or full-text?]
    A --> B[Scale + typos + ranking?]
    B --> C[DB search vs Search Engine]
    C --> D[Plan sync from primary DB]
```

---

## 2. Clarify Requirements First

Before naming a search engine, ask:

1. **What kind of search?**
   - Exact lookup (`order_id`, `email`)?
   - Prefix / typeahead (`"ni"` -> `"nike"`)?
   - Full-text + typo tolerance (`"runing shos"` -> `"running shoes"`)?
   - Multi-filter facets (brand + price range + rating + color)?
   - Semantic / meaning search (`"gift for coffee lover"`)?
2. **Dataset size and QPS?** (10k rows vs 100M products)
3. **Freshness needed?** (Instant, or 1 to 5 seconds lag is fine?)
4. **Custom relevance ranking?** (Boost popular, in-stock, or nearby items?)
5. **Ops budget?** (Small team wanting managed SaaS vs infra team running clusters?)

---

## 3. Why Normal Databases Struggle With Search

Suppose a user searches `"running shoes"` in a SQL table of 10 million products.

```sql
SELECT * FROM products WHERE description LIKE '%running shoes%';
```

Why this hurts:

| Problem | What happens |
|---------|--------------|
| Leading wildcard `%...%` | Normal B-tree index cannot jump to the word; full table scan! |
| Typos (`"runing shos"`) | Returns 0 results |
| Word order (`"shoes running"`) | Returns 0 results |
| Word forms (`"run"` vs `"running"`) | Does not match cleanly |
| Relevance score | Cannot easily rank best match first |
| Faceted counts | Counting brand/color/size buckets across millions of rows is slow |

Normal databases are built for **structured lookups and transactions**. Search engines are built for **finding and ranking text fast**.

---

## 4. How a Search Engine Works (Inverted Index in 1 Minute)

Think of the **index at the back of a textbook**.

Instead of scanning every page to find the word "Caching", you look up "Caching" in the back and see: `pages 14, 42, 88`.

That is an **inverted index**.

```text
Documents:
  Doc 1: "Nike running shoes"
  Doc 2: "Adidas running jacket"
  Doc 3: "Nike basketball shoes"

Inverted Index:
  "nike"       -> [Doc 1, Doc 3]
  "running"    -> [Doc 1, Doc 2]
  "shoes"      -> [Doc 1, Doc 3]
  "adidas"     -> [Doc 2]
  "jacket"     -> [Doc 2]
  "basketball" -> [Doc 3]
```

```mermaid
flowchart LR
    Q[Query: nike shoes] --> T[Tokenize + lowercase]
    T --> I[Look up inverted index]
    I --> M[Intersect: Doc 1, Doc 3]
    M --> R[Rank by relevance score]
```

Search engines also apply text analysis:

- **Lowercasing:** `"Nike"` -> `"nike"`
- **Stemming:** `"running"` -> `"run"`
- **Stop words:** ignore `"the"`, `"is"`, `"a"`
- **Synonyms:** `"sneakers"` <-> `"shoes"`
- **Fuzzy matching:** tolerate 1 to 2 character typos

---

## 5. The Search Options Map

| Option | Best for | Pros | Cons |
|--------|----------|------|------|
| **SQL indexes / Postgres Full-Text (`tsvector`)** | Small to medium apps, simple search | Zero extra infra, always in sync with DB | Weaker typos, facets, custom ranking at huge scale |
| **Elasticsearch / OpenSearch** | Large-scale full-text search, facets, logs, complex ranking | Industry standard, scalable, rich queries | Heavy ops, RAM hungry, needs async sync |
| **Meilisearch / Typesense** | Fast product/site search with great typo tolerance | Easy setup, instant-feel UX, lighter than ES | Less suited for massive log analytics or ultra-complex clusters |
| **Algolia** | Managed consumer search (ecommerce, docs) | Fastest time to market, great UI/ranking tools | Paid SaaS cost grows with records/searches |
| **Trie + Redis** | Prefix autocomplete / typeahead | Ultra-low latency for keystrokes | Only prefix matching, not full-text search |
| **Vector DB / Hybrid (pgvector, Pinecone, ES vector)** | Meaning-based / AI / semantic search | Understands intent, not just exact words | Needs embeddings pipeline; often combined with keyword search |

---

## 6. The Decision Checklist

| Need | Lean toward |
|------|-------------|
| Exact lookup by ID, email, status? | **Primary DB index** (no search engine!) |
| Small dataset (<1M rows), basic keyword search, small team? | **PostgreSQL Full-Text Search** |
| High-scale product/content search with facets, synonyms, custom ranking? | **Elasticsearch / OpenSearch** |
| Fast developer-friendly site/app search with typo tolerance? | **Typesense / Meilisearch / Algolia** |
| Massive log / trace search across servers? | **OpenSearch / Elasticsearch** (or Loki/ClickHouse depending on workload) |
| Keystroke prefix autocomplete only? | **Trie / Redis** (see [Search Autocomplete](../problems/04-search-autocomplete.md)) |
| Search by meaning ("warm waterproof winter gear")? | **Hybrid search** (Keyword + Vector) |

---

## 7. Decision Flow

```mermaid
flowchart TD
    Start[Need search?] --> Q1{Only exact match or simple filters<br/>on structured columns?}
    Q1 -->|Yes| DBIdx[Primary DB B-tree Index<br/>No search engine needed]
    Q1 -->|No| Q2{Small/medium app and basic<br/>keyword search is enough?}

    Q2 -->|Yes| PGFTS[PostgreSQL Full-Text Search]
    Q2 -->|No| Q3{Need prefix typeahead only?}

    Q3 -->|Yes| Trie[Trie + Redis Cache]
    Q3 -->|No| Q4{Want low ops / fast typo-tolerant<br/>product search?}

    Q4 -->|Yes, managed SaaS ok| Algolia[Algolia]
    Q4 -->|Yes, self-host light| Typesense[Meilisearch / Typesense]
    Q4 -->|No, huge scale / complex facets / logs| ES[Elasticsearch / OpenSearch]
```

---

## 8. PostgreSQL Full-Text vs Elasticsearch vs Managed Search

| Point | PostgreSQL Full-Text | Elasticsearch / OpenSearch | Typesense / Meilisearch / Algolia |
|-------|----------------------|----------------------------|-----------------------------------|
| Extra infrastructure | None | Separate distributed cluster | Lighter server or managed SaaS |
| Data sync needed? | No (same DB!) | Yes (eventual consistency) | Yes (eventual consistency) |
| Typo tolerance | Basic (needs extensions like `pg_trgm`) | Strong | Built-in and tuned out of the box |
| Faceted counts at scale | Struggles on millions of rows | Built for it | Great for catalog scale |
| Custom relevance tuning | Limited | Very powerful | Good and developer-friendly |
| Operational effort | Low | High | Low to medium |
| Can be source of truth? | **Yes** | **No** (derived index) | **No** (derived index) |

### Crucial rule

> **Never treat a search engine as your primary database (source of truth).**

Always store the true data in PostgreSQL / MongoDB / etc., and treat the search engine as a **rebuildable index**.

---

## 9. Where Vector / Semantic Search Fits

Keyword search fails when users use different words than the product title.

Example:

- Product title: `"Insulated Gore-Tex Parka"`
- User searches: `"warm rain coat for snow"`

Keyword match may miss it. **Vector search** converts text into embeddings (arrays of numbers capturing meaning) and finds nearby vectors.

### Best practice today: Hybrid Search

| Method | Good at | Weak at |
|--------|---------|---------|
| Keyword (BM25 / inverted index) | Exact model numbers (`"iPhone 16 Pro"`), SKUs, brands | Meaning and phrasing differences |
| Vector (semantic) | Intent, concepts, paraphrases | Exact IDs, model codes, strict filters |
| **Hybrid (Keyword + Vector)** | Best of both | Slightly more pipeline work |

Many engines (PostgreSQL with `pgvector`, Elasticsearch, OpenSearch, Typesense) support hybrid search so you do not always need a separate vector database.

---

## 10. How to Keep Search in Sync With Your Primary DB

This is the follow-up question interviewers almost always ask:

> *"If a seller updates a product price in PostgreSQL, how does Elasticsearch get updated?"*

### Bad way: Dual write directly from the API

```text
API writes to Postgres -> then API writes to Elasticsearch
```

**Why it breaks:** If Postgres succeeds and Elasticsearch fails (or app crashes between them), they stay out of sync forever.

### Better way: Async sync via CDC / Outbox + Kafka

```mermaid
flowchart LR
    API[Product API] --> DB[(Primary DB<br/>PostgreSQL)]
    DB -->|CDC / Outbox| Bus[(Kafka / Queue)]
    Bus --> Indexer[Search Indexer Worker]
    Indexer --> ES[(Elasticsearch / Search Engine)]
```

1. API writes to **Primary DB** (source of truth).
2. A change event (`PRODUCT_UPDATED`) is emitted via **CDC (like Debezium)** or an **Outbox table**.
3. An **Indexer worker** consumes events in batches and updates the search engine.
4. Search index catches up in 1 to 5 seconds (**eventual consistency**).
5. You can also run a **full re-index job** from the primary DB whenever mappings change.

---

## 11. Interview Answer Template

Use this structure:

1. **Classify the search need** (exact lookup vs basic full-text vs rich ranked/faceted search)
2. **Choose the simplest tool that fits** (start with Postgres FTS if small; Elasticsearch/OpenSearch or Typesense/Algolia if search is core)
3. **Clarify source of truth** (Primary DB owns truth; search engine is a derived index)
4. **Explain the sync pipeline** (CDC/Outbox -> Kafka/Queue -> Indexer worker)
5. **State freshness trade-off** (1 to 5 seconds lag is fine; checkout still reads Primary DB)

### Template fill-in

> "Search here requires **[typo tolerance / faceted filters / relevance ranking]** across **[scale]**, where SQL `LIKE` queries will not scale. So I will keep **[PostgreSQL]** as the source of truth and add **[Elasticsearch / OpenSearch]** as a dedicated search index. Updates flow asynchronously via **[CDC / Kafka -> Indexer worker]**, accepting a few seconds of eventual consistency in search results."

---

## 12. Example 1: Small SaaS Admin Search

### Need

- 200,000 customer records
- Support team searches by email, name, or invoice ID
- Small 3-person engineering team

### Choice

**PostgreSQL indexes + `tsvector` / `pg_trgm`** (no separate search engine)

### Why

- Zero sync bugs
- Zero extra cluster to operate
- Fast enough for 200k rows
- Add Elasticsearch later only if scale or ranking demands it

---

## 13. Example 2: Ecommerce Product Search (Filters + Typos + Ranking)

### Need

- 50 million products
- Typo tolerance (`"iphne 16"`)
- Faceted filters (brand, price range, rating, delivery speed)
- Ranking by relevance + popularity + in-stock boost

### Choice

**PostgreSQL (source of truth) + Elasticsearch / OpenSearch (search) + Kafka CDC sync**

```mermaid
flowchart TB
    Buyer[Buyer searches] --> SearchAPI[Search Service]
    SearchAPI --> ES[(Elasticsearch<br/>inverted index + facets)]
    Seller[Seller updates product] --> CatalogAPI[Catalog Service]
    CatalogAPI --> PG[(PostgreSQL<br/>source of truth)]
    PG -->|CDC| Kafka[(Kafka)]
    Kafka --> Worker[Indexer Worker]
    Worker --> ES
```

### Key note

Search can be 2 seconds behind on stock count. When the buyer clicks **Buy Now**, checkout verifies stock against **PostgreSQL**.

---

## 14. Example 3: Log Search & Observability

### Need

- Billions of log lines per day across microservices
- Engineers search error messages by service, time range, and trace ID

### Choice

**OpenSearch / Elasticsearch** (with time-based index rollover and retention) or specialized log stores (Loki / ClickHouse)

### Why

- Built for append-heavy time-partitioned text data
- Old indices (older than 30 days) can be dropped cheaply instead of running slow `DELETE` queries

---

## 15. Anti-Patterns Interviewers Catch

| Anti-pattern | Why it hurts | Better choice |
|--------------|--------------|---------------|
| Using `LIKE '%word%'` on a big SQL table | Full table scans melt the DB | Postgres FTS or dedicated search engine |
| Using Elasticsearch as the only primary database | Risk of data loss / hard transactional integrity | Keep SQL/NoSQL as source of truth |
| Dual-writing DB + Search from the API request | Silent drift when one write fails | Outbox / CDC -> Queue -> Indexer |
| Adding Elasticsearch for exact ID/email lookups | Huge ops cost for nothing | Normal DB B-tree index |
| Indexing one document per request at high write rate | Overloads search cluster | Batch/bulk index in workers |
| Using vector search alone for SKU / exact model codes | Misses exact identifiers | Use keyword or hybrid search |
| No re-index plan | Schema/analyzer changes break search | Always keep a batch re-indexer from primary DB |

---

## 16. One-Page Cheat Sheet

```text
Exact ID / email / status lookup        -> Primary DB B-tree index
Small app, simple keyword search        -> PostgreSQL Full-Text Search
Prefix typeahead only                   -> Trie + Redis
Fast typo-tolerant product/docs search  -> Algolia / Typesense / Meilisearch
Huge scale, facets, custom rank, logs   -> Elasticsearch / OpenSearch
Meaning / intent search                 -> Hybrid (Keyword + Vector)
```

```mermaid
flowchart LR
    Exact[Exact lookup] --> BTree[DB Index]
    Small[Small text search] --> PG[Postgres FTS]
    Rich[Rich facets + scale] --> ES[Elasticsearch / OpenSearch]
    SaaS[Low-ops product search] --> Managed[Algolia / Typesense]
```

---

## 17. Practice Questions

1. Why does `WHERE name LIKE '%shoe%'` perform poorly on a 10M-row SQL table?
2. Explain an inverted index using a textbook analogy.
3. Why should Elasticsearch rarely be your only source-of-truth database?
4. What goes wrong if your API writes to PostgreSQL and then directly writes to Elasticsearch in the same request?
5. How does a CDC + Kafka + Indexer pipeline fix the sync problem?
6. When is PostgreSQL Full-Text Search a *better* choice than Elasticsearch?
7. Why do modern ecommerce search systems often combine keyword search with vector search (hybrid)?

Write answers in your own words.

---

## 18. Quick Recap

| Idea | Takeaway |
|------|----------|
| Inverted index | Maps words to documents for fast text lookup |
| Start simple | DB indexes and Postgres FTS cover many small/medium apps |
| Dedicated search | Add ES/OpenSearch or Typesense/Algolia for typos, facets, ranking, and scale |
| Derived index | Primary DB is source of truth; search is synced asynchronously |
| Hybrid search | Combine keyword + vector when meaning and exact terms both matter |

### Remember this sentence

> **Use your primary database for exact lookups and small text search; add a dedicated search engine synced asynchronously from the primary DB when typos, facets, ranking, or search scale become core requirements.**
