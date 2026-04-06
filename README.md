# Instagram Thrift Creator Store — Database ER Diagram

**Web Dev Cohort 2026 · Databases**

## Assignment timeline

| Milestone | Date & time |
|-----------|-------------|
| Start | Apr 6, 2026, 10:30 AM |
| Due | Apr 6, 2026, 11:59 PM |
| Eval begins | Apr 7, 2026, 12:00 AM |
| Eval ends | Apr 7, 2026, 11:59 PM |

## What this submission is

This repository contains a single **Entity-Relationship (ER) diagram** export for an Instagram-based thrift and handmade store. The design supports:

- **Thrift vs handmade** products via `product_kind` on **PRODUCT** and inventory semantics on **STOCK_LINE** (e.g. unique one-off vs batch fields such as `batch_code` / `batch_made_on`).
- **Stock and variants** (size, color, condition) without cramming everything into one product row.
- **Orders** with **many line items** (**ORDER_LINE** as the junction between **ORDER** and sellable inventory **STOCK_LINE**).
- **Customers** who can place **many orders**.
- **Payment** and **shipping** as separate concerns linked to orders.

## Viewing the diagram

Open **`Instagram-Thrift-Creator-Store-ERD.png`** in this folder (or view it on GitHub). The diagram uses **Crow’s Foot notation** with **PK** / **FK** labels and cardinalities on relationships.

## Entities (summary)

| Entity | Role |
|--------|------|
| **CUSTOMER** | Contact and channel info (e.g. Instagram / WhatsApp), account identity. |
| **ORDER** | One purchase event: status, totals, notes. |
| **ORDER_LINE** | Line items: quantity, price/title snapshots, links **ORDER** → **STOCK_LINE** (and **PRODUCT** where shown). |
| **PRODUCT** | Catalog item: kind (thrift/handmade), listing price, active flag, category. |
| **CATEGORY** | Product taxonomy; optional **parent_category_id** for hierarchy. |
| **STOCK_LINE** | Sellable inventory row: quantity, condition, optional batch metadata, links to **SIZE** / **COLOR**. |
| **SIZE**, **COLOR** | Normalized variant dimensions. |
| **PAYMENT** | Amount, method, status, timestamps, external reference. |
| **SHIPMENT** | Address, carrier, tracking, ship/delivery status and timestamps. |

## Design notes

- **Many-to-many** between orders and concrete sellable SKUs is modeled through **ORDER_LINE** and **STOCK_LINE**, not by duplicating product rows per order.
- **Condition** is stored on **STOCK_LINE** (where it applies per physical unit or variant), not only on the abstract **PRODUCT**.
- **Snapshots** on **ORDER_LINE** preserve what the customer was charged and what the line was called at checkout if catalog text or price changes later.

---

*Submission: image export of ER diagram + short README (this file).*
