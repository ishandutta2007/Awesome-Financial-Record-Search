<p align="center">
  <img src="assets/banner.svg" alt="Awesome Financial Record Search - Curated FinTech Search, Enterprise RAG, Vector Engines, and Text-to-SQL Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Record-Search/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Financial-Record-Search?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Record-Search/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Record-Search/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Financial-Record-Search?style=flat-square&color=blue" alt="Last Commit"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔍 Awesome Financial Record Search

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects for Financial Record Search, Enterprise AI RAG, Hybrid Vector Engines, OCR Document Indexing, and Natural-Language Text-to-SQL**

*Last updated: December 2026*

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Record Search**. These search engines, enterprise AI knowledge hubs, and document indexers allow accountants, auditors, and finance teams to locate any invoice number, vendor bill, journal voucher, bank transaction, contract clause, or regulatory filing across millions of records in milliseconds—combining typo-tolerant lexical search, semantic vector embeddings, OCR table extraction, and strict role-based permission filtering.

**Open-source emphasis**: This list highlights major active projects for self-hosting, flagship enterprise AI & permission-aware search platforms (Onyx, OpenSearch, Vespa, Apache Solr), ultra-fast typo-tolerant & hybrid search engines (Meilisearch, Typesense, Tantivy, ParadeDB), vector databases & financial document RAG pipelines (RAGFlow, Docling, Milvus, Qdrant, Chroma, Weaviate, Paperless-ngx, OpenContracts), and natural-language financial SQL search (Wren AI) — ideal for FinTech search engineers, financial controllers, internal auditors, and AI architects.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 🌐 Sector Overview & Market Dynamics

The global enterprise search market is valued at approximately **$6 billion to $7.5 billion** and is projected to scale toward **$11 billion to $15 billion** over the next decade, with the Banking, Financial Services, and Insurance (BFSI) vertical representing the largest demand driver (~22%–26% of total market share) due to strict regulatory recordkeeping mandates (e.g., SEC Rule 17a-4, MiFID II) and massive unstructured financial data volumes.

The sector is **moderately concentrated** at the foundational infrastructure layer—where hyperscalers (Microsoft, Google Cloud, AWS) and large public platforms dominate—while remaining **fragmented** across specialized AI search, compliance-first e-discovery, and vertical FinTech RAG vendors competing on accuracy, latency, and permission-aware retrieval.

---

## ☁️ SaaS/Hosted Platforms

*Sorted by Company Size (Valuation / Annual Revenue, descending).*

