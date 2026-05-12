# Module Name: Admission & Medical Coding
## Project: Hospital ERP
**Module Code:** ADM-MC

---

## 📝 Module Overview
This module serves as the foundational "Gatekeeper" for the Hospital ERP system. Its primary purpose is to:

- **Eliminate Duplication:** Ensure every patient has a single "Unified File" linked to their National ID.
- **Identity Management:** Issue a Digital Medical Identity required for verification in all other hospital departments.
- **Clinical Safety:** Manage the **Risk Profile** (Blood Type, Allergies, Chronic Diseases), which is a mandatory prerequisite for any admission to wards, surgery, or ER.

---

## 👥 Team Members & Responsibilities (4 Members)

| Member Name | Primary Responsibility | Assigned Tasks | GitHub Profile |
| :--- | :--- | :--- | :--- |
| Ali Ali | (place holder) | (place holder) | https://github.com/aliali29 |
| Mohammed Dandash | (place holder) | (place holder) | https://github.com/MohamadDandash |
| Majd Omran | (place holder) | (place holder) | https://github.com/majdomran-it |
| Hussien Mussa | (place holder) | (place holder) | https://github.com/Husseinm963 |

---

## 🚀 Analysis & Design Progress
- [ ] Requirement Elicitation: Completed list of FRs/NFRs
- [ ] UML Behavioral Diagrams: Use Case and Activity Diagrams
- [ ] UML Structural Diagrams: ERD and Class Diagrams
- [ ] Dynamic Modeling: Sequence Diagrams for identity verification and risk profile checks
- [ ] Interface Design: Low-fidelity Wireframes for National ID search and data entry

---

## 🔗 Integration Points
This module is the core dependency for the entire hospital ecosystem:

**Inbound:**
- Data received from: [National ID Database Authority / External API] (Placeholder)

**Outbound:**
- Module 2 (Finance): Patient identity for billing and insurance linking
- Module 3 (Inpatient): Verification and risk profile clearance before bed assignment
- Module 4 (Pharmacy): Allergy data to prevent medication errors
- Module 5 (Surgery): Patient data for surgery scheduling and safety
- Module 6 (ER): Identity verification for triage and flow management

---
## 🛠 Tools Used
- **Modeling:** [e.g., StarUML / Lucidchart / Visual Paradigm] (Placeholder)
- **Documentation:** Markdown (GitHub)
- **Version Control:** GitHub (Project Management & Traceability)