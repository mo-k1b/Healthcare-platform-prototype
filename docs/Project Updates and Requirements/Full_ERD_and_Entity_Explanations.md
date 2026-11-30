# Healthcare Management Platform for Yemen
## Complete Entity–Relationship Design and Entity Explanations

**Project:** Design and Development of a Secure Integrated Healthcare Management Platform: A Prototype for Yemen  
**Institution:** University of Nyíregyháza  
**Programme:** BSc Computer Science  
**Document status:** Database-design draft for academic review  
**Source baseline:** *Healthcare_Platform_ERD_Design_Update_v1.4* (28 November 2026) and the approved referral decisions recorded subsequently.

---

## 1. Purpose and scope

This document consolidates the current logical database design into a Markdown reference. It describes the nine modules, their principal entities, relationships, key attributes and business rules. It is a design document, not a claim that the database has already been implemented.

The current model contains **50 entities across nine modules**: 45 entities in the original eight modules and five entities in the laboratory and imaging referral extension.

### 1.1 Agreed scope decisions

- The platform uses one global user identity. Patient and staff roles are represented through related profiles.
- Staff roles and administrative authority are facility-scoped. A facility role does not automatically grant system-wide privileges.
- Appointments are doctor-specific. Department and specialist care is accessed through the normal appointment-booking workflow.
- Referrals are limited to **laboratory and imaging investigations**.
- A referral is created during an existing consultation and **does not store or preselect a destination facility**.
- One referral may contain multiple requested investigations. Each referral item is fulfilled independently.
- A separate `PATIENT_SERVICE` entity/workflow is not included in this prototype. Tests and imaging procedures remain related to referrals in the current model.
- `MEDICAL_SERVICE.is_active` controls whether a catalogue service can be selected for new referrals. `REFERRAL_ITEM.is_active` controls whether a particular requested item remains available for fulfilment.
- Only approved results are published to the patient's medical record. Result correction and re-upload must be retained as separate submissions.

### 1.2 Notation

- **PK** — Primary key.
- **FK** — Foreign key.
- **UNIQUE** — Unique constraint.
- **1:N** — One-to-many relationship.
- **1:1** — One-to-one relationship.
- **M:N** — Many-to-many relationship, normally implemented through an associative entity.
- `o|` / `||` in Mermaid ER diagrams indicate optional/mandatory one-side cardinality; `o{` / `|{` indicate zero-or-many / one-or-many.

> Attribute lists below reproduce the attributes visible in the current ERD diagrams and design report. Where the source diagram does not show a complete attribute list, the entity explanation is provided without inventing additional columns. Datatypes and final enum values remain to be specified during physical database design.

---

# 2. Module 1 — Identity and User Accounts

**Purpose:** Establish one global identity for each person and distinguish the global account from patient and facility-specific staff identities.

## 2.1 ERD

```mermaid
erDiagram
    NATIONALITY ||--o{ USER_ACCOUNT : classifies
    DISTRICT ||--o{ USER_ACCOUNT : residence
    CITY ||--o{ DISTRICT : contains
    USER_ACCOUNT ||--|| PATIENT_PROFILE : has
    USER_ACCOUNT ||--|{ USER_IDENTITY_DOCUMENT : identifies
    IDENTITY_TYPE ||--o{ USER_IDENTITY_DOCUMENT : categorizes
    USER_ACCOUNT ||--o{ USER_PROFILE_CHANGE_LOG : has_changes

    USER_ACCOUNT {
        int user_id PK
        int nationality_id FK
        int district_id FK
        bit gender
        varchar first_name
        varchar middle_name
        varchar last_name
        date date_of_birth
        varchar email
        varchar password_hash
        varchar primary_phone
        text address_details
        varchar account_status
        datetime created_at
        datetime updated_at
    }
    PATIENT_PROFILE {
        int patient_id PK
        int user_id FK_UQ
        datetime created_at
    }
    NATIONALITY {
        int nationality_id PK
        varchar nationality_name
        varchar country_code
    }
    CITY {
        int city_id PK
        varchar city_name
    }
    DISTRICT {
        int district_id PK
        int city_id FK
        varchar district_name
    }
    IDENTITY_TYPE {
        int identity_type_id PK
        varchar identity_type_name
    }
    USER_IDENTITY_DOCUMENT {
        int identity_document_id PK
        int user_id FK
        int identity_type_id FK
        varchar identity_number
        date issue_date
        date expiry_date
        boolean is_current
    }
    USER_PROFILE_CHANGE_LOG {
        int change_id PK
        int user_id FK
        int changed_by_user_id FK
        varchar field_name
        text old_value
        text new_value
        text change_reason
        datetime changed_at
    }
```

## 2.2 Entity explanations

### `USER_ACCOUNT`
The global account represents one person across all participating facilities. It stores the person's core identity, contact and account information. Email is deliberately not unique; identity-document uniqueness is used to help prevent duplicate identities. District is mandatory. The nationality seed row must exist before accounts using the default nationality are inserted.

**Key rules:**
- Every account automatically receives one `PATIENT_PROFILE`, including accounts belonging to doctors and other staff.
- Receptionists may create global patient accounts. Staff registration must select an existing global account rather than create a new identity.
- Sensitive identity changes require approval by an authorized Facility System Administrator and are applied globally. Old and new values are retained in the change log.

### `PATIENT_PROFILE`
A patient profile is created automatically in the same transaction as `USER_ACCOUNT`. One patient profile is shared across facilities; separate patient profiles are not created for each facility. Patients may view their own medical history, prescriptions, diagnoses, allergies, conditions and completed reports, but cannot directly edit clinical records or self-enter allergies and conditions.

### `NATIONALITY`
A predefined reference catalogue used by `USER_ACCOUNT`. Yemeni nationality is the default through the seeded row with `nationality_id = 0`. Nationality is independent of identity-document type.

