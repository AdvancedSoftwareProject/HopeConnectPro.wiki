The `donor feedback` module allows donors to rate and review organizations once they have donated or sponsored. It creates transparency, credibility, and quality of services based on donor feedback.

![Screenshot 2025-05-17 231842](https://github.com/user-attachments/assets/8d64c3ee-bbcd-49be-ae8e-fc92e653b5f6)

## ✨ Features

* Donors provide an optional **rating (1–5)** and text feedback.
*  Feedback is optionally associated with a **specific organization**.
*  When `review_content` is present, the system uses **Google Cloud Natural Language API** to:
  - Detect **sentiment** (Positive, Neutral, Negative)
  - Detect **entities** (e.g. keywords or names)
*  All feedback is saved in the `donor_feedback` table.

## 🔐 Role-Based Permissions
![Screenshot 2025-05-18 012338](https://github.com/user-attachments/assets/3c5583b6-0639-4710-8d57-2c5e0c7d8b1f)

**Permissions are enforced via middleware:** `verifyToken` + `checkPermission`.

## 🌐 API Endpoints
![Screenshot 2025-05-17 232802](https://github.com/user-attachments/assets/ab976343-c176-435d-a9fd-6c6a527f7213)

## 🧠 Sentiment Analysis Integration


When a donor submits a review with text (`review_content`), the system calls:

```javascript
const result = await analyzeFeedback(review_content);
```

This triggers the Google Cloud Natural Language API, which returns:
```json

{
  "score": 0.8,
  "magnitude": 1.2,
  "sentiment": "Positive",
  "entities": ["organization", "support"]
}
```

## 🛠️ Example Request
POST /api/donor-feedback
```json

{
  "donor_id": 12,
  "organization_id": 5,
  "rating": 5,
  "review_content": "The organization was very helpful and transparent."
}
```

## 📥 Response
```json
{
  "message": "Feedback created successfully",
  "feedback": {
    "id": 7,
    "donor_id": 12,
    "organization_id": 5,
    "rating": 5,
    "review_content": "The organization was very helpful and transparent.",
    "created_at": "2025-05-12T17:12:55.000Z"
  },
  "analysis": {
    "score": 0.9,
    "magnitude": 1.3,
    "sentiment": "Positive",
    "entities": ["organization", "transparent"]
  }
}

```

## ✅ Benefits
* Promotes accountability and transparency

* Enhances organizations by using real feedback

* Fosters trust with prospective donors

* Includes a smart layer with auto sentiment analysis



