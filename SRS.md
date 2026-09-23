!<img width="1920" height="1080" alt="UI-PMS-001-A_Patient_Management" src="https://github.com/user-attachments/assets/f886a3c9-16b4-40ed-98d4-9fa3eb4c4c9f" />)# Software Requirements Specification (SRS)

## Patient Management System

**Document ID:** SRS-PMS-001  
**Version:** 1.0  
**Date:** 23-Sep-2026

## 1. Purpose

This SRS defines a simple Patient Management System containing exactly **two user stories**:

1. Patient Registration
2. Patient Search and View

The document is intended to be used as the requirements source for an Agentic SDLC workflow.

## 2. Scope

### In Scope
- Register a new patient with basic demographic and contact information.
- Search for an existing patient.
- View basic patient information.

### Out of Scope
- Appointments
- Billing
- Prescriptions
- Clinical documentation
- Laboratory management
- Pharmacy
- Reports
- DICOM image management

## 3. User Role

### Receptionist / Patient Administrator

The user can register patients, search patients, and view patient details.

## 4. User Stories

### US-PMS-001 — Register Patient

**User Story:**  
As a receptionist, I want to register a new patient so that a patient record is available in the system.

**Acceptance Criteria**
- Patient Name is mandatory.
- Date of Birth is validated.
- Patient ID is unique.
- Required patient information is validated before saving.
- A successful save creates the patient record.
- Duplicate Patient IDs are rejected.

**Related Requirements:** REQ-PMS-001, REQ-PMS-002, REQ-PMS-003

### US-PMS-002 — Search and View Patient

**User Story:**  
As a receptionist, I want to search and view a patient so that I can quickly access basic patient information.

**Acceptance Criteria**
- User can search by Patient ID.
- User can search by Patient Name.
- Matching patient records are displayed.
- Selecting a patient displays the patient's basic details.
- A clear message is displayed when no matching patient is found.

**Related Requirements:** REQ-PMS-004, REQ-PMS-005, REQ-PMS-006

## 5. Functional Requirements

| Requirement ID | Requirement | User Story |
|---|---|---|
| REQ-PMS-001 | The system shall provide fields for Patient ID, Patient Name, Date of Birth, Gender and Phone Number. | US-PMS-001 |
| REQ-PMS-002 | The system shall validate required patient information before saving. | US-PMS-001 |
| REQ-PMS-003 | The system shall prevent creation of a duplicate Patient ID. | US-PMS-001 |
| REQ-PMS-004 | The system shall allow users to search patients by Patient ID or Patient Name. | US-PMS-002 |
| REQ-PMS-005 | The system shall display matching patient records in a list. | US-PMS-002 |
| REQ-PMS-006 | The system shall display the selected patient's basic details. | US-PMS-002 |

## 6. UI Reference

### UI-PMS-001-A — Patient Management Screen

![Patient Management Screen](images/UI-PMS-001-A_Patient_Management.png)

**Reference resolution:** 1920 × 1080 pixels.

| UI Area | Description |
|---|---|
| Navigation | Provides access to application modules. |
| Patient Search | Allows search by Patient ID or Patient Name. |
| Patient List | Displays matching patient records. |
| Patient Details | Displays details of the selected patient. |
| Add Patient | Starts patient registration. |
| Edit Patient | Allows authorized modification of the selected patient. |

### UI Dimensions

- Patient list area: approximately **1130 px wide**
- Patient detail panel: approximately **405 px wide**
- Search/action row: approximately **60 px high**
- Reference screen: **1920 × 1080 px**

## 7. Validation Rules

1. Patient Name shall not be blank.
2. Date of Birth shall be a valid date.
3. Patient ID shall be unique.
4. Phone Number shall follow the configured valid format.
5. Required fields shall be clearly identified.

## 8. Basic Security and Privacy

1. Only authorized users shall access patient information.
2. Patient information shall not be unnecessarily exposed in error messages.
3. Test environments should use synthetic or appropriately controlled patient data.
4. Patient information shall be protected according to applicable privacy and security requirements.

## 9. Traceability

| User Story | Requirements | UI Reference |
|---|---|---|
| US-PMS-001 | REQ-PMS-001, REQ-PMS-002, REQ-PMS-003 | UI-PMS-001-A |
| US-PMS-002 | REQ-PMS-004, REQ-PMS-005, REQ-PMS-006 | UI-PMS-001-A |

## 10. Agent Processing Guidance

The SRS is the authoritative requirement source.

An Agentic SDLC requirement-analysis agent should:

1. Read this SRS.
2. Identify all `REQ-*` requirements.
3. Identify all `US-*` user stories.
4. Preserve requirement-to-user-story traceability.
5. Use acceptance criteria when creating or updating GitHub Issues.
6. Use the UI reference for UI-related implementation.
7. Avoid inventing requirements that are not present in this SRS.

### Expected User Story Output

The requirement-analysis process should produce exactly:

- **US-PMS-001 — Register Patient**
- **US-PMS-002 — Search and View Patient**

No additional user stories should be generated from this SRS.

## 11. Package Structure

```text
Patient_Management_SRS_MD/
├── SRS_Patient_Management_System.md
└── images/
    └── UI-PMS-001-A_Patient_Management.png
```
