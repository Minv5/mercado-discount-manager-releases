[简体中文](README.md) | English

# Mercado Discount Manager — Cross-Border Mercado Libre ERP Suite

[![Latest Release](https://img.shields.io/github/v/release/Minv5/mercado-discount-manager-releases?color=brightgreen&label=Latest%20Release)](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%20arm64-informational.svg)](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)
[![Official API](https://img.shields.io/badge/API-Mercado%20Libre%20Official-FFE600.svg)](#highlights)
[![MiniApp](https://img.shields.io/badge/Mobile-WeChat%20MiniProgram-07C160.svg)](#mobile-sync)

**Mercado Discount Manager** is a native **cross-border ERP desktop suite** built for multi-store, multi-site **Mercado Libre** sellers—paired with a **WeChat Mini Program mobile workspace** and an ultra-lightweight **24/7 OpenWrt headless sync worker**.

Connecting directly to official Mercado Libre APIs across **🇲🇽 Mexico (MLM), 🇧🇷 Brazil (MLB), 🇨🇱 Chile (MLC), 🇨🇴 Colombia (MCO), and 🇦🇷 Argentina (MLA)**, it runs natively on **Windows (x64)** and **macOS (Apple Silicon)** with zero environment setup. It unifies executive analytics, local product vault & CBT publishing, online listing & inventory operations, net-proceeds promotion management, Product Ads optimization, order fulfillment & profit accounting, and multilingual customer service inside a single black-gold native desktop client.

> This repository serves as the **official standalone release distribution & license status channel** (binaries only; no source code). Download the latest installer directly from **[Latest Releases](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)**.

---

## 🗺️ End-to-End ERP Workflow

```mermaid
flowchart LR
    A["📊 Overview Dashboard"] --> B["📝 Listing Vault"]
    B --> C["📦 Online Items"]
    C --> D["🏷️ Promotions Center"]
    D --> E["📣 Product Ads"]
    E --> F["🚚 Order Fulfillment"]
    F --> G["💬 Service Center"]
    G -.-> H["📱 WeChat Mini Program & 24/7 Router Worker"]
```

### Module Overview

| Module | Core Focus | Key Value |
| :--- | :--- | :--- |
| **📊 Overview** | Executive financial-terminal dashboard | Real-time orders, net revenue, net profit, 5-site traffic, store health & to-dos |
| **📝 Listing Vault** | Local millisecond product vault & CBT publisher | Draft prep, batch pricing/sizing/variants, AI title optimization & online write-back |
| **📦 Online Items** | Live catalog operations & item cleaner | Tencent Docs auto stock sync, infraction checks, trends, reviews & zombie cleanup |
| **🚚 Orders** | Fulfillment, SLA tracking & per-order profit | China-holiday CBT SLA countdowns, barcode-safe SKU label stamping & CNY profit |
| **🏷️ Promotions** | Multi-store promo matrix & BuyBox pricing | Authoritative net-proceeds deal math, anti-loss webhook guard & expiry alerts |
| **📣 Product Ads** | Cross-store advertising & ROI diagnostics | Post-ad true net profit, one-click pause bleeding items, campaign creation & CSV |
| **💬 Service Center** | Unified QA, buyer messages & claim mediation | Instant ES/PT ↔ ZH translation, night-shift auto-reply, TTS alerts & dispute tools |
| **📱 Mobile & 24/7** | WeChat Mini Program + headless router worker | Seamless takeover when desktop sleeps; view profits, orders & reply on mobile |

---

<a id="highlights"></a>
## 🌟 Signature Differentiators

### 1. Direct Official API Integration + Mandatory Safety Guardrails
* Connects directly to official Mercado Libre OAuth 2.0 and REST APIs without fragile browser automation or screen scraping.
* Every live mutation—bulk promotion enrollment/edits/exits, listing pauses/deletions, refunds/mediations, and ad changes—requires **explicit two-phase confirmation with clear previews**.
* Includes real-time webhook protection that **automatically exits active promotions on price edits** to prevent negative-margin exposure (with optional auto re-enrollment after price review approval).

### 2. Unified Profit Engine Across All Modules
* Pulls authoritative Mercado Libre net proceeds (net payout, sale fee, official shipping cost) paired with live USD/CNY exchange rates.
* Maintain **SKU purchase costs and per-store label fees** once (via UI, Excel multi-sheet import, or locked per-order overrides), and real CNY net profit & margin automatically flow across **Overview, Listing Vault, Online Items, Orders, Promotions, BuyBox, Product Ads, and the WeChat Mini Program**.

### 3. Seamless Desktop + Mobile + 24/7 Soft-Router Relay
* While your desktop is awake, it pushes fresh snapshots to the mobile gateway; once your computer sleeps or powers off, an ultra-lightweight worker (< 25 MB RAM on OpenWrt) seamlessly takes over order, QA, message, and claim syncing without token conflicts.

### 4. Smart Multi-Channel Alerts (Neural TTS Voice + WeChat Push)
* Built-in store-aware **Chinese neural voice announcements** with debounced queuing announce incoming orders, pre-sales questions, buyer messages, and claims without overlapping.
* Optional **PushPlus WeChat notifications** deliver instant alerts for orders, customer messages, disputes, and promotions expiring within 24 hours.

### 5. Global Multi-Store Sync & Native Black-Gold Desktop UX
* Native desktop performance in a cohesive black-gold theme—fast, non-blocking, and responsive across large multi-store catalogs.
* Global multi-store filter state persists and synchronizes across workspaces, paired with multi-ID/multi-SKU paste search and 4px inline task progress bars.

### 6. Local High-Speed Draft Vault + Online Batch Write-Back
* Edit, price, size, translate, and organize thousands of drafts locally at zero API latency before publishing via CBT, and push selective or combined live updates (price, stock, images, site-routed ES/PT videos & titles, attributes, weight, dimensions) back to active listings.

### 7. Direct Tencent Docs & Spreadsheet Auto Stock Sync
* Reads public Tencent Docs spreadsheets directly alongside Excel/CSV files to compute exact stock plans (pause zero-stock, restock, update) and runs scheduled daily auto-syncs with failure cooldown retries.

### 8. Local AES-GCM Security & One-Click Dual-Platform Updates
* OAuth tokens, app secrets, and credentials are encrypted locally on your machine with **AES-GCM**.
* Built-in automatic release checks and one-click verified upgrades for both Windows (x64) and macOS (arm64).

---

## 🧩 Detailed Module Capabilities

### 1. 📊 Overview Dashboard (Executive Cockpit)

> **Overview**: A financial-terminal landing view consolidating 7/14/30-day multi-store sales, profitability, 5-site traffic, reputation health, ad spend, and urgent action items.

![Overview Dashboard](screenshots/01_overview.png)

* **Synchronized Dual-Track Revenue & 5-Site Visits Chart**: Displays daily order volume, CNY net proceeds, and CNY net profit alongside toggleable daily visit curves for Mexico, Brazil, Chile, Colombia, and Argentina with multi-store filtering.
* **5-Site Dual Analog/Digital Clocks**: Live local time dials for all 5 Latin American markets with automatic day/night indicators and relative calendar-day tags.
* **5-Site Listing Donut Chart**: Instant distribution of active listings across marketplaces.
* **Store Reputation Health & Product Ads Summary**: Audits official seller reputation levels (5-star green to 1-star red), claims, delayed handling, and cancellation rates with automated risk labels, alongside 30-day ad spend, impressions, clicks, units, ACOS, and ROAS.
* **One-Click Action Cards**: Live counters for pending shipments, unanswered customer messages, low-stock items (≤ 3), and promotions expiring within 24 hours—clicking jumps straight to the target workspace.

---

### 2. 📝 Listing Vault (Local Product Vault & CBT Publisher)

> **Overview**: A local high-speed staging hub featuring a responsive **Product Card Grid** for rapid sourcing prep, bulk editing, AI copy optimization, multi-store CBT publishing, and live online write-back.

![Listing Vault Card Grid](screenshots/02_listing_vault.png)

* **Multi-Source Intake & Multi-Dimensional Search**: Create manually, batch-import via Excel/CSV, import purchase costs, or clone existing items; filter by store, site, status, date ranges, custom groups, language-aware cross-lingual title search (ZH/ES/PT/EN), item/CBT IDs, category, price/cost/profit/weight ranges, dimensions, and variants.
* **Visual Product Card Stream**: Compact cards showing thumbnails, variant badges, marketplace tags, quick-copy IDs, Price / Cost / Profit tiles (with negative-margin alerts), weight/dimensions, and variant drill-down.
* **Complete Batch Editing Toolkit**:
  * *Batch Settings*: Adjust price/cost/profit (delta, percentage, or fixed), batch stock, weight (fixed, random range, or delta), manual dimensions, or **weight-based volume estimation**;
  * *More Actions*: Generate or trim variants, batch edit category attributes (auto-aligned with official category schemas), keyword find/replace across titles & descriptions, batch CBT category updates, group copy/move/management, CSV export, image URL pre-check, and safe delete (recycle-bin backup delete, hard delete, or delete-by-filter).
* **AI Title Translation & Differentiation**: Guided 4-step workflow to translate ZH/EN listings into localized ES/PT or rewrite differentiated titles/descriptions to reduce catalog overlap.
* **CBT Batch Publishing & Resume**: Publish across multiple stores with unified listing type (`Premium` / `Classic`), net-proceeds or list-price mode, stock override, variant caps, size charts, warranty, brand override, title/description affixes, progress tracking, and resume support.
* **Online Sync Write-Back**: Push single or combined updates directly from the vault to active Mercado Libre listings—net-proceeds pricing, stock, images, **site-routed Spanish/Portuguese videos & titles**, descriptions, attributes, weight, dimensions, and activate/pause/delete actions.

---

### 3. 📦 Online Items (Live Catalog Operations & Item Cleaner)

> **Overview**: Centralized operational console for live multi-store listings, uniting automated inventory sync, compliance diagnostics, profit simulation, review monitoring, market trends, and bulk zombie-listing cleanup.

![Online Items Console](screenshots/03_online_items.png)

* **Live Multi-Store Catalog Table**: Filter by store, site, status (including low-stock alerts), and multi-term search; inspect SKU, list price, official net proceeds, stock, and unit net profit; batch pause, permanently delete, or export UTF-8 CSV reports.
* **Tencent Docs & Excel/CSV Stock Sync**: Reads public Tencent Docs sheets or local spreadsheets directly to plan zero-stock pauses, restocks, and quantity updates, with support for **scheduled daily automated stock syncing**.
* **Official Infraction Audit & Fee Calculator**: Fetches live official moderation/infraction causes with one-click item jump; calculates live marketplace commission fees, net profit, and break-even pricing.
* **Item Reviews & Bad-Review Monitor**: Loads star ratings and buyer comments with low-star reviews (≤ 3★) surfaced first for immediate quality triage.
* **Official Site Trends**: Pulls Mercado Libre's official Top 50 trending search keywords across all 5 core sites with one-click browser jump to inspect competitor pricing.
* **Embedded Item Compliance & Cleaner Engine**: Scans catalogs by total visits (0 / ≤ 5 / ≤ 10 / ≤ 20), listing quality score, listing age grace period, and policy/moderation subtypes; supports draft caching, 0-visit ID copy/export, guarded full-store wipe mode, and high-concurrency batch deletion.

![Item Compliance & Cleaner](screenshots/04_item_cleaner.png)

---

### 4. 🚚 Order Management (Fulfillment, SLA & Profit Accounting)

> **Overview**: Cross-border fulfillment console combining China-holiday CBT handling countdowns, live FX conversion, per-order profit settlement, barcode-safe SKU label stamping, and dispatch exports.

![Order Management & Profit Settlement](screenshots/05_orders.png)

* **CBT Handling SLA Calendar**: Built-in 2025–2027 Chinese public holidays and adjusted weekend workdays (plus custom exemption dates) combined with listing lead times to compute accurate dispatch countdowns.
* **Per-Order Financial & Profit Settlement**: Combines official gross amount, sale fee, shipping cost, and live FX rates with SKU purchase costs and store label fees to calculate CNY net proceeds, net profit, and cost margin; manual per-order cost overrides lock safely against automated overwrites.
* **Multi-Page Label Splitting & Automatic SKU Stamping**: Splits Mercado Libre PDF shipping labels and detects 1D barcode bounding boxes to stamp clean `SKU*qty` pick lines in non-overlapping whitespace while tracking printed vs. unprinted orders.
* **Batch Copy, Exports & Logistics Audits**: Batch-copy order IDs, pack IDs, shipment IDs, tracking numbers, SKUs, or Excel-ready tables; export profit CSVs and warehouse dispatch Excel files; ingest audited package weight/dimension data, contact buyers directly from orders, and optionally schedule automated category dispatch packaging.

---

### 5. 🏷️ Promotions Center (Promo Matrix, Net-Proceeds Math & BuyBox)

> **Overview**: Dedicated promotion and pricing engine covering official deals, lightning deals, DOD, marketplace campaigns, and seller campaigns—built around authoritative net-proceeds math and anti-loss safeguards.

![Item Promotions Matrix](screenshots/06_promotions.png)

* **Authoritative Net-Proceeds Pricing Engine**: Reads official payout, fixed shipping cost, and fee-rate breakdown to back-calculate deal prices while protecting shipping in full, automatically flagging in-promotion price lock inconsistencies and skipping ineligible items.
* **Multi-Mode Bulk Execution & Targeted ID Ops**: Supports Auto-Detect, Bulk Enroll, Bulk Update, and Bulk Cancel across stores, sites, seller campaigns, and official deals—plus seller campaign creation, item promotion lookup, targeted ID actions, and optional **auto-shutdown after completion**.
* **Official-Style Item Promotions Matrix**: Groups active and candidate promotions per product with side-by-side original vs. discounted prices and post-promo net profit, bulk join/adjust/exit controls, and localized failure explanations from execution history.
* **BuyBox Price-to-Win Scanner**: Evaluates BuyBox status (`winning`, `competing`, `sharing_first_place`) against official Price-to-Win benchmarks and your minimum margin % or minimum CNY profit floor—classifying items as Matchable, Thin Margin, or Loss-Blocked.
* **Anti-Loss Webhook Guard & 24h Expiry Alerts**: Automatically exits old promotions when online prices change and proactively alerts on promotions expiring within 24 hours via dashboard badges, Mini Program to-dos, and WeChat push.

---

### 6. 📣 Product Ads (Campaign Management & Post-Ad Net Profit)

> **Overview**: Cross-store Mercado Libre Product Ads console linking ad metrics with real product costs and BuyBox status to cut wasted spend and scale profitable listings.

![Product Ads Management & Diagnostics](screenshots/07_ads.png)

* **Full-Funnel Ad KPIs**: Aggregates 7–90 day active campaigns, impressions, clicks, CTR, spend, CPC, units sold, CVR, ad sales, ACOS, and ROAS.
* **Automated 5-Tier Item Diagnostics**: Flags every advertised item as `🔴 Bleeding (Spend, 0 Units)`, `🟡 High ACOS`, `🟢 Healthy ROI`, `🔵 Observing`, or `⚪ No Impressions`—with **one-click pause for bleeding items**.
* **True Post-Ad Net Profit (CNY)**: Combines ad spend, ad sales, SKU cost, label fee, and live FX rates to show true profitability after advertising costs.
* **Direct Online Controls & Reporting**: Create new Product Ads campaigns (`Profitability` / `Growth` / `Visibility` strategies), edit daily budgets and target ACOS, batch pause/enroll items, bulk-add site catalogs, jump straight to Online Items or Seller Central, and export full CSV reports.

---

### 7. 💬 Service Center (Multilingual Support, Auto-Reply & Claims)

> **Overview**: Unified inbox for **Pre-Sales Questions**, **Post-Sales Messages**, and **Dispute Claims** with real-time ES/PT ↔ ZH translation, night-shift automation, and dispute risk controls.

![Service Center Multilingual Hub](screenshots/08_service_center.png)

* **Three-in-One Inbox**: Filter by channel, store, site, and unread/pending status; view and upload image attachments; jump directly to linked orders or online listings; send quickly via `Ctrl+Enter`.
* **Real-Time Bi-Directional Translation**: Automatically translates Spanish and Portuguese buyer messages into Chinese; compose replies in Chinese and translate into localized target-site Spanish or Portuguese with one click.
* **Pre-Sales & Night-Shift Auto-Reply**: Configure keyword rules (shipping, stock, authenticity templates included) and off-hours schedules (e.g. 23:00–08:00), strictly enforcing Mercado Libre's single-answer-per-question policy.
* **Claims Risk & Mediation Toolkit**: Highlights claim reasons, return stages, monetary impact, and **whether the claim affects store reputation**; includes proactive anti-dispute care templates and two-phase confirmed actions for **Partial Refund Offers, Full Refunds, and Platform Mediation**.
* **Toast Popups & Neural Voice Alerts**: Announces incoming events by store name with debounced audio playback and one-click mute toggle.

---

<a id="mobile-sync"></a>
### 8. 📱 WeChat Mini Program & 24/7 OpenWrt Router Worker

> **Overview**: Mobile ERP companion and ultra-lightweight always-on relay so your stores remain monitored and actionable even when your computer is off.

![WeChat Mini Program & 24/7 Router Worker](screenshots/09_miniapp.png)

* **WeChat Mini Program (4 Core Pages)**:
  * *Workspace*: Multi-store & multi-site filters, Today / Week / Month (Beijing Time) sales, order count, pending shipments, net proceeds & real profit, plus red-dot counters for QA, Messages, Claims, and 24h Expiring Promos;
  * *Orders Center*: Searchable status tabs with full order drawer (fees, profit breakdown, tracking number, print status, shipping address, line items, and one-tap buyer chat);
  * *Customer Service & Bilingual Chat*: Full QA, post-sales chat, and claim timeline views with automatic Chinese → Spanish/Portuguese translation on send;
  * *QR Code Pairing*: Scan a desktop-generated QR code for encrypted token authentication—no manual secret typing.
* **24/7 Headless OpenWrt Sync Worker**: Ultra-lightweight (< 25 MB RAM) with multi-tenant directory isolation, yielding automatically while desktop is active and taking over syncing, mobile reply execution, and PushPlus alerts when desktop sleeps.

---

### 9. ⚙️ Settings, Multi-Store OAuth2 & Security Foundation

* **Multi-Store & Multi-App OAuth 2.0**: Manage multiple Mercado Libre developer apps and storefronts with custom aliases, automatic token refresh, and expiration notifications.
* **Commercial Licensing & Local Encryption**: Local **AES-GCM** credential storage with multi-machine licensing and periodic security validation.
* **In-App Auto-Updater**: Automatic background checks against this repository's releases with verified one-click upgrade and restart.

---

## 📥 Download & Installation (No Setup Required)

No Python environment or runtime dependencies required. Download pre-built standalone packages directly from **[Latest Releases](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)**:

### Windows (Windows 10 / 11 · x64)
1. Visit **[Latest Releases](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)** and download **`美客多活动管家-Windows-x64-v*.zip`**;
2. Extract the archive to a local folder;
3. Double-click **`美客多活动管家.exe`** to launch.

### macOS (macOS 12+ · Apple Silicon)
1. Visit **[Latest Releases](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)** and download **`美客多活动管家-macOS-arm64-v*.zip`**;
2. Extract and drag **`美客多活动管家.app`** into `/Applications`;
3. Launch directly; future updates can be installed in one click inside the app.

---

## 🛡️ Local Data & Privacy Security

* **Local Data Directories**:
  * **Windows**: `%LOCALAPPDATA%\MercadoDiscountManagerStandalone\data`
  * **macOS**: `~/Library/Application Support/MercadoDiscountManagerStandalone/data`
* **Encrypted Local Credentials**: All OAuth tokens, app secrets, and credentials are encrypted locally via **AES-GCM** and never uploaded; all marketplace requests connect directly from your machine to official Mercado Libre endpoints.
* **Explicit Write Confirmation**: Every live storefront change—promotions, pricing, inventory, ads, or refunds—requires explicit two-phase confirmation prior to submission.