| Product | Description | Company Size (Valuation / Revenue) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Notion AI Search & Q&A](https://notion.so)** | Collaborative workspace search engine indexing internal financial playbooks, board memos, vendor contracts, and synced databases with natural-language Q&A. | $11B valuation (~$600M–$865M ARR) | $10/user/month (Plus, annual); $20/user/month (Business, includes full Notion AI) | Free forever: 5,000 blocks (solo) / 1,000 blocks (2+ members), 5 MB/file (512 MB total), 7-day history, 10 guests; limited AI trial responses |
| **[Xero Global Search](https://xero.com)** | Instant global accounting record search built into Xero enabling finance teams to look up invoices, bills, contacts, quotes, purchase orders, and bank transactions from anywhere in the ledger. | ~$9.5B market cap (~$1.6B–$1.9B annual revenue) | Starts at $13/month (Early/Starter US) or £16/month (Ignite UK) | 30-day free trial (full core access, no credit card required); no permanent free tier |
| **[Glean](https://glean.com)** | AI-powered enterprise work assistant and federated search platform indexing ERP, accounting, Google Drive, Slack, Jira, and SharePoint records while strictly honoring source-system user permissions. | $7.2B valuation (~$300M–$385M ARR) | Est. $10–$75/user/month (annual commitment, typically 100-seat minimum) | No public free tier or self-serve free trial; custom PoC/demo via sales |
| **[Elastic Enterprise Search (Elastic Cloud)](https://elastic.co)** | Cloud search and AI relevance platform built on Elasticsearch uniting hybrid BM25 + dense-vector retrieval, Workplace Search connectors, and real-time financial audit log search. | ~$1.7B–$1.87B annual revenue (NYSE: ESTC) | Starts at $99/month (Standard hosted tier) | 14-day free trial (up to 4 GB RAM per availability zone; 7 days on AWS Marketplace) |
| **[Algolia](https://algolia.com)** | Ultra-fast hosted NeuralSearch API combining typo-tolerant keyword matching and semantic vector search to power sub-50ms transaction, SKU, and invoice lookup inside FinTech apps. | $2.25B valuation (~$230M–$250M ARR) | $0/month base (Grow pay-as-you-go; ~$0.50/1k extra searches, ~$0.40/1k extra records) | Free forever (Build): 10,000 searches/month, 50,000 records, 5,000 AI recommendations/month, 1 GB index |
| **[Hebbia](https://hebbia.com)** | AI-native financial research and multi-document analysis platform (Matrix) engineered for investment banks, private equity, and audit teams to query thousands of SEC filings, contracts, and data rooms simultaneously. | $700M valuation (~$30M–$50M ARR) | Custom-quoted enterprise contracts (named Core User Licenses, annual commitments) | No free tier or self-serve free trial; demo/private PoC via sales |
| **[Lucidworks](https://lucidworks.com)** | Enterprise search and AI discovery platform built on Apache Solr delivering hybrid semantic-lexical search, signal-based ranking, and large-scale financial document indexing. | ~$270M valuation (~$41M–$47M annual revenue) | Custom-quoted (based on deployment type, data scale & query volume) | No free tier or self-serve free trial; personalized demo/PoC via sales |
| **[Guru](https://getguru.com)** | AI enterprise search, intranet, and verified knowledge base platform connecting financial SOPs, accounting policies, and SaaS app records with instant browser-extension lookup. | ~$150M+ est. valuation (private) | Custom-quoted enterprise contracts (previously $15–$25/user/month) | No permanent free tier or self-serve free trial; discovery working session via sales |
| **[Coveo](https://coveo.com)** | Enterprise AI relevance and federated search platform delivering personalized, permission-trimmed search and generative answering across complex financial, CRM, and ERP repositories. | ~$130M+ annual revenue (TSX: CVO) | Starts at ~$600–$1,320/month (base cloud; ~$30,000+/year for enterprise) | 14- to 30-day time-limited free trial / developer sandbox; no production free tier |
| **[Sinequa](https://sinequa.com)** | Enterprise neural search and RAG platform built for global financial institutions, combining deep NLP entity extraction with connectors across 200+ repositories and mainframes. | ~$17M–$33M est. annual revenue (acquired by ChapsVision) | Custom-quoted (based on indexed document volume & deployed apps) | No free tier or self-serve free trial; personalized demo/PoC via sales |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** <a href="https://github.com/n8n-io/n8n/stargazers"><img src="https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fair-code workflow automation platform enabling finance teams to connect ERPs, email invoices, OCR parsers, and vector databases into automated financial indexing pipelines.

- **[RAGFlow (`infiniflow/ragflow`)](https://github.com/infiniflow/ragflow)** <a href="https://github.com/infiniflow/ragflow/stargazers"><img src="https://img.shields.io/github/stars/infiniflow/ragflow?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source RAG engine based on deep document understanding, excelling at layout-aware parsing of complex financial PDFs, multi-column tables, and scanned statements with grounded citations.

- **[Docling (`docling-project/docling`)](https://github.com/docling-project/docling)** <a href="https://github.com/docling-project/docling/stargazers"><img src="https://img.shields.io/github/stars/docling-project/docling?style=social&color=white" alt="GitHub_Stars"/></a>  
  State-of-the-art open-source AI document parser from IBM Research extracting structured line-item tables, tax totals, and layout hierarchies from PDF invoices, bank statements, and financial filings into searchable JSON/Markdown.

- **[Meilisearch (`meilisearch/meilisearch`)](https://github.com/meilisearch/meilisearch)** <a href="https://github.com/meilisearch/meilisearch/stargazers"><img src="https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white" alt="GitHub_Stars"/></a>  
  Blazing-fast, developer-friendly open-source search engine written in Rust (Algolia alternative) delivering sub-50ms typo-tolerant search, faceted filtering (by date, vendor, currency, status), and hybrid semantic search over millions of invoices and transactions.

- **[LlamaIndex (`run-llama/llama_index`)](https://github.com/run-llama/llama_index)** <a href="https://github.com/run-llama/llama_index/stargazers"><img src="https://img.shields.io/github/stars/run-llama/llama_index?style=social&color=white" alt="GitHub_Stars"/></a>  
  Leading open-source data framework for building custom hybrid retrieval pipelines, financial document agents, and cited Q&A over SEC filings and contracts.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com/paperless-ngx/paperless-ngx)** <a href="https://github.com/paperless-ngx/paperless-ngx/stargazers"><img src="https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white" alt="GitHub_Stars"/></a>  
  Self-hosted open-source financial document archive combining automated email/scanner intake, Tesseract OCR, ML auto-tagging by vendor/document type, Archive Serial Numbers (ASN), and instant full-text search.

- **[Milvus (`milvus-io/milvus`)](https://github.com/milvus-io/milvus)** <a href="https://github.com/milvus-io/milvus/stargazers"><img src="https://img.shields.io/github/stars/milvus-io/milvus?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native, distributed open-source vector database built for billion-scale semantic search, hybrid sparse+dense retrieval, and multi-tenant financial RAG workloads.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** <a href="https://github.com/frappe/erpnext/stargazers"><img src="https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white" alt="GitHub_Stars"/></a>  
  Comprehensive open-source ERP featuring an instant command-bar global search (`Ctrl+G`) across invoices, journal entries, suppliers, customers, items, and financial reports.

- **[Outline (`outline/outline`)](https://github.com/outline/outline)** <a href="https://github.com/outline/outline/stargazers"><img src="https://img.shields.io/github/stars/outline/outline?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fast, collaborative open-source enterprise knowledge base (Guru/Notion alternative) featuring instant full-text search across accounting SOPs, tax guides, and corporate policies with SSO.

- **[Khoj (`khoj-ai/khoj`)](https://github.com/khoj-ai/khoj)** <a href="https://github.com/khoj-ai/khoj/stargazers"><img src="https://img.shields.io/github/stars/khoj-ai/khoj?style=social&color=white" alt="GitHub_Stars"/></a>  
  Self-hostable open-source AI personal/team search assistant indexing local PDFs, spreadsheets, Notion/Obsidian notes, and emails for instant semantic financial Q&A.

- **[Qdrant (`qdrant/qdrant`)](https://github.com/qdrant/qdrant)** <a href="https://github.com/qdrant/qdrant/stargazers"><img src="https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-performance open-source vector search engine written in Rust featuring payload filtering, hybrid sparse+dense vectors, and multi-tenant isolation for semantic financial record retrieval.

- **[Onyx (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** <a href="https://github.com/onyx-dot-app/onyx/stargazers"><img src="https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white" alt="GitHub_Stars"/></a>  
  Flagship open-source Enterprise AI Search and RAG platform (formerly Danswer; self-hosted Glean alternative) featuring 40+ connectors (Google Drive, SharePoint, Slack, Confluence, Jira, S3, PostgreSQL), hybrid BM25 + vector search, document-level ACL permissions, and verifiable citations.

- **[Chroma (`chroma-core/chroma`)](https://github.com/chroma-core/chroma)** <a href="https://github.com/chroma-core/chroma/stargazers"><img src="https://img.shields.io/github/stars/chroma-core/chroma?style=social&color=white" alt="GitHub_Stars"/></a>  
  Developer-friendly open-source AI-native embedding database for rapid prototyping and production deployment of semantic financial document search and RAG applications.

- **[Haystack (`deepset-ai/haystack`)](https://github.com/deepset-ai/haystack)** <a href="https://github.com/deepset-ai/haystack/stargazers"><img src="https://img.shields.io/github/stars/deepset-ai/haystack?style=social&color=white" alt="GitHub_Stars"/></a>  
  Production-ready open-source AI orchestration framework for building custom hybrid retrieval pipelines, reranking (`BGE-Reranker`), and cited financial Q&A over SEC filings and contracts.

- **[Typesense (`typesense/typesense`)](https://github.com/typesense/typesense)** <a href="https://github.com/typesense/typesense/stargazers"><img src="https://img.shields.io/github/stars/typesense/typesense?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-speed, in-memory open-source search engine written in C++ offering instant typo-tolerant lookup, dynamic range filtering, vector search, and high-availability Raft clustering for FinTech applications.

- **[pgvector (`pgvector/pgvector`)](https://github.com/pgvector/pgvector)** <a href="https://github.com/pgvector/pgvector/stargazers"><img src="https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source PostgreSQL extension bringing HNSW and IVFFlat semantic vector similarity search directly inside relational PostgreSQL accounting and ledger tables with zero ETL sync lag.

- **[BookStack (`BookStackApp/BookStack`)](https://github.com/BookStackApp/BookStack)** <a href="https://github.com/BookStackApp/BookStack/stargazers"><img src="https://img.shields.io/github/stars/BookStackApp/BookStack?style=social&color=white" alt="GitHub_Stars"/></a>  
  Self-hosted, structured open-source documentation and wiki platform ideal for organizing searchable finance playbooks, audit checklists, and compliance procedures.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** <a href="https://github.com/Canner/WrenAI/stargazers"><img src="https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Generative BI (GenBI) and natural-language search engine centered on a semantic Modeling Definition Language (MDL) allowing finance teams to query ERP and ledger tables in plain English.

- **[SurfSense (`MODSetter/SurfSense`)](https://github.com/MODSetter/SurfSense)** <a href="https://github.com/MODSetter/SurfSense/stargazers"><img src="https://img.shields.io/github/stars/MODSetter/SurfSense?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source AI research and personal knowledge agent connecting local files, Slack, Notion, and web sources for cross-repository financial Q&A.

- **[Weaviate (`weaviate/weaviate`)](https://github.com/weaviate/weaviate)** <a href="https://github.com/weaviate/weaviate/stargazers"><img src="https://img.shields.io/github/stars/weaviate/weaviate?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source AI-native vector database written in Go supporting hybrid BM25 + vector search, multi-tenancy, and built-in generative modules for financial record retrieval.

- **[Tantivy (`quickwit-oss/tantivy`)](https://github.com/quickwit-oss/tantivy)** <a href="https://github.com/quickwit-oss/tantivy/stargazers"><img src="https://img.shields.io/github/stars/quickwit-oss/tantivy?style=social&color=white" alt="GitHub_Stars"/></a>  
  Rust-built Lucene-inspired full-text search engine library powering ultra-low-latency lexical indexing and faceted aggregation over financial transaction logs.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com/opensearch-project/OpenSearch)** <a href="https://github.com/opensearch-project/OpenSearch/stargazers"><img src="https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white" alt="GitHub_Stars"/></a>  
  Apache 2.0-licensed distributed search and analytics engine supporting petabyte-scale financial transaction indexing, k-NN vector search, hybrid neural pipelines, and fine-grained document/field-level security.

- **[Quickwit (`quickwit-oss/quickwit`)](https://github.com/quickwit-oss/quickwit)** <a href="https://github.com/quickwit-oss/quickwit/stargazers"><img src="https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native distributed search engine querying immutable financial audit logs and transaction archives directly on S3/MinIO object storage with sub-second latency.

- **[ParadeDB (`paradedb/paradedb`)](https://github.com/paradedb/paradedb)** <a href="https://github.com/paradedb/paradedb/stargazers"><img src="https://img.shields.io/github/stars/paradedb/paradedb?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source PostgreSQL extension bringing Elastic-grade BM25 full-text search (via Tantivy) directly inside relational PostgreSQL accounting and ledger tables.

- **[Vespa (`vespa-engine/vespa`)](https://github.com/vespa-engine/vespa)** <a href="https://github.com/vespa-engine/vespa/stargazers"><img src="https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white" alt="GitHub_Stars"/></a>  
  Industrial-strength open-source big-data serving engine uniting lexical BM25, multi-vector ColBERT/dense embeddings, tensor ranking, and real-time structured filtering across billions of financial records.

- **[hledger (`simonmichael/hledger`)](https://github.com/simonmichael/hledger)** <a href="https://github.com/simonmichael/hledger/stargazers"><img src="https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fast, auditable open-source Plain Text Accounting suite (`hledger-web` & CLI) enabling instant regex, payee, account, tag, and date-range filtering across decades of double-entry transactions.

- **[Fava (`beancount/fava`)](https://github.com/beancount/fava)** <a href="https://github.com/beancount/fava/stargazers"><img src="https://img.shields.io/github/stars/beancount/fava?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modern web interface for Beancount Plain Text Accounting providing instant full-text, account, and SQL-like query filtering over double-entry ledgers.

- **[Apache Solr (`apache/solr`)](https://github.com/apache/solr)** <a href="https://github.com/apache/solr/stargazers"><img src="https://img.shields.io/github/stars/apache/solr?style=social&color=white" alt="GitHub_Stars"/></a>  
  Battle-tested open-source enterprise search platform built on Apache Lucene powering complex faceted queries, highlighting, dense vector search, and distributed indexing across financial archives.

- **[OpenContracts (`JSv4/OpenContracts`)](https://github.com/JSv4/OpenContracts)** <a href="https://github.com/JSv4/OpenContracts/stargazers"><img src="https://img.shields.io/github/stars/JSv4/OpenContracts?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source enterprise financial and legal document analytics platform (Hebbia Matrix alternative) combining layout-aware PDF parsing, vector search, and structured multi-document table extraction.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries:
1. Keep descriptions factual and concise.
2. Link to official websites or GitHub repositories.
3. For SaaS products, include verified starting pricing, free tier/trial limits, and company size.
4. For open-source projects, include the `style=social&color=white` GitHub_Stars_Badge linking to `/stargazers` and maintain descending star-count order.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Financial-Record-Search&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Financial-Record-Search&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Financial Record Search**! If you found this curated list helpful:

- ⭐ **Star** this repository to show your support and help others discover it.
- 🍴 **Fork** it to customize or contribute new financial search tools.
- 📢 **Share** it with your FinTech, accounting, and AI engineering peers.
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007).

---

## ⚠️ Disclaimer

Pricing, free tier limits, valuations, and GitHub Stars_Counts are based on publicly available information as of December 2026 and are subject to change. Always verify exact terms on each vendor's official pricing page.
