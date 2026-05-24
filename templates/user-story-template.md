# User Story Template & Guide

*A practical reference for writing high-quality user stories with acceptance criteria*

---

## The User Story Format

```
As a [type of user],
I want [to perform some action / have some capability],
So that [I achieve some goal / benefit].
```

**Example:**
```
As a recruitment coordinator,
I want to receive an automated alert when a candidate's compliance document is expiring,
So that I can chase the renewal before it affects their placement eligibility.
```

---

## User Story Quality Checklist — INVEST

A good user story is:

| Letter | Criterion | What It Means |
|--------|-----------|--------------|
| **I** | Independent | Can be developed without depending on another story where possible |
| **N** | Negotiable | Details are open to discussion — the story is not a fixed contract |
| **V** | Valuable | Delivers something the user or business cares about |
| **E** | Estimable | The team can estimate the effort to build it |
| **S** | Small | Can be completed within a single sprint |
| **T** | Testable | Has clear acceptance criteria that can be verified |

---

## Acceptance Criteria — Given / When / Then Format

Acceptance criteria define exactly when a story is "done" and should be testable.

**Format:**
```
Given [some context / starting state],
When [an action is taken],
Then [the expected outcome].
```

**Example — for the story above:**
```
Given a candidate has a compliance document expiring within 14 days,
When the daily system check runs,
Then the recruitment coordinator receives an email notification with the candidate name, document type, and expiry date.

Given the coordinator clicks "Mark as chased" on the notification,
When the action is saved,
Then the notification is removed from the pending list and a timestamp is recorded.

Given a document is renewed and re-uploaded,
When the new expiry date is confirmed by the system,
Then no further notifications are sent for that document until 14 days before the new expiry.
```

---

## User Story Card Template

```
─────────────────────────────────────────────────────────
USER STORY

ID:          [US-XXX]
Epic:        [Epic Name]
Sprint:      [Sprint Number / Backlog]
Priority:    [Must Have / Should Have / Could Have]
Story Points: [Estimate]

AS A:        [User type]
I WANT:      [Action / capability]
SO THAT:     [Benefit / goal]

─────────────────────────────────────────────────────────
ACCEPTANCE CRITERIA

Given [context], When [action], Then [outcome].

1. Given [  ], When [  ], Then [  ].
2. Given [  ], When [  ], Then [  ].
3. Given [  ], When [  ], Then [  ].

─────────────────────────────────────────────────────────
NOTES / OPEN QUESTIONS

- [Open question or constraint]
- [Dependency on another story / system]

─────────────────────────────────────────────────────────
DEFINITION OF DONE (team-level — applies to all stories)

☐ Code reviewed and merged
☐ Unit tests passing
☐ Acceptance criteria verified by BA
☐ Product Owner sign-off
☐ Deployed to test environment
☐ No critical defects outstanding
─────────────────────────────────────────────────────────
```

---

## Common User Story Mistakes to Avoid

| Mistake | Example | Fix |
|---------|---------|-----|
| **Technical focus** | "As a developer, I want to create a database table..." | Stories should be from the user's perspective, not the developer's |
| **No "so that"** | "As a user, I want a dashboard" | Always include the benefit — it drives design decisions |
| **Too large (epic-sized)** | "As a user, I want to manage all my data" | Break down into specific, sprint-sized stories |
| **Vague acceptance criteria** | "The system should work correctly" | Be specific and testable: "Given X, When Y, Then Z" |
| **Missing edge cases** | Only happy-path criteria | Include error states, empty states, and boundary conditions |
| **Passive voice** | "Data should be shown" | "The system displays the name, date, and status in a sortable table" |

---

## Story Splitting Techniques

When a story is too large for a sprint, split it using these patterns:

| Pattern | Example |
|---------|---------|
| **By workflow step** | "Add item" / "Edit item" / "Delete item" as separate stories |
| **By user type** | Admin can do X / Standard user can do Y |
| **By data variation** | Handle file type A first, then B in a later story |
| **By happy path first** | Story 1: successful submission. Story 2: error handling. |
| **By interface** | Core functionality first, then notifications, then reporting |

---

## Example: Full Story Set for a Feature

**Feature:** Candidate document management

| ID | Story | Priority |
|----|-------|---------|
| US-001 | As a coordinator, I want to upload compliance documents for a candidate so that their record is complete | Must Have |
| US-002 | As a coordinator, I want to see the expiry status of all compliance documents on a single screen so that I can prioritise chasing | Must Have |
| US-003 | As a coordinator, I want to receive email alerts 14 days before a document expires so that I can take action in time | Must Have |
| US-004 | As a coordinator, I want to mark an expiry notification as "chased" so that I can track my follow-up actions | Should Have |
| US-005 | As a manager, I want a dashboard showing the % of active candidates with all-compliant documents so that I can report to the trust | Should Have |
| US-006 | As a candidate, I want to upload my own documents via a self-service portal so that I don't need to email them to a coordinator | Could Have |

---

*Template created by Sai Harini Devarakonda — [BA Templates Toolkit](../README.md)*
