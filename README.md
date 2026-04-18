# House Plan Management System

A production-grade, cross-platform application for managing house plans across multiple stakeholder roles — developed as a 4-person team capstone project using React, React Native, and Azure SQL.

---

## Overview

The House Plan Management System is a multi-role property management platform that allows clients, designers, and project managers to interact with house plans through a single, unified system. The application runs simultaneously on web (React) and mobile (React Native for iOS and Android), with all data persisted in a cloud-hosted Azure SQL database.

This was a collaborative team project. My personal responsibilities covered frontend development across the web and mobile platforms, as well as the full database architecture and backend data layer.

---

## Problem Statement

Traditional house plan workflows rely on disconnected tools — email threads, physical drawings, spreadsheets — making it difficult for all stakeholders to stay aligned. There was no centralised system where a client could view progress, a designer could upload revisions, and a manager could track project status simultaneously. Our team built this system to solve that coordination problem.

---

## Team and Role Breakdown

| Team Member | Role |
|---|---|
| Kgalalelo Sithole | Frontend  Developer and Database Designer |
| Bulelwa Rantle | Frontend & Mobile Developer |
| Nelisiwe Sono | Web Frontend Developer |
| Kelebogile Pitso| Backend and API designer & developer  |

> **My contributions specifically:**
> - Designed and implemented the Azure SQL database schema from scratch
> - Contributed to the the React web application frontend
> - Contributes to the React Native mobile application (iOS and Android)
> - Ensured consistent data access across both frontend platforms via the shared cloud database
>
> **Subsystems:**
> - User authentication and role management
> - Client request management
> - Project creation and tracking
> - Client and designer communication
> - Design delivery to the correct client
> - Proof of payment system
> - Document and file upload and storage

---

## Key Features

- **Multi-role access control** — Three distinct user roles (client, designer, project manager), each with tailored views and permissions within the same platform
- **Cross-platform delivery** — A single codebase serving a React web application and a React Native mobile application (iOS and Android)
- **Real-time managerial dashboard** — Google Analytics integration surfaces live system usage data and user activity metrics for evidence-based decision-making
- **Automated deployment pipeline** — CI/CD automation via GitHub and Netlify; every push to the main branch triggers an automated build and deploy, eliminating manual release effort
- **Cloud database** — Azure SQL cloud database manages all relational data across platforms with consistent state

---

## Technical Architecture

```
┌─────────────────────────────────────────────────┐
│                  Frontend Layer                  │
│                                                  │
│   React Web App          React Native Mobile     │
│   (Netlify CDN)          (iOS & Android)         │
└──────────────────────┬──────────────────────────┘
                       │
                       │  REST API
                       │
┌──────────────────────▼──────────────────────────┐
│                  Data Layer                      │
│                                                  │
│              Azure SQL Database                  │
│         (Cloud-hosted relational store)          │
└─────────────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│               Observability Layer                │
│                                                  │
│              Google Analytics                    │
│      (Real-time usage dashboards & metrics)      │
└─────────────────────────────────────────────────┘
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Web Frontend | React (JavaScript) |
| Mobile Frontend | React Native (iOS & Android) |
| Database | Azure SQL (cloud-hosted) |
| Deployment | Netlify |
| CI/CD | GitHub Actions (main-branch triggers) |
| Analytics | Google Analytics |
| Version Control | Git / GitHub |

---

## Database Design — My Contribution

I was responsible for designing the  Azure SQL database schema to support multi-role access with clear data separation between user types. Key design decisions included:

- Normalised schema to eliminate data redundancy across roles
- Role-based data access implemented at the query level
- Referential integrity enforced through foreign key constraints
- Cloud hosting to enable simultaneous access from web and mobile clients without synchronisation issues

The schema was designed to serve all seven subsystems listed below, with each subsystem's data requirements accounted for during the initial architecture phase rather than retrofitted during development.

---

## Frontend Development — My Contribution

I was responsible for building both frontend surfaces of the application, delivering the following seven subsystems across web and mobile:

**User Authentication and Role Management**
- Implemented login and registration flows with role-based access control, ensuring clients, designers, and project managers each accessed only the views and data relevant to their role

**Client Request Management**
- Built the interface through which clients could submit new house plan requests, attach relevant documentation, and track the status of submitted requests in real time

**Project Creation and Tracking**
- Developed the project management views allowing managers to create projects from approved client requests and monitor progress across all active projects on a centralised dashboard

**Client and Designer Communication**
- Implemented an in-platform messaging interface enabling direct, traceable communication between clients and designers, keeping all project-related correspondence within the system

**Design Delivery to Client**
- Built the delivery workflow through which designers could upload completed or revised plans and assign them directly to the requesting client, with status updates triggered on delivery

**Proof of Payment System**
- Developed the payment confirmation interface allowing clients to upload proof of payment, with status updates visible to the relevant project manager for verification and approval

**Document and File Upload and Storage**
- Implemented file upload functionality across multiple subsystems — supporting plan documents, proof of payment, and design deliverables — with files stored and retrieved via the Azure SQL backend

**Cross-Platform Delivery**
- All seven subsystems were delivered on both the React web platform and the React Native mobile application (iOS and Android)
- Testing was conducted on live devices to verify consistent behaviour across platforms
- Both clients consumed the same Azure SQL database layer, maintaining a single source of truth across all surfaces

---

## Project Management Approach

The team followed a structured SDLC process across all phases:

- **Requirements gathering** — Stakeholder needs documented for all three user roles before development began
- **Architecture design** — Database schema and component structure reviewed by the full team prior to implementation
- **Development** — Iterative build with regular integration checkpoints across web and mobile
- **Testing** — Functional testing conducted on live devices for iOS and Android
- **Delivery** — Full live demonstration of the deployed system to a stakeholder panel

---

## Outcomes

- Delivered a fully functional, cross-platform system covering seven distinct subsystems, on schedule as a team
- Real-time visibility into system usage established through an integrated analytics dashboard
- Successfully demonstrated on live web and mobile devices to a stakeholder panel

---

## What I Learned

Working in a team taught me as much about communication and coordination as it did about code. Being responsible for both the database layer and both frontends meant I had to think carefully about how data flowed through the entire system — from schema design to what the user sees on screen. Designing the database to serve seven subsystems simultaneously reinforced the importance of planning data architecture before writing a single line of application code. Building the same application for web and mobile in parallel also sharpened my understanding of shared state, consistent data access, and the discipline required to keep two platforms in sync throughout a delivery lifecycle.

---

## Author

**Kgalalelo Sithole** — Frontend Developer and Database Designer
BSc Information Technology (Computer Science and Informatics) — University of Johannesburg
[LinkedIn](https://linkedin.com/in/kgalalelo-sithole) · [GitHub](https://github.com/KKS-Projects) · kgalalelokgaugelo@gmail.com
