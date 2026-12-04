# Awesome-Billing-Invoicing

# Top Billing & Invoicing Software Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Billing & Invoicing

> 🌟 A curated directory of leading SaaS subscription billing platforms, usage-based metering engines, SMB invoicing suites, open-source recurring billing systems, self-hosted invoice generators, and e-invoicing standards for **Subscription Management**, **Usage-Based Pricing**, and **Automated Accounts Receivable**.

---

## 📌 Overview

As businesses adopt hybrid monetization models—combining flat recurring subscriptions, tiered seats, AI token/API usage-based metering, and automated global tax compliance—**Billing & Invoicing Platforms** serve as the core revenue infrastructure linking product usage to cash collection and ASC 606 / IFRS 15 revenue recognition.

This repository tracks the end-to-end billing, metering, and invoicing tech stack:
- ☁️ **SaaS / Hosted Platforms**: Enterprise subscription & usage-based billing engines (**Stripe Billing**, **Zuora**, **Chargebee**, **Recurly**, **Maxio**), B2B AR/AP automation (**BILL**), and SMB/freelancer invoicing platforms (**Intuit QuickBooks Billing**, **Zoho Invoice**, **FreshBooks**, **Wave**).
- 🛠️ **Open-Source GitHub Projects**: Self-hosted invoicing & client billing suites (**Invoice Ninja**, **Crater**, **Kimai**, **Akaunting**, **ERPNext**, **Odoo**), enterprise subscription & usage-based metering engines (**Kill Bill**, **Lago**, **OpenMeter**, **Flexprice**, **UniBee**), and headless PDF/XML e-invoice libraries (**Invoicer**, **PHP-Invoice**, **ZUGFeRD / Mustangproject**).
- 📑 **E-Invoicing & Revenue Standards**: Global structured invoicing protocols (`Peppol BIS 3.0`, `UBL 2.1`, `ZUGFeRD / Factur-X`, `EN 16931`, `ASC 606 / IFRS 15`) enabling automated B2B/B2G tax compliance and deterministic invoice generation.

---

## 📑 Table of Contents

