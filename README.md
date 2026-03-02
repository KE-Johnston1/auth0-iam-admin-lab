Auth0 IAM Admin Lab
This project demonstrates core Identity and Access Management (IAM) administration tasks using Auth0. It simulates real IT Support and SaaS Support workflows, including user lifecycle management, role-based access control (RBAC), MFA configuration, and application setup. All tasks were completed in a cloud identity platform environment and documented with screenshots.

Project Objectives
Create and manage users

Create and assign roles

Configure Multi‑Factor Authentication (MFA)

Register an internal application

Review user metadata and access

Demonstrate IAM administration through screenshots

Produce clear documentation suitable for IT Support portfolios

User Creation
Three users were created to represent different departments within a fictional organisation. Each user was created using the Username‑Password‑Authentication connection.

Screenshots to insert here:

screenshots/create-user-sam.png  <img width="955" height="688" alt="Screenshot 2026-03-02 133342" src="https://github.com/user-attachments/assets/0c34ac19-afb6-429b-9977-ba9211571151" />


screenshots/create-user-norm.png <img width="957" height="684" alt="Screenshot 2026-03-02 133650" src="https://github.com/user-attachments/assets/ff1667ed-1cb2-4af7-8e1a-5a141ae71016" />


screenshots/create-user-tina.png 
<img width="957" height="684" alt="Screenshot 2026-03-02 133650" src="https://github.com/user-attachments/assets/48c647f0-6789-48d7-8791-b17a098861dd" />

User List and Admin Actions
The user list provides visibility into user accounts, login history, and available administrative actions such as password resets, email verification, blocking, and deletion.

Screenshot to insert here:

screenshots/user-list-actions.png

markdown
![User management actions](screenshots/user-list-actions.png)
Role Management
Roles were created to group users by department and enforce role‑based access control (RBAC). Each role includes a clear description to define its purpose.

Roles created:

HR_Staff — Access to HR‑related applications

Account_Staff — Access to accounting tools

IT_Support — Access for IT support staff

Screenshots to insert here:

screenshots/role-list.png
<img width="1321" height="707" alt="Screenshot 2026-03-02 134116" src="https://github.com/user-attachments/assets/81bc282b-7503-4ea1-92d7-fa06f48c14f8" />


screenshots/create-role-hr.png
<img width="1251" height="701" alt="Screenshot 2026-03-02 134852" src="https://github.com/user-attachments/assets/6f9f9739-43cd-48ba-abf5-252c7a59e457" />


Assigning Roles to Users
Each user was assigned to the appropriate role using the Roles tab within their profile. This demonstrates how RBAC is applied in Auth0.

Screenshots to insert here:

screenshots/user-roles-tab.png
<img width="1215" height="572" alt="Screenshot 2026-03-02 135450" src="https://github.com/user-attachments/assets/92fc4a89-56a3-4f5e-b488-2c20d766d2bb" />


screenshots/assign-role-it.png
<img width="1193" height="668" alt="Screenshot 2026-03-02 140001" src="https://github.com/user-attachments/assets/d7d8071d-8d30-4ead-acf3-af843511454f" />

<img width="864" height="391" alt="Screenshot 2026-03-02 140152" src="https://github.com/user-attachments/assets/68ee5837-078b-4d7c-a165-4cc735844b80" />


Multi‑Factor Authentication (MFA)
MFA was configured to strengthen account security. The One‑Time Password (OTP) factor was enabled, allowing authentication via apps such as Google Authenticator.

Other factors remain disabled due to Auth0 free‑tier limitations.

Screenshots to insert here:

screenshots/mfa-options.png

screenshots/mfa-otp-enabled.png
<img width="622" height="368" alt="Screenshot 2026-03-02 143431" src="https://github.com/user-attachments/assets/2c19fe16-6272-49d5-89a2-06c78df47146" />

markdown
![MFA options](screenshots/mfa-options.png)
![MFA OTP enabled](screenshots/mfa-otp-enabled.png)
Application Setup
An internal application named Internal Tool Portal was created using the Regular Web Application template. This simulates a company internal system that users would authenticate into.

Screenshot to insert here:

screenshots/app-internal-tools.png

markdown
![Internal Tool Portal settings](screenshots/app-internal-tools.png)
<img width="610" height="367" alt="Screenshot 2026-03-02 144353" src="https://github.com/user-attachments/assets/48c75d6c-a6f6-4734-a307-795bad4f487d" />


User Profile Details
Each user profile provides detailed identity information including:

Email and verification status

Signup timestamp

Primary identity provider

Latest login

Browser and device information

Passkey status

Screenshots to insert here:

screenshots/user-details-1.png

screenshots/user-details-2.png

screenshots/user-details-3.png

markdown
![User details 1](screenshots/user-details-1.png)
![User details 2](screenshots/user-details-2.png)
![User details 3](screenshots/user-details-3.png)
Authorized Applications
The Authorized Applications tab shows which applications a user has granted access to. In this project, no applications appear due to Auth0 free‑tier limitations, but the screenshot demonstrates where access visibility is managed.

Screenshot to insert here:

screenshots/user-authorized-apps.png

markdown
![Authorized applications](screenshots/user-authorized-apps.png)
Summary
This project demonstrates:

User lifecycle management

Role‑based access control

MFA configuration

Application registration

IAM console navigation

Documentation and evidence‑driven workflow

It provides a realistic example of the identity administration tasks performed in IT Support, SaaS Support, and Security Operations roles.