### `CITY`
The parent geographical level for districts. It provides a consistent location reference for users and facilities.

### `DISTRICT`
Each district belongs to one city. `USER_ACCOUNT.district_id` and `FACILITY.district_id` are mandatory foreign keys.

### `IDENTITY_TYPE`
A predefined and centrally maintained catalogue of identity-document types. The selected document type is independent of the person's nationality.

### `USER_IDENTITY_DOCUMENT`
Stores identity documents associated with a global user account. Every user must provide at least one current identity document before registration is completed. Previous documents are retained as historical records.

**Integrity rules:**
- At most one current identity document is permitted per user. The design proposes a generated current-user key and a `UNIQUE` index in MySQL.
- Identity number uniqueness is globally enforced together with identity type, subject to final jurisdiction-specific validation.
- The relationship is 1:N, although the registration business rule requires at least one current document at completed registration.

### `USER_PROFILE_CHANGE_LOG`
An append-only history of sensitive identity/profile changes. It records the user, the person who made the change, the affected field, old and new values, reason and timestamp. Approved sensitive changes take effect globally across facilities.

## 2.3 Relationships and integrity

- `USER_ACCOUNT` 1:1 `PATIENT_PROFILE`.
- `USER_ACCOUNT` 1:N `USER_IDENTITY_DOCUMENT` and `USER_PROFILE_CHANGE_LOG`.
- `NATIONALITY` 1:N `USER_ACCOUNT`.
- `CITY` 1:N `DISTRICT`.
- `DISTRICT` 1:N `USER_ACCOUNT` and `FACILITY`.
- `IDENTITY_TYPE` 1:N `USER_IDENTITY_DOCUMENT`.

---

# 3. Module 2 — Facilities and Departments

**Purpose:** Represent participating healthcare facilities and their internal departments.

## 3.1 ERD

```mermaid
erDiagram
    DISTRICT ||--o{ FACILITY : locates
    FACILITY ||--o{ DEPARTMENT : contains
    DEPARTMENT_TYPE ||--o{ DEPARTMENT : classifies
    FACILITY ||--|{ FACILITY_TYPE_ASSIGNMENT : has
    FACILITY_TYPE ||--o{ FACILITY_TYPE_ASSIGNMENT : assigned_type

    FACILITY {
        int facility_id PK
        int district_id FK
        varchar facility_name
        varchar facility_code UK
        varchar ownership_type
        text address_details
        varchar phone
        varchar email
        varchar facility_status
        datetime created_at
    }
    FACILITY_TYPE {
        int facility_type_id PK
        varchar type_name
    }
    FACILITY_TYPE_ASSIGNMENT {
        int assignment_id PK
        int facility_id FK
        int facility_type_id FK
    }
    DEPARTMENT_TYPE {
        int department_type_id PK
        varchar type_name
    }
    DEPARTMENT {
        int department_id PK
        int facility_id FK
        int department_type_id FK
        varchar department_name
        varchar department_status
    }
```

## 3.2 Entity explanations

### `FACILITY`
Represents a participating healthcare facility and its contact, location, ownership and status information. A facility belongs to one district and may have multiple facility types through `FACILITY_TYPE_ASSIGNMENT`. Facility is the scope boundary for staff administration and facility-scoped roles.

**Design note:** Earlier drafts proposed `PUBLIC` and `PRIVATE` ownership values. `NGO/charitable` appeared in a generated draft but was not separately confirmed and must not be implemented without approval. Ownership type is distinct from facility type.

### `FACILITY_TYPE`
A reference catalogue for facility categories. A facility may have more than one type; for example, a hospital may also provide laboratory services.

### `FACILITY_TYPE_ASSIGNMENT`
Associative entity implementing the M:N relationship between `FACILITY` and `FACILITY_TYPE`. The pair `(facility_id, facility_type_id)` is unique. Each facility must have at least one type before activation.

### `DEPARTMENT_TYPE`
A reference catalogue for department categories. It separates general department classification from the facility-specific department name.

### `DEPARTMENT`
A department belongs to exactly one facility and is not shared across facilities. It is used to filter doctors and schedules; appointment booking remains doctor-specific. The pair `(facility_id, department_name)` is unique. Facility activation requires at least one department under the validated design baseline.

## 3.3 Relationships and integrity

- `FACILITY` 1:N `DEPARTMENT` and `FACILITY_TYPE_ASSIGNMENT`.
- `FACILITY_TYPE` 1:N `FACILITY_TYPE_ASSIGNMENT`; `FACILITY` and `FACILITY_TYPE` form an M:N relationship.
- `DEPARTMENT_TYPE` 1:N `DEPARTMENT`.
- Each department belongs to one facility.

---

# 4. Module 3 — Staff Roles and Permissions

**Purpose:** Separate global user identity from facility-specific employment/affiliation and enforce facility-scoped authorization.

## 4.1 ERD

```mermaid
erDiagram
    USER_ACCOUNT ||--o{ STAFF_PROFILE : identifies
    FACILITY ||--o{ STAFF_PROFILE : engages
    STAFF_PROFILE ||--o{ STAFF_FACILITY_ROLE : receives
    FACILITY ||--o{ STAFF_FACILITY_ROLE : scopes
    ROLE ||--o{ STAFF_FACILITY_ROLE : assigned_role
    STAFF_PROFILE ||--o{ STAFF_DEPARTMENT : assigned_to
    DEPARTMENT ||--o{ STAFF_DEPARTMENT : includes
    ROLE ||--o{ ROLE_PERMISSION : grants
    PERMISSION ||--o{ ROLE_PERMISSION : included_in

    STAFF_PROFILE {
        int staff_id PK
        int user_id FK
        int facility_id FK
        varchar staff_status
        datetime created_at
    }
    ROLE {
        int role_id PK
        varchar role_name
    }
    PERMISSION {
        int permission_id PK
        varchar permission_code
        text description
    }
    ROLE_PERMISSION {
        int role_permission_id PK
        int role_id FK
        int permission_id FK
    }
    STAFF_FACILITY_ROLE {
        int staff_facility_role_id PK
        int staff_id FK
        int facility_id FK
        int role_id FK
        boolean is_active
    }
    STAFF_DEPARTMENT {
        int staff_department_id PK
        int staff_id FK
        int department_id FK
        datetime assigned_at
        boolean is_active
    }
```

