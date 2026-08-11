# Daniel Lucero

### Product-minded engineer building reliable AI and data systems for fintech

I design and deliver production-oriented systems at the intersection of financial operations, AI automation, data platforms and developer experience.

My focus is turning complex business processes into products that are observable, auditable and useful to real operators, especially in payments, collections, accounting and customer risk.

Currently focused on: AI copilots for business systems · payment and document workflows · churn intelligence · data quality · secure integrations

## Selected work

### AI ERP Copilot: search, operations and business context

Designed a multi-tenant AI interface for querying and operating on ERP data through governed tools.

- Structured responses with freshness metadata, scopes and audit trails
- SQL sanitization and table allowlists for safer data access
- Semantic search over business entities and internal knowledge
- QA framework based on golden questions, data reconciliation and permission checks
- Validated knowledge retrieval at 6/6 top-1 golden questions in an initial knowledge base

Themes: AI infrastructure · enterprise search · authorization · auditability · data governance

### Predictive churn intelligence for an ISP

Built a scoring workflow to identify customers at risk of cancellation and support retention campaigns.

- Combined payment recency, payment history, suspensions, orders and contract balance
- Delivered model inference, REST API and scheduled batch scoring
- Scored 100% of 16,536 active contracts in the evaluated snapshot
- Documented ROC AUC of 0.9691 and recall of approximately 84% in the initial validation
- Designed the operating loop for monitoring, threshold calibration and retraining

Themes: risk analytics · customer lifetime value · predictive modeling · production ML

### Intelligent document extraction for purchases and payments

Designed an API-first document workflow that converts invoices and payment receipts into structured records ready for human review.

- Multimodal extraction for invoices, credit notes, transfers and deposits
- Deterministic validation for duplicates, amount matching, authorized banks and customer identity
- Human-in-the-loop states for approval, review, rejection and fraud flags
- Confidence-aware model routing to balance cost, latency and accuracy
- Benchmarks reached approximately 0.94-0.99 confidence on several critical fields

Themes: payments automation · reconciliation · fraud prevention · document AI · operational efficiency

### Data platform and ETL quality controls

Defined the pattern OLTP -> ETL -> marts -> MCP -> agent for exposing trustworthy operational data to AI products.

- Data dictionaries, lineage, freshness contracts and incremental cursors
- Reconciliation controls across customers, sales, invoices, collections, inventory and payments
- QA gates covering data definition, integrity, security, PII and agent behavior
- Initial validation executed 63 controls: 60 passed, 3 passed with observations, 0 failures
- Inventory validation included 460 movements and 2,519 lines with documented full agreement for those entities

Themes: data engineering · financial data quality · observability · reconciliation · governance

## What I bring to a fintech team

- I connect product intent with technical execution and measurable outcomes.
- I treat financial data as an auditable system of record, not just a data source.
- I design for permissions, traceability, freshness and human review from the beginning.
- I can move from architecture and contracts to validation, rollout and operational follow-up.

## Areas of interest

Payments · lending · collections · fraud and risk · financial operations · embedded finance · AI for regulated workflows · data platforms

> Most of my work is developed for private production environments. This profile focuses on the problems solved, architecture decisions, validation approach and measurable outcomes without exposing proprietary code or customer data.
