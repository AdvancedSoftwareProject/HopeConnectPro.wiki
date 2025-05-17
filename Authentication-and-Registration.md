# **Overview**
In this system, users are divided into specific roles, each with distinct responsibilities and permissions to ensure smooth operation and secure access. The roles help organize users according to their functions and define what actions they are authorized to perform.

# **Defined Roles**

### **Owner** 👑  
The highest-level role with full control over the system. The Owner manages overall platform settings, users, organizations, and has the authority to assign or change roles.

### **Admin** 🛠️  
Responsible for managing users, approving registrations, overseeing donations and campaigns, and maintaining general system health. Admins have broad permissions but are under the Owner’s supervision.

### **Organization** 🏢  
Represents institutions or groups such as orphanages or charities. Organization users manage their specific profiles, track donations, and coordinate volunteers and campaigns related to their entity.

### **Donor** 💰  
Individuals who contribute donations. Donors can view donation histories, make donations, and update their profiles.

### **Volunteer** 🙋  
Users who assist organizations by participating in events, helping with campaigns, and supporting orphanages. Volunteers can view assignments and update their availability.

# **Registration Process**

## General Flow 
- **Receive User Data**: The system accepts registration details such as name, email, password, phone, role, status, profile picture, address, and optionally, an organization association.  
- **Check for Existing User**: The system verifies if the email is already registered.  
- **Hash Password** 🔐: The password is securely hashed using `bcrypt`.  
- **Create User**: A new user entry is added to the database with the hashed password and other details.  
- **Response** ✅: The API returns success with user details except the password.

## Role-specific Notes  
- **Owner/Admin**: Typically created by an existing admin or system process.  
- **Organization**: When registering as an organization user, `organization_id` links them to their organization.  
- **Donor/Volunteer**: Regular users with permissions limited to their role.

# **Login Process**

- **Receive Credentials** 📨: Email and password.  
- **User Lookup** 🔍: Find user by email.  
- **Password Verification**: Compare the provided password with the stored hashed password using `bcrypt`.  
- **JWT Token Generation**: If verified, generate a JWT token containing user ID, email, and role. The token expires after 1 hour.  
- **Response**: Return user information and JWT token for authenticated access to protected resources.

# **Authentication Features** 🛡️🔐

#### **Password Management**  
- **Password Hashing** 🔐: All user passwords are hashed using `bcrypt` before storing in the database to prevent plain-text exposure and enhance security.  
- **Password Complexity Validation**: When changing passwords, the system enforces rules to ensure the new password has at least 6 characters, includes uppercase and lowercase letters, and contains digits to avoid weak passwords.

#### **JWT Token-Based Authentication**  
- **Token Generation**: JWT tokens are generated to authenticate users and protect API access. The tokens include user information and have expiration times configured in the backend.  
- **Token Validation**: Tokens are verified for authenticity and expiry before allowing access to protected resources, ensuring security against unauthorized use.

# **Role-based Permissions**

Permissions control what actions each user role can perform. They are centralized in a permissions configuration object, defining capabilities such as:
Managing users (view, update, delete).

* Creating, viewing, updating, and deleting donations.
* Access to orphanage and volunteer management.
* Access to service requests, sponsorships, emergency campaigns, and deliveries.
* Messaging and report generation.
* Admin role has full access; other roles have limited permissions based on their responsibilities.


## **Role-Based Permissions Table**
| Permission                     | Donor | Volunteer | Admin | Organization | Owner |
|-------------------------------|:-----:|:---------:|:-----:|:------------:|:-----:|
| Can update user               | ✔️    | ✔️        | ✔️    | ✔️           | ✔️    |
| Can delete user               | ❌    | ❌        | ✔️    | ❌           | ✔️    |
| Can create donation           | ✔️    | ❌        | ✔️    | ✔️           | ✔️    |
| Can view orphanage details    | ✔️    | ✔️        | ✔️    | ✔️           | ✔️    |
| Can create organization       | ❌    | ❌        | ✔️    | ❌           | ✔️    |
| Can manage volunteers         | ❌    | ❌        | ✔️    | ✔️           | ✔️    |
| Can generate reports          | ❌    | ❌        | ✔️    | ✔️           | ✔️    |
| Can manage sponsorships       | ❌    | ❌        | ✔️    | ✔️           | ✔️    |
| Can handle emergency cases    | ❌    | ❌        | ✔️    | ✔️           | ✔️    |
| Can manage deliveries         | ❌    | ❌        | ✔️    | ✔️           | ✔️    |
| Can send messages             | ❌    | ❌        | ✔️    | ✔️           | ✔️    |
| ...                           | ...   | ...       | ...   | ...          | ...   |