## 4.2 Entity explanations

### `STAFF_PROFILE`
Represents a user's staff affiliation at one facility. The Facility System Administrator must select an existing global `USER_ACCOUNT`; staff registration cannot create a new global account. The same global user may have separate staff profiles at multiple facilities. Deactivation is facility-specific and does not deactivate the global account, patient profile or other facility profiles.

When a staff profile is deactivated, its facility roles and department assignments are automatically deactivated while history is retained. Historical consultations and prescriptions remain accessible to authorized users. `UNIQUE(user_id, facility_id)` prevents duplicate staff profiles for the same user at one facility.

### `ROLE`
Stores reusable role definitions such as Doctor, Receptionist, Laboratory Staff, Authorized Laboratory Professional and Facility Administrator. Patient is not a staff role. Administrative permissions do not automatically grant clinical permissions.

### `PERMISSION`
Defines individual actions, such as viewing patient records, registering patients, creating appointments or approving results. Backend authorization must enforce both permission and facility scope.

### `ROLE_PERMISSION`
Associative entity implementing the M:N relationship between roles and permissions. The pair `(role_id, permission_id)` is unique. Role permissions are predefined/configured by authorized facility administrators within their facility scope.

### `STAFF_FACILITY_ROLE`
Assigns one or more roles to a staff member at a facility. The same person may have different roles at different facilities. System-wide access must not be inferred from a facility role; global/system administrator authorization requires a separately defined implementation-level model.

**Integrity note:** `facility_id` is repeated although `STAFF_PROFILE` already contains it. This is acceptable only if a composite foreign key ensures both facility references match.

### `STAFF_DEPARTMENT`
Associates staff with one or more departments within their facility. Department assignment is deactivated automatically when the related staff profile is deactivated. The department must belong to the same facility as the staff profile; enforce this with a composite FK or equivalent application-level constraint. `UNIQUE(staff_id, department_id)` prevents duplicate assignments.

## 4.3 Relationships and integrity

- `USER_ACCOUNT` 1:N `STAFF_PROFILE`; `FACILITY` 1:N `STAFF_PROFILE`.
- `STAFF_PROFILE` 1:N `STAFF_FACILITY_ROLE` and `STAFF_DEPARTMENT`.
- `ROLE` M:N `PERMISSION` through `ROLE_PERMISSION`.
- The facility in a staff profile must match the facility of its role and department assignments.

---

# 5. Module 4 — Doctor Professional Information

**Purpose:** Maintain facility-specific doctor information, professional credentials, specializations and doctor-managed contact details.

## 5.1 ERD

```mermaid
erDiagram
    STAFF_PROFILE ||--o| DOCTOR_PROFILE : has_doctor_profile
    DOCTOR_PROFILE ||--o{ DOCTOR_SPECIALIZATION : has
    SPECIALIZATION ||--o{ DOCTOR_SPECIALIZATION : classifies
    DOCTOR_PROFILE ||--o{ DOCTOR_QUALIFICATION : holds
    DOCTOR_PROFILE ||--o{ DOCTOR_CONTACT : maintains

    DOCTOR_PROFILE {
        int doctor_id PK
        int staff_id FK_UQ
        varchar license_number UK
        text professional_bio
        varchar doctor_status
    }
    SPECIALIZATION {
        int specialization_id PK
        varchar specialization_name
        text description
        boolean is_active
    }
    DOCTOR_SPECIALIZATION {
        int doctor_specialization_id PK
        int doctor_id FK
        int specialization_id FK
        boolean is_primary
        datetime assigned_at
    }
    DOCTOR_QUALIFICATION {
        int qualification_id PK
        int doctor_id FK
        varchar qualification_name
        varchar institution
        date award_date
        varchar qualification_document
    }
    DOCTOR_CONTACT {
        int doctor_contact_id PK
        int doctor_id FK
        varchar contact_type
        varchar contact_value
        boolean is_primary
    }
```

## 5.2 Entity explanations

### `DOCTOR_PROFILE`
A doctor profile belongs to a facility-specific `STAFF_PROFILE`, not directly to the global account. The same person working as a doctor at two facilities has separate doctor profiles. The doctor licence number is globally unique. The Facility Administrator manages the professional profile; doctors have read-only access to this profile. Doctor contact details are managed by the doctor.

### `SPECIALIZATION`
A predefined specialization catalogue managed by authorized administrators.

### `DOCTOR_SPECIALIZATION`
Associative entity implementing the M:N relationship between doctor profiles and specializations. A doctor may have multiple specializations. At most one primary specialization should be enforced per doctor, for example through a suitable unique generated-column strategy.

### `DOCTOR_QUALIFICATION`
Stores qualifications associated with the facility-specific doctor profile. It is managed by the Facility Administrator; the doctor can view but cannot directly edit professional qualifications.

### `DOCTOR_CONTACT`
Stores doctor-managed contact details. Facility administrators may have administrative oversight, but maintenance belongs to the doctor. Only one primary contact per contact type/doctor may be enforced if that is the intended user-interface rule; the final uniqueness rule requires confirmation.

## 5.3 Relationships and integrity

