# Contact-Management-Rest-API
This is a Java-based Contact management REST API with CRUD oprations
I built a REST API for contact management where multiple users can securely store and manage their personal contacts. The system uses JWT for stateless authentication and ensures complete data isolation between users."
Technical Highlights to Mention:

Architecture Decision:
"I chose a layered architecture with clear separation - Controllers handle HTTP, Services contain business logic, Repositories manage data access, and Entities represent our domain model."
Security Implementation:
"I implemented JWT-based authentication because it's stateless and perfect for REST APIs. Each user's data is completely isolated using user ID filtering in database queries."
Database Design:
"I used a One-to-Many relationship between Users and Contacts with proper foreign key constraints to ensure data integrity and enable efficient queries."
File Handling:
"For photos, I store files on the file system and save paths in the database. This keeps the database lightweight while still allowing easy file serving."

Challenges You Solved:

User Data Isolation: "Ensured users can only access their own contacts through user ID validation"
File Management: "Implemented secure file upload with unique naming to prevent conflicts"
Password Security: "Used BCrypt for password hashing and implemented secure reset flow"
Stateless Authentication: "JWT tokens eliminate server-side session management"
