# Awesome-Revenue-Recognition-Automation

![Awesome Revenue Recognition Banner](assets/banner.svg)

## Top Revenue Recognition Automation Ecosystem 🏆

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on ASC 606 / IFRS 15 Revenue Recognition, Deferred Revenue Schedules, Subscription & Usage-Based Billing, Programmable Double-Entry Ledgers & Revenue Waterfall Analytics*  

**Last updated: December 2026**

---

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Revenue-Recognition-Automation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Revenue-Recognition-Automation?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Revenue-Recognition-Automation/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Revenue-Recognition-Automation?style=flat-square&logo=github&color=blue" alt="GitHub Forks" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Revenue-Recognition-Automation/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Revenue-Recognition-Automation?style=flat-square&color=green" alt="License" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github&color=181717" /></a>

---

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Revenue Recognition Automation**. These systems automate the 5-step ASC 606 and IFRS 15 accounting standards—allocating Standalone Selling Prices (SSP) across performance obligations, generating daily/monthly deferred revenue amortization schedules, handling contract modifications and mid-cycle upgrades/downgrades, and posting audit-ready revenue waterfall journal entries.

**Examples** include Sage Intacct Revenue Recognition, Stripe Revenue Recognition, Zuora Revenue, RightRev, Maxio, Chargebee RevRec, NetSuite Advanced Revenue Management (ARM), Rillet, Tabs, and Sequence (the category leaders).