- `STAFF_PROFILE` 1:0..1 `DOCTOR_PROFILE`.
- `DOCTOR_PROFILE` M:N `SPECIALIZATION` through `DOCTOR_SPECIALIZATION`.
- `DOCTOR_PROFILE` 1:N `DOCTOR_QUALIFICATION` and `DOCTOR_CONTACT`.

---

# 6. Module 5 — Doctor Schedules and Availability

**Purpose:** Define recurring doctor availability and date-specific exceptions used to calculate bookable appointment slots.

## 6.1 ERD

```mermaid
erDiagram
    DOCTOR_PROFILE ||--o{ DOCTOR_SCHEDULE : has
    FACILITY ||--o{ DOCTOR_SCHEDULE : hosts
    DEPARTMENT ||--o{ DOCTOR_SCHEDULE : organizes
    DOCTOR_SCHEDULE ||--o{ SCHEDULE_EXCEPTION : modified_by

    DOCTOR_SCHEDULE {
        int schedule_id PK
        int doctor_id FK
        int facility_id FK
        int department_id FK
        int day_of_week
        time start_time
        time end_time
        int slot_duration_minutes
        int capacity
        date effective_from
        date effective_until
        boolean is_active
        datetime created_at
        datetime updated_at
    }
    SCHEDULE_EXCEPTION {
        int exception_id PK
        int schedule_id FK
        date exception_date
        time start_time
        time end_time
        varchar exception_type
        text reason
        int created_by_user_id FK
    }
```

## 6.2 Entity explanations

### `DOCTOR_SCHEDULE`
A recurring schedule belongs to one doctor, facility and department. Bookable slots are generated from recurring schedules, date-specific exceptions and existing appointments. A separate `APPOINTMENT_SLOT` table was not approved. Overlapping doctor appointments/schedules across affiliated facilities must be prevented.

Schedule changes take effect immediately under the latest validation decision, and affected existing appointments must be identified and handled. Earlier workflow documents specify 12-hour notice for changes affecting existing appointments; this conflicts with the later immediate-change decision and must be reconciled before implementation. The doctor must be actively assigned to the facility and department during the schedule's effective period.

### `SCHEDULE_EXCEPTION`
A date-specific exception overrides the recurring schedule. It can represent full-day or partial-day unavailability and, if supported, additional availability. Every exception is attributable to a user and auditable.

## 6.3 Relationships and integrity

- `DOCTOR_PROFILE` 1:N `DOCTOR_SCHEDULE`.
- `FACILITY` 1:N `DOCTOR_SCHEDULE`.
- `DEPARTMENT` 1:N `DOCTOR_SCHEDULE`.
- `DOCTOR_SCHEDULE` 1:N `SCHEDULE_EXCEPTION`.
- Doctor, facility and department assignments must be valid and active for the schedule period.

---

# 7. Module 6 — Appointment Management

**Purpose:** Support doctor-specific booking, follow-up authorization, cancellation/rescheduling and appointment status history.

## 7.1 ERD

```mermaid
erDiagram
    PATIENT_PROFILE ||--o{ APPOINTMENT : books
    DOCTOR_PROFILE ||--o{ APPOINTMENT : attends
    FACILITY ||--o{ APPOINTMENT : hosts
    DEPARTMENT ||--o{ APPOINTMENT : categorizes
    DOCTOR_SCHEDULE ||--o{ APPOINTMENT : supplies_availability
    APPOINTMENT ||--o{ APPOINTMENT_STATUS_HISTORY : records
    APPOINTMENT ||--o| FOLLOWUP_AUTHORIZATION : source_appointment
    FOLLOWUP_AUTHORIZATION o|--o| APPOINTMENT : used_for_followup

    APPOINTMENT {
        int appointment_id PK
        int patient_id FK
        int doctor_id FK
        int facility_id FK
        int department_id FK
        int schedule_id FK
        int followup_authorization_id FK
        int rescheduled_to_appointment_id FK
        datetime appointment_start
        datetime appointment_end
        varchar appointment_type
        varchar appointment_status
        decimal fee_amount
        char currency
        datetime booked_at
        datetime cancelled_at
    }
    APPOINTMENT_STATUS_HISTORY {
        int history_id PK
        int appointment_id FK
        varchar previous_status
        varchar new_status
        int changed_by_user_id FK
        datetime changed_at
    }
    FOLLOWUP_AUTHORIZATION {
        int authorization_id PK
        int source_appointment_id FK
        int patient_id FK
        int doctor_id FK
        datetime authorized_at
        datetime expires_at
        varchar authorization_status
        boolean single_use
    }
```

## 7.2 Entity explanations

### `APPOINTMENT`
Each appointment is with one specific doctor; department is a filter/context rather than an independent booking target. Patients may book across eligible facilities, while receptionists may book only within their assigned facility. The selected slot is reserved atomically at booking, including while payment is pending.

A patient may hold multiple future appointments with different doctors, but only one active future regular appointment with the same doctor across facilities. Patient-initiated cancellation/rescheduling is allowed at least four hours before the start time; exactly four hours is allowed. Rescheduling preserves the original appointment history: the original booking is cancelled/rescheduled and a new appointment is created only after the new slot is successfully reserved. Patients and receptionists can view appointment history, including cancelled and missed appointments. An unpaid appointment remains pending through its appointment date; `NO_SHOW` is recorded only when the patient actually fails to attend.

### `APPOINTMENT_STATUS_HISTORY`
An append-only history of appointment status transitions. It captures cancellation, rescheduling, completion and no-show transitions. Exact allowed status values and the transition matrix must be finalized before implementation.

### `FOLLOWUP_AUTHORIZATION`
Allows a doctor to authorize a follow-up appointment. Authorization expires by the day of the authorized appointment and may be used for one follow-up booking only. The foreign-key design must be directional to avoid a circular dependency: the authorization points to its source appointment, and the booked follow-up appointment references the authorization.

