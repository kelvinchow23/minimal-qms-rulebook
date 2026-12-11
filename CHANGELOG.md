# Changelog

What each release of minimalQMS contains. A release is a tag on this repository
(`QMS-rev-A`, with the version number `1.0.0` that the template tool reads) and the same tag on
the playbook (SOP-001 section 5). Projects run under a release, never under `main`.

## Unreleased (toward QMS-rev-B)

- **New OTS parts go straight onto the library's `main`** (SOP-002 section 5, SOP-001 section 6,
  `AGENTS.md` hard rule 1). The OTS library is a shared register that ties an internal number to
  a supplier's part, like a shared spreadsheet, and needs no review: a new part, or a correction
  to its supplier data, is pulled, added with `new_pn.py`, checked and pushed at once, by anyone,
  an agent included. Marking a part obsolete still follows SOP-001. Parts held on branches until
  their product's review were taking the same numbers: the lab sensor node and the plate resort
  both took ECJ-0005 to ECJ-0007, ECS-0001 and HWB-0037, and the plate resort and the
  photoreactor both took ECJ-0012.

- **A part no longer sold** (SOP-005 section 5b, gate checklists G2 and G3). When an OTS part on a
  BOM is discontinued with no listed alternate: mark it obsolete in the library, count the stock
  on hand and record it as a risk, and record the replacement as a future improvement. A design may
  be approved and released with the part while the stock covers the planned builds; the risk is
  accepted at release with the count, and building beyond the stock needs the replacement. The
  library already marked such parts obsolete; nothing said what the product does. Found on the
  plate resort, whose drive motor was discontinued before its first order.
- **Agent-driven: design approaches are chosen before design work** (SOP-004 section 3a). The agent
  drafts the plan, requirements and risks, then proposes two or three design approaches with one
  recommended; the person chooses one, recorded in `worklog.md`. At the agent-driven level G0, G1
  and G2 pass in one approval, so nothing made the scope and requirements come before the design;
  on the plate resort base the design was reworked before any scope or requirement was written.
  The balanced and human-driven levels already pass G0 and G1 first.
- **Order of work, at every level** (SOP-004 section 3b). Even when G0 to G2 pass in one
  approval, the work runs in order: the repository brought to the current release, the tracker,
  the scoping and planning records (plan, requirements, risks, the chosen design approach), then
  the design. The agent shows each planning record as it is drafted; the person decides whether to
  review them before design. Holds for a new project, an adoption and a change request.
- **G2 freezes the CAD, PCB files, make files and BOM; the rest is written from the first build**
  (SOP-004 sections 3, 3a, 7a, 9, 10; A02, A06, A08; SOP-006 section 4; SOP-007 section 3). The
  assembly instruction, the test procedures (A03), the traveller (A04) and the operating and
  service guide are written from the first build and required at G3, at every level, so the
  design stage stops at the CAD and the PCB.
- **The published tracker follows change-request branches** (product template
  `lifecycle.yml`, `tools/lifecycle.py`, `AGENTS.md`; SOP-001 section 6). The tracker is
  published on push to `main` and to `ecr/**`, and its header names the branch and commit it was
  built from, with a work-in-progress line on any branch other than `main`. ECR branches are named
  `ecr/<nnn>-<short-name>`. Each product repository needs a one-time setting: the `github-pages`
  environment must allow `ecr/*`. One Pages site shows the last branch published.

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
