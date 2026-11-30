Thesis: Design and Development of a Secure Integrated Healthcare Management Platform: A Prototype for Yemen

Name: Mohammed Khaled Mohammed Ba Dhib

Neptun Code: CM8P6T

Update Date: 5 November 2026


### Completion of actor requirements and business rules

Laboratory Staff

| ID | Category | Requirement or rule |
| --- | --- | --- |
| FR-LAB-01 | Functional | The system shall allow Laboratory Staff to retrieve valid laboratory requests assigned to their facility. |
| FR-LAB-02 | Functional | The system shall allow Laboratory Staff to record test progress and upload result documents against the corresponding request. |
| FR-LAB-03 | Functional | The system shall allow Laboratory Staff to correct and re-upload results returned for correction. |
| NFR-LAB-01 | Non-functional | Laboratory functions shall require authenticated, role-based access and protect patient information from unauthorized access. |
| NFR-LAB-02 | Non-functional | Uploaded results and processing actions shall remain accurate, traceable and auditable. |
| BR-LAB-01 | Business rule | Only valid laboratory requests may be processed. |
| BR-LAB-02 | Business rule | Laboratory Staff shall not approve their own uploaded results; approval is reserved for an authorized laboratory professional. |
| BR-LAB-03 | Business rule | A laboratory request does not create a laboratory appointment or booking. |

Authorized Laboratory Professional

| ID | Category | Requirement or rule |
| --- | --- | --- |
| FR-ALP-01 | Functional | The system shall allow authorized professionals to review uploaded laboratory results and approve or reject them. |
| FR-ALP-02 | Functional | The system shall allow rejected results to be returned to Laboratory Staff with a correction request. |
| NFR-ALP-01 | Non-functional | Result review and approval shall be restricted to authenticated users with the designated authorization. |
| NFR-ALP-02 | Non-functional | The system shall preserve result integrity and maintain traceability of review decisions. |
| BR-ALP-01 | Business rule | Uploading and approving a result are separate responsibilities. |
| BR-ALP-02 | Business rule | A professional shall not approve a result uploaded by the same user. |
| BR-ALP-03 | Business rule | Only approved laboratory results may be added to the patient's medical record. |

Facility Administrator

| ID | Category | Requirement or rule |
| --- | --- | --- |
| FR-ADM-01 | Functional | The system shall allow administrators to manage departments, staff accounts and staff affiliations within their facility. |
| FR-ADM-02 | Functional | The system shall allow administrators to assign predefined roles and configure additional permissions. |
| FR-ADM-03 | Functional | The system shall allow administrators to configure consultation fees and review fee-exemption requests. |
| NFR-ADM-01 | Non-functional | Administrative access shall be restricted by facility scope and assigned permissions. |
| NFR-ADM-02 | Non-functional | Administrative changes affecting staff, permissions or fees shall be recorded in an audit log. |
| BR-ADM-01 | Business rule | An administrator may manage only the facility to which they are assigned. |
| BR-ADM-02 | Business rule | A facility may have more than one administrator. |


#### Actor overview


![Embedded diagram or figure 1](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_01.png)


## Overall use-case model


![Embedded diagram or figure 2](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_02.png)


![Embedded diagram or figure 3](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_03.png)

![Embedded diagram or figure 4](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_04.png)


## Patient registration and profile management

A receptionist registers patients using a mandatory National ID. The system checks for an existing patient before creating a new record. Patients cannot self-register or edit their personal data; receptionists may update only permitted fields.


#### Patient Registration and Profile Management


![Embedded diagram or figure 5](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_05.png)

Workflow notes: Patients cannot self-register or edit personal data. National ID is mandatory; duplicate records must be prevented.


## Patient search and facility discovery


#### Patient Search and Facility Discovery


![Embedded diagram or figure 6](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_06.png)


## Appointment booking

Patients may book across eligible facilities. Receptionists may book only within their own facility. The system shows available slots only, checks booking restrictions and atomically reserves the selected slot. Booking does not require advance payment.


#### Appointment Booking


![Embedded diagram or figure 7](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_07.png)


## Appointment cancellation

Patient-initiated cancellation is allowed at least 4 hours before the appointment. The cancellation workflow notifies the patient only.


#### Patient Appointment Cancellation


![Embedded diagram or figure 8](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_08.png)


## Appointment rescheduling

Patient-initiated rescheduling is allowed at least 4 hours before the original appointment. The original appointment remains unchanged unless the new slot is successfully reserved. Notify the patient only.


#### Patient Appointment Rescheduling


![Embedded diagram or figure 9](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_09.png)


## Doctor schedule management

Doctors manage recurring schedules by facility and date-specific exceptions. Any doctor-initiated rescheduling or schedule change affecting existing appointments requires at least 12 hours' notice. Affected patients are notified; doctors do not receive notifications.


#### Doctor Schedule Management


![Embedded diagram or figure 10](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_10.png)


## Doctor consultation

Doctors access assigned appointments and the medical histories of assigned patients. They record consultation details and may create prescriptions, referrals and laboratory test requests.


#### Doctor Consultation


![Embedded diagram or figure 11](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_11.png)


## Laboratory test processing

Laboratory staff retrieve valid requests, perform tests and upload results. An authorized laboratory professional separately verifies and approves or rejects uploaded results.


#### Laboratory Test Processing


![Embedded diagram or figure 12](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_12.png)


## Patient medical record access

Each patient has one unified record. Access is controlled by role, facility and patient relationship. Patients can view their records but cannot edit them.


#### Patient Medical Record Access


![Embedded diagram or figure 13](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_13.png)


## Prescription and referral recording

Prescription details and diagnosis are recorded in the platform. Medicine names are stored in a separate restricted section. Pharmacy access is limited to medicine names; no external pharmacy integration is included.


#### Prescription and Referral Recording


![Embedded diagram or figure 14](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_14.png)


## Facility administration

Facility administrators manage their own facility's departments, staff accounts, roles, permissions, consultation fees and fee-exemption requests. Multiple administrators may exist per facility.


#### Facility Administration


![Embedded diagram or figure 15](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_15.png)


## Payment and fee management

Receptionists collect and record payments and issue receipts. Routine consultation eligibility depends on full payment, an approved exemption or authorized outstanding-balance approval. Emergency care must not be blocked by payment or registration issues.


#### Payment and Fee Management


![Embedded diagram or figure 16](Actors_Completion_and_Activity_Diagrams_v0.1_assets/image_16.png)
