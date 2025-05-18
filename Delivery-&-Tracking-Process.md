# Overview
>This module handles the logistics of delivering physical donations (clothes, food, educational materials) to orphanages or organizations. It includes delivery scheduling, live tracking, and coordination with pickup and delivery personnel.
---

## Key Features:

### 📦 Delivery Workflow

1. **Scheduling Deliveries**
   - Each donation with physical items creates a new entry in the `deliveries` table.
   - Admin/Staff assigns a pickup and delivery time using the `pickup_delivery_coordination` table.
   - Items are categorized (Clothes, Food, Educational Materials), and status is set to `Pending`.

2. **Tracking Updates**
   - As the delivery progresses, status updates are recorded in the `tracking_updates` table.
   - Examples:
     - "Package left the warehouse"
     - "In Transit"
     - "Delivered"
   - These updates are used to sync the main delivery status for transparency.

---
## 🚗 Coordination & Driver Assignment

### Purpose:
To assign responsible users (volunteers/staff) to perform pickup and delivery tasks and track execution accuracy.

### Step-by-Step Process:
1. System or Admin assigns `pickup_by` and `delivery_by` in the `pickup_delivery_coordination` table.
2. Pickup and delivery locations are saved.
3. Scheduled and actual times are logged for tracking purposes.
4. Status changes from `Scheduled` → `In Progress` → `Completed`.

---
## 🗺️ Live Export to Google Sheets

1. Admin can export the **latest delivery status** per `delivery_id` to Google Sheets using a protected route: `GET /api/tracking-updates/external/export-sheet`
2. Useful for:
- Logistics team reports
- Transparency with donors and partner organizations

---
## ✅ Completion of Delivery

- Once delivery is successful:
- `tracking_updates.status` → `Delivered`
- `deliveries.delivery_status` is updated
- Entry marked as completed in `pickup_delivery_coordination`

---
## 📌 Tables Involved

| Table | Description |
|-------|-------------|
| `deliveries` | Stores core delivery records |
| `tracking_updates` | Logs delivery status updates |
| `pickup_delivery_coordination` | Assigns and tracks who handles the logistics |

---

## 🏁 Conclusion

The delivery module ensures a secure and transparent journey for every donation — from warehouse to recipient — enabling donors and organizations to trust the process and measure impact.

### 📄 View Live Tracking Sheet:
[🟢 Open Google Sheet](https://docs.google.com/spreadsheets/d/1P-fdNyiFwKJpMRT1QbZu619scg-dI6IHDYkM27gV9Oc/edit?gid=0#gid=0)  
*This sheet contains the latest tracking status of all deliveries in real time.*
