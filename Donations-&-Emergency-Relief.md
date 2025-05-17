# 💰 Donations & Emergency Campaigns
##  Purpose

This module handles normal and emergency donation processes. It allows users to donate money to orphanages, sponsor emergency campaigns, and monitor the status of each donation.


## 🧩 Table Structures
### 1. `donations`

Stores standard donations made to orphanages.

![Screenshot 2025-05-18 014919](https://github.com/user-attachments/assets/ce70996f-5fe8-4146-816e-84a253a0f8c2)


### 2. `emergency_campaigns`

Stores emergency relief campaigns that users can support.

![Screenshot 2025-05-18 015014](https://github.com/user-attachments/assets/8c21e663-72b0-4fd0-b53b-30fb53310f44)


### 3. `emergency_donations`

Tracks individual donations linked to emergency campaigns.

![Screenshot 2025-05-18 014728](https://github.com/user-attachments/assets/b6b3d45f-e3d3-41cd-b156-7c489d98156d)



## 🔄 Relationships

* A `donation` belongs to a `user` and optionally to an `orphanage`.
 * An `emergency_donation` belongs to both a `user` and an `emergency_campaign`.
*  One campaign can have many emergency donations.


## 🔐 Role-Based Permissions
![Screenshot 2025-05-18 015056](https://github.com/user-attachments/assets/62f21c53-9451-455f-a393-655c50ee9870)

> Permissions are enforced using middleware: `verifyToken` + `checkPermission`.


## 🌐 API Endpoints

### Donations
![Screenshot 2025-05-18 015129](https://github.com/user-attachments/assets/bc3c39a8-653d-4547-820d-a07521417ab8)


### Emergency Campaigns
![image](https://github.com/user-attachments/assets/8c47f196-e4cd-4626-aeae-ef2c171dcfc8)

### Emergency Donations
![Screenshot 2025-05-18 015236](https://github.com/user-attachments/assets/7b17733a-2319-43ca-9202-e25c5d9dd483)


##  Example: Standard Donation Request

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
## 📥 Example Response

```json
{
  "id": 25,
  "userId": 15,
  "orphanageId": 3,
  "amount": 100,
  "status": "Pending",
  "trackingStatus": "Pending",
  "createdAt": "2025-05-18T12:33:44.000Z"
}
```

## ✅ Key Features

*  Tracks regular donations and urgent donations with status updates.
*  Automatically confirms payments on money donations.
*  Binds donations to campaigns and orphanages.
*  Exports campaign data to Google Sheets.
*  Uses permissions with middleware and role-based access.
