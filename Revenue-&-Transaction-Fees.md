## Overview

<div style="color: #4a4a4a; background-color: #f5f5f5; padding: 10px; border-left: 4px solid #ccc; margin-bottom: 15px;">
This module handles financial tracking for the HopeConnect platform. It ensures that every incoming donation, sponsorship, partnership, or emergency campaign contribution is properly logged as revenue. It also calculates and stores any transaction fees deducted from those contributions.
</div>

### Key Features 💰

1. **Revenue Tracking**
   - Record income from multiple sources: general donations, sponsorships, NGO partnerships, and emergency campaigns.
   - Link each revenue entry to its original source by ID.
   - Allow orphanage-specific income tracking.

2. **Transaction Fee Management**
   - Store percentage-based or fixed fees applied to donations.
   - Link transaction fees to donation records.
   - Ensure fee values are independently stored and editable.

3. **External Chart Export (Revenue)**
   - Generate a bar chart of revenue sources using QuickChart API.
   - Share analytics-friendly image links for reports or dashboards.

---

## 1️⃣ Revenue Table

### Description:
Tracks all incoming revenue entries. Each entry is classified by source and may optionally be linked to a specific donation, sponsorship, partner organization, or emergency campaign.

### Implemented Routes:

- **Create Revenue**
  - `POST /api/revenue`
  - Creates a new revenue entry after validating the source ID.

- **Get All Revenue**
  - `GET /api/revenue`
  - Returns a list of all revenue entries.

- **Get Revenue by ID**
  - `GET /api/revenue/:id`
  - Returns one entry, or a message if not found.

- **Update Revenue**
  - `PUT /api/revenue/:id`
  - Updates amount, source, and foreign keys.

- **Delete Revenue**
  - `DELETE /api/revenue/:id`
  - Deletes a revenue entry by ID.

- **Generate Revenue Chart**
  - `GET /api/revenue/chart`
  - Returns a hosted bar chart image URL (via QuickChart API) showing aggregated totals by source.

---

## 2️⃣ Transaction Fees Table

### Description:
Stores transaction fees applied to donation records. This helps maintain platform sustainability and enables transparency in fee deductions.

### Implemented Routes:

- **Create Transaction Fee**
  - `POST /api/transaction-fees`
  - Adds a fee based on donation ID and provided values.

- **Get All Fees**
  - `GET /api/transaction-fees`
  - Returns all transaction fees.

- **Get Fee by ID**
  - `GET /api/transaction-fees/:id`
  - Returns a specific fee entry.

- **Update Transaction Fee**
  - `PUT /api/transaction-fees/:id`
  - Allows changing the percentage or fee amount.

- **Delete Transaction Fee**
  - `DELETE /api/transaction-fees/:id`
  - Deletes a fee record by ID.

---

## 📌 Notes

- Revenue source types are restricted to:
  - `Donation`, `Sponsorship`, `Partnership`, `Emergency Campaign`
- Each revenue record is validated against its linked source.
- The `generateRevenueChart()` helper aggregates and visualizes revenue grouped by source using external API: [QuickChart.io](https://quickchart.io)
