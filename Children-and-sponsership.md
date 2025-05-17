
# Overview 💡 
The child (orphan) and sponsorship tables form the core of the orphanage management system, enabling the critical connection between donors and children in need. These tables support the one-to-one sponsorship model that provides sustainable funding for orphans while creating meaningful relationships between sponsors and children.

# Purpose and Importance 📌
The Child and Sponsorship tables serve a critical purpose in our organization's mission to support orphaned children. These database structures are far more than simple data repositories—they are the technical foundation that enables our entire sponsorship program to function effectively.


# Workflows 🔄 

* Creating an Orphan: Check orphanage capacity, gather information, create record
* Sponsoring an Orphan: Find available orphan, verify payment capability, create sponsorship
* Ending a Sponsorship: Update record with end date, change status to completed


# Security and Permissions 🔒 
* Role-based access control with granular permissions
* Authentication required for all endpoints
* Specific permissions for different operations (view, create, update, delete)


# Orphan (Child)🧒

##  Purpose 🎯
The Orphan (Child) Table stores comprehensive information about each child in the system. It includes key fields such as ID, full name, date of birth, gender, orphanage ID, education status, and health condition. Each orphan record is linked to an orphanage and can have multiple sponsorships over time, with only one sponsorship active at any given moment. Important rules govern this table to ensure data integrity: every orphan must have basic identification details, can only maintain one active sponsor at a time.

