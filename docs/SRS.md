# Software Requirements Specification (SRS)
## Project: Hospital ERP System
## Module/Subsystem: ADM-MC (Admission & Medical Coding)
**Version:** 1.0  
**Date:** 2026-05-12

---

## 1. Introduction
### 1.1 Purpose
* **Instruction:** The purpose of this document is to define the functional and non-functional requirements for the Admission & Medical Coding (ADM-MC) module. This module serves as the foundational component of the Hospital ERP, ensuring accurate patient identification and safety data management
. The intended audience includes developers, the integration team, and hospital administrative stakeholders.

### 1.2 Scope
* **Core Goals:** Eliminate patient record duplication, establish a "Unified File" per patient, and provide a digital medical identity.

* **What the system WILL do:** Verify identities via National ID, manage the "Risk Profile" (allergies, blood type, chronic diseases), and act as the gatekeeper for patient admissions.
* **What the system WILL NOT do:** It will not handle financial billing, pharmacy inventory, or specific surgical scheduling.

### 1.3 Definitions, Acronyms, and Abbreviations
| Term | Definition |
|------|------------|
| ADM-MC | Admission & Medical Coding Module |
| Unified File | A single, unique record for a patient across all hospital departments |
| Risk Profile | A mandatory data set including blood type, allergies, and chronic diseases |
| Digital ID | A digital identifier used by all departments to verify patient identity |

### 1.4 References

  * IEEE 830-1998 Standard for Software Requirements Specifications.
  * Hospital ERP Master Architectural Document.

### 1.5 Overview
* This document is organized into four sections: Introduction, Overall Description of the module's role, Specific Requirements using an Agile approach (User Stories), and Appendices for technical models

---

## 2. Overall Description
### 2.1 Product Perspective
* The ADM-MC module is a core component of the larger Hospital ERP system.
* It acts as the primary data source for all other subsystems; no procedure or service in Pharmacy, Surgery, or Inpatient departments can be executed without identity verification through this module.

* **2.1.1 System Interfaces:** Provides APIs for patient verification and Risk Profile retrieval to Modules 2 through 6.
* **2.1.2 User Interfaces:** Uses the shared Hospital ERP interface patterns for admission, search, and risk-profile management screens.
* **2.1.3 Hardware Interfaces:** None.
* **2.1.4 Software Interfaces:** Integrates with the shared Hospital ERP application stack and the central patient data repository.
* **2.1.5 Communications Interfaces:** Exposes and consumes secure HTTP/REST APIs.
* **2.1.6 Memory & Operational Constraints:** Operates within standard workstation/server resources defined by the Hospital ERP deployment environment.

### 2.2 Product Functions
* Unified Registration: Creating a unique record using the National ID.
* Duplicate Prevention: Blocking the creation of a new file if a record already exists.
* Digital Identity Issuance: Generating a digital ID for cross-departmental use.
* Medical Coding/Risk Profiling: Recording critical medical alerts.

### 2.3 User Characteristics
* Admission Clerks: High-frequency users focused on administrative data entry.
* Medical Staff (Nurses/Doctors): Responsible for clinical coding and updating the Risk Profile.

### 2.4 Constraints, Assumptions, and Dependencies
* Dependency: All other hospital modules are strictly dependent on the output of this module.
* Constraint: The system must prevent admission to any department (Wards, Surgery, ER) if the Risk Profile is incomplete.

---

## 3. Specific Requirements (Agile Approach)

### 3.1 External Interface Requirements

**API Endpoints:**
* `GET /api/v1/patient/verify/{NationalID}`: Returns unified file status.
* `POST /api/v1/patient/risk-profile`: Updates medical alerts.

**UI Layouts:** [Link to Figma/Mockups] (Placeholder)

### 3.2 System Features & User Stories

#### 3.2.1 Feature: Unified Patient Registration
*   **Description:** Use of National ID to ensure a unique record and prevent duplication.
*   **Priority:** High.
*   **User Stories:**
    *   **Story 1:** As an Admission Clerk, I want to input a patient's National ID so that the system can prevent the creation of a duplicate record if they already exist.
        * *Acceptance Criteria:* System displays an "Existing Record" error if the ID is found.
        * *GitHub Issue:* [#IssueID] (Placeholder)
    *   **Story 2:** As a System, I want to generate a Digital Medical Identity so that it can be used for verification in all departments.
        * *Acceptance Criteria:* A unique digital ID is generated only after successful validation of the National ID.
        * *GitHub Issue:* [#IssueID] (Placeholder)

#### 3.2.2 Feature: Risk Profile Gatekeeping
*   **Description:** Mandatory medical data entry before department admission.
*   **Priority:** High.
*   **User Stories:**
    *   **Story 1:** As a Nurse/Doctor, I want to complete the Risk Profile (Allergies, Blood Type, Chronic Diseases) so that the patient is cleared for admission to other departments.
        * *Acceptance Criteria:* The system blocks status changes to "Admitted" in Modules 3, 5, and 6 if Risk Profile fields are empty.
        * *GitHub Issue:* [#IssueID] (Placeholder)

### 3.3 Performance Requirements
* National ID search results must be returned in under [X] seconds.
* The system must handle [Y] concurrent registration requests during peak hours (Placeholder).

### 3.4 Logical Database Requirements

**Patient Table:** National ID (PK), Name, Digital ID, Registration Date.

**RiskProfile Table:** PatientID (FK), BloodType, AllergyArray, ChronicDiseaseArray.

### 3.5 Software System Attributes

* **Reliability:** Core services must have [99.9%] availability.
* **Security:** Risk Profile editing is restricted to authorized medical personnel using [Authentication Protocol] (Placeholder).
* **Maintainability:** All APIs must be documented using Swagger/OpenAPI.

---

## 4. Appendices
### Appendix A: Glossary & Models

**Data Flow Diagram (DFD):** Showing patient data transfer.

**ERD:** [Entity Relationship Diagram Link] (Placeholder)

### Appendix B: GitHub Traceability Checklist
* **Instruction for Team Members:** 
  * [ ] Every User Story has a corresponding GitHub Issue.
  * [ ] Labels for "Requirement" and "Module 1" are applied.
