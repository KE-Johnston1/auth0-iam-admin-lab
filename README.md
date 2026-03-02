Auth0 IAM Admin Lab
This project demonstrates practical Identity and Access Management (IAM) administration using Auth0. It mirrors the type of work carried out in IT Support, SaaS Support, and early‑career Security roles, focusing on user lifecycle management, role based access control (RBAC), multi‑factor authentication (MFA), and application configuration. All tasks were completed in a cloud identity environment and documented with screenshots for clarity and evidence.
Why I Built This Project
I created this project to strengthen my hands on understanding of IAM concepts and to demonstrate that I can confidently manage users, roles, authentication settings, and applications within a modern identity platform. The work reflects real world tasks performed in IT Support and Security Operations, and showcases my ability to document technical processes clearly and professionally.

Objectives
Create and manage user accounts

Build and assign RBAC roles

Configure MFA to strengthen authentication

Register and configure an internal application

Review user metadata and access

Demonstrate clear, structured documentation suitable for a professional portfolio

User Creation
Three users were created to represent different departments within a fictional organisation. Each user was created using the Username‑Password‑Authentication connection.

Screenshots to insert here:

screenshots/create-user-sam.png  <img width="955" height="688" alt="Screenshot 2026-03-02 133342" src="https://github.com/user-attachments/assets/0c34ac19-afb6-429b-9977-ba9211571151" />


screenshots/create-user-norm.png <img width="957" height="684" alt="Screenshot 2026-03-02 133650" src="https://github.com/user-attachments/assets/ff1667ed-1cb2-4af7-8e1a-5a141ae71016" />


screenshots/create-user-tina.png 
<img width="957" height="684" alt="Screenshot 2026-03-02 133650" src="https://github.com/user-attachments/assets/48c647f0-6789-48d7-8791-b17a098861dd" />

User List and Admin Actions
The user list provides visibility into account status, login history, and available administrative controls such as password resets, email verification, blocking, and deletion. This reflects the day‑to‑day operational tasks of an IT Support or IAM administrator.


Role Management
Roles were created to group users by department and enforce RBAC. Each role includes a clear description to define its purpose and intended access.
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
Roles were assigned to users through the Roles tab within each user profile. This demonstrates how RBAC is applied to control access across applications and services.

Screenshots to insert here:

screenshots/user-roles-tab.png
<img width="1215" height="572" alt="Screenshot 2026-03-02 135450" src="https://github.com/user-attachments/assets/92fc4a89-56a3-4f5e-b488-2c20d766d2bb" />


screenshots/assign-role-it.png
<img width="1193" height="668" alt="Screenshot 2026-03-02 140001" src="https://github.com/user-attachments/assets/d7d8071d-8d30-4ead-acf3-af843511454f" />

<img width="864" height="391" alt="Screenshot 2026-03-02 140152" src="https://github.com/user-attachments/assets/68ee5837-078b-4d7c-a165-4cc735844b80" />


Multi‑Factor Authentication (MFA)
MFA was configured to improve account security. The One Time Password (OTP) factor was enabled, allowing users to authenticate using an app such as Google Authenticator. Other factors remain disabled due to Auth0 free tier limitations, but the configuration process is still demonstrated.

Screenshots to insert here:

screenshots/mfa-options.png

screenshots/mfa-otp-enabled.png
<img width="622" height="368" alt="Screenshot 2026-03-02 143431" src="https://github.com/user-attachments/assets/2c19fe16-6272-49d5-89a2-06c78df47146" />

markdown
![MFA options](screenshots/mfa-options.png)
![MFA OTP enabled](screenshots/mfa-otp-enabled.png)
Application Setup
An internal application named Internal Tool Portal was created using the Regular Web Application template. This simulates a typical internal system that staff would authenticate into.

Screenshot to insert here:

screenshots/app-internal-tools.png
<img width="610" height="367" alt="Screenshot 2026-03-02 144353" src="https://github.com/user-attachments/assets/48c75d6c-a6f6-4734-a307-795bad4f487d" />


User Profile Details
Each user profile provides detailed identity information including:

Email and verification status

Signup timestamp

Primary identity provider

Latest login

Browser and device information

Passkey status

Authorised Applications
The Authorised Applications tab shows which applications a user has granted access to. In this project, no applications appear due to free tier limitations, but the screenshot demonstrates where access visibility is managed.

This project demonstrates a practical understanding of:

User lifecycle management

Role based access control

MFA configuration

Application registration and configuration

IAM console navigation

Evidence driven documentation

What I Learned
Completing this project helped me develop:

A stronger understanding of how identity platforms structure users, roles, and applications

Confidence navigating IAM dashboards and interpreting user metadata

Awareness of how MFA and RBAC contribute to organisational security

The ability to document technical processes clearly for colleagues or stakeholders

It also reinforced the importance of least privilege access and secure authentication flows.
Next Steps
To extend this project further, I plan to:

Add an API and assign permissions to roles

Implement a simple front‑end login flow using Auth0’s Universal Login

Explore automation using Auth0 Management API

Compare Auth0 IAM workflows with Azure AD / Entra ID

These additions will deepen my understanding of identity systems and prepare me for more advanced IAM responsibilities.

Summary
This project reflects the type of structured, evidence‑driven work expected in IT Support, SaaS Support, and entry‑level Security roles. It demonstrates not only technical ability, but also clear communication, attention to detail, and a professional approach to documentation.
