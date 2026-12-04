[简体中文](README.md) | English

# Mercado Discount Manager — Cross-Border Mercado Libre ERP Suite

[![Latest Release](https://img.shields.io/github/v/release/Minv5/mercado-discount-manager-releases?color=brightgreen&label=Latest%20Release)](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%20arm64-informational.svg)](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)
[![Official API](https://img.shields.io/badge/API-Mercado%20Libre%20Official-FFE600.svg)](#highlights)
[![MiniApp](https://img.shields.io/badge/Mobile-WeChat%20MiniProgram-07C160.svg)](#mobile-sync)

A native cross-border **ERP desktop suite** built for multi-store **Mercado Libre** sellers, paired with a **WeChat Mini Program mobile workspace**. Connecting directly to official Mercado Libre APIs across **🇲🇽 Mexico (MLM), 🇧🇷 Brazil (MLB), 🇨🇱 Chile (MLC), 🇨🇴 Colombia (MCO), and 🇦🇷 Argentina (MLA)**, it runs natively on **Windows (x64)** and **macOS (Apple Silicon)** with zero setup.

> Official standalone release & auto-update channel (binaries only; no source code). Get the latest build from **[Latest Releases](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)**.

---

## 🖼️ Product Gallery (Click Any Screenshot to View Full Resolution)

<table>
  <tr>
    <td align="center" width="33%">
      <a href="screenshots/01_overview.png"><img src="screenshots/01_overview.png" alt="Overview Dashboard" width="100%"></a><br/>
      <sub><b>1. Overview</b> · Dual-Track Trends & 5-Site Clocks</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/02_listing_vault.png"><img src="screenshots/02_listing_vault.png" alt="Listing Vault" width="100%"></a><br/>
      <sub><b>2. Listing Vault</b> · Card Grid & Batch Prep</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/03_online_items.png"><img src="screenshots/03_online_items.png" alt="Online Items" width="100%"></a><br/>
      <sub><b>3. Online Items</b> · Profit & Auto Stock Sync</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="screenshots/04_item_cleaner.png"><img src="screenshots/04_item_cleaner.png" alt="Item Cleaner" width="100%"></a><br/>
      <sub><b>4. Item Cleaner</b> · Compliance & Sales Guard</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/05_orders.png"><img src="screenshots/05_orders.png" alt="Order Management" width="100%"></a><br/>
      <sub><b>5. Orders</b> · SLA Countdowns & Per-Order Profit</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/06_promotions.png"><img src="screenshots/06_promotions.png" alt="Promotions Matrix" width="100%"></a><br/>
      <sub><b>6. Promotions</b> · Matrix & Net-Proceeds Math</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="screenshots/07_ads.png"><img src="screenshots/07_ads.png" alt="Product Ads" width="100%"></a><br/>
      <sub><b>7. Product Ads</b> · Diagnostics & Post-Ad Profit</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/08_service_center.png"><img src="screenshots/08_service_center.png" alt="Service Center" width="100%"></a><br/>
      <sub><b>8. Service Center</b> · ES/PT Translation & Claims</sub>
    </td>
    <td align="center" width="33%">
      <a href="screenshots/09_miniapp.png"><img src="screenshots/09_miniapp.png" alt="WeChat Mini Program" width="100%"></a><br/>
      <sub><b>9. Mini Program</b> · Mobile Profit, Orders & Chat</sub>
    </td>
  </tr>
</table>

---

<a id="highlights"></a>
## 🌟 Signature Highlights

* **Direct Official API + Two-Phase Safety Guardrails**: 100% official Mercado Libre integration with mandatory preview & confirmation before any live write, plus automatic anti-loss promotion exit on price edits.
* **Unified End-to-End Profit Engine**: Combines official net proceeds, sale fees, shipping costs, and live FX rates with your SKU purchase costs & store label fees—calculating real CNY net profit across **Overview, Listing Vault, Online Items, Orders, Promotions, Product Ads, and Mobile**.
* **Native Deep-Green & Gold UX + Global Multi-Store Sync**: Smooth, non-blocking desktop client with persistent cross-module multi-store filtering and multi-ID / multi-SKU batch search.
* **Desktop + WeChat Mini Program Companion**: Pair securely via QR code to monitor Today / Week / Month net profit, inspect full order drawers, and reply to buyers with automatic ES/PT translation from your phone.
* **Smart Voice & WeChat Alerts + Auto Stock Sync**: Store-aware neural voice announcements, PushPlus WeChat alerts (orders, QA, messages, claims & 24h expiring promos), and direct Tencent Docs / Excel scheduled inventory syncing.

---

## 🧩 Core Modules

### 1. 📊 Overview Dashboard (Executive Cockpit)
Consolidates multi-store performance, traffic, reputation health, and urgent to-dos in one glance.
* **Dual-Track Revenue & 5-Site Visits**: Filter 7 / 14 / 30-day trends across stores, pairing daily orders, CNY net proceeds, and net profit with toggleable 5-site visit curves.
* **5-Site Dual Clocks & Listing Donut**: Live local clocks with day/night indicators for all 5 Latin American markets alongside active catalog distribution.
* **Reputation Health & Action Cards**: Tracks official seller levels, claims/delay/cancellation rates, 30-day ad ROI, and clickable counters for pending shipments, unread messages, low stock (≤ 3), and 24h expiring promos.

### 2. 📝 Listing Vault (Local Product Vault & CBT Publisher)
High-speed local staging vault with a visual Product Card Grid decoupling sourcing edits from live publishing.
* **Multi-Source Intake & Cross-Lingual Search**: Manual creation, Excel/CSV batch import, cost import, and cloning; filter by ZH/ES/PT/EN titles, groups, categories, and price/cost/profit/weight ranges.
* **Complete Batch Toolkit**: Batch price/stock/weight/volume estimation, variant generation & trimming, official category attribute editing, keyword replacement, image pre-checks, and 4-step **AI title translation & differentiation**.
* **CBT Publishing & Live Online Write-Back**: Multi-store resumable publishing plus direct batch updates to live listings (net-proceeds pricing, stock, images, site-routed ES/PT videos & titles).

### 3. 📦 Online Items (Live Operations & Item Cleaner)
Centralized catalog console combining automated stock sync, compliance audits, market trends, and zombie-item cleanup.
* **Tencent Docs & Spreadsheet Auto Stock Sync**: Reads public Tencent Docs sheets or Excel/CSV files to auto-pause zero-stock SKUs, restock, and run daily scheduled syncs.
* **Infractions, Fee Calculator, Trends & Reviews**: Inspect live moderation causes, simulate category fees and break-even prices, browse official Top 50 site trends, and triage bad reviews (≤ 3★) first.
* **Embedded Compliance & Item Cleaner**: Filter by 0/low visits, quality score, grace period, and moderation subtypes with built-in protection for active selling items, guarded wipe mode, and high-concurrency batch deletion.

### 4. 🚚 Order Management (Fulfillment, SLA & Profit)
End-to-end fulfillment workspace combining accurate CBT handling timers, label stamping, and per-order accounting.
* **China-Holiday CBT SLA Calendar**: Built-in 2025–2027 Chinese public holidays and adjusted workdays for accurate dispatch countdowns.
* **Per-Order Profit Settlement**: Breaks down gross sales, fees, shipping, SKU costs, and label fees into CNY net profit & margin with lockable manual cost overrides.
* **Barcode-Safe SKU Label Stamping & Exports**: Splits multi-page PDF shipping labels and stamps clean `SKU*qty` pick lines without covering barcodes, tracks printed orders, and exports profit CSVs & dispatch Excel sheets.

### 5. 🏷️ Promotions Center (Matrix, Net-Proceeds Math & BuyBox)
Multi-store promotion engine built around authoritative net-proceeds deal pricing and margin protection.
* **Authoritative Net-Proceeds Pricing**: Protects fixed shipping in full when back-calculating deal prices, flagging price-lock inconsistencies and skipping ineligible items automatically.
* **Official-Style Item Promotions Matrix**: Displays active and eligible campaigns per product with side-by-side discounted prices, post-promo net profit, bulk join/edit/exit actions, and clear failure reasons.
* **BuyBox Scanner & Anti-Loss Safeguards**: Scans Price-to-Win against your profit floor (Matchable / Thin Margin / Loss-Blocked), auto-exits old promos on price edits, and alerts on 24h expiring deals.

### 6. 📣 Product Ads (Campaign Control & Post-Ad Profit)
Cross-store Product Ads console tying ad metrics directly to SKU costs and BuyBox status.
* **Full KPIs & 5-Tier Item Diagnostics**: Tracks 7–90 day impressions, clicks, CTR, spend, CPC, units, CVR, ACOS, and ROAS—flagging `🟢 Healthy`, `🟡 High ACOS`, and `🔴 Bleeding` items with **one-click pause for bleeders**.
* **True Post-Ad Net Profit**: Calculates true CNY net profit per advertised item after ad spend, purchase cost, and label fees.
* **Direct Campaign Controls & Exports**: Create campaigns, adjust daily budgets & target ACOS, bulk-add site catalogs, jump straight to Online Items or Seller Central, and export full CSV analytics.

### 7. 💬 Service Center (Multilingual Support & Claims)
Unified inbox for **Pre-Sales Questions, Post-Sales Messages, and Claims** built for seamless ES/PT communication.
* **Bi-Directional ES/PT ↔ ZH Translation**: Auto-translates buyer messages into Chinese and converts Chinese replies into localized Spanish or Portuguese in one click, with image attachments and order/item jump links.
* **Pre-Sales & Night-Shift Auto-Reply**: Keyword-triggered off-hours auto-replies adhering strictly to Mercado Libre's single-answer policy.
* **Claims Risk & Voice Alerts**: Highlights claim causes, return stages, and **store reputation impact**, supports confirmed partial/full refunds or platform mediation, and announces new events by store via neural TTS.

<a id="mobile-sync"></a>
### 8. 📱 WeChat Mini Program & Security Foundation
Mobile ERP companion backed by multi-store OAuth 2.0 management and verified auto-updates.
* **Mobile Workspace & Bilingual Chat**: Pair via QR code to inspect Today/Week/Month net profit, unread to-dos, full order profit drawers, and send auto-translated ES/PT replies from mobile.
* **Multi-Store & Multi-App OAuth 2.0**: Supports multiple Mercado Libre apps and storefronts with custom aliases, automatic token refresh, and expiry alerts.
* **One-Click Auto-Updates**: Automatically checks this repository for new releases and upgrades safely in one click.

---

## 📥 Download & Installation (No Setup Required)

Download ready-to-run standalone packages from **[Latest Releases](https://github.com/Minv5/mercado-discount-manager-releases/releases/latest)** (no Python installation required):

* **Windows (Windows 10/11 · x64)**: Download `美客多活动管家-Windows-x64-v*.zip` → Unzip → Double-click **`美客多活动管家.exe`**.
* **macOS (macOS 12+ · Apple Silicon)**: Download `美客多活动管家-macOS-arm64-v*.zip` → Unzip → Drag **`美客多活动管家.app`** into `/Applications`.

---

## 🛡️ Local Data & Privacy Security

* **Local Data Paths**: `%LOCALAPPDATA%\MercadoDiscountManagerStandalone\data` (Windows) · `~/Library/Application Support/MercadoDiscountManagerStandalone/data` (macOS).
* **Encrypted Local Credentials**: All OAuth tokens and secrets are stored locally using **AES-GCM** encryption; all marketplace traffic connects directly from your machine to official Mercado Libre APIs.
* **Explicit Write Confirmation**: Every live change to prices, promotions, inventory, ad budgets, or refunds requires explicit two-phase confirmation.
