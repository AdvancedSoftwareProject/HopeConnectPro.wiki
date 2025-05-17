
**#overview **
This section provides an overview of key functional models in the system that handle user interaction, communication, reporting, and alerts. These models help enable advanced features like messaging between users, generating detailed reports for orphanages, and sending emergency email notifications.

# Messaging System ✉️

Our messaging system enables seamless and secure communication between users on the platform.

## **Key Features 🔑**

- Allows users to send direct messages to other users by specifying the recipient and message content.
- Automatically tracks the sender based on the logged-in user and timestamps each message.
- Users can view their complete conversation history, including both sent and received messages, ordered chronologically.
- Provides functionality to mark messages as "seen" when a conversation is opened, helping users identify unread messages.
- Enables senders to check the read status of their sent messages, improving communication transparency.

This messaging feature enhances user interaction and collaboration within the platform by providing reliable and easy-to-use communication tools.


# #Reporting System 📊 

Our reporting system provides comprehensive financial and descriptive summaries to track the performance and income sources of charitable entities (e.g., orphanages).

## **Key Benefits 🔑**

- Enables orphanages or administrators to generate periodic reports detailing income sources such as donations, sponsorships, partnerships, and emergency campaigns.
- Generates downloadable PDF reports with detailed data, including visual charts illustrating the breakdown of income and expenses.
- Facilitates transparency and accountability by presenting organized, comprehensive data to support communication with donors and partners.
- Supports efficient report management, including viewing all reports and secure deletion.

This model significantly improves financial and administrative documentation, strengthening trust with stakeholders and donors.

### **Notification System**📢

The `email_notifications` model powers the system’s ability to send **automated email alerts**, mainly in urgent or critical situations such as **emergency campaigns**.

**This feature allows the platform to:**

- Instantly notify specific users about important events or updates.
- Ensure delivery tracking through a recorded status (`Sent` or `Failed`) and timestamp.
- Improve communication reliability between the system and its users.

Each email notification is stored in a dedicated table, helping admins audit who received what and when.

This model strengthens the platform’s responsiveness, especially in high-priority scenarios where users need to be informed immediately.

* This image shows a sample generated PDF report that includes financial charts and detailed orphanage information.  
[Sample PDF Report](https://drive.google.com/file/d/1h9h9tAs4Tm4UwKZ8O47nwZe5CpfKFayb/view?usp=sharing)

* A snapshot of the automated email notification sent to users during emergency campaigns.  
[Email Notification Example](https://drive.google.com/file/d/1EvUAAOEUMs_WOOtMyaN_yL5fDuvZsZOD/view?usp=sharing)



## Summary

This documentation outlined the core systems that enhance user interaction, operational transparency, and communication effectiveness within our platform. The **Messaging System** enables users to communicate smoothly and keep track of conversations, fostering collaboration. The **Reporting System** provides detailed financial insights that support accountability and decision-making for charitable organizations. Finally, the **Notification System** ensures timely and reliable communication of urgent updates, particularly during emergency situations.

Together, these systems create a cohesive and robust environment that supports both users and administrators in achieving the platform’s mission efficiently and transparently.



