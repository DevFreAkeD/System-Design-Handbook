# System Design Handbook - Your Ultimate Resource for Learning and Mastering System Design.

A curated learning resource for practicing and mastering **system design**, from fundamentals to real-world architectures.

## Goal

A comprehensive, structured handbook for learning and mastering system design, covering core concepts, technology deep dives, architectural trade-offs, decision-making guides, and real-world system design case studies.
Learn how to design scalable, reliable, and efficient systems by understanding not just how things work, but why architectural decisions are made.

## How to Use This Repo

1. Start with **Fundamentals** to learn core concepts.
2. Go deeper into **Technologies** (Redis, Databases, Kafka, etc.) when you need tool-level detail.
3. Use **Decision Guides** when choosing between tools in interviews.
4. Apply the concepts to the **Case Studies**.
5. Capture your own learnings and document the assumptions behind each decision.

## Learning Path

### 1. Fundamentals

| Topic |
|-------|
| [Scalability & Load Balancing](fundamentals/01-scalability-and-load-balancing.md) |
| [Caching](fundamentals/02-caching.md) |
| [Databases (SQL vs NoSQL)](fundamentals/03-databases-sql-vs-nosql.md) |
| [CAP Theorem & Consistency](fundamentals/04-cap-theorem-and-consistency.md) |
| [Message Queues](fundamentals/05-message-queues.md) |
| [CDN & Content Delivery](fundamentals/06-cdn-and-content-delivery.md) |
| [Sharding & Partitioning](fundamentals/07-sharding-and-partitioning.md) |
| [Availability & Fault Tolerance](fundamentals/08-availability-and-fault-tolerance.md) |
| [API Gateway & Rate Limiting](fundamentals/09-api-gateway-and-rate-limiting.md) |

### 2. Technologies

| Technology |
|------------|
| [Redis](technologies/01-redis.md) |
| [PostgreSQL](technologies/02-postgresql.md) |
| [MongoDB](technologies/03-mongodb.md) |
| [Apache Kafka](technologies/04-kafka.md) |
| [RabbitMQ](technologies/05-rabbitmq.md) |

### 3. Decision Guides

| Guide |
|-------|
| [How to Choose a Database](decision-guides/01-how-to-choose-a-database.md) |
| [How to Choose Messaging (RabbitMQ / Kafka / related)](decision-guides/02-how-to-choose-messaging.md) |

### 4. Case Studies

| Case Study |
|------------|
| [GTA VI Distribution & Preload Platform](case%20study/01-gta-vi-distribution.md) |

## Folder Structure

```text
Learn-System-Design/
├── README.md
├── fundamentals/          # Core concept notes
├── technologies/          # Deep dives into tools
├── decision-guides/       # Frameworks for choosing between tools
└── case study/            # End-to-end system design case studies
```

## Contributing Notes

- Keep write-ups focused on **why** a decision was made, not only what was built.
- Prefer diagrams for data flow and component interactions.
- Call out assumptions, bottlenecks, and failure modes explicitly.
- Use Mermaid diagrams when practical so the visuals remain editable.

## Support & Contribute

If you find this resource useful, please **star** the repo.

Have a system design problem to suggest or want to contribute? Open an [issue](https://github.com/DevFreAkeD/Learn-System-Design/issues). Feedback and contributions are welcome.

Happy designing.
