# Healthcare Platform Prototype

**Thesis title:** Design and Development of a Secure Integrated Healthcare Management Platform: A Prototype for Yemen

## Overview

This repository contains the design documentation and implementation for a BSc thesis project. The system is a **prototype** of an integrated healthcare management platform, addressing the absence of a unified national digital healthcare infrastructure in Yemen. The design is partly inspired by Hungary's "Egészséges Ablak" (Healthy Window) e-health system.

> **Scope note:** This is a BSc thesis prototype, not a production system. It demonstrates a well-defined set of core functions rather than a complete national deployment. Only synthetic test data is used during development and testing.

## Core Features (Prototype Scope)

- Patient and healthcare staff management
- Appointment booking
- Electronic Health Records (EHR)
- Medical referrals
- E-prescriptions
- Role-Based Access Control (RBAC)
- Audit logging
- Data protection (encryption in transit and at rest)

Additional features (ratings, facility licensing, FAQ chatbot) may be added if time permits. National ID integration is demonstrated through a simulated interface only.

## Future Enhancements (Out of Prototype Scope)

- Video consultations (peer-to-peer WebRTC)
- Epidemic/outbreak early-warning system
- Blood bank management
- Real-time hospital bed availability tracker

## Technology Stack

- **Frontend/Backend:** ASP.NET Core (MVC + Web API)
- **Data Access:** Entity Framework Core
- **Database:** SQL Server
- **Authentication:** ASP.NET Core Identity + JWT
- **Architecture:** Three-tier (Presentation, Business Logic, Data Access)

## Repository Structure

```
/docs
  /requirements     - use cases, functional & non-functional requirements
  /design           - ERD, architecture diagrams, wireframes
  /thesis-drafts    - thesis chapter drafts
/src                - application source code
```

## Status

📋 Requirements & design phase
