# Preliminary Requirements Specification

Design and Development of a Secure Integrated Healthcare Management Platform: A Prototype for Yemen

Version 0.1 | 12 October 2026

Mohammed Khaled Mohammed Ba Dhib | Neptun: CM8P6T


## 1. Project overview

This thesis proposes a prototype of an integrated healthcare management system tailored to the context of Yemen. It aims to demonstrate how shared patient registration, role-based access, doctor availability and appointment booking can operate across multiple healthcare facilities.

This document presents preliminary, reviewable requirements for four foundational areas: (1) registration, (2) actors and permissions, (3) doctor schedules, and (4) appointments. It is not yet a complete specification.


### 1.1 Scope and assumptions

Prototype facility types: hospitals, clinics and laboratories; initial appointment workflows concern doctors in hospitals and clinics.

One centralized patient identity is shared across participating facilities. National ID is required for standard registration; emergency and identity-exception procedures require later specification.

Ministry of Health administrative dashboards, national licensing workflows and advanced healthcare modules are outside the initial prototype scope.

Cash or pay-at-facility is the baseline payment approach; an online payment gateway is not required.

Detailed clinical records, prescriptions and laboratory processing are later modules; an encounter reference is needed for follow-up authorization.


## 2. Actors and responsibilities

| Actor | Core responsibility |
| --- | --- |
| Patient | Register, maintain permitted profile information, view and manage appointments. |
| Doctor | Set availability by facility, conduct consultations, authorize follow-up visits. |
| Receptionist | Register and locate patients, book on their behalf, check in arrivals, record permitted payments. |
| Laboratory staff | Access authorized laboratory requests and upload results (later module). |
| Authorized laboratory professional | Verify and approve laboratory results for release (later module). |
| Facility administrator | Manage departments, staff/facility affiliations, access permissions and configurable fees; review urgent doctor absences. |


### 2.1 Actor and authorization requirements

| ID | Functional requirement |
| --- | --- |
| FR-ACT-01 | The system shall authenticate users and provide interfaces according to assigned roles. |
| FR-ACT-02 | The system shall restrict staff operations to facilities and permissions assigned to them. |
| FR-ACT-03 | The system shall allow authorized facility administrators to manage staff affiliations and permissions. |

Business rules: Doctors may be affiliated with multiple facilities. Receptionists must not edit clinical records. Administrative privileges do not automatically grant clinical privileges.


## 3. Registration

Goal: Create a consistent patient identity that can be used by authorized participating facilities without duplicate records.

| ID | Functional requirement |
| --- | --- |
| FR-REG-01 | The system shall register patients using a national ID and required demographic/contact details. |
| FR-REG-02 | The system shall allow authorized receptionists to register patients on their behalf. |
| FR-REG-03 | The system shall check national ID uniqueness before creating a patient record. |
| FR-REG-04 | The system shall allow patients and authorized staff to update permitted profile fields. |
| FR-REG-05 | The system shall log identity/profile modifications with user and timestamp. |

Business rules: Each standard patient registration uses one unique national ID; a patient has one shared record across facilities. A patient record created by a receptionist does not require an activated patient online account. Identity exceptions and emergency registration will be specified separately.


## 4. Doctor schedules

Goal: Maintain accurate doctor availability across multiple facilities and generate bookable consultation slots.

| ID | Functional requirement |
| --- | --- |
| FR-SCH-01 | The system shall allow doctors to define recurring weekly working hours for each affiliated facility. |
| FR-SCH-02 | The system shall support date-specific exceptions, including reduced hours and unavailability. |
| FR-SCH-03 | The system shall generate appointment slots from availability and consultation duration. |
| FR-SCH-04 | The system shall prevent overlapping doctor appointments across all affiliated facilities. |
| FR-SCH-05 | The system shall identify affected appointments before applying schedule changes. |
| FR-SCH-06 | The system shall allow doctors to report unexpected unavailability immediately with a reason and affected period. |

Business rules: Date-specific exceptions override recurring hours. Planned changes affecting booked appointments normally require at least 48 hours’ notice. Unexpected illness/emergency can be reported immediately without prior administrator approval; affected not-yet-started appointments are cancelled, patients are notified, and the event is reviewed afterward. In-progress consultations remain unchanged.


## 5. Appointment management

Goal: Support doctor-specific booking, regular and authorized follow-up appointments, and controlled changes to existing reservations.

| ID | Functional requirement |
| --- | --- |
| FR-APT-01 | The system shall let patients select facility, department, doctor, date and available time slot. |
| FR-APT-02 | The system shall allow receptionists to book appointments for existing or newly registered patients. |
| FR-APT-03 | The system shall show patients their future appointments and appointment status. |
| FR-APT-04 | The system shall support cancellation and rescheduling subject to applicable rules. |
| FR-APT-05 | The system shall prevent double booking and overlapping appointments for the same patient or doctor. |
| FR-APT-06 | The system shall distinguish regular appointments from follow-up appointments. |
| FR-APT-07 | The system shall allow patients or receptionists to book follow-ups using valid authorizations. |
| FR-APT-08 | The system shall record cancellation/rescheduling charges and generate notifications for affected bookings. |


### 5.1 Appointment business rules

Each appointment is with a specific doctor; departments serve as filters rather than independent booking targets.

Patients may hold multiple future appointments with different doctors, but only one active future regular appointment with the same doctor across all facilities to prevent holding multiple appointments.

Patient-initiated cancellation or rescheduling is allowed at least 12 hours before appointment start; late cancellation charges a fee that will be recorded to the patient account.

Patient-initiated cancellation and rescheduling fees are percentages of the original consultation fee, configured by the facility and disclosed before confirmation.

Doctor-initiated cancellations do not incur patient cancellation/rescheduling fees; eligible paid appointments initiate refunds.

Booking does not require advance online payment. Rescheduling preserves existing recorded payments and calculates any fee difference.


## 6. Preliminary non-functional requirements

| ID | Quality attribute | Requirement |
| --- | --- | --- |
| NFR-01 | Security | The system shall enforce authenticated access and role/facility-based authorization. |
| NFR-02 | Privacy | Patient information shall be visible only to users with appropriate permissions. |
| NFR-03 | Integrity | Booking operations shall be atomic to prevent duplicate reservations under concurrent requests. |
| NFR-04 | Auditability | The system shall retain auditable records of profile, scheduling, appointment and fee changes. |
| NFR-05 | Usability | Core registration and booking workflows shall be usable by patients and reception staff. |
| NFR-06 | Reliability | Confirmed schedule changes and cancellations shall remain consistent even if notification delivery fails. |
| NFR-07 | Maintainability | The prototype shall separate registration, authorization, scheduling and appointment functions into maintainable modules. |

Quantitative performance, availability, accessibility and security test targets will be specified after supervisor feedback and selection of the implementation stack.


## 7. Illustrative acceptance checks

| Case | Expected outcome |
| --- | --- |
| Patient books Doctor A and Doctor B on different non-overlapping times | Allowed. |
| Patient tries to book a second future regular visit with Doctor A | Rejected, even at another facility. |
| Two users attempt to reserve the same doctor slot simultaneously | Only one reservation succeeds. |
| Patient cancels exactly 12 hours before appointment | Allowed; with no fee. |
| Doctor reports illness for the entire next working day | Affected future appointments cancelled; patients notified; no patient fee; review logged. |


## 8. Next steps

Validate the prototype scope and the five operational actor categories (with laboratory approval as a distinct permission).

Move on to identify the functional and non-functional requirements for the other actors: Lab Staff and Facility Administrators.

Develop use-case diagrams and workflows for registration, scheduling and booking.