## 7.3 Relationships and integrity

- `PATIENT_PROFILE`, `DOCTOR_PROFILE`, `FACILITY`, `DEPARTMENT` and `DOCTOR_SCHEDULE` each relate 1:N to `APPOINTMENT`.
- `APPOINTMENT` 1:N `APPOINTMENT_STATUS_HISTORY`.
- A `FOLLOWUP_AUTHORIZATION` is consumed by at most one follow-up appointment.

---

# 8. Module 7 — Finance and Payments

**Purpose:** Define facility consultation fees, payments, refunds, fee exemptions and outstanding-balance approvals.

## 8.1 ERD

```mermaid
erDiagram
    FACILITY ||--o{ CONSULTATION_FEE : defines
    DEPARTMENT ||--o{ CONSULTATION_FEE : default_fee
    DOCTOR_PROFILE o|--o{ CONSULTATION_FEE : optional_override
    APPOINTMENT ||--o{ PAYMENT : has
    STAFF_PROFILE ||--o{ PAYMENT : receives
    PAYMENT ||--o{ REFUND : refunded_by
    PATIENT_PROFILE ||--o{ FEE_EXEMPTION_REQUEST : requests
    APPOINTMENT ||--o{ FEE_EXEMPTION_REQUEST : applies_to
    STAFF_PROFILE o|--o{ FEE_EXEMPTION_REQUEST : reviews
    APPOINTMENT ||--o{ PAYMENT_EXCEPTION_APPROVAL : exception_for
    STAFF_PROFILE ||--o{ PAYMENT_EXCEPTION_APPROVAL : approves

    CONSULTATION_FEE {
        int fee_id PK
        int facility_id FK
        int department_id FK
        int doctor_id FK_optional
        decimal amount
        char currency
        date effective_from
        date effective_until
        boolean is_active
    }
    PAYMENT {
        int payment_id PK
        int appointment_id FK
        int received_by_staff_id FK
        decimal amount
        char currency
        varchar payment_status
        datetime paid_at
        varchar receipt_number
    }
    REFUND {
        int refund_id PK
        int payment_id FK
        decimal refund_amount
        text refund_reason
        varchar refund_status
        int approved_by_staff_id FK
        datetime refunded_at
    }
    FEE_EXEMPTION_REQUEST {
        int exemption_id PK
        int patient_id FK
        int appointment_id FK
        int reviewed_by_staff_id FK
        decimal requested_amount
        text reason
        varchar exemption_status
        datetime submitted_at
        datetime reviewed_at
    }
    PAYMENT_EXCEPTION_APPROVAL {
        int approval_id PK
        int appointment_id FK
        int approved_by_staff_id FK
        varchar approval_type
        decimal outstanding_amount
        varchar approval_status
        datetime approved_at
        text reason
    }
```

## 8.2 Entity explanations

### `CONSULTATION_FEE`
Supports a general department fee and a doctor-specific fee. A doctor-specific fee overrides the department default. Fee configuration is managed by authorized Facility Administrators within their facility scope. The appointment stores a fee snapshot so later fee changes do not rewrite historical bookings.

### `PAYMENT`
Payments are made at the facility; no online payment gateway or `payment_method` field is included. Receptionists collect and record payments and issue receipts. The current validated workflow assumes full payment rather than partial payments. `received_by_staff_id` is required for successful payment records; pending records, if stored, may require a nullable receiver until collection.

### `REFUND`
A refund is a separate record linked to the original payment. The original payment is preserved and is not deleted or overwritten. Refund approval is facility-scoped and auditable. The refund amount must not exceed the refundable amount of the original payment.

### `FEE_EXEMPTION_REQUEST`
Allows a Facility Administrator to approve full or partial fee exemptions. The exemption is tied to a specific appointment and patient. The review decision and reviewer must be recorded.

### `PAYMENT_EXCEPTION_APPROVAL`
Allows a routine consultation to proceed when an outstanding balance is explicitly authorized. The outstanding balance must be paid at the facility where the consultation occurred. Approval is performed by a Facility Administrator within that facility's scope.

## 8.3 Relationships and integrity

- `FACILITY` and `DEPARTMENT` 1:N `CONSULTATION_FEE`; optional `DOCTOR_PROFILE` selects a doctor-specific override.
- `APPOINTMENT` 1:N `PAYMENT`.
- `PAYMENT` 1:N `REFUND`; cumulative refunds must not exceed the refundable amount.
- `APPOINTMENT` 1:N `FEE_EXEMPTION_REQUEST` and `PAYMENT_EXCEPTION_APPROVAL`.

---

# 9. Module 8 — Medical Records and Consultations

**Purpose:** Maintain longitudinal patient clinical information, consultation records, diagnoses, medications, allergies, conditions and controlled record access.

## 9.1 ERD

