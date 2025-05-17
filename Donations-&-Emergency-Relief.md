<html>
<body>
<!--StartFragment--><html><head></head><body><h1>💰 Donations &amp; Emergency Relief</h1>
<h2>📌 Purpose</h2>
<p>This module handles both <strong>standard donations</strong> to orphanages and <strong>emergency campaigns</strong> in response to urgent needs. It enables users to contribute, track their donation status, and support ongoing or one-time relief campaigns. With built-in role-based access, automated payment verification, and campaign progress monitoring, it serves as a vital pillar in the donation infrastructure of the platform.</p>
<hr>
<h2>🧩 Table Structures</h2>
<h3>1. <code inline="">donations</code></h3>
<p>Stores standard donations made to orphanages.</p>
<p><img src="https://github.com/user-attachments/assets/d8b51020-63f8-492e-9940-7471d98d3273" alt="donations table"></p>
<h4>Fields Description:</h4>
<ul>
<li>
<p><code inline="">id</code>: Unique identifier for each donation</p>
</li>
<li>
<p><code inline="">userId</code>: Reference to donor (user)</p>
</li>
<li>
<p><code inline="">orphanageId</code>: Reference to the receiving orphanage</p>
</li>
<li>
<p><code inline="">category</code>: Donation category (General Fund, Education Support, Medical Aid)</p>
</li>
<li>
<p><code inline="">amount</code>: Value of the donation</p>
</li>
<li>
<p><code inline="">donationType</code>: Money, Clothes, Food, Educational Materials</p>
</li>
<li>
<p><code inline="">description</code>: Optional donation details</p>
</li>
<li>
<p><code inline="">fundCategory</code>: Additional categorization (same values as category)</p>
</li>
<li>
<p><code inline="">usageDetails</code>: Optional notes about how donation will be used</p>
</li>
<li>
<p><code inline="">status</code>: Current state of donation (Pending, Completed, Cancelled)</p>
</li>
<li>
<p><code inline="">trackingStatus</code>: Tracks usage progress (Pending, Used, Completed)</p>
</li>
</ul>
<h4>Business Rules:</h4>
<ul>
<li>
<p>If donationType is "Money", payment validation might be needed</p>
</li>
<li>
<p> Donations are defaulted to <code inline="">Pending</code>  until processing</p>
</li>
</ul>
<hr>
<h3>2. <code inline="">emergency_campaigns</code></h3>
<p>Proclaims emergency campaigns that can be donated to by users.</p>
<p><img src="https://github.com/user-attachments/assets/f20b42bc-a07e-4c75-aab8-b3904335e161" alt="emergency_campaigns"></p>
<h4>Fields Description:</h4>
<ul>
<li>
<p><code inline="">id</code>: Unique ID for the campaign</p>
</li>
<li>
<p><code inline="">campaign_name</code>: Title of the campaign</p>
</li>
<li>
<p><code inline="">description</code>: Purpose and scope of the campaign</p>
</li>
<li>
<p><code inline="">target_amount</code>: Financial goal</p>
</li>
<li>
<p><code inline="">amount_raised</code>: Accumulated donations so far</p>
</li>
<li>
<p><code inline="">start_date</code>: Campaign launch date</p>
</li>
<li>
<p><code inline="">end_date</code>: Optional end date</p>
</li>
<li>
<p><code inline="">status</code>: Campaign state (Active, Completed, Expired)</p>
</li>
<li>
<p><code inline="">created_at</code>: Record creation timestamp</p>
</li>
</ul>
<h4>Business Rules:</h4>
<ul>
<li>
<p>Admins create and remove campaigns</p>
</li>
<li>
<p>Editing a campaign is not allowed when it is in Completed or Expired status</p>
</li>
</ul>
<hr>
<h3>3. <code inline="">emergency_donations</code></h3>
<p>Logs individual donations linked to emergency campaigns.</p>
<p><img src="https://github.com/user-attachments/assets/45986682-b5c1-4d64-81da-9dcdb1beec1f" alt="emergency_donations"></p>
<h4>Fields Description:</h4>
<ul>
<li>
<p><code inline="">id</code>: Unique identifier</p>
</li>
<li>
<p><code inline="">donor_id</code>: Linked user</p>
</li>
<li>
<p><code inline="">campaign_id</code>: Linked emergency campaign</p>
</li>
<li>
<p><code inline="">amount</code>: Donated amount</p>
</li>
<li>
<p><code inline="">donation_date</code>: Timestamp of donation</p>
</li>
<li>
<p><code inline="">created_at</code>: Record creation time</p>
</li>
</ul>
<h4>Business Rules:</h4>
<ul>
<li>
<p>A user may donate to any active campaign</p>
</li>
<li>
<p>Each donation belongs to a specific campaign and donor</p>
</li>
</ul>
<hr>
<h2>🔄 Relationships</h2>
<ul>
<li>
<p>A <code inline="">donation</code> belongs to a <code inline="">user</code> and optionally to an <code inline="">orphanage</code></p>
</li>
<li>
<p>An <code inline="">emergency_donation</code> belongs to both a <code inline="">user</code> and an <code inline="">emergency_campaign</code></p>
</li>
<li>
<p>An <code inline="">emergency_campaign</code> can have many <code inline="">emergency_donations</code></p>
</li>
</ul>
<hr>
<h2>🔐 Permissions &amp; Security</h2>

