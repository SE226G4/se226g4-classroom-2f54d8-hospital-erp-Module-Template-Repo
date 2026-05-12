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
* **Instruction:** Explain how your software fits into the bigger picture. 
  * **For Subsystem Teams:** State clearly that your module is a component of a larger system. How does it interact with the master database or other modules?
  * **For the Integration Team:** Provide the high-level block diagram showing all subsystems and their connection points.

*   **2.1.1 System Interfaces:** [List the exact integration points and APIs your module exposes to, or consumes from, other teams].
*   **2.1.2 User Interfaces:** [Describe the logical characteristics of your UI. Are you following a shared design system?].
*   **2.1.3 Hardware Interfaces:** [List any required hardware, e.g., barcode scanners for labs, or state "None"].
*   **2.1.4 Software Interfaces:** [Specify OS requirements, database dependencies, or third-party libraries].
*   **2.1.5 Communications Interfaces:** [Define networking protocols used, e.g., HTTP/REST, WebSockets].
*   **2.1.6 Memory & Operational Constraints:** [State minimum RAM, storage, and normal operating assumptions].

### 2.2 Product Functions
* **Instruction:** Provide a high-level, bulleted summary of the major functions your software performs. Do not go into deep detail here (save it for Section 3).

### 2.3 User Characteristics
* **Instruction:** Who will use your specific module? (e.g., Lab Technicians, Doctors, System Admins). Describe their technical expertise level.

### 2.4 Constraints, Assumptions, and Dependencies
* **Instruction:** List any factors that limit your development (e.g., medical data privacy laws, reliance on another team finishing their API first, specific coding languages mandated).

---

## 3. Specific Requirements (Agile Approach)
* **Instruction:** This section translates traditional functional requirements into Agile User Stories. Every feature must be traceable to the project management board.

### 3.1 External Interface Requirements
* **Instruction:** Detail the exact data formats, API endpoints, and UI layouts needed for the interfaces mentioned in section 2.1.

### 3.2 System Features & User Stories
* **Instruction:** Organize your requirements by Feature. For each feature, write the underlying requirements as User Stories and link them to your GitHub Issues.

#### 3.2.1 Feature: [Insert Feature Name, e.g., Patient Registration]
*   **Description:** [Briefly describe the feature].
*   **Priority:** [High / Medium / Low].
*   **User Stories:**
    *   **Story 1:** As a [User Role], I want to [Action/Goal] so that [Benefit/Value]. 
        * *Acceptance Criteria:* [List what must be true for this to be considered 'Done'].
        * *GitHub Issue:* [Link to Issue, e.g., #12]
    *   **Story 2:** As a [User Role], I want to [Action/Goal] so that [Benefit/Value].
        * *Acceptance Criteria:* [List criteria].
        * *GitHub Issue:* [Link to Issue, e.g., #13]

#### 3.2.2 Feature: [Insert Feature Name]
*   [Repeat the structure above for all module features].

### 3.3 Performance Requirements
* **Instruction:** Specify quantitative limits. (e.g., "The module must return query results in under 2 seconds for up to 50 concurrent users").

### 3.4 Logical Database Requirements
* **Instruction:** Describe the data entities managed by your module. If you are using a shared database, specify which tables your team is responsible for. (Include ERD models in the Appendix).

### 3.5 Software System Attributes
* **Instruction:** Define the Non-Functional Requirements (NFRs) for your module:
  * **Reliability:** [Acceptable failure rates].
  * **Security:** [Authentication methods, data encryption protocols].
  * **Maintainability & Portability:** [Coding standards, documentation rules].

---

## 4. Appendices
### Appendix A: Glossary & Models
* **Instruction:** Include any Data Flow Diagrams (DFDs), Entity-Relationship Diagrams (ERDs), or detailed UI Mockups here.

### Appendix B: GitHub Traceability Checklist
* **Instruction for Team Members:** Before submitting this SRS, ensure that:
  * [ ] Every User Story in Section 3.2 has a corresponding GitHub Issue.
  * [ ] Every GitHub Issue has an appropriate label (e.g., `enhancement`, `requirement`).
  * [ ] Pull Requests reference the Issue IDs (e.g., `Closes #12`). 