# Awesome-Financial-Record-Search

## Top Financial Record Search Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Instant Global Ledger & Invoice Search, AI Enterprise Search & Permission-Aware RAG, Hybrid Lexical + Semantic Vector Engines, OCR Financial Document Indexing & Natural-Language Text-to-SQL*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Record Search**. These search engines, enterprise AI knowledge hubs, and document indexers allow accountants, auditors, and finance teams to locate any invoice number, vendor bill, journal voucher, bank transaction, contract clause, or regulatory filing across millions of records in milliseconds—combining typo-tolerant lexical search, semantic vector embeddings, OCR table extraction, and strict role-based permission filtering.



**Examples** include Xero Global Search, Glean, Algolia, Elastic Enterprise Search, Guru, Coveo, Sinequa, Lucidworks, Hebbia, and Notion AI Search (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship enterprise AI & permission-aware search platforms (Onyx, OpenSearch, Vespa, Apache Solr), ultra-fast typo-tolerant & hybrid search engines (Meilisearch, Typesense, Tantivy, ParadeDB), vector databases & financial document RAG pipelines (Qdrant, Weaviate, Milvus, Docling, Paperless-ngx, OpenContracts), and natural-language financial SQL search (Wren AI) — ideal for FinTech search engineers, financial controllers, internal auditors, and AI architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Xero Global Search](https://xero.com)** | Instant global accounting record search built into Xero enabling finance teams to look up invoices, bills, contacts, quotes, purchase orders, and bank transactions from anywhere in the ledger. | Starts at $13/month (Early/Starter US) or £16/month (Ignite UK) | 30-day free trial (full core access, no credit card required); no permanent free tier |
| **[Glean](https://glean.com)** | AI-powered enterprise work assistant and federated search platform indexing ERP, accounting, Google Drive, Slack, Jira, and SharePoint records while strictly honoring source-system user permissions. | Est. $10–$75/user/month (annual commitment, typically 100-seat minimum) | No public free tier or self-serve free trial; custom PoC/demo via sales |
| **[Algolia](https://algolia.com)** | Ultra-fast hosted NeuralSearch API combining typo-tolerant keyword matching and semantic vector search to power sub-50ms transaction, SKU, and invoice lookup inside FinTech apps. | $0/month base (Grow pay-as-you-go; ~$0.50/1k extra searches, ~$0.40/1k extra records) | Free forever (Build): 10,000 searches/month, 50,000 records, 5,000 AI recommendations/month, 1 GB index |
| **[Elastic Enterprise Search (Elastic Cloud)](https://elastic.co)** | Cloud search and AI relevance platform built on Elasticsearch uniting hybrid BM25 + dense-vector retrieval, Workplace Search connectors, and real-time financial audit log search. | Starts at $99/month (Standard hosted tier) | 14-day free trial (up to 4 GB RAM per availability zone; 7 days on AWS Marketplace) |
| **[Guru](https://getguru.com)** | AI enterprise search, intranet, and verified knowledge base platform connecting financial SOPs, accounting policies, and SaaS app records with instant browser-extension lookup. | Custom-quoted enterprise contracts (previously $15–$25/user/month) | No permanent free tier or self-serve free trial; discovery working session via sales |
| **[Coveo](https://coveo.com)** | Enterprise AI relevance and federated search platform delivering personalized, permission-trimmed search and generative answering across complex financial, CRM, and ERP repositories. | Starts at ~$600–$1,320/month (base cloud; ~$30,000+/year for enterprise) | 14- to 30-day time-limited free trial / developer sandbox; no production free tier |
| **[Sinequa](https://sinequa.com)** | Enterprise neural search and RAG platform built for global financial institutions, combining deep NLP entity extraction with connectors across 200+ repositories and mainframes. | Custom-quoted (based on indexed document volume & deployed apps) | No free tier or self-serve free trial; personalized demo/PoC via sales |
| **[Lucidworks](https://lucidworks.com)** | Enterprise search and AI discovery platform built on Apache Solr delivering hybrid semantic-lexical search, signal-based ranking, and large-scale financial document indexing. | Custom-quoted (based on deployment type, data scale & query volume) | No free tier or self-serve free trial; personalized demo/PoC via sales |
| **[Hebbia](https://hebbia.com)** | AI-native financial research and multi-document analysis platform (Matrix) engineered for investment banks, private equity, and audit teams to query thousands of SEC filings, contracts, and data rooms simultaneously. | Custom-quoted enterprise contracts (named Core User Licenses, annual commitments) | No free tier or self-serve free trial; demo/private PoC via sales |
| **[Notion AI Search & Q&A](https://notion.so)** | Collaborative workspace search engine indexing internal financial playbooks, board memos, vendor contracts, and synced databases with natural-language Q&A. | $10/user/month (Plus, annual); $20/user/month (Business, includes full Notion AI) | Free forever: 5,000 blocks (solo) / 1,000 blocks (2+ members), 5 MB/file (512 MB total), 7-day history, 10 guests; limited AI trial responses |



## Open-Source GitHub Projects



- **[Onyx (formerly Danswer `onyx-dot-app/onyx`)](https://github.com)**  

  Flagship open-source Enterprise AI Search and RAG platform (self-hosted Glean alternative) featuring 40+ connectors (Google Drive, SharePoint, Slack, Confluence, Jira, S3, PostgreSQL), hybrid BM25 + vector search, document-level ACL permissions, and verifiable citations.



- **[Meilisearch (`meilisearch/meilisearch`)](https://github.com)**  

  Blazing-fast, developer-friendly open-source search engine written in Rust (Algolia alternative) delivering sub-50ms typo-tolerant search, faceted filtering (by date, vendor, currency, status), and hybrid semantic search over millions of invoices and transactions.



- **[Typesense (`typesense/typesense`)](https://github.com)**  

  High-speed, in-memory open-source search engine written in C++ offering instant typo-tolerant lookup, dynamic range filtering, vector search, and high-availability Raft clustering for FinTech applications.



- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com)**  

  Apache 2.0-licensed distributed search and analytics engine supporting petabyte-scale financial transaction indexing, k-NN vector search, hybrid neural pipelines, and fine-grained document/field-level security.



- **[Vespa (`vespa-engine/vespa`)](https://github.com)**  

  Industrial-strength open-source big-data serving engine uniting lexical BM25, multi-vector ColBERT/dense embeddings, tensor ranking, and real-time structured filtering across billions of financial records.



- **[Apache Solr (`apache/solr`)](https://github.com)**  

  Battle-tested open-source enterprise search platform built on Apache Lucene powering complex faceted queries, highlighting, dense vector search, and distributed indexing across financial archives.



- **[ParadeDB (`paradedb/paradedb`) & pgvector (`pgvector/pgvector`)](https://github.com)**  

  Open-source PostgreSQL extensions bringing Elastic-grade BM25 full-text search (via Tantivy) and HNSW semantic vector search directly inside relational PostgreSQL accounting and ledger tables with zero ETL sync lag.



- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  

  Self-hosted open-source financial document archive combining automated email/scanner intake, Tesseract OCR, ML auto-tagging by vendor/document type, Archive Serial Numbers (ASN), and instant full-text search.



- **[Docling (IBM Research `docling-project/docling`)](https://github.com)**  

  State-of-the-art open-source AI document parser extracting structured line-item tables, tax totals, and layout hierarchies from PDF invoices, bank statements, and financial filings into searchable JSON/Markdown.



- **[OpenContracts (`JSv4/OpenContracts`)](https://github.com)**  

  Open-source enterprise financial and legal document analytics platform (Hebbia Matrix alternative) combining layout-aware PDF parsing, vector search, and structured multi-document table extraction.



- **[Qdrant (`qdrant/qdrant`) & Weaviate (`weaviate/weaviate`)](https://github.com)**  

  High-performance open-source vector search engines written in Rust and Go featuring payload filtering, hybrid sparse+dense vectors, and multi-tenant isolation for semantic financial record retrieval.



- **[Tantivy (`quickwit-oss/tantivy`) & Quickwit (`quickwit-oss/quickwit`)](https://github.com)**  

  Rust-built Lucene-inspired full-text search library and cloud-native search engine querying immutable financial audit logs and transaction archives directly on S3/MinIO object storage.



- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  

  Open-source Generative BI (GenBI) and natural-language search engine centered on a semantic Modeling Definition Language (MDL) allowing finance teams to query ERP and ledger tables in plain English.



- **[Khoj (`khoj-ai/khoj`) & SurfSense (`MODSetter/SurfSense`)](https://github.com)**  

  Self-hostable open-source AI personal/team search assistants indexing local PDFs, spreadsheets, Notion/Obsidian notes, and emails for instant semantic financial Q&A.



- **[Outline (`outline/outline`) & BookStack (`BookStackApp/BookStack`)](https://github.com)**  

  Fast, collaborative open-source enterprise knowledge bases (Guru/Notion alternatives) featuring instant full-text search across accounting SOPs, tax guides, and corporate policies with SSO.



- **[ERPNext (`frappe/erpnext` - Global Awesome Bar & Ledger Search)](https://github.com)**  

  Comprehensive open-source ERP featuring an instant command-bar global search (`Ctrl+G`) across invoices, journal entries, suppliers, customers, items, and financial reports.



- **[fava (`beancount/fava`) & hledger-web (`simonmichael/hledger`)](https://github.com)**  

  Fast, auditable open-source Plain Text Accounting web interfaces enabling instant regex, payee, account, tag, and date-range filtering across decades of double-entry transactions.



- **[Haystack (`deepset-ai/haystack`) & LlamaIndex (`run-llama/llama_index`)](https://github.com)**  

  Industry-standard open-source AI orchestration frameworks for building custom hybrid retrieval pipelines, reranking (`BGE-Reranker`), and cited financial Q&A over SEC filings and contracts.



- **[n8n (`n8n-io/n8n`)](https://github.com)**
