## Overview

The **Revenue** and **Transaction Fees** modules handle the financial core of the HopeConnect platform.  
They ensure that all incoming donations, sponsorships, and partnership incomes are logged accurately, and any applied transaction fees are recorded for accountability and transparency.


---

## Revenue System 📈

The **Revenue** model captures and categorizes income based on its source.  
It provides a structured way to analyze how much funding is coming from donations, sponsorships, partnerships, and emergency campaigns.

### Key Features 🔑

- Categorizes income based on source: `Donation`, `Sponsorship`, `Partnership`, `Emergency Campaign`.
- Links revenue records to their specific origin using foreign keys (`donation_id`, `sponsorship_id`, etc.).
- Tracks total amounts received and links them optionally to orphanages.
- Generates external visual analytics (bar chart) via QuickChart API.
---

### Supported Endpoints:
| Method | Route                        | Description                      |
|--------|------------------------------|----------------------------------|
| POST   | `/api/revenue`               | Create a new revenue record.     |
| GET    | `/api/revenue`               | Retrieve all revenues.           |
| GET    | `/api/revenue/:id`           | Retrieve a specific revenue.     |
| PUT    | `/api/revenue/:id`           | Update a revenue record.         |
| DELETE | `/api/revenue/:id`           | Delete a revenue record.         |
| GET    | `/api/revenue/chart`         | Generate chart (external API).   |

---

## Transaction Fees System 💳

The **Transaction Fees** module logs any percentage-based or fixed service fees deducted from donation amounts.  
This module enhances platform sustainability and keeps financial records transparent.

### Key Features 🔐

- Tracks both `fee_percentage` and `fee_amount` deducted from donations.
- Links each fee entry directly to a record in `emergency_donations`.
- Enables easy updates and deletions of fees for correction or audits.
- Tested successfully via Postman to confirm reliability.

### Supported Endpoints:
| Method | Route                                 | Description                        |
|--------|----------------------------------------|------------------------------------|
| POST   | `/api/transaction-fees`               | Create a new transaction fee.      |
| GET    | `/api/transaction-fees`               | Retrieve all transaction fees.     |
| GET    | `/api/transaction-fees/:id`           | Retrieve a specific fee.           |
| PUT    | `/api/transaction-fees/:id`           | Update an existing fee.            |
| DELETE | `/api/transaction-fees/:id`           | Delete a fee record.               |

---
## Visual Chart Example 📊

A revenue bar chart is generated using external API `QuickChart.io`, based on total revenue per source:

- Donations
- Sponsorships
- Partnerships
- Emergency Campaigns

![Revenue Chart](https://drive.google.com/uc?export=view&id=1Cs62hH6TPRUmHnSZX8RzygyTNx9Kxjt1)  
*Figure: Revenue distribution per source*

---

## Revenue Table Snapshot 📋

The following screenshot shows a sample of the revenue records stored in the database.

![Revenue Table](https://drive.google.com/uc?export=view&id=13F0t1hKgQiifOuk32A64kTUPhdhIFz1z)  
*Figure: Revenue table view (from database)*