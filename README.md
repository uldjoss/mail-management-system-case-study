# mail-management-system-case-study
# Mail Management System — DRH & CNDP-TICE (Ministry of National Education)

> **Note:** Source code is kept private due to institutional confidentiality policies at the Ministry of National Education. This repository provides an architectural and functional overview of the deployed system.

Web-based correspondence management platform designed, developed, and deployed to digitize incoming and outgoing mail workflows for the Human Resources Directorate (DRH) in collaboration with CNDP-TICE.

## Context & Problem
Prior to deployment, mail tracking relied on manual paper registers and spreadsheets, slowing down document lookup and traceability across daily administrative operations.

## Solution & Key Features
- **Scale & Usage:** Built for **7 active users** handling **3,000+ mail records per year**.
- **User Dashboards:** Intuitive, role-aligned dashboards giving each user clear visibility into correspondence status and history.
- **Database Architecture:** Relational PostgreSQL schema comprising **8 structured tables**, administered with **pgAdmin**.
- **Full-Stack Implementation:** Server-side processing in **PHP** and **PostgreSQL**, user interfaces in **HTML/CSS**, and interactive client behaviors in **TypeScript**.

## Impact & Timeline
- **Operational since:** January 2026
- **Academic defense:** July 2026
- **Traceability performance:** Reduced mail lookup/traceability time from **5–10 minutes** down to **0.05 seconds**.

## Additional Stack
Alongside PHP/PostgreSQL projects, I build modern web applications and APIs using **React, Node.js, JavaScript/TypeScript, and Git/GitHub**.

## Author
**DJOSSOU Komi Ulrich** — Bachelor's in Software Architecture (*ChatGPT AI Foundations* & *Claude Code 101* certified).

## Screenshots

> Screenshots were taken on a demonstration instance with sample data.
> The source code is not public for confidentiality reasons.

### 1. Secure Login
![Login page]<img width="1920" height="1080" alt="Screenshot 2026-03-24 155518" src="https://github.com/user-attachments/assets/a9ea0d52-2d41-442d-83d4-5b2f57556ab2" />

Authentication page of the mail management platform. Access is restricted to registered users, each redirected to an interface matching their role.

### 2. Administrator Dashboard
![Admin dashboard]<img width="1920" height="1080" alt="Screenshot 2026-03-24 155701" src="https://github.com/user-attachments/assets/bb9c9629-e5ad-40b6-bde8-f707b0270eba" />

Real-time overview of incoming and outgoing mail: assigned vs. unassigned, signed vs. unsigned, with a status chart and a daily activity summary.

### 3. Incoming Mail Registration
![Create incoming mail]<img width="1920" height="1080" alt="Screenshot 2026-03-24 160052" src="https://github.com/user-attachments/assets/5d85e52a-4aad-4cac-b32d-8d8cfa70be8f" />

Form used by HR staff to register an incoming letter (reference, sender, arrival date, subject, assignee). A notification panel alerts users when a new mail is assigned to them.

### 4. User Management
![User management]<img width="1920" height="1080" alt="71" src="https://github.com/user-attachments/assets/25197bc9-a3f1-492a-99e7-02a770d6fd12" />

Administrator screen to create, edit and delete user accounts and assign roles (HR director, HR officers, division heads).

### 5. HR Officer Mail Tracking
![HR mail list]<img width="1920" height="1080" alt="Screenshot 2026-04-13 161621" src="https://github.com/user-attachments/assets/61e39057-cc05-430f-9725-a961ef226c34" />

Complete list of incoming mail with quick filters (due today, overdue, urgent), full-text search, deadlines, status tracking and assignment to the relevant division.

### 6. Division Head Workspace
![Division head view]<img width="1920" height="1080" alt="Screenshot 2026-03-24 160739" src="https://github.com/user-attachments/assets/f62543ba-a7b4-4e01-93a7-8f5562bf233a" />

Personalized view for a division head showing only the mails assigned to them, with HR instructions, deadlines and processing status (pending, in progress, completed).

### A few screenshots of the project's structure on GitHub
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/5c483ee7-2aa5-44ec-96cc-cd94795470cf" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/0c6ab21f-aa1b-4d13-a034-0498b20aec70" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/b802064d-72d1-4d89-93a8-cd5ea45c2e7a" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/640f3854-1f0c-4538-a4bb-3a71d464304d" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/c8f6c7cf-679e-4d40-b022-67e2f7df33d4" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/48d5896f-12ac-4707-9f38-4b6b9d04cac7" />



