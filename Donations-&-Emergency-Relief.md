# 💰 Donations & Emergency Relief

## 📌 Purpose

This module handles both routine donations to orphanages and emergency campaigns on the basis of exigent needs. It enables users to contribute, track donation status, and make routine or ad-hoc relief campaign contributions. With role-based access control integrated, payment validation through automation, and campaign progress analysis, it forms an essential support for the platform's donation framework.****
---

## 🧩 Table Structures

### 1. `donations`

Stores standard donations made to orphanages.  
![donations table](https://github.com/user-attachments/assets/d8b51020-63f8-492e-9940-7471d98d3273)

**Fields Description:**
- `id`: Unique identifier for each donation
- `userId`: Reference to donor (user)
- `orphanageId`: Reference to the receiving orphanage
- `category`: Donation category (General Fund, Education Support, Medical Aid)
- `amount`: Value of the donation
- `donationType`: Money, Clothes, Food, Educational Materials
- `description`: Optional donation details
- `fundCategory`: Additional categorization (same values as category)
- `usageDetails`: Optional notes about how donation will be used
- `status`: Current state of donation (Pending, Completed, Cancelled)
- `trackingStatus`: Tracks usage progress (Pending, Used, Completed)

**Business Rules:**
- If donationType is "Money", payment validation might be needed
- Donations are defaulted to `Pending` until processing

---

### 2. `emergency_campaigns`

Proclaims emergency campaigns that can be donated to by users.  
![emergency_campaigns](https://github.com/user-attachments/assets/f20b42bc-a07e-4c75-aab8-b3904335e161)

**Fields Description:**
- `id`: Unique ID for the campaign
- `campaign_name`: Title of the campaign
- `description`: Purpose and scope of the campaign
- `target_amount`: Financial goal
- `amount_raised`: Accumulated donations so far
- `start_date`: Campaign launch date
- `end_date`: Optional end date
- `status`: Campaign state (Active, Completed, Expired)
- `created_at`: Record creation timestamp

**Business Rules:**
- Admins create and remove campaigns
- Editing a campaign is not allowed when it is in Completed or Expired status

---

### 3. `emergency_donations`

Logs individual donations linked to emergency campaigns.  
![emergency_donations](https://github.com/user-attachments/assets/45986682-b5c1-4d64-81da-9dcdb1beec1f)

**Fields Description:**
- `id`: Unique identifier
- `donor_id`: Linked user
- `campaign_id`: Linked emergency campaign
- `amount`: Donated amount
- `donation_date`: Timestamp of donation
- `created_at`: Record creation time

**Business Rules:**
- A user may donate to any active campaign
- Each donation belongs to a specific campaign and donor

---

## 🔄 Relationships

- A `donation` belongs to a `user` and optionally to an `orphanage`
- An `emergency_donation` belongs to both a `user` and an `emergency_campaign`
- An `emergency_campaign` can have many `emergency_donations`

---

## 🔐 Permissions & Security

| Role  | Action                             | Notes                          |
|-------|------------------------------------|--------------------------------|
| Donor | Create donations                   | Authenticated via token        |
| Donor | View own donation history          | `/users/:id/donations`         |
| Admin | Create/edit/delete campaigns       | `/emergency-campaigns`         |
| Admin | Export campaigns to Google Sheets  | External API integration       |

> All routes protected by: `verifyToken` + `checkPermission`

---

## 🌐 API Endpoints

### Donations
- `GET /donations`
- `GET /donations/:id`
- `POST /donations`
- `PUT /donations/:id`
- `DELETE /donations/:id`
- `PUT /donations/:id/status`
- `POST /donations/:donationId/verify-payment`

### Emergency Campaigns
- `GET /emergency-campaigns`
- `POST /emergency-campaigns`
- `PUT /emergency-campaigns/:id`
- `DELETE /emergency-campaigns/:id`
- `GET /emergency-campaigns/export-to-sheets`

### Emergency Donations
- `GET /emergency-donations`
- `GET /emergency-donations/user/:userId`
- `GET /emergency-donations/:id`
- `POST /emergency-donations`
- `PUT /emergency-donations/:id`
- `DELETE /emergency-donations/:id`

---

## 📤 Example Request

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
```
##✅ Key Features
* Maps regular and emergency donations
* Tracks the status of payment for cash donations
* Associations donations with orphanages and donors
* Exports emergency campaign data to Google Sheets
* Enables tracking of real-time campaign progress