**Open-source emphasis**: Dedicated turnkey ASC 606 / IFRS 15 subledger SaaS platforms are niche in open source, so this section is heavily expanded with every major active open-source project for ERP deferred-revenue & recognition engines, open-source subscription & usage-based billing systems, programmable double-entry financial ledgers, dbt revenue-modeling frameworks, and auditable plain-text accounting tools — ideal for CFO data teams, technical accountants, fintech engineers, and RevOps architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [Star History](#star-history)
- [How to Contribute](#how-to-contribute)
- [Support](#support)
- [Disclaimer](#disclaimer)

---

## Sector Overview & Market Dynamics 📊

The **Revenue Recognition Automation** market is estimated at **$2.5–3.2B TAM (2026)**, driven by ASC 606/IFRS 15 compliance mandates across SaaS, subscription, and usage-based businesses. The sector is **moderately concentrated** — the top 5 vendors (Zuora, NetSuite, Sage Intacct, Stripe, Maxio) capture ~55–60% of enterprise deal value, while a long tail of specialized players (RightRev, Rillet, Tabs, Sequence) and open-source alternatives serve mid-market and developer-first segments. Buyer switching costs are high post-implementation, creating sticky revenue but also high barriers to entry for new entrants.

---

## SaaS/Hosted Platforms 💼

| # | Platform | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) | Description |
|---|----------|-------------------------|-------------------|-----------------------------------|-------------|
| 1 | **[Oracle NetSuite ARM](https://netsuite.com)** | ~$4,500/mo (base ERP) + $999/mo ARM module | 14-day free trial (full ERP) | **$50B+ revenue** (Oracle FY2024) | Enterprise ERP revenue subledger automating fair-value price allocation, multi-element arrangement rules, deferred revenue reclassification, and multi-book accounting. |
| 2 | **[Sage Intacct Revenue Recognition](https://sage.com)** | ~$400/mo base + $150/mo RevRec module | 30-day free trial (full platform) | **$2.3B revenue** (Sage FY2024) | Cloud financial management module automating ASC 606 and IFRS 15 compliance, dual-reporting deferred revenue schedules, SSP allocations, and contract modifications. |
| 3 | **[Stripe Revenue Recognition](https://stripe.com)** | **Free** (included with Stripe Billing) | **Free forever** (Stripe Billing free tier: 0.7% + $0.30 per transaction) | **$65B+ valuation** (2024 secondary) | Automated accrual accounting and revenue recognition engine built into Stripe that transforms transactions, subscriptions, invoices, and refunds into ASC 606 compliant waterfall reports. |
| 4 | **[Zuora Revenue](https://zuora.com)** | ~$1,500/mo (RevPro) | 30-day free trial (RevPro sandbox) | **$1.1B revenue** (Zuora FY2024) | Enterprise revenue recognition automation platform engineered for complex recurring, consumption, and multi-element contracts at massive transaction volumes. |
| 5 | **[Maxio](https://maxio.com)** | $599/mo (Growth plan) | 30-day free trial (full platform) | **~$150M ARR** (2024 estimate) | B2B SaaS financial operations platform uniting subscription billing, GAAP-compliant revenue recognition schedules, and SaaS metrics (ARR, NRR, cohort retention). |
| 6 | **[Chargebee RevRec](https://chargebee.com)** | $549/mo (Scale plan includes RevRec) | **Free forever** (Launch plan: $0 for first $100K revenue, then 0.75%) | **$3.5B valuation** (2023 Series H) | Automated revenue recognition solution connecting CRM and subscription billing data to generate auditable ASC 606 / IFRS 15 journal entries and waterfall schedules. |
| 7 | **[RightRev](https://rightrev.com)** | ~$2,000/mo (custom quote) | 30-day free trial (Salesforce sandbox) | **~$50M ARR** (2024 estimate) | Modern revenue recognition subledger built natively for Salesforce and high-growth SaaS enterprises handling complex bundles, usage ramps, and real-time ASC 606 compliance. |
| 8 | **[Rillet](https://rillet.com)** | $2,500/mo (Startup plan) | 14-day free trial (full platform) | **$13M seed** (2024, Sequoia-led) | AI-native ERP and general ledger built for modern SaaS and AI companies featuring automated Stripe/CRM sync, ASC 606 revenue schedules, and instant month-end close. |
| 9 | **[Tabs](https://tabs.inc)** | $2,000/mo (Growth plan) | 14-day free trial (full platform) | **$25M Series A** (2024, General Catalyst) | AI-powered revenue automation platform ingesting unstructured PDF contracts and MSA terms to automate billing schedules, ASC 606 revenue recognition, and collections. |
| 10 | **[Sequence](https://sequencehq.com)** | $1,500/mo (Scale plan) | **Free forever** (Starter: $0 up to $1M ARR) | **$18M Series A** (2023, Andreessen Horowitz) | Quote-to-revenue platform uniting CPQ, complex usage-based billing, and automated ASC 606 revenue recognition for B2B software companies. |

> **Sorting**: By company size (revenue/valuation), descending. Valuations/ARR are best-available public estimates as of Dec 2026.

---

## Open-Source GitHub Projects ⭐

| GitHub_Stars | Project | Description |
|-------|---------|-------------|
| [![Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers) | **[TigerBeetle](https://github.com/tigerbeetle/tigerbeetle)** | High-performance, mission-critical open-source financial accounting database delivering strict double-entry immutability and ultra-high-throughput clearing for usage-based revenue events. |
| [![Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers) | **[n8n](https://github.com/n8n-io/n8n)** | Fair-code/open-source workflow automation tool connecting CRM closed-won deals, Lago/Stripe subscription webhooks, and ERP deferred revenue journal entries. |
| [![Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers) | **[Lago](https://github.com/getlago/lago)** | Leading open-source metering and usage-based billing platform providing granular billable metrics, subscription lifecycle events, credit notes, and webhook feeds for downstream revenue recognition. |
| [![Stars](https://img.shields.io/github/stars/dbdb/db?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | **[DuckDB](https://github.com/duckdb/duckdb)** | Ultra-fast in-process analytical SQL engine used by finance data teams to compute daily pro-rata revenue amortization across millions of subscription line items locally. |
| [![Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers) | **[Formance Ledger](https://github.com/formancehq/ledger)** | Open-source programmable double-entry financial ledger engineered to model multi-step money flows, unearned/deferred revenue liabilities, and automated daily revenue recognition postings. |
| [![Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers) | **[Kill Bill](https://github.com/killbill/killbill)** | Battle-tested open-source subscription billing and payments platform supporting complex proration, mid-cycle plan upgrades/downgrades, invoicing, and extensible accounting plugins. |
| [![Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers) | **[Beancount](https://github.com/beancount/beancount) & [Fava](https://github.com/beancount/fava)** | Programmatic plain-text double-entry accounting language paired with the Fava web UI—widely used by technical finance teams to script deterministic ASC 606 daily amortization entries in Git. |
| [![Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers) | **[Grist](https://github.com/gristlabs/grist-core)** | Modern open-source relational spreadsheet with native Python formula support and granular audit permissions—ideal for building auditable ASC 606 contract-level waterfall schedules. |
| [![Stars](https://img.shields.io/github/stars/blnkfinance/blnk?style=social&color=white)](https://github.com/blnkfinance/blnk/stargazers) | **[Blnk](https://github.com/blnkfinance/blnk)** | Open-source financial ledger engine built for fintechs and SaaS platforms to track customer balances, prepaid credits, escrow liabilities, and reconciled revenue events. |
| [![Stars](https://img.shields.io/github/stars/bigcapitalhq/bigcapital?style=social&color=white)](https://github.com/bigcapitalhq/bigcapital/stargazers) | **[Bigcapital](https://github.com/bigcapitalhq/bigcapital)** | Modern open-source double-entry accounting application featuring customizable charts of accounts, accrued/deferred journal entries, and real-time P&L and balance sheet statements. |
| [![Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers) | **[Akaunting](https://github.com/akaunting/akaunting)** | Free, open-source online accounting software built on Laravel supporting recurring invoices, double-entry bookkeeping, client portals, and extensible financial apps. |
| [![Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers) | **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)** | Popular open-source invoicing and recurring billing platform supporting multi-currency subscriptions, retainer deposits, quotes, and payment gateway reconciliation. |
| [![Stars](https://img.shields.io/github/stars/LerianStudio/midaz?style=social&color=white)](https://github.com/LerianStudio/midaz/stargazers) | **[Midaz](https://github.com/LerianStudio/midaz)** | Open-source cloud-native ledger infrastructure designed for programmable multi-asset accounting, subledger partitioning, and real-time balance tracking. |
| [![Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) | **[dbt Core](https://github.com/dbt-labs/dbt-core) & [Fivetran dbt_stripe](https://github.com/fivetran/dbt_stripe)** | Industry-standard analytics engineering framework and open-source SQL modeling packages transforming raw Stripe/billing invoices into daily GAAP revenue recognition waterfall tables. |
| [![Stars](https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white)](https://github.com/simonmichael/hledger/stargazers) | **[hledger](https://github.com/simonmichael/hledger)** | Fast, cross-platform plain-text double-entry accounting tool supporting periodic/automated amortization rules, multi-currency revaluation, and auditable revenue waterfall reports. |
| [![Stars](https://img.shields.io/github/stars/docusealco/docuseal?style=social&color=white)](https://github.com/docusealco/docuseal/stargazers) | **[DocuSeal](https://github.com/docusealco/docuseal)** | Open-source document signing and structured PDF contract platform capturing standardized order-form terms, start/end dates, and performance obligations upstream of billing. |
| [![Stars](https://img.shields.io/github/stars/ledgersmb/LedgerSMB?style=social&color=white)](https://github.com/ledgersmb/LedgerSMB/stargazers) | **[LedgerSMB](https://github.com/ledgersmb/LedgerSMB)** | Enterprise-grade PostgreSQL-backed open-source ERP and double-entry accounting system featuring strict auditability, separation of duties, and recurring transaction schedules. |
| [![Stars](https://img.shields.io/github/stars/tryton/tryton?style=social&color=white)](https://github.com/tryton/tryton/stargazers) | **[Tryton](https://github.com/tryton/tryton)** | Modular, three-tier open-source enterprise platform offering rigorous double-entry accounting, analytic cost/revenue centers, and scheduled deferral journals. |
| [![Stars](https://img.shields.io/github/stars/Gnucash/gnucash?style=social&color=white)](https://github.com/Gnucash/gnucash/stargazers) | **[GnuCash](https://github.com/Gnucash/gnucash)** | Established desktop double-entry accounting supporting scheduled recurring deferred-to-earned revenue split transactions. |

> **Sorting**: By GitHub_Stars (descending). Badges link to each repo's stargazers page. Stars_Counts are live.

### Additional Strong Open-Source Options

- **[ERPNext](https://github.com/frappe/erpnext)** — Comprehensive open-source ERP featuring built-in Deferred Revenue and Deferred Expense accounting, automated monthly recognition schedules, subscription billing, and double-entry journals.
- **[Odoo](https://github.com/odoo/odoo)** — Modular open-source business suite offering automated Deferred Revenue recognition models, multi-year contract schedules, recurring subscriptions, and audit-ready general ledger entries.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Revenue-Recognition-Automation&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Revenue-Recognition-Automation&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Revenue-Recognition-Automation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Revenue-Recognition-Automation&type=date&legend=top-left)

---

## How to Contribute 🤝

1. Fork the repo
2. Add your entry in the appropriate section (SaaS or Open-Source)
3. Keep descriptions factual, concise, and link to official sites
4. For SaaS: include pricing, free tier/trial, and company size
5. For Open-Source: ensure the GitHub link is correct (Stars_Badge auto-updates)
6. Submit a PR

---

## Support ☕

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list maintained and growing. Thank you! 🙏

---

## Disclaimer ⚖️

This list is for informational purposes only. Pricing, features, and free-tier limits change frequently — always verify with the vendor's official site before making decisions. Inclusion does not imply endorsement. The author is not affiliated with any listed company or project.

---

*Inspired by [awesome](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)*
