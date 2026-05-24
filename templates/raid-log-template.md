# RAID Log Template

**Project Name:** [Project Name]  
**Owner:** [BA / PM Name]  
**Last Updated:** [Date]  

---

## How to Use This RAID Log

- **Review weekly** during active delivery; monthly during planning phases
- When a **Risk materialises**, move it to Issues and create a resolution plan
- RAG status: 🟢 Green = monitor | 🟡 Amber = active mitigation | 🔴 Red = escalate now
- Every Amber/Red item must have a named **Owner** and a **due date**

---

## RISKS

*Things that might happen and would negatively impact the project.*

| ID | Description | Category | Probability (1–5) | Impact (1–5) | Score | RAG | Owner | Mitigation Action | Due Date | Residual Score | Status |
|----|-------------|---------|-------------------|-------------|-------|-----|-------|------------------|----------|---------------|--------|
| R-001 | [e.g. Key SME unavailable during UAT period] | Resource | 3 | 4 | 12 | 🔴 | [Name] | Identify backup SME; schedule UAT early | [Date] | 6 | Open |
| R-002 | [e.g. Integration API not ready for testing window] | Technical | 2 | 5 | 10 | 🔴 | [Name] | Escalate to IT lead; agree contingency date | [Date] | 4 | Open |
| R-003 | [e.g. Stakeholder approval delayed] | Governance | 3 | 3 | 9 | 🟡 | [Name] | Schedule approval meeting 2 weeks before deadline | [Date] | 3 | Open |
| R-004 | [Add more risks...] | | | | | | | | | | |

**Risk Scoring Guide:**
- Probability: 1 = Rare, 2 = Unlikely, 3 = Possible, 4 = Likely, 5 = Almost Certain
- Impact: 1 = Negligible, 2 = Minor, 3 = Moderate, 4 = Major, 5 = Critical
- Score 1–4 = 🟢, 5–9 = 🟡, 10–25 = 🔴

---

## ASSUMPTIONS

*Statements believed to be true; if wrong, create a risk.*

| ID | Assumption | Owner | Date Logged | Validated? | Impact if Wrong |
|----|-----------|-------|-------------|-----------|----------------|
| A-001 | [e.g. Existing user data will be migrated by IT team, not project BA] | [IT Lead] | [Date] | Pending | Migration timeline delayed; scope increases |
| A-002 | [e.g. All departments will release staff for UAT testing for 3 days] | [Business Owner] | [Date] | Confirmed | UAT period compressed; quality risk |
| A-003 | [e.g. Training will be delivered by the project team, not L&D] | [Sponsor] | [Date] | Pending | Resource gap if incorrect |
| A-004 | [Add more...] | | | | |

---

## ISSUES

*Things that HAVE already happened and are causing or will cause problems.*

| ID | Description | Category | Severity | Raised By | Date Raised | Owner | Resolution Plan | Target Resolution | Status |
|----|-------------|---------|---------|-----------|-------------|-------|----------------|-----------------|--------|
| I-001 | [e.g. UAT environment not provisioned — blocking test execution] | Technical | High | [BA Name] | [Date] | [IT Lead] | IT lead escalating to infrastructure team; daily check-in | [Date] | Open — escalated |
| I-002 | [e.g. Requirement FR-012 contradicts current policy — needs governance decision] | Governance | Medium | [BA Name] | [Date] | [Sponsor] | Policy exception request raised; awaiting approval | [Date] | In progress |
| I-003 | [Add more...] | | | | | | | | |

**Severity Guide:**
- **Critical** — project will fail without resolution this week
- **High** — significant impact on timeline or quality; resolve within 2 weeks
- **Medium** — manageable workaround exists; resolve this phase
- **Low** — minor impact; resolve when capacity allows

---

## DEPENDENCIES

*Things the project needs from other projects, teams, or external parties.*

| ID | Description | Type | Provider | Required By | Impact if Missed | Status | Owner |
|----|-------------|------|---------|------------|-----------------|--------|-------|
| D-001 | [e.g. HR system API endpoint documentation and test environment access] | Technical | IT Department | [Date] | Integration build delayed by minimum 2 weeks | Requested — awaiting confirmation | [IT Lead] |
| D-002 | [e.g. Completed organisation restructure before system configuration begins] | Organisational | [Programme Name] | [Date] | System roles and permissions will need rework | At risk — restructure delayed | [Sponsor] |
| D-003 | [e.g. Supplier X to deliver data extract file in agreed format] | External | [Supplier Name] | [Date] | Data migration cannot commence | Confirmed — SLA in contract | [Commercial Lead] |
| D-004 | [Add more...] | | | | | | |

---

## RAID Log Change History

| Date | Changed By | Change Description |
|------|-----------|-------------------|
| [Date] | [Name] | Initial RAID log created |
| [Date] | [Name] | R-001 escalated to Red — SME confirmed unavailable week of [date] |
| [Date] | [Name] | I-001 resolved — UAT environment provisioned |

---

*Template created by Sai Harini Devarakonda — [BA Templates Toolkit](../README.md)*