```mermaid
erDiagram
    APPOINTMENT ||--o| CONSULTATION : produces
    PATIENT_PROFILE ||--o{ CONSULTATION : owns
    DOCTOR_PROFILE ||--o{ CONSULTATION : conducts
    FACILITY ||--o{ CONSULTATION : occurs_at
    DEPARTMENT ||--o{ CONSULTATION : occurs_in
    CONSULTATION ||--o{ CLINICAL_NOTE : documents
    CONSULTATION ||--o{ CLINICAL_AMENDMENT : amended_by
    CONSULTATION ||--o{ CONSULTATION_DIAGNOSIS : records
    DIAGNOSIS ||--o{ CONSULTATION_DIAGNOSIS : selected
    MEDICATION ||--o{ MEDICATION_FORMULATION : has
    CONSULTATION ||--o{ CONSULTATION_MEDICATION : prescribes
    MEDICATION_FORMULATION ||--o{ CONSULTATION_MEDICATION : prescribed_as
    PATIENT_PROFILE ||--o{ PATIENT_ALLERGY : has
    PATIENT_PROFILE ||--o{ PATIENT_CONDITION : has
    DIAGNOSIS o|--o{ PATIENT_CONDITION : optional_catalogue_link
    PATIENT_PROFILE ||--o{ PATIENT_RECORD_ACCESS : grants_context
    DOCTOR_PROFILE ||--o{ PATIENT_RECORD_ACCESS : receives
    APPOINTMENT ||--o{ PATIENT_RECORD_ACCESS : authorizes

    CONSULTATION {
        int consultation_id PK
        int appointment_id FK_UQ
        int patient_id FK
        int doctor_id FK
        int facility_id FK
        int department_id FK
        datetime started_at
        datetime ended_at
        varchar consultation_status
        text chief_complaint
        text symptoms
        text examination_findings
        text treatment_plan
        text follow_up_instructions
        datetime created_at
        datetime updated_at
    }
    CLINICAL_NOTE {
        int note_id PK
        int consultation_id FK
        varchar note_type
        text note_content
        int created_by_user_id FK
        datetime created_at
        datetime updated_at
    }
    CLINICAL_AMENDMENT {
        int amendment_id PK
        int consultation_id FK
        int created_by_user_id FK
        text amendment_reason
        text amendment_content
        datetime created_at
    }
    DIAGNOSIS {
        int diagnosis_id PK
        varchar diagnosis_code UK
        varchar diagnosis_name
        text description
        int created_by_user_id FK
        datetime created_at
    }
    CONSULTATION_DIAGNOSIS {
        int consultation_diagnosis_id PK
        int consultation_id FK
        int diagnosis_id FK
        boolean is_primary
        text notes
    }
    MEDICATION {
        int medication_id PK
        varchar medication_code
        varchar medication_name
        text description
        int created_by_user_id FK
        datetime created_at
    }
    MEDICATION_FORMULATION {
        int formulation_id PK
        int medication_id FK
        varchar strength
        varchar dosage_form
        int created_by_user_id FK
        datetime created_at
    }
    CONSULTATION_MEDICATION {
        int consultation_medication_id PK
        int consultation_id FK
        int formulation_id FK
        varchar dosage
        varchar frequency
        varchar route
        varchar duration
        varchar quantity
        text usage_instructions
    }
    PATIENT_ALLERGY {
        int allergy_id PK
        int patient_id FK
        varchar allergen_name
        varchar reaction
        varchar severity
        text notes
        int recorded_by_user_id FK
        datetime recorded_at
    }
    PATIENT_CONDITION {
        int condition_id PK
        int patient_id FK
        int diagnosis_id FK_optional
        varchar condition_name
        varchar condition_status
        date diagnosed_date
        text notes
        int recorded_by_user_id FK
        datetime recorded_at
    }
    PATIENT_RECORD_ACCESS {
        int access_id PK
        int patient_id FK
        int doctor_id FK
        int appointment_id FK
        datetime granted_at
        datetime expires_at
        varchar access_status
    }
```

## 9.2 Entity explanations

### `CONSULTATION`
A consultation is created when the doctor starts the examination, not when the appointment is booked. One appointment can generate at most one consultation. A completed consultation is read-only except for a clinical amendment by the original doctor. Other authorized doctors may conduct a new consultation with the patient; they do not amend another doctor's completed consultation. Patients may view their own consultations and medical history but cannot edit clinical records.

### `CLINICAL_NOTE`
Stores structured or additional notes associated with a consultation. Receptionists cannot access or edit clinical notes. Author and timestamps support traceability.

### `CLINICAL_AMENDMENT`
Only the doctor who completed the original consultation may add an amendment. Other authorized doctors may create a new consultation but cannot amend the original record. The original completed consultation remains unchanged; the amendment is stored separately. Patients can view amendments in their medical history.

### `DIAGNOSIS`
A shared diagnosis catalogue searchable by code or name. Doctors may add missing diagnoses. Doctors cannot edit existing catalogue entries; additions are retained for reuse.

### `CONSULTATION_DIAGNOSIS`
An associative entity between consultations and diagnoses. It supports multiple diagnoses per consultation and a single-primary-diagnosis rule, which should be enforced.

### `MEDICATION`
A shared medication catalogue searchable by name or code. Doctors may add missing medications but cannot edit an existing medication's identity/name. They may extend an existing medication by adding formulations.

### `MEDICATION_FORMULATION`
Stores strengths and dosage forms associated with a medication. One medication may have multiple formulations. Duplicate `(medication_id, strength, dosage_form)` combinations are prevented.

### `CONSULTATION_MEDICATION`
Stores prescription details as part of the consultation. There is no separate prescription entity in the current model. Patients can view and download prescription details; authorized doctors can view prescription history subject to patient-record access.

### `PATIENT_ALLERGY`
Stores allergies as part of the longitudinal patient history. Patients can view allergies but cannot create or edit clinical allergy records directly. Authorized clinical staff record and maintain allergy information.

### `PATIENT_CONDITION`
Stores ongoing or historical patient conditions separately from a single consultation. It may link to the shared diagnosis catalogue or store a condition name when no catalogue match exists. Patients can view conditions but cannot directly create or edit them.

### `PATIENT_RECORD_ACCESS`
Controls doctor access to patient history. A doctor cannot access a patient's history merely because the patient exists in the platform; access is appointment-based. Each doctor receives access through their own active appointment. Access expires when the consultation is completed or the appointment is otherwise no longer valid. Emergency access is excluded from this prototype.

## 9.3 Relationships and integrity