Role | Action | Notes
-- | -- | --
Donor | Create donations | Authenticated via token
Donor | View own donation history | /users/:id/donations
Admin | Create/edit/delete campaigns | /emergency-campaigns
Admin | Export campaigns to Google Sheets | External API integration


<blockquote>
<p>All routes protected by: <code inline="">verifyToken</code> + <code inline="">checkPermission</code></p>
</blockquote>
<hr>
<h2>🌐 API Endpoints</h2>
<h3>Donations</h3>
<ul>
<li>
<p><code inline="">GET /donations</code></p>
</li>
<li>
<p><code inline="">GET /donations/:id</code></p>
</li>
<li>
<p><code inline="">POST /donations</code></p>
</li>
<li>
<p><code inline="">PUT /donations/:id</code></p>
</li>
<li>
<p><code inline="">DELETE /donations/:id</code></p>
</li>
<li>
<p><code inline="">PUT /donations/:id/status</code></p>
</li>
<li>
<p><code inline="">POST /donations/:donationId/verify-payment</code></p>
</li>
</ul>
<h3>Emergency Campaigns</h3>
<ul>
<li>
<p><code inline="">GET /emergency-campaigns</code></p>
</li>
<li>
<p><code inline="">POST /emergency-campaigns</code></p>
</li>
<li>
<p><code inline="">PUT /emergency-campaigns/:id</code></p>
</li>
<li>
<p><code inline="">DELETE /emergency-campaigns/:id</code></p>
</li>
<li>
<p><code inline="">GET /emergency-campaigns/export-to-sheets</code></p>
</li>
</ul>
<h3>Emergency Donations</h3>
<ul>
<li>
<p><code inline="">GET /emergency-donations</code></p>
</li>
<li>
<p><code inline="">GET /emergency-donations/user/:userId</code></p>
</li>
<li>
<p><code inline="">GET /emergency-donations/:id</code></p>
</li>
<li>
<p><code inline="">POST /emergency-donations</code></p>
</li>
<li>
<p><code inline="">PUT /emergency-donations/:id</code></p>
</li>
<li>
<p><code inline="">DELETE /emergency-donations/:id</code></p>
</li>
</ul>
<hr>
<h2>📤 Example Request</h2>
<pre><code class="language-json">POST /donations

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
</code></pre>
<h2>📥 Example Response</h2>
<pre><code class="language-json">{
  "id": 25,
  "userId": 15,
  "orphanageId": 3,
  "amount": 100,
  "status": "Pending",
  "trackingStatus": "Pending",
  "createdAt": "2025-05-18T12:33:44.000Z"
}
</code></pre>
<hr>
<h2>✅ Key Features</h2>
<ul>
<li>
<p>Tracks both general and emergency donations</p>
</li>
<li>
<p>Verifies payment status for monetary donations</p>
</li>
<li>
<p>Connects donations with orphanages and donors</p>
</li>
<li>
<p>Exports emergency campaign data to Google Sheets</p>
</li>
<li>
<p>Supports real-time campaign progress tracking</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>