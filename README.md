# Awesome-Revenue-Recognition-Automation

# Top Revenue Recognition Automation Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on ASC 606 / IFRS 15 Revenue Recognition, Deferred Revenue Schedules, Subscription & Usage-Based Billing, Programmable Double-Entry Ledgers & Revenue Waterfall Analytics*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Revenue Recognition Automation**. These systems automate the 5-step ASC 606 and IFRS 15 accounting standards—allocating Standalone Selling Prices (SSP) across performance obligations, generating daily/monthly deferred revenue amortization schedules, handling contract modifications and mid-cycle upgrades/downgrades, and posting audit-ready revenue waterfall journal entries.

**Examples** include Sage Intacct Revenue Recognition, Stripe Revenue Recognition, Zuora Revenue, RightRev, Maxio, Chargebee RevRec, NetSuite Advanced Revenue Management (ARM), Rillet, Tabs, and Sequence (the category leaders).

**Open-source emphasis**: Dedicated turnkey ASC 606 / IFRS 15 subledger SaaS platforms are niche in open source, so this section is heavily expanded with every major active open-source project for ERP deferred-revenue & recognition engines, open-source subscription & usage-based billing systems, programmable double-entry financial ledgers, dbt revenue-modeling frameworks, and auditable plain-text accounting tools — ideal for CFO data teams, technical accountants, fintech engineers, and RevOps architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Sage Intacct Revenue Recognition](https://sage.com)**  
  Cloud financial management module automating ASC 606 and IFRS 15 compliance, dual-reporting deferred revenue schedules, SSP allocations, and contract modifications.

- **[Stripe Revenue Recognition](https://stripe.com)**  
  Automated accrual accounting and revenue recognition engine built into Stripe that transforms transactions, subscriptions, invoices, and refunds into ASC 606 compliant waterfall reports.

- **[Zuora Revenue](https://zuora.com)**  
  Enterprise revenue recognition automation platform engineered for complex recurring, consumption, and multi-element contracts at massive transaction volumes.

- **[RightRev](https://rightrev.com)**  
  Modern revenue recognition subledger built natively for Salesforce and high-growth SaaS enterprises handling complex bundles, usage ramps, and real-time ASC 606 compliance.

- **[Maxio (formerly Chargify & SaaSOptics)](https://maxio.com)**  
  B2B SaaS financial operations platform uniting subscription billing, GAAP-compliant revenue recognition schedules, and SaaS metrics (ARR, NRR, cohort retention).

- **[Chargebee RevRec](https://chargebee.com)**  
  Automated revenue recognition solution connecting CRM and subscription billing data to generate auditable ASC 606 / IFRS 15 journal entries and waterfall schedules.

- **[Oracle NetSuite Advanced Revenue Management (ARM)](https://netsuite.com)**  
  Enterprise ERP revenue subledger automating fair-value price allocation, multi-element arrangement rules, deferred revenue reclassification, and multi-book accounting.

- **[Rillet](https://rillet.com)**  
  AI-native ERP and general ledger built for modern SaaS and AI companies featuring automated Stripe/CRM sync, ASC 606 revenue schedules, and instant month-end close.

- **[Tabs](https://tabs.inc)**  
  AI-powered revenue automation platform ingesting unstructured PDF contracts and MSA terms to automate billing schedules, ASC 606 revenue recognition, and collections.

- **[Sequence](https://sequencehq.com)**  
  Quote-to-revenue platform uniting CPQ, complex usage-based billing, and automated ASC 606 revenue recognition for B2B software companies.

## Open-Source GitHub Projects

- **[ERPNext (Frappe Deferred Revenue & Accounting)](https://github.com)**  
  Comprehensive open-source ERP featuring built-in Deferred Revenue and Deferred Expense accounting, automated monthly recognition schedules, subscription billing, and double-entry journals.

- **[Odoo (Accounting, Deferred Revenues & Subscriptions)](https://github.com)**  
  Modular open-source business suite offering automated Deferred Revenue recognition models, multi-year contract schedules, recurring subscriptions, and audit-ready general ledger entries.

- **[Lago (`getlago/lago`)](https://github.com)**  
  Leading open-source metering and usage-based billing platform providing granular billable metrics, subscription lifecycle events, credit notes, and webhook feeds for downstream revenue recognition.

- **[Kill Bill (`killbill/killbill`)](https://github.com)**  
  Battle-tested open-source subscription billing and payments platform supporting complex proration, mid-cycle plan upgrades/downgrades, invoicing, and extensible accounting plugins.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com)**  
  Open-source programmable double-entry financial ledger engineered to model multi-step money flows, unearned/deferred revenue liabilities, and automated daily revenue recognition postings.

- **[Blnk (`blnkfinance/blnk`)](https://github.com)**  
  Open-source financial ledger engine built for fintechs and SaaS platforms to track customer balances, prepaid credits, escrow liabilities, and reconciled revenue events.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  
  High-performance, mission-critical open-source financial accounting database delivering strict double-entry immutability and ultra-high-throughput clearing for usage-based revenue events.

- **[Midaz (`LerianStudio/midaz`)](https://github.com)**  
  Open-source cloud-native ledger infrastructure designed for programmable multi-asset accounting, subledger partitioning, and real-time balance tracking.

- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  
  Modern open-source double-entry accounting application featuring customizable charts of accounts, accrued/deferred journal entries, and real-time P&L and balance sheet statements.

- **[Akaunting (`akaunting/akaunting`)](https://github.com)**  
  Free, open-source online accounting software built on Laravel supporting recurring invoices, double-entry bookkeeping, client portals, and extensible financial apps.

- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com)**  
  Enterprise-grade PostgreSQL-backed open-source ERP and double-entry accounting system featuring strict auditability, separation of duties, and recurring transaction schedules.

- **[Tryton (`tryton/tryton`)](https://github.com)**  
  Modular, three-tier open-source enterprise platform offering rigorous double-entry accounting, analytic cost/revenue centers, and scheduled deferral journals.

- **[Beancount (`beancount/beancount`) & Fava (`beancount/fava`)](https://github.com)**  
  Programmatic plain-text double-entry accounting language paired with the Fava web UI—widely used by technical finance teams to script deterministic ASC 606 daily amortization entries in Git.

- **[hledger (`simonmichael/hledger`)](https://github.com)**  
  Fast, cross-platform plain-text double-entry accounting tool supporting periodic/automated amortization rules, multi-currency revaluation, and auditable revenue waterfall reports.

- **[dbt Core (`dbt-labs/dbt-core`) & Fivetran `dbt_stripe` (`fivetran/dbt_stripe`)](https://github.com)**  
  Industry-standard analytics engineering framework and open-source SQL modeling packages transforming raw Stripe/billing invoices into daily GAAP revenue recognition waterfall tables.

- **[Grist (`gristlabs/grist-core`)](https://github.com)**  
  Modern open-source relational spreadsheet with native Python formula support and granular audit permissions—ideal for building auditable ASC 606 contract-level waterfall schedules.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  Ultra-fast in-process analytical SQL engine used by finance data teams to compute daily pro-rata revenue amortization across millions of subscription line items locally.

- **[Invoice Ninja (`invoiceninja/invoiceninja`)](https://github.com)**  
  Popular open-source invoicing and recurring billing platform supporting multi-currency subscriptions, retainer deposits, quotes, and payment gateway reconciliation.

- **[OpenContract / DocuSeal (`docusealco/docuseal`)](https://github.com)**  
  Open-source document signing and structured PDF contract platform capturing standardized order-form terms, start/end dates, and performance obligations upstream of billing.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Fair-code/open-source workflow automation tool connecting CRM closed-won deals, Lago/Stripe subscription webhooks, and ERP deferred revenue journal entries.

### Additional Strong Open-Source Options

- **[GnuCash (`Gnucash/gnucash`)](https://github.com)** for established desktop double-entry accounting supporting scheduled recurring deferred-to-earned revenue split transactions.
