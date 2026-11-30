# MongoDB labs and Signal Desk

This repository collects Om Solanki’s 18 MongoDB experiments and the report for Signal Desk, a separate application that uses MongoDB. The labs move from modelling documents and running queries to replication, sharding and vector search. Each chapter has a README that explains the exercise and points to the available implementation or evidence.

**[Browse all 18 experiments](experiments/README.md)** · [Read the consolidated lab report](reports/MongoDB_Lab_Experiments_01_to_18.pdf) · [Find the Signal Desk source](mini-project/SOURCE.md)

## Choose a starting point

| If you want to… | Open |
| --- | --- |
| See how documents are queried and joined | [Query APIs and bulk operations](experiments/Chapter_04/) and [aggregation pipelines](experiments/Chapter_05/) |
| Explore how a database handles failures and scale | [Replica sets and failover](experiments/Chapter_08/) and [sharding](experiments/Chapter_11/) |
| Follow the retrieval experiment | [Vector search and RAG foundations](experiments/Chapter_17/) |
| Review the mini-project | [Signal Desk report](reports/Signal_Desk_Mini_Project_Report.pdf), [application repository](https://github.com/SOLANKYYY/signal-desk) and [live sign-in page](https://signal-desk-xi-seven.vercel.app/) |

## Experiment index

| Chapter | Topic |
|---|---|
| [01](experiments/Chapter_01/) | NoSQL Database Models and Application Mapping |
| [02](experiments/Chapter_02/) | Environment Setup and CRUD Operations |
| [03](experiments/Chapter_03/) | Document Modelling, Validation and Large Objects |
| [04](experiments/Chapter_04/) | Query APIs, Updates and Bulk Operations |
| [05](experiments/Chapter_05/) | Aggregation Pipelines and Collection Joins |
| [06](experiments/Chapter_06/) | Indexing Strategies and Performance Tuning |
| [07](experiments/Chapter_07/) | Working Sets, Cache Behaviour and Schema Redesign |
| [08](experiments/Chapter_08/) | Replica Sets and Automatic Failover |
| [09](experiments/Chapter_09/) | Consistency, Write Concern and Network Partitions |
| [10](experiments/Chapter_10/) | Transactions, Concurrency and Durability |
| [11](experiments/Chapter_11/) | Sharding and Horizontal Scalability |
| [12](experiments/Chapter_12/) | Database Security and the CIA Triad |
| [13](experiments/Chapter_13/) | Container Orchestration and Persistent MongoDB Deployment |
| [14](experiments/Chapter_14/) | Monitoring, Backup and Restore |
| [15](experiments/Chapter_15/) | Secure Multi-Tenant Application APIs |
| [16](experiments/Chapter_16/) | Polyglot Persistence and a Hybrid Query Service |
| [17](experiments/Chapter_17/) | Vector Search and RAG Foundations |
| [18](experiments/Chapter_18/) | Comparative Threat-Intelligence Capstone |

## Run an exercise

Open the selected chapter and follow its README. Dependencies, datasets and startup commands vary by experiment. For chapters that use containers, the [Docker Hub index](DOCKER_HUB_LINKS.md) records the image links and the publication evidence available for each one. Chapter 17 documents its model download separately.

The [file manifest](FILE_MANIFEST.json) records file origins and checksums. The [submission notes](SUBMISSION_NOTES.md) explain how the material was assembled and where evidence is incomplete. Chapters 11 and 12 also retain their original submission directories to preserve earlier links.

## Reports

The [lab report](reports/MongoDB_Lab_Experiments_01_to_18.pdf) gives each experiment a page with its objective, procedure and result, followed by a Docker index. The [Signal Desk report](reports/Signal_Desk_Mini_Project_Report.pdf) covers the chat application and its MongoDB integration. They are separate PDFs for printing. Application development and deployment instructions are in the [Signal Desk repository](https://github.com/SOLANKYYY/signal-desk).
