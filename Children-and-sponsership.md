
# Overview 💡 
The child (orphan) and sponsorship tables form the core of the orphanage management system, enabling the critical connection between donors and children in need. These tables support the one-to-one sponsorship model that provides sustainable funding for orphans while creating meaningful relationships between sponsors and children.

# Purpose and Importance 📌
The Child and Sponsorship tables serve a critical purpose in our organization's mission to support orphaned children. These database structures are far more than simple data repositories—they are the technical foundation that enables our entire sponsorship program to function effectively.

# Orphan (Child)🧒

##  Purpose 🎯
The Orphan (Child) Table stores comprehensive information about each child in the system. It includes key fields such as ID, full name, date of birth, gender, orphanage ID, education status, and health condition. Each orphan record is linked to an orphanage and can have multiple sponsorships over time, with only one sponsorship active at any given moment. Important rules govern this table to ensure data integrity: every orphan must have basic identification details, can only maintain one active sponsor at a time.

## Schema Structure  🧩
![Screenshot 2025-05-17 231755](https://github.com/user-attachments/assets/ee71ba74-31c5-485c-a37f-161fa57ed94d) ![Screenshot 2025-05-17 231810](https://github.com/user-attachments/assets/30ffb75b-c277-41ca-ba96-d6aeb80c9630)





Sponsorship 🤝
The Sponsorship table manages the financial relationship between sponsors and orphans, capturing key details such as the sponsorship ID, start and end dates, orphan ID, sponsor (user) ID, monthly amount, and current status. Each record links a single sponsor to a specific orphan, following a one-to-one relationship model. Important rules include a minimum monthly commitment of $50, the requirement that each orphan can have only one active sponsor at a time.