## Schema Structure  🧩
![Screenshot 2025-05-17 231755](https://github.com/user-attachments/assets/ee71ba74-31c5-485c-a37f-161fa57ed94d) ![Screenshot 2025-05-17 231810](https://github.com/user-attachments/assets/30ffb75b-c277-41ca-ba96-d6aeb80c9630)

1- Fields Description :
* id: Unique identifier for each orphan record
* full_name: The child's complete name, required for identification
* date_of_birth: Used for age calculation and demographic reporting
* gender: Important for demographic reporting and appropriate placement
* orphanage_id: Links the child to their current orphanage, can be NULL if not currently in an orphanage
* education_status: Tracks the child's educational progress, including current grade level, school name, academic achievements
* health_condition: Documents any medical conditions, treatments, or special needs
* update_content: Contains the latest information about the child's progress, used for sponsor updates
* image_url: Stores the path to the child's profile picture, important for sponsor connection
* created_at: Timestamp for record creation, useful for tracking when the child entered the system

2- Relationships :
* Belongs to Orphanage: Each child is associated with one orphanage, which provides their housing and care
* Has many Sponsorships: A child can have multiple sponsorship records over time, though only one active at once
* Indirectly related to Users: Through sponsorships, children are connected to sponsors (users)

3- Business Rules :
* Each orphan must have basic identification (name, DOB, gender)
* A child can only have one active sponsorship at a time
* When a child leaves the system (adoption, aging out), their record is preserved for historical purposes
* Education and health information should be updated regularly
* Profile images must follow privacy and security guidelines

## API Endpoints 📘
##  Create Orphan  
Route: POST /orphans


Purpose 📤 : Allows authorized users to create a new orphan record in the system by providing the required personal information and optional details.


Request Parameters:


* full_name: Full name of the orphan (required)
* date_of_birth: Date of birth in YYYY-MM-DD format (required)
* gender: Gender of the orphan, must be either 'Male' or 'Female' (required)
* orphanage_id: ID of the orphanage where the child resides (optional)
* education_status: Information about the child's education (optional)
* health_condition: Information about the child's health (optional)
* update_content: Latest updates about the child (optional)
* image_url: URL to the child's profile picture (optional)

Example : 

![Screenshot 2025-05-17 234804](https://github.com/user-attachments/assets/d8a5589a-df70-4978-bf6c-ab672d216f9d)



Response :


* Success (201 Created): 


![Screenshot 2025-05-17 235311](https://github.com/user-attachments/assets/283f37e0-b478-4f89-b6d6-49baf58ed965)


* Error (400 Bad Request):


![Screenshot 2025-05-17 235503](https://github.com/user-attachments/assets/84063bc5-6fb2-4815-a6cb-ee576263caf9)


* Error (500 Internal Server Error):


![Screenshot 2025-05-17 235554](https://github.com/user-attachments/assets/bd5940ad-27ba-4abd-b29f-09d9fb9fc678)



🎯 Required Permissions 🎯:
* User must be authenticated (verifyToken middleware)
* User must have the "canCreateOrphan" permission (checkPermission middleware)



# Update Orphan information 
Route: PUT /orphans/:id


Purpose ✏️
Allows authorized users to update an existing orphan's information by providing the orphan's ID and the fields that need to be modified.



Path Parameters:
id: The unique identifier of the orphan to update


Request Parameters:
* full_name: Full name of the orphan (optional)
* date_of_birth: Date of birth in YYYY-MM-DD format (optional)
* gender: Gender of the orphan, must be either 'Male' or 'Female' (optional)
* orphanage_id: ID of the orphanage where the child resides (optional)
* education_status: Information about the child's education (optional)
* health_condition: Information about the child's health (optional)
* update_content: Latest updates about the child (optional)
* image_url: URL to the child's profile picture (optional)


Example : 


![Screenshot 2025-05-18 000317](https://github.com/user-attachments/assets/0c5d0f6d-142c-4d9c-b31a-27e1995964f4)



* Success (200 OK):


![Screenshot 2025-05-18 000408](https://github.com/user-attachments/assets/26642c40-02dd-451c-a8a5-21f6a1a2c0a5)



* Error (404 Not Found):


![Screenshot 2025-05-18 000456](https://github.com/user-attachments/assets/d8543eb1-87a7-4b0e-b237-a44f5871199e)




* Error (400 Bad Request):


![Screenshot 2025-05-18 000456](https://github.com/user-attachments/assets/7876ae07-e3c2-413c-980c-9510e4e7744f)



* Error (500 Internal Server Error):



![Screenshot 2025-05-18 000612](https://github.com/user-attachments/assets/1e0d1b5e-9560-48c6-bd60-9a475a67763c)




 🎯  Required Permissions  🎯:
* User must be authenticated (verifyToken middleware)
* User must have the "canUpdateOrphan" permission (checkPermission middleware)

# Sponsorship 🤝

##  Purpose 🎯
The Sponsorship table manages the financial relationship between sponsors and orphans, capturing key details such as the sponsorship ID, start and end dates, orphan ID, sponsor (user) ID, monthly amount, and current status. Each record links a single sponsor to a specific orphan, following a one-to-one relationship model. Important rules include a minimum monthly commitment of $50, the requirement that each orphan can have only one active sponsor at a time.

## Schema Structure  🧩
![Screenshot 2025-05-17 233011](https://github.com/user-attachments/assets/84d6cbf6-9764-4ab5-a94e-96dc0007dd58)
![Screenshot 2025-05-17 233030](https://github.com/user-attachments/assets/85bfbcba-c865-4108-aac4-f3f626dc5ad6)

1- Fields Description :
* id: Unique identifier for each sponsorship record
* startDate: When the sponsorship begins, used for billing cycles and duration tracking
* orphanId: References the child being sponsored, creates the relationship
* userId: References the sponsor (user), links to payment information
* endDate: Optional date when sponsorship ended, NULL for active sponsorships
* amount: Monthly financial commitment from the sponsor, minimum $50
* status: Current state of the sponsorship (Active, Completed, Cancelled)
* createdAt: When the sponsorship record was created in the system
* updatedAt: When the sponsorship record was last modified

2- Relationships :
* Belongs to Orphan: Each sponsorship is associated with exactly one child
* Belongs to User: Each sponsorship is associated with exactly one sponsor
* Cascade Deletion: If an user is deleted, their sponsorships are also deleted

3- Business Rules :
* An orphan can only have one active sponsorship at a time
* When a sponsorship ends, the endDate is set and status changes to 'Completed'
* Sponsorship status transitions: Active → Completed or Active → Cancelled




## API Endpoints 📘
##  Create SponserShip 

Route: POST /sponsorships

Purpose 💰
Allows authorized users to create a new sponsorship relationship between a sponsor (user) and an orphan, establishing a financial commitment to support the child.

Request Parameters:
* startDate: Date when the sponsorship begins in YYYY-MM-DD format (required)
* orphanId: ID of the orphan to be sponsored (required)
* userId: ID of the user who will be the sponsor (required)
* amount: Monthly sponsorship amount in USD 
* endDate: Optional end date for the sponsorship in YYYY-MM-DD format (optional) 


Example: 


![Screenshot 2025-05-18 001752](https://github.com/user-attachments/assets/aa2f5be8-97a2-4b37-9329-442c5f1ad671)



Response:



* Success (201 Created):


![Screenshot 2025-05-18 001829](https://github.com/user-attachments/assets/62ba2c3b-1e58-44d4-bebf-996d2e249771)




* Error (400 Bad Request) - Orphan Already Sponsored:




![Screenshot 2025-05-18 001911](https://github.com/user-attachments/assets/18cfe740-569b-40f9-aaba-27e0eff42f17)




* Error (400 Bad Request) - Invalid Data:



![Screenshot 2025-05-18 001957](https://github.com/user-attachments/assets/c2a0cb92-140a-4469-8999-9baf62aef0a9)





* Error (404 Not Found):


![Screenshot 2025-05-18 002034](https://github.com/user-attachments/assets/f50f83b5-9730-4b52-af61-574bc5196ee9)



* Error (500 Internal Server Error):




![Screenshot 2025-05-18 002104](https://github.com/user-attachments/assets/21bea266-e69e-4e13-90ba-06f2a3f2e0e3)





🎯 Required Permissions 🎯 :
* User must be authenticated (verifyToken middleware)
* User must have the "canCreateSponsorship" permission (checkPermission middleware)


# Integration with Other System Components 🔗
1- Orphanage Management:
* Orphan records are linked to orphanages
* Orphanage staff can manage their orphans
2- User Management:
* Sponsors are users in the system
* User roles determine permissions
3- Donation System:
* Sponsorships are a type of recurring donation
* Donation receipts include sponsorship information
4- Communication System:
* Sponsors receive updates about their sponsored children
5- Volunteer Coordination:
* Volunteers can interact with orphans
* Service requests may target specific orphans


 # Summary 💡

The Child (Orphan) and Sponsorship tables are fundamental components of our orphanage management system, providing the infrastructure for our child sponsorship program. These tables work together to create and maintain the vital connection between donors and children in need.
