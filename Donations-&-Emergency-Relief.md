# 💰 Donations & Emergency Campaigns

This module handles both standard and emergency donation processes. It allows users to donate to orphanages, support emergency campaigns, and monitor the status of each donation.

---

## 🧩 Table Structures

### 1. `donations`

Stores standard donations made to orphanages.

| Column           | Type              | Description                             |
|------------------|-------------------|-----------------------------------------|
| id               | Integer           | Primary key                             |
| userId           | Integer (FK)      | References `users` table                |
| orphanageId      | Integer (FK)      | References `orphanages` table           |
| category         | Enum              | `General Fund`, `Education Support`, `Medical Aid` |
| amount           | Decimal           | Amount donated                          |
| donationType     | Enum              | `Money`, `Clothes`, `Food`, `Educational Materials` |
| fundCategory     | Enum              | Optional fund classification            |
| description      | Text              | Optional details                        |
| usageDetails     | Text              | Optional usage info                     |
| donationDate     | Date              | Default: now                            |
| status           | Enum              | `Pending`, `Completed`, `Cancelled`     |
| trackingStatus   | Enum              | `Pending`, `Completed`, `Used`          |

---

### 2. `emergency_campaigns`

Stores emergency relief campaigns that users can support.

| Column           | Type              | Description                             |
|------------------|-------------------|-----------------------------------------|
| id               | Integer           | Primary key                             |
| campaign_name    | String            | Name of the campaign                    |
| description      | Text              | Details about the campaign              |
| target_amount    | Decimal           | Goal amount to raise                    |
| amount_raised    | Decimal           | Automatically updated                   |
| start_date       | Date              | Campaign start                          |
| end_date         | Date              | Optional end date                       |
| status           | Enum              | `Active`, `Completed`, `Expired`        |

---

### 3. `emergency_donations`

Tracks individual donations linked to emergency campaigns.

| Column        | Type         | Description                              |
|---------------|--------------|------------------------------------------|
| id            | Integer      | Primary key                              |
| donor_id      | Integer (FK) | References `users` table                 |
| campaign_id   | Integer (FK) | References `emergency_campaigns` table   |
| amount        | Decimal      | Amount donated                           |
| donation_date | Date         | Default: now                             |

---

## 🔄 Relationships

- A `donation` belongs to a `user` and optionally to an `orphanage`.
- An `emergency_donation` belongs to both a `user` and an `emergency_campaign`.
- One campaign can have many emergency donations.

---

## 🔐 Role-Based Permissions

| Role     | Action                               | Notes                               |
|----------|--------------------------------------|-------------------------------------|
| Donor    | Create donations                     | Must be logged in                   |
| Donor    | View own donations                   | Includes emergency and normal       |
| Admin    | Manage all donations and campaigns   | Can edit/delete campaigns           |
| Staff    | View orphanage-specific donations    | Via filtered orphanage ID           |

> Permissions are enforced using middleware: `verifyToken` + `checkPermission`.

---

## 🌐 API Endpoints

### Donations
| Method | Endpoint                                       | Description                              |
|--------|------------------------------------------------|------------------------------------------|
| GET    | `/donations`                                   | View all donations (admin only)          |
| GET    | `/donations/:id`                               | Get specific donation                    |
| POST   | `/donations`                                   | Create a new donation                    |
| PUT    | `/donations/:id`                               | Update existing donation                 |
| DELETE | `/donations/:id`                               | Delete donation                          |
| GET    | `/users/:userId/donations`                     | Get all donations by user                |
| GET    | `/orphanages/:orphanageId/donations`           | Get donations for orphanage              |
| PUT    | `/donations/:id/status`                        | Update donation status                   |
| POST   | `/donations/:donationId/verify-payment`        | Verify donation payment (Money only)     |

### Emergency Campaigns
| Method | Endpoint                                       | Description                              |
|--------|------------------------------------------------|------------------------------------------|
| GET    | `/emergency-campaigns`                         | Get all campaigns                        |
| POST   | `/emergency-campaigns`                         | Create new campaign                      |
| PUT    | `/emergency-campaigns/:id`                     | Update campaign (admin only)             |
| DELETE | `/emergency-campaigns/:id`                     | Delete campaign (admin only)             |
| GET    | `/emergency-campaigns/export-to-sheets`        | Export campaigns to Google Sheets        |
| GET    | `/emergency-campaigns/fetch-external`          | Fetch disasters from external API        |

### Emergency Donations
| Method | Endpoint                                       | Description                              |
|--------|------------------------------------------------|------------------------------------------|
| GET    | `/emergency-donations`                         | View all emergency donations             |
| GET    | `/emergency-donations/user/:userId`            | Get by donor                             |
| GET    | `/emergency-donations/:id`                     | Get by ID                                |
| POST   | `/emergency-donations`                         | Create emergency donation                |
| PUT    | `/emergency-donations/:id`                     | Update donation                          |
| DELETE | `/emergency-donations/:id`                     | Delete donation                          |

---

## 📌 Example: Standard Donation Request

```json
POST /donations

{
  "userId": 15,
  "orphanageId": 3,
  "category": "Education Support",
  "amount": 100,
  "donationType": "Money",
  "description": "For school supplies",
  "fundCategory": "Education Support",
  "usageDetails": "To buy books for 3 children",
  "transactionId": "PAY123456ABC"
}
