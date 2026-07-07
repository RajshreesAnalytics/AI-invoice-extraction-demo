# AI Invoice Extraction Demo 🧾

An AI-powered invoice data extraction agent built using Google Antigravity CLI as part of Kaggle's 5-Day AI Agents Course with Google.

---

## What This Project Does

This agent automatically extracts structured data from invoice images — eliminating manual data entry and catching calculation errors that humans might miss.

**Input:** Invoice images (PNG/JPG)  
**Output:** Structured JSON and CSV files ready for Excel or database use

---

## Key Features

- ✅ Automatically extracts invoice data from images (Invoice No, Date, Vendor, Amount, Items)
- ✅ Independently detects subtotal/total mismatches — caught a $40 discrepancy in inv1 where subtotal was $400 but total showed $440
- ✅ Exports clean structured data in both JSON and CSV formats
- ✅ No manual data entry required

---

## The Problem It Solves

Data analysts spend significant time manually extracting data from invoices, receipts, and financial documents. This is:
- Time-consuming
- Error-prone
- Repetitive

This AI agent handles extraction AND validation automatically — catching inconsistencies a tired human reviewer might miss.

---

## Dataset

The extracted dataset (`invoices_data.csv`) contains:

| Column | Description |
|--------|-------------|
| invoice_id | Unique invoice identifier |
| invoice_number | Invoice number |
| type | Invoice type (Invoice / Commercial Invoice) |
| date | Invoice date |
| due_date | Payment due date |
| vendor_name | Vendor/seller name |
| bill_to_name | Buyer name |
| bill_to_company | Buyer company |
| item_description | Item/service description |
| item_unit_price | Unit price |
| item_qty | Quantity |

---

## Tech Stack

- Google Antigravity CLI
- Gemini Vision (multimodal image reading)
- Python
- JSON / CSV output

---

## Built By

**Rajshree Gupta** | Data Analyst  
GitHub: [RajshreesAnalytics](https://github.com/RajshreesAnalytics)  
YouTube: [TheData_plug](https://www.youtube.com/@TheData_plug)

---

*Built as part of Kaggle's 5-Day AI Agents Course with Google (Day 2 — June 2026)*
