# Overview 🔍

The Volunteer Coordination system is a critical component of our orphanage management platform, enabling orphanages to request various services and connecting them with qualified volunteers. This system consists of three main tables: Volunteers, Service Requests, and Volunteer Matches.

# Purpose and Importance 📌
The volunteer coordination system serves several important purposes:

* Provides orphanages with access to specialized skills and services they may not have in-house
* Creates opportunities for community members to contribute their time and expertise
* Establishes a structured framework for managing volunteer activities
* Ensures appropriate matching between volunteer skills and orphanage needs
* Tracks the history and impact of volunteer services
* This system is essential for extending the support network beyond financial contributions, allowing individuals to make meaningful personal contributions to children's wellbeing and development.

# Volunteer Table 🤝
The Volunteer table stores information about individuals who have registered to provide services to orphanages.

## Shcema 📋


![Screenshot 2025-05-18 001132](https://github.com/user-attachments/assets/4501e460-b383-4c5e-8e0d-66ec5b97f3b3)

![Screenshot 2025-05-18 001139](https://github.com/user-attachments/assets/6526727d-0138-4627-9770-0cba25d2feae)


## Volunteer Fields Description 📝 
<table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>INTEGER</td>
      <td>Primary key, auto-incremented</td>
    </tr>
    <tr>
      <td>userId</td>
      <td>INTEGER</td>
      <td>Foreign key to users table, identifies the user account associated with this volunteer</td>
    </tr>
    <tr>
      <td>skills</td>
      <td>TEXT</td>
      <td>Description of the volunteer's skills and expertise areas</td>
    </tr>
    <tr>
      <td>availability</td>
      <td>TEXT</td>
      <td>Information about when the volunteer is available to provide services</td>
    </tr>
    <tr>
      <td>createdAt</td>
      <td>DATE</td>
      <td>When the volunteer record was created</td>
    </tr>
    <tr>
      <td>updatedAt</td>
      <td>DATE</td>
      <td>When the volunteer record was last updated</td>
    </tr>
    <tr>
      <td>orphanageId</td>
      <td>INTEGER</td>
      <td>Foreign key to orphanages table, can identify a specific orphanage the volunteer is associated with</td>
    </tr>
  </tbody>
</table>


## Volunteer Relationships 🔗
* Belongs to: User (through userId)
* Belongs to: Orphanage (through orphanageId)
* Has many: Volunteer Matches (through volunteer_id in the volunteer_matches table)


## Volunteer Business Rules ⚙️

* Each volunteer must be associated with a registered user account
* A user can only register as a volunteer once
* Skills and availability information should be provided to facilitate matching
* Volunteers may be associated with a specific orphanage or available to all orphanages
* When a user account is deleted, their volunteer record is also deleted (CASCADE)


## API Endpoints 

### <table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>Endpoint</th>
      <th>Method</th>
      <th>Description</th>
      <th>Permission Required</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>/volunteers</td>
      <td>GET</td>
      <td>Get all volunteers</td>
      <td>canViewVolunteers</td>
    </tr>
    <tr>
      <td>/volunteers/:id</td>
      <td>GET</td>
      <td>Get volunteer by ID</td>
      <td>canViewVolunteers</td>
    </tr>
    <tr>
      <td>/volunteers</td>
      <td>POST</td>
      <td>Create new volunteer</td>
      <td>canCreateVolunteer</td>
    </tr>
    <tr>
      <td>/volunteers/:id</td>
      <td>PUT</td>
      <td>Update volunteer details</td>
      <td>canUpdateVolunteer</td>
    </tr>
    <tr>
      <td>/volunteers/:id</td>
      <td>DELETE</td>
      <td>Delete a volunteer</td>
      <td>canDeleteVolunteer</td>
    </tr>
    <tr>
      <td>/volunteers/user/:userId</td>
      <td>GET</td>
      <td>Get volunteer by user ID</td>
      <td>canViewVolunteerByUserId</td>
    </tr>
    <tr>
      <td>/volunteers/:id/availability</td>
      <td>PUT</td>
      <td>Update volunteer availability</td>
      <td>canUpdateVolunteerAvailability</td>
    </tr>
    <tr>
      <td>/volunteers/:id/skills</td>
      <td>PUT</td>
      <td>Update volunteer skills</td>
      <td>canUpdateVolunteerSkills</td>
    </tr>
  </tbody>
</table>


# Service Request Table 🗃️
The Service Request table stores requests from orphanages for various types of volunteer assistance.

## Service Request Schema Definition 📋 

![Screenshot 2025-05-18 001743](https://github.com/user-attachments/assets/55650550-7b38-469a-a3b2-583e64af3235)

![Screenshot 2025-05-18 001750](https://github.com/user-attachments/assets/dc96aa22-34f9-45aa-950f-caa34f31b988)


## Service Request Fields Description 📝

<table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>INTEGER</td>
      <td>Primary key, auto-incremented</td>
    </tr>
    <tr>
      <td>orphanageId</td>
      <td>INTEGER</td>
      <td>Foreign key to orphanages table, identifies which orphanage made the request</td>
    </tr>
    <tr>
      <td>serviceType</td>
      <td>ENUM</td>
      <td>Type of service needed: 'Teaching', 'Mentoring', 'Healthcare Assistance', or 'Other'</td>
    </tr>
    <tr>
      <td>description</td>
      <td>TEXT</td>
      <td>Detailed description of the service needed</td>
    </tr>
    <tr>
      <td>requestDate</td>
      <td>DATE</td>
      <td>When the service is requested for</td>
    </tr>
    <tr>
      <td>status</td>
      <td>ENUM</td>
      <td>Current status of the request: 'Pending', 'Matched', 'Completed', or 'Cancelled'</td>
    </tr>
    <tr>
      <td>createdAt</td>
      <td>DATE</td>
      <td>When the service request was created</td>
    </tr>
    <tr>
      <td>updatedAt</td>
      <td>DATE</td>
      <td>When the service request was last updated</td>
    </tr>
  </tbody>
</table>



## Service Request Relationships 🔗
* Belongs to: Orphanage (through orphanageId)
* Has many: Volunteer Matches (through service_request_id in the volunteer_matches table)

## Service Request Business Rules ⚙️
* Each service request must be associated with an orphanage
* Service type and description are required fields
* New requests are automatically set to 'Pending' status
* When an orphanage is deleted, all its service requests are also deleted (CASCADE)
* Service requests can be filtered by type to match with volunteers having relevant skills

## API Endpoints
### <table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>Endpoint</th>
      <th>Method</th>
      <th>Description</th>
      <th>Permission Required</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>/service-requests</td>
      <td>GET</td>
      <td>Get all service requests</td>
      <td>canViewServiceRequests</td>
    </tr>
    <tr>
      <td>/service-requests/:id</td>
      <td>GET</td>
      <td>Get service request by ID</td>
      <td>canViewServiceRequests</td>
    </tr>
    <tr>
      <td>/service-requests/type/:type</td>
      <td>GET</td>
      <td>Get service requests by type</td>
      <td>canViewServiceRequests</td>
    </tr>
    <tr>
      <td>/service-requests</td>
      <td>POST</td>
      <td>Create new service request</td>
      <td>canCreateServiceRequest</td>
    </tr>
    <tr>
      <td>/service-requests/:id</td>
      <td>PUT</td>
      <td>Update service request</td>
      <td>canUpdateServiceRequest</td>
    </tr>
    <tr>
      <td>/service-requests/:id</td>
      <td>DELETE</td>
      <td>Delete a service request</td>
      <td>canDeleteServiceRequest</td>
    </tr>
    <tr>
      <td>/orphanages/:orphanageId/service-requests</td>
      <td>GET</td>
      <td>Get orphanage service requests</td>
      <td>canViewOrphanageServiceRequests</td>
    </tr>
    <tr>
      <td>/service-requests/:id/status</td>
      <td>PUT</td>
      <td>Update service request status</td>
      <td>canUpdateServiceRequestStatus</td>
    </tr>
  </tbody>
</table>


# Volunteer Match Table 🤝 
The Volunteer Match table connects volunteers with service requests, tracking the status of these matches.

## Volunteer Match Schema Definition 📋
![Screenshot 2025-05-18 002204](https://github.com/user-attachments/assets/e1a7fce7-64c3-4083-b2c2-8d514cabea5f)

![Screenshot 2025-05-18 002212](https://github.com/user-attachments/assets/5754817a-e200-47cf-8849-bdc19b29d6e1)

## Volunteer Match Fields Description 📝
<table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>INTEGER</td>
      <td>Primary key, auto-incremented</td>
    </tr>
    <tr>
      <td>volunteer_id</td>
      <td>INTEGER</td>
      <td>Foreign key to volunteers table</td>
    </tr>
    <tr>
      <td>service_request_id</td>
      <td>INTEGER</td>
      <td>Foreign key to service_requests table</td>
    </tr>
    <tr>
      <td>match_status</td>
      <td>ENUM</td>
      <td>Status of the match: 'Pending', 'Accepted', 'Completed', or 'Cancelled'</td>
    </tr>
    <tr>
      <td>match_date</td>
      <td>DATE</td>
      <td>When the match was created</td>
    </tr>
    <tr>
      <td>service_date</td>
      <td>DATE</td>
      <td>When the service is scheduled to be performed</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>DATE</td>
      <td>When the match record was created</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>DATE</td>
      <td>When the match record was last updated</td>
    </tr>
  </tbody>
</table>

## Volunteer Match Relationships 🔗
* Belongs to: Volunteer (through volunteer_id)
* Belongs to: Service Request (through service_request_id)

## Volunteer Match Business Rules ⚙️
* Each match connects exactly one volunteer with one service request
* When a volunteer or service request is deleted, related matches are also deleted (CASCADE)
* A service request can have multiple potential volunteer matches

## API Endpoints
### <table border="1" cellpadding="5" cellspacing="0">
  <thead>
    <tr>
      <th>Endpoint</th>
      <th>Method</th>
      <th>Description</th>
      <th>Permission Required</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>/volunteer-matches</td>
      <td>GET</td>
      <td>Get all volunteer matches</td>
      <td>canViewVolunteerMatches</td>
    </tr>
    <tr>
      <td>/volunteer-matches/:id</td>
      <td>GET</td>
      <td>Get volunteer match by ID</td>
      <td>canViewVolunteerMatches</td>
    </tr>
    <tr>
      <td>/volunteer-matches</td>
      <td>POST</td>
      <td>Create new volunteer match</td>
      <td>canCreateVolunteerMatch</td>
    </tr>
    <tr>
      <td>/volunteer-matches/:id</td>
      <td>PUT</td>
      <td>Update volunteer match</td>
      <td>canUpdateVolunteerMatch</td>
    </tr>
    <tr>
      <td>/volunteer-matches/:id</td>
      <td>DELETE</td>
      <td>Delete a volunteer match</td>
      <td>canDeleteVolunteerMatch</td>
    </tr>
  </tbody>
</table>



# Workflows 🔄
## Volunteer Registration ✍️
1. User creates an account or logs in to existing account
2. User navigates to volunteer registration
3. User provides skills and availability information
4. System creates a volunteer record associated with the user
5. Volunteer becomes available for matching with service requests
## Creating Service Requests ➕
1.Orphanage staff logs in to the system
2.Staff navigates to service request creation
3.Staff selects service type and provides detailed description
5.Staff submits the request
6.System creates a new service request with 'Pending' status
6.Request becomes available for volunteer matching
## Matching Volunteers with Requests 🔗
1. System identifies potential matches based on:
* Volunteer skills and service request type
* Volunteer availability and request date
* Volunteer orphanage association (if any)
2. Administrator or system creates volunteer match records
3. Volunteers are notified of potential matches
4. Volunteers can accept or decline matches

# Security and Permissions 🛡️
1- Volunteer Management:
* canViewVolunteers: View volunteer profiles
* canCreateVolunteer: Register as a volunteer
* canUpdateVolunteer: Update volunteer information
* canDeleteVolunteer: Remove volunteer records

2- Service Request Management:
* canViewServiceRequests: View service requests
* canCreateServiceRequest: Create new service requests
* canUpdateServiceRequest: Modify service requests
* canDeleteServiceRequest: Remove service requests

3- Volunteer Match Management:
* canViewVolunteerMatches: View match records
* canCreateVolunteerMatch: Create new matches
* canUpdateVolunteerMatch: Update match status
* canDeleteVolunteerMatch: Remove match records

4- Role-Based Access:
* Administrators: All permissions
* Orphanage Staff: Service request management
* Volunteers: Limited permissions to their own records
* Regular Users: View-only access to public information

# Integration with Other System Components 🔗
The volunteer coordination system integrates with other parts of the platform:

1-User Management:
* Volunteers are linked to user accounts
2- Orphanage Management:
* Orphanages can request volunteer services
3- Feedback System:
* Orphanages can rate volunteer services
* Volunteers can provide feedback on their experience

# Summery 💡 
This comprehensive integration ensures that volunteer coordination is seamlessly incorporated into the overall orphanage management system, providing a holistic approach to supporting children's needs through both financial and service contributions.