- `APPOINTMENT` 1:0..1 `CONSULTATION`.
- `CONSULTATION` 1:N `CLINICAL_NOTE`, `CLINICAL_AMENDMENT`, `CONSULTATION_DIAGNOSIS` and `CONSULTATION_MEDICATION`.
- `DIAGNOSIS` M:N `CONSULTATION` through `CONSULTATION_DIAGNOSIS`.
- `MEDICATION` 1:N `MEDICATION_FORMULATION`.
- `PATIENT_PROFILE` 1:N `PATIENT_ALLERGY`, `PATIENT_CONDITION` and `PATIENT_RECORD_ACCESS`.

---

# 10. Module 9 — Laboratory and Imaging Referral Management

**Purpose:** Represent doctor-issued requests for laboratory investigations and medical imaging, together with each requested service, its result submission and review, and referral status history.

## 10.1 ERD

```mermaid
erDiagram
    CONSULTATION ||--o{ REFERRAL : generates
    PATIENT_PROFILE ||--o{ REFERRAL : receives
    DOCTOR_PROFILE ||--o{ REFERRAL : creates
    FACILITY ||--o{ REFERRAL : originating_facility
    REFERRAL ||--|{ REFERRAL_ITEM : contains
    MEDICAL_SERVICE ||--o{ REFERRAL_ITEM : identifies
    REFERRAL_ITEM ||--o{ REFERRAL_RESULT : receives_submissions
    STAFF_PROFILE ||--o{ REFERRAL_RESULT : uploads
    STAFF_PROFILE ||--o{ REFERRAL_RESULT : reviews
    REFERRAL ||--o{ REFERRAL_STATUS_HISTORY : tracks
    USER_ACCOUNT ||--o{ REFERRAL_STATUS_HISTORY : changes

    REFERRAL {
        int referral_id PK
        int consultation_id FK
        int patient_id FK
        int referring_doctor_id FK
        int referring_facility_id FK
        varchar referral_category
        varchar priority
        text clinical_reason
        text clinical_notes
        datetime created_at
        date valid_until
        varchar referral_status
    }
    REFERRAL_ITEM {
        int referral_item_id PK
        int referral_id FK
        int medical_service_id FK
        text instructions
        boolean is_active
    }
    MEDICAL_SERVICE {
        int medical_service_id PK
        varchar service_name
        varchar service_category
        text description
        boolean is_active
    }
    REFERRAL_RESULT {
        int result_id PK
        int referral_item_id FK
        int uploaded_by_staff_id FK
        varchar result_summary
        varchar report_reference
        varchar review_status
        int reviewed_by_staff_id FK
        text review_comments
        datetime uploaded_at
        datetime reviewed_at
    }
    REFERRAL_STATUS_HISTORY {
        int history_id PK
        int referral_id FK
        varchar previous_status
        varchar new_status
        datetime changed_at
        text remarks
    }
```

## 10.2 Entity explanations

### `REFERRAL`
The central record for a diagnostic request created by a doctor during an existing consultation. It is linked to the patient, originating consultation, referring doctor and originating facility.

**Scope restrictions:**
- No `destination_facility_id` is stored. The referral is not pre-assigned to a laboratory or imaging centre.
- `referral_category` is restricted to `LABORATORY` or `IMAGING`.
- Department and specialist referrals are excluded. Patients use the normal appointment-booking workflow for those cases.
- A referral may contain multiple requested investigations through `REFERRAL_ITEM`.

### `REFERRAL_ITEM`
Each row represents one laboratory test or imaging procedure requested under a referral. It is linked to one `MEDICAL_SERVICE` catalogue entry.

`is_active` indicates whether this particular requested item remains available for fulfilment. After completion it becomes `FALSE` and must not be reused for another performance. Items are fulfilled independently; completing one item does not deactivate the other items in the same referral.

### `MEDICAL_SERVICE`
A catalogue of selectable laboratory tests and imaging procedures. `service_category` distinguishes `LABORATORY` from `IMAGING`. `is_active` controls whether the catalogue entry may be selected for new referrals; it does not represent completion of a patient investigation.

### `REFERRAL_RESULT`
Captures a result submission for an individual referral item, including the result summary and report reference. Each submission records the uploading staff member and a review decision by an authorized laboratory professional. A rejected result may be corrected and uploaded again as a new result submission; therefore one referral item may have multiple result submissions (1:N).

**Approval rules:**
- Only an approved result is published to the patient's medical record.
- The reviewer must be different from the uploader.
- Rejected submissions remain part of the history; correction creates a new submission rather than overwriting the rejected one.

### `REFERRAL_STATUS_HISTORY`
An append-only record of referral-level status changes, including the responsible user, previous and new status, timestamp and remarks.

## 10.3 Relationships and integrity

- `CONSULTATION` 1:N `REFERRAL`.
- `PATIENT_PROFILE` 1:N `REFERRAL`.
- `DOCTOR_PROFILE` 1:N `REFERRAL`.
- `FACILITY` 1:N `REFERRAL` for the originating facility only.
- `REFERRAL` 1:N `REFERRAL_ITEM`.
- `MEDICAL_SERVICE` 1:N `REFERRAL_ITEM`.
- `REFERRAL_ITEM` 1:N `REFERRAL_RESULT`, preserving corrected and re-uploaded submissions.
- `REFERRAL` 1:N `REFERRAL_STATUS_HISTORY`.
- No destination-facility relationship is included.
- A separate `PATIENT_SERVICE` workflow is not introduced. Laboratory and imaging processing remains referral-based in this prototype.

---

# 11. Cross-module relationships and integrity rules

