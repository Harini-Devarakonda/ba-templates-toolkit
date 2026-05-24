# Business Requirements Document (BRD) Template

**Document Version:** 1.0  
**Project Name:** [Project Name]  
**Author:** [Name]  
**Date:** [DD/MM/YYYY]  
**Status:** Draft / Under Review / Approved  

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | [Author] | Initial draft |

**Approvals:**

| Name | Role | Signature | Date |
|------|------|-----------|------|
| [Name] | [Sponsor / Business Owner] | | |
| [Name] | [IT Lead] | | |
| [Name] | [Business Analyst] | | |

---

## 1. Executive Summary

*2–3 paragraph summary: what is being requested, why, and what the expected outcome is.*

[Describe the business problem or opportunity in plain language. Who is affected? What is the cost of inaction? What does success look like?]

---

## 2. Business Context and Background

### 2.1 Current State (As-Is)
*Describe the current process, system, or situation. What works? What doesn't?*

[Describe the current state — include process overview, pain points, workarounds, and constraints.]

### 2.2 Future State (To-Be)
*Describe the desired future state after the change.*

[Describe what the business needs — what capabilities, outcomes, or improvements are expected.]

### 2.3 Gap Analysis

| Area | Current State (As-Is) | Future State (To-Be) | Gap / Change Required |
|------|-----------------------|----------------------|----------------------|
| [Process area] | | | |
| [Technology] | | | |
| [People / Skills] | | | |

---

## 3. Objectives and Success Criteria

### 3.1 Business Objectives
*What business goals does this project support?*

1. [Objective 1 — aligned to organisational strategy]
2. [Objective 2]
3. [Objective 3]

### 3.2 Success Criteria
*How will we know the project has succeeded? Measurable where possible.*

| Success Criterion | Measurement Method | Target |
|-------------------|--------------------|--------|
| [e.g. Reduce processing time] | [Time study before/after] | [e.g. < 2 hours per case] |
| [e.g. User adoption] | [System login rates] | [> 80% within 3 months] |

---

## 4. Scope

### 4.1 In Scope
*What is explicitly included in this project.*

- [Process / system / functionality 1]
- [Process / system / functionality 2]
- [Process / system / functionality 3]

### 4.2 Out of Scope
*What is explicitly excluded — prevents scope creep.*

- [Item 1 — e.g. Payroll integration]
- [Item 2 — e.g. Mobile application]
- [Item 3 — e.g. Reporting for non-UK regions]

### 4.3 Assumptions
*Statements assumed to be true for this document to hold.*

| ID | Assumption | Owner | Impact if Wrong |
|----|-----------|-------|----------------|
| A1 | [Assumption text] | [Name] | [Risk if incorrect] |
| A2 | | | |

### 4.4 Constraints
*Limitations the project must operate within.*

- **Budget:** [e.g. Fixed budget of £X]
- **Timeline:** [e.g. Must go live before [date] due to [reason]]
- **Technology:** [e.g. Must integrate with existing SAP system]
- **Regulatory:** [e.g. Must comply with GDPR / NHS Data Security Standards]

---

## 5. Stakeholders

| Name | Role | Organisation | Interest | Influence | Engagement Level |
|------|------|-------------|---------|-----------|-----------------|
| [Name] | [Sponsor] | [Org] | High | High | Manage closely |
| [Name] | [End User Rep] | [Org] | High | Low | Keep informed |
| [Name] | [IT Lead] | [Org] | Medium | High | Consult |

---

## 6. Functional Requirements

*What the system/process must DO.*

### 6.1 [Requirement Category — e.g. User Management]

| ID | Requirement | Priority | Source | Notes |
|----|------------|---------|--------|-------|
| FR-001 | [The system shall allow users to...] | Must Have | [Stakeholder name] | |
| FR-002 | [The system shall send...] | Should Have | | |
| FR-003 | [The system shall display...] | Could Have | | |

**MoSCoW Priority Key:**
- **Must Have** — non-negotiable for launch
- **Should Have** — important, include if possible
- **Could Have** — nice to have, include if time/budget allows
- **Won't Have** — explicitly excluded for this release

### 6.2 [Next Category]

| ID | Requirement | Priority | Source | Notes |
|----|------------|---------|--------|-------|
| FR-010 | | | | |

---

## 7. Non-Functional Requirements

*Quality attributes: how the system must PERFORM or BEHAVE.*

| ID | Category | Requirement | Target | Notes |
|----|---------|------------|--------|-------|
| NFR-001 | Performance | Page load time | < 3 seconds | |
| NFR-002 | Availability | System uptime | 99.5% during business hours | |
| NFR-003 | Security | Authentication | MFA required for all users | |
| NFR-004 | Accessibility | WCAG compliance | WCAG 2.1 AA minimum | |
| NFR-005 | Data Retention | Records kept | 7 years per policy | |

---

## 8. Business Rules

*Rules and policies the solution must enforce.*

| ID | Business Rule | Source |
|----|--------------|--------|
| BR-001 | [e.g. All transactions above £10,000 require dual approval] | [Policy reference] |
| BR-002 | | |

---

## 9. Dependencies

| ID | Dependency | Type | Owner | Impact if Not Met | Due |
|----|-----------|------|-------|-------------------|-----|
| D-001 | [e.g. API from HR system available] | Technical | [IT Team] | [Integration delayed] | [Date] |
| D-002 | | | | | |

---

## 10. Risks

| ID | Risk Description | Probability | Impact | Score | Mitigation |
|----|-----------------|------------|--------|-------|-----------|
| R-001 | [Risk description] | Medium | High | 12 | [Mitigation plan] |
| R-002 | | | | | |

---

## 11. Appendices

### Appendix A: Process Maps
*[Link to or embed process flow diagrams — as-is and to-be]*

### Appendix B: Data Dictionary
*[Field-level definitions for any data elements referenced in requirements]*

### Appendix C: Glossary

| Term | Definition |
|------|-----------|
| [Term] | [Definition] |

---

*Template created by Sai Harini Devarakonda — [BA Templates Toolkit](../README.md)*
