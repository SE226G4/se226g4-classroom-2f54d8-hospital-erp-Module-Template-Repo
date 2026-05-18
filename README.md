# Module Name:  Admission & Medical Coding (ADM-MC)
## Project: Hospital ERP / MediChain
**Module Code:** ADM-MC

---

## 📝 Module Overview
This module serves as the "Nucleus" and the "Single Source of Truth" for the entire Hospital ERP system
. Its primary purpose is to manage patient identity and medical safety data, ensuring that no medical procedure can be performed without a verified digital identity

## Key Strategic Objectives:
* Zero Duplication: Utilizing the National ID as a unique, definitive key to prevent overlapping patient records
.
* Digital Medical ID: Creating a unified profile that follows the patient across all hospital departments (Inpatient, Surgery, Emergency)
.
* Risk Profile Enforcement: Mandatory documentation of allergies, blood types, and chronic diseases. This acts as a "Technical Constraint" that prevents the Pharmacy from dispensing medicine or Surgery from scheduling operations if data is missing

---

## 👥 Team Members & Responsibilities
*This table is flexible. Assign tasks based on team size (4 to 6 members).*

| Member Name | Primary Responsibility | Assigned Tasks (Examples) | GitHub Profile |
| :--- | :--- | :--- | :--- |
| **Ali Ali** | Integration & Architecture | Component Diagrams, API Specs, Team Coordination | [https://github.com/aliali29] |
| **Majd Omran** | Requirements & Analysis | Functional Requirements, Use Case Diagrams | [https://github.com/majdomran-it] |
| **Mohammed Dandash** | Process Modeling | Activity Diagrams, Business Rules Validation | [https://github.com/MohamadDandash] |
| **Hussien Mousa** | Data Design | ERD, Database Schema, Class Diagrams | [https://github.com/Husseinm963] |
| **Student 5 (Optional)** | Interaction Design | Sequence Diagrams, Logic Flow | [Link] |
| **Student 6 (Optional)** | UI/UX & Frontend | Wireframes, Interface Logic, User Stories | [Link] |

---

## 🚀 Analysis & Design Progress
- [ ] **Requirement Elicitation:** Completed list of FRs/NFRs.
- [ ] **UML Behavioral Diagrams:** Use Case and Activity Diagrams.
- [ ] **UML Structural Diagrams:** ERD and Class Diagrams.
- [ ] **Dynamic Modeling:** Sequence Diagrams for core processes.
- [ ] **Interface Design:** Low-fidelity Wireframes.

---

## 🔗 Integration Points
*As the central data provider, this module integrates with:*
* **Inbound:** 
  * Civil Registry (External): Verification data for National IDs to ensure record uniqueness and data integrity
* **Outbound:** 
  * Pharmacy (PHM-LOG): Providing the Risk Profile to verify allergies before medication is dispensed
  * Surgery (SURG-OPT): Verifying blood types and patient readiness before surgical schedulin
  * Inpatient & Bed Management (IPD-BED): Synchronizing digital identities for bed assignments and admissions
---
## 🛠 Tools Used
* **Modeling:** e.g., StarUML / Lucidchart.
* **Documentation:** Markdown / LaTeX.
* **Version Control:** GitHub.