- [💡 What is Billing & Invoicing Software?](#-what-is-billing--invoicing-software)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Billing & Invoicing Software?

| Model / Layer | Core Capabilities | Primary Focus |
|:---|:---|:---|
| **Subscription & Usage Metering** | Real-Time Events, Proration & Dunning | ⚡ Rating high-volume API/AI usage events, managing mid-cycle upgrades/downgrades, automating smart payment retries, and handling global VAT/GST. |
| **SMB Invoicing & AR Automation** | Estimates, Payment Links & Reminders | 🧾 Generating branded PDF/online invoices, accepting one-click ACH/card payments, tracking overdue aging, and syncing directly to the General Ledger. |
| **Open-Source Billing & E-Invoicing** | Self-Hosted Engines & `UBL`/`Peppol` XML | 🛠️ Deploying sovereign recurring billing engines (`Kill Bill`, `Lago`, `OpenMeter`) or full SMB invoicing portals (`Invoice Ninja`, `Crater`) with zero revenue share. |

---

## 📊 Sector Overview & Market Dynamics

> The global subscription billing and invoicing software market exceeds **$16 billion** annually and is undergoing a major architectural shift driven by **AI usage-based pricing** and **mandatory global e-invoicing regulations** (such as EU ViDA, Peppol, and real-time tax clearance). While **Stripe Billing**, **Chargebee**, **Zuora**, and **Maxio** dominate SaaS and enterprise quote-to-revenue workflows, **Zoho Invoice**, **Wave**, **QuickBooks**, and **FreshBooks** anchor SMB invoicing—and open-source engines like **Lago**, **OpenMeter**, **Kill Bill**, and **Invoice Ninja** have surged in adoption among engineering-led teams avoiding percentage-of-revenue fees.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial SaaS platforms for subscription billing, usage-based pricing, and SMB/enterprise invoicing. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Billing Models & Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Intuit QuickBooks (Invoicing & Billing)](https://intuit.com)** | **~$180B+ Market Cap** (NASDAQ: INTU; $16B+ annual revenue) | 📗 Market-leading SMB invoicing and accounting suite featuring customizable invoices, recurring billing schedules, instant QuickBooks Payments, and automated reminders. | One-time, recurring invoices, progress invoicing, ACH & card links | **$38/month** (Simple Start); **$85/month** (Essentials); **$140/month** (Plus) + payment processing fees | **30-day free trial** with full access to unlimited invoices and recurring billing |
| **[Stripe Billing](https://stripe.com)** | **~$159B–$200B Valuation** ($8.7B+ raised; $159B–$200B tender offer valuation) | 💳 Developer-first subscription and usage-based billing engine with high-throughput meter ingestion, hosted Customer Portal, Adaptive Pricing, and Smart Retries. | Flat-rate, per-seat, tiered, high-volume usage metering, hybrid subscriptions | **0.7% of billing volume** (Pay-as-you-go) or **$620/month** (Scale plan starting at $100K/mo volume) | **Permanent Free Sandbox**; pay-as-you-go in production with no monthly base fee |
| **[Zoho Invoice](https://zoho.com)** | **Bootstrapped / Profitable** ($1B+ annual revenue across Zoho Corp) | 🟡 Completely free cloud invoicing software for freelancers and SMBs featuring automated payment reminders, time tracking, multi-currency quotes, and client portals. | One-time, recurring invoices, retainer invoices, timesheet billing | **$0/month** (100% free forever for SMBs; paid upgrades via **Zoho Billing** from **$29/month**) | **Permanent Free Forever Plan** (1,000 invoices/year, unlimited customers, zero Zoho fees) |
| **[BILL (`Bill.com` AR & Invoicing)](https://bill.com)** | **~$5.5B+ Market Cap** (NYSE: BILL; $1.3B+ annual revenue) | 🧾 Accounts Receivable and Accounts Payable automation platform offering recurring invoicing, automated collections, ACH/card portals, and ERP two-way sync. | One-time & recurring B2B invoices, batch billing, ACH/card/wire acceptance | **$45/user/month** (Essentials); **$55/user/month** (Team); **$79/user/month** (Corporate) | **30-day free trial** with full access to automated invoicing and AR workflows |
| **[Chargebee](https://chargebee.com)** | **$3.5B Valuation** ($470M+ raised, Series H unicorn) | ⚡ Enterprise-grade recurring billing and monetization platform offering catalog management, usage-based rating, smart dunning, CPQ, and RevRec. | Subscriptions, metered usage, tiered/volume pricing, hybrid entitlements | **$0/month** (Starter up to $250K cumulative billing, then **0.75%**); **$599/month** (Performance) | **Permanent Free Starter Tier** ($0/mo for first $250K cumulative billing) |
| **[Zuora](https://zuora.com)** | **~$1.7B Valuation** (Acquired by Silver Lake & GIC for $1.7B; $450M+ revenue) | 🏢 Enterprise Quote-to-Revenue suite (**Zuora Billing**, **Zuora Revenue**, **Zephr**) built for complex enterprise subscriptions, dynamic usage rating, and ASC 606 compliance. | Complex enterprise subscriptions, consumption rating, multi-entity & RevRec | **Custom enterprise pricing** (Typically **$50,000+/year** scaled by GMV and modules) | **No permanent free tier**; tailored enterprise sandbox & architecture demo |
| **[FreshBooks](https://freshbooks.com)** | **$1B+ Valuation** ($160M+ raised, unicorn) | 🧾 Invoicing-first cloud accounting platform tailored for freelancers, agencies, and service businesses with time-to-invoice conversion, retainers, and auto-billing. | One-time, recurring invoices, retainers, time/expense billing, late fees | **$23/month** (Lite, 5 billable clients); **$43/month** (Plus, 50 clients); **$70/month** (Premium) | **30-day free trial** (no credit card required) with unlimited invoice creation |
| **[Wave (Wave Financial)](https://waveapps.com)** | **~$400M+ Acquisition** (Acquired by H&R Block for $405M) | 🌊 Popular small-business invoicing and accounting software offering unlimited invoice creation, recurring billing, and online payment acceptance with zero base fee. | One-time & recurring invoices, auto-pay credit card & bank ACH payments | **$0/month** (Starter plan); **$19/month** ($170/yr Pro plan adds auto-import & unlimited receipt scans) | **Permanent Free Tier** (Unlimited estimates, invoices, and bookkeeping on Starter) |
