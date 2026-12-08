# Changelog

What each release of minimalQMS contains. A release is a tag on this repository
(`QMS-rev-A`, with the version number `1.0.0` that the template tool reads) and the same tag on
the playbook (SOP-001 section 5). Projects run under a release, never under `main`.

## Unreleased (toward QMS-rev-B)

- **Open items outside the records are reviewed at release** (SOP-007 section 6, SOP-004-A06 G4):
  before the G3 and G4 approvals the agent lists the product repository's open issues and pull
  requests in the change tracker; each is closed, or its record says why it stays open. The
  release check reads only the records, so an issue left open after its ECR was approved went
  unseen (LSN issues 9 and 26).
- **Closing an ECR closes its issue** (SOP-001 section 6, step 6), where the register line names one.
- **A change request may be carried forward at a release** as `later: <the change that takes it
  up>`, listed in `next`, like a finding for the next revision (SOP-007 section 6, SOP-001-A05).
  The release check already treats a `later` status as carried forward.

## QMS-rev-A (1.0.0), released 2026-12-07

The first release: enough to take a hardware product from an idea to
released units with an AI agent doing the work and keeping the records, and a person approving.
It was built while running one pilot product through it end to end (the lab sensor node,
LSN-A-0001 revision A, released 2026-12-04).

**Procedures (revision A of each)**

| SOP | Controls |
|---|---|
| SOP-001 Document and change control | Versions, change requests (ECR), what an approval must prove, roles, deviations, retention, how minimalQMS itself is released |
| SOP-002 Part numbering, revisions and part classes | Part numbers (never reused, never deleted), revisions, lifecycle, classes, serial numbers, variants |
| SOP-003 Design review | Check-ins, working decisions, formal reviews, findings |
| SOP-004 Design and development planning | Gates G0 to G4, involvement levels, requirements, risks, changes after release, adopting an existing design, scorecard, build package, future improvements |
| SOP-005 Purchasing and suppliers | Supplier approval, the purchase list |
| SOP-006 Incoming inspection and build records | Inspection by class, build records, travellers, unit history |
| SOP-007 Test and release | Test procedures, results, release conditions, release of units |
| SOP-008 Nonconformance and corrective action | Nonconformance records and dispositions |

**How it works**

- Five stages, each ending at a gate. The involvement level (agent-driven, balanced,
  human-driven) sets how many gates one approval covers.
- After the first release, every change is a change request: the same cycle again for what
  it changes, at an involvement level of its own. Agent-driven is one request and one approval.
- Release conditions: a list of what may not be open at release, checked by a tool.
- An agent never approves, and merges, tags or publishes only on a person's words that name
  the item, quoted in the record first.
- A project runs under one release of minimalQMS from the start of a piece of work to its end.
- Off-the-shelf parts are not tied to a gate: one may be added to the OTS library, with its
  part number and its model, at any time. Custom part and assembly numbers wait for the design
  stage.

**Product template** (`copier copy gh:kelvinchow23/minimal-qms-rulebook <folder>`)

- The repository layout, every form, the agent instructions (`AGENTS.md`) and the project page.
- Building more units of a released product: someone clones the repository and asks the agent,
  which walks them through ordering, printing from the released plates, building, testing and
  releasing each unit (`qms/build-more-units.md` in every product repo).
- The playbook's skills stand alone; what ties each to minimalQMS is one section at its end.
- `tools/lifecycle.py`: the project tracker, a page written from the records, with the gate
  timeline, what needs a decision, requirements and risks, builds, a change in progress, and
  the release check (`--release-check`).

**Not in this release**

- SOP-009, the management layer (policy, objectives, internal audit, management review,
  training).
- Automatic checks (CI). The agent runs the checks and shows the result.
- The change-request procedure has been run once, on a change to documents only (the pilot's
  revision B, 2026-12-07). It has not yet been run on a change that needs a unit built or tested.
- Rules for changing the playbook's work instructions. The playbook is tagged with each
  release; how a skill is changed between releases is not yet in SOP-001.
- Guided mode: question sets per gate that lead a developer with no quality background
  through the process. Likely agent skills in the playbook.
- Document rendering: PDF or Word output of controlled documents with approval blocks, for
  a reader who does not use git or for an auditor.