1. **Global identity:** `USER_ACCOUNT` is the single global identity. `PATIENT_PROFILE` is mandatory and created automatically; `STAFF_PROFILE` and `DOCTOR_PROFILE` are facility-specific extensions.
2. **Facility scope:** Staff permissions, department assignments, doctor profiles, schedules, fees, payments and administrative actions must be constrained to the relevant facility.
3. **Staff deactivation:** Deactivating a `STAFF_PROFILE` deactivates its facility roles and department assignments while preserving the global account and historical clinical and financial records.
4. **Identity documents:** Registration requires at least one current identity document. Only one current document is permitted per user; historical documents remain stored.
5. **Scheduling:** Doctor appointments must not overlap across facilities. Slot reservation must be atomic; available slots are generated from schedules and exceptions rather than stored in a separate slot table.
6. **Appointment lifecycle:** The slot is reserved at booking. Appointment history is retained, the four-hour cancellation/rescheduling rule applies, and `NO_SHOW` is recorded only after actual non-attendance.
7. **Payment eligibility:** Routine consultation may proceed after full payment, an approved full or partial fee exemption, or an approved outstanding-balance exception. Any outstanding balance is paid at the facility where the consultation occurred.
8. **Clinical access:** Doctors access patient history only through their own active appointment. Receptionists must not access clinical notes, diagnoses, allergies, conditions or prescription details.
9. **Clinical integrity:** A completed consultation is not edited. Only its original doctor may append an amendment; another authorized doctor records a new consultation.
10. **Patient access:** Patients may view their own clinical history but cannot modify clinical data.
11. **PDF reports:** Reports are generated locally on the user's device. The current model does not store a central PDF or include a `MEDICAL_REPORT` entity.
12. **Emergency workflow:** Emergency case handling and emergency record-access functions are outside the current prototype scope.
13. **Referral results:** Only approved results become part of the patient's medical record. Uploaded or rejected results must not be presented as approved clinical results.

---

# 12. Activity-diagram alignment review

The current activity diagrams and the ERD are broadly aligned in their main patient, appointment, consultation, prescription and medical-record concepts. They are not yet fully aligned. The following changes are required before treating the activity diagrams as implementation-ready.

### 12.1 Doctor consultation
The current diagram has separate decisions for “Referral required?” and “Laboratory test required?”, with a separate “Create laboratory test request only” action. Replace these with one diagnostic-investigation decision that creates a `LABORATORY` or `IMAGING` referral and adds one or more `REFERRAL_ITEM` records. Tests must not be created outside referrals in the current agreed model.

### 12.2 Referral scope
Revise the existing “Record destination, reason and notes” step. Only laboratory and imaging referrals are supported. Department and specialist needs follow normal facility/department/doctor appointment booking.

### 12.3 Imaging
Add the imaging branch explicitly; it is not represented in the current Doctor Consultation activity diagram.

### 12.4 Laboratory processing
The activity diagram must show result upload, independent review, approval/rejection, correction and re-upload. The ERD retains uploader, reviewer, review status and submission history. A single result row per referral item would not preserve the correction loop.

### 12.5 Facility assignment conflict
The earlier Laboratory Staff requirements state that requests are assigned to their facility and that staff retrieve requests assigned to that facility. This conflicts with the approved decision to omit `destination_facility_id`. The activity diagram must show how laboratory staff access a valid patient-presented referral without assigning a destination facility, or the workflow rule must be reconsidered.

### 12.6 Patient record publication
Only approved results enter the patient record. The activity diagram and ERD must both enforce this rule; uploaded or rejected results must not appear as approved clinical results.

**Conclusion:** The activity diagrams are a useful workflow baseline, but the Doctor Consultation, Referral Recording and Laboratory Test Processing diagrams must be revised to match the final referral scope and the no-destination-facility decision.

---

# 13. Items to finalize before SQL implementation

The following items remain unresolved in the current design baseline and should be settled before physical schema implementation:

1. **Schedule-change timing:** Resolve immediate schedule changes versus the earlier 12-hour/48-hour notice proposals, including treatment of existing appointments.
2. **Laboratory request access:** Define how laboratory and imaging staff retrieve and access patient-presented referrals when no destination facility is stored.
3. **Facility ownership:** Confirm permitted ownership values. `PUBLIC` and `PRIVATE` were established; `NGO/charitable` was not explicitly approved.
4. **System administrator:** Finalize global/system administrator permissions separately from facility-scoped Facility System Administrator permissions.
5. **Approval references:** Decide how a global system administrator is represented in reviewer/approver foreign keys currently referencing `STAFF_PROFILE`.
6. **Doctor identity:** Review the facility-specific `DOCTOR_PROFILE` design against the globally unique doctor licence number and intended cross-facility professional identity.
7. **Follow-up authorization:** Remove the circular relationship before DDL. Use a single directional reference and enforce single-use authorization.
8. **Status definitions:** Define status values and permitted transitions for accounts, staff, facilities, appointments, payments, refunds, exemptions, consultations, referrals, referral items, result reviews and record access.
9. **Facility consistency:** Add composite foreign keys or equivalent constraints so staff, department, schedule, appointment, payment and doctor references belong to the same facility.
10. **Payment calculations:** Specify appointment fee snapshots, cancellation fees, refund calculations and the cumulative refund limit.
11. **Partial payment handling:** Confirm whether successful `PAYMENT` records always represent full payment and how unpaid/pending appointments are represented.
12. **Audit coverage:** Define audit logging for schedule changes, staff deactivation, role changes, fee changes, clinical amendments, profile changes and referral/result actions.
13. **Document storage:** Define storage and access rules for qualification documents and laboratory/imaging result files.
14. **Referral fulfilment and item reuse:** Define the exact event that changes `REFERRAL_ITEM.is_active` to `FALSE`, how completion is confirmed, and how the system prevents a completed item from being used again.
15. **Result submission history:** Confirm the retention and display rules for rejected submissions, corrected submissions and the final approved result.

---

## End of database-design reference

This Markdown document records the current logical ERD and the accompanying design decisions. It should be updated when the remaining implementation decisions are approved. Final table definitions, datatypes, indexes, composite constraints and migration scripts should be produced only after those decisions are settled.
