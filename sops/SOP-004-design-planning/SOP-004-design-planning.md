---
id: SOP-004
title: Design and development planning
rev: A
status: released       # 2026-12-07, with QMS-rev A (1.0.0)
owner: Quality lead
standard: ISO 9001:2026 # clause refs not yet checked against the purchased text
---

# SOP-004 Design and development planning

Each section ends with its basis: *ISO §x.y* (required by the standard) or *minimalQMS
choice* (may be changed by teams using minimalQMS).

## 1. Purpose
To plan each product's development in stages, with gates that state what must be complete
before work proceeds.
*Basis: ISO §8.3.2*

## 2. Scope
Every product repo, from the start of a project to close-out, and for every change after it. Day-to-day
scheduling is outside this procedure; any tool may be used.

## 3. Stages and gates
Development runs in five stages, the same for every product; the involvement level (section 3a) sets how many gates are passed in one approval. Each stage ends at a gate, where the work is approved
before the next stage starts. Gates are the stage reviews ISO 9001 refers to.

| Stage | Gate | Name | Required to pass |
|---|---|---|---|
| Scope | **G0** | Scope approved | `plan.yaml`: goal, scope, make/buy, roles, target dates |
| Requirements | **G1** | Requirements reviewed | `requirements.yaml` with a verification method for each requirement, and `risks.csv` |
| Design | **G2** | Design freeze | The design outputs needed to buy and make the parts, exported and reviewed against requirements and risks: the CAD, the PCB fabrication and assembly files, the make files (A02) and the BOM (A01); approved for build (SOP-002 section 5): parts may be ordered and first units built |
| Build and verify | **G3** | Verified | Units built from the approved design and tested; results show the requirements are met (SOP-006, SOP-007); the assembly instruction, the test procedures (A03) and the traveller (A04) are written from the first build; fixes found on the way are in the build document, and its revision is released; the operating and service guide is written with what the build and tests showed (tagged, SOP-002 section 5) |
| Release and close-out | **G4** | Released | Units released (SOP-007) with the operating and service guide issued; future improvements listed (section 11); what went wrong in the work, including errors made by agents, noted in `worklog.md`; scorecard compiled (section 8) |

`gates.yaml` lists the records each gate requires. A gate is not passed with records missing.
The gate checklists (SOP-004-A06) list the records and the questions answered at each gate.
A gate that does not apply may be skipped, with the reason stated in `plan.yaml`.
*Basis: ISO §8.3.2, §8.3.4, §8.6. The five gates are a minimalQMS choice. Writing the
assembly instruction, test procedures and guide from the first build, before release, is a
minimalQMS choice (ISO §8.3.5 and §8.5.1 require them before production, not before the first
unit).*

## 3a. Involvement levels
Each product chooses how much the human signs off and how much the agent does and records,
like an agent tool's permission modes. The gates are always G0 to G4; the level sets which
gates are passed together in one approval. Gates passed together share one date and one
approval reference in `plan.yaml`. The level is set per project in `plan.yaml`
(`involvement`), and after the first release per change request on its ECR line (section 7), so each can use a different one: for example an agent-driven first
prototype, then a human-driven change for the version others will build. Before the first
release it may change between gates through a PR, for the gates not yet passed. The design controls ISO 9001 §8.3 requires (inputs, reviews,
verification, validation, controlled changes, records) are met at every level, scaled to the
product.

| | **Agent-driven** | **Balanced** | **Human-driven** |
|---|---|---|---|
| Gates passed together | **G0 + G1 + G2** in one approval of the build package, before anything is ordered; **G3 + G4** closed with one recorded line once the first unit works in its intended use | **G0 + G1**, then **G2**, then **G3 + G4** | Each gate on its own (section 3) |
| Requirements | 3 to 6 essential functions in `requirements.yaml`, each with how it is checked | Requirements and a short `risks.csv` | Full requirements, `risks.csv`, independent review |
| Before design work | The agent drafts `plan.yaml`, `requirements.yaml` and `risks.csv` (not yet approved, section 3b), then proposes two or three design approaches: for each, the requirements it meets, its cost and what is not known, with one recommended. The person chooses one before design work starts; the choice is recorded in `worklog.md` | G0 and G1 are passed first | G0 and G1 are passed first |
| Design history | `worklog.md`: decisions and their reasons, written with the human as the work happens; each approval quoted in `plan.yaml`; no review record | `worklog.md` and one review record per gate (package and minutes in one file) | Review package and minutes per gate (SOP-003) |
| Build document | At G2: A01 BOM and A02 make files. From the first build: instructions, A03 with the essential checks, A04 traveller | The same, with a test procedure for each requirement in A03 | The same, plus incoming inspection (A05) and traceability where required |
| Operating and service guide | One page, written by the agent from the first build | The same, reviewed at G3 + G4 | Reviewed at G3 and G4 |
| Verification | Essential functional checks only, listed in A03 | A test for each requirement (SOP-007) | Test procedures, results and release records (SOP-007) |
| Validation | The G3 + G4 line: the first unit works in its intended use | At G3 + G4 | At G3 and G4 |
| Release record | The G3 + G4 line; `release.yaml` only for a unit that goes to someone else | `release.yaml` for every unit (SOP-007) | `release.yaml` for every unit (SOP-007) |
| Changes | Before the first release: a pull request and a worklog line, at every level. After it: a change request with one request and one approval (section 7) | After the first release: a change request with two approvals (section 7) | After the first release: a change request, each stage on its own (section 7) |

At every level the agent writes only what was discussed with the human or is in the CAD and
other sources; what was not decided is marked "not decided", never filled in. Approvals are
always the human's own words (SOP-001 section 7). `gates.yaml` lists each gate's records
and, per level, the gates passed together and the lighter records each level needs.
*Basis: ISO §8.3.2 (stages and controls set by the nature, duration and complexity of the
work), §8.3.4, §7.5.1 (documented information to the extent necessary). The three levels are
a minimalQMS choice.*

## 3b. Order of work
The work runs in the same order at every involvement level, also when several gates are passed
in one approval:
1. Bring the repository to the current release: render it for a new project or an adoption
   (section 7a), or update it before a change request is raised (section 4).
2. Run the tracker (`tools/lifecycle.py`), so the published page shows the work from its start.
3. Draft the scoping and planning records: `plan.yaml`, `requirements.yaml` and `risks.csv`
   (for a change request, its ECR line with what it affects, section 7), and a short design
   plan: the design approaches with the one chosen, in `worklog.md`.
4. Do the design.

The agent shows each planning record to the person as it is drafted, at every level. The person
decides whether to review the records before design starts; without a review they are approved
with the gate group. The design stage ends with the design outputs listed for G2 (section 3).
*Basis: ISO §8.3.2 (stages, with the inputs determined before the design), §8.3.3. The order
and showing each record as it is drafted are a minimalQMS choice.*

## 4. Plan
`plan.yaml` states the involvement level, the origin (a new design, or an existing one
being adopted, section 7a), the goal, scope, responsibilities (from `roles.yaml`), and for each
gate the target date, actual date and approval reference. Change a target date through a
PR with a one-line reason; earlier targets remain in the git history.

**The minimalQMS release a project runs under.** `plan.yaml` records it (`qms_rev`), and it
is a released version of minimalQMS (SOP-001 section 5), not its `main`. A project keeps one
release from the start of a piece of work to its end:
- a new project starts from the latest release;
- it moves to a later release (`copier update`, in a pull request of its own) only between
  pieces of work: before a change request is raised, never while a gate group or a change
  request is in work. The agent proposes the update when a change request is raised and a
  later release exists; the person decides;
- the playbook's work instructions are read as they stand at the same release. The parts
  library is the exception: it is always used as it is on its `main` (SOP-002 section 5).
*Basis: ISO §8.3.2, §7.5.3. Recording planned and actual dates, and holding one release per
piece of work, are minimalQMS choices.*

## 5. Requirements and risks
- `requirements.yaml`: each requirement has an ID (`REQ-nnn`), a statement, a source
  (customer, standard or internal) and a verification method (test, inspection, analysis
  or review). The source says who the requirement and each of its numbers came from: the
  person's own words, a standard or datasheet, a measurement, or `agent-proposed` when the
  agent suggested it and the person accepted it without a number of their own. A limit that
  is agent-proposed is a first guess: it is marked so, and the G1 review asks where each
  number comes from before it is frozen, because a limit that is too strict fails good units.
- Applicable standards are listed with each requirement that comes from one (`standard`).
- `risks.csv`: a simplified FMEA. Each line has an ID (`RISK-nnn`), the hazard or failure,
  its effect, severity and likelihood (1–5), the controls, and the requirement or test that
  verifies the controls. A serious risk is one with severity 4 or 5; each must have a control
before G1 is passed.

Both are frozen at G1. Later changes follow SOP-001.

**Items and the scope of a release.** A product may be more than one item, each released by
itself (e.g. the hardware, and the software that runs on it). `plan.yaml` lists the items and
says which ones this project releases (`releases`). Every requirement names its item (`item`).
At G3 only the requirements of the items being released are verified and counted; the
requirements, risks and findings of an item that is not being released are shown apart, marked
as out of scope, and never as verified.

**Every risk has an end status at G3.** The `status` of a risk starts as `open` and ends as one
of the following, each followed by the date and the evidence:
- `closed`: the control is in the design or the documents, and the requirement, test or check
  that verifies it passed;
- `accepted`: the control did not remove the risk, or there is none; a named person accepted
  what remains, and the user is told where it matters (operating and service guide);
- `transferred`: the risk belongs to an item that this project does not release; it goes with
  that item.
A risk still `open` at the G3 review is a decision for that review. A product is not released
with an open risk.

**Hardware and software.** Where the product has software, the hardware and the software are
separate items by default. The hardware is verified by a hardware bring-up test (SOP-007
section 3): every sensor, actuator and interface answers and reads plausibly, run with a
small test tool that belongs to the test procedure. Software that has never run on a unit is
not frozen at G2 and does not hold up the hardware release; it is released by itself, with its
own requirements and tests, and names the hardware revision it runs on.
*Basis: ISO §8.3.3, §6.1.2. The FMEA format is a minimalQMS choice.*

## 6. Passing a gate
G0 is passed by an explicit approval (SOP-001 section 7). G1 to G4 are passed by a formal
review (SOP-003). Record the actual date and the approval reference
in `plan.yaml`.

Gates are passed in order. Several gates may be passed in quick succession, including in
one session, provided each gate's records and approval exist before work for the next gate
starts. Ideas for later gates are recorded in `worklog.md` until that gate is reached.
When verification fails, the work stays in the build-and-verify stage. A design
problem is corrected by a design change (SOP-001) with a review of that change, followed by
a rebuild or retest. G3 is passed only when the results meet the requirements.
*Basis: ISO §8.3.4, §8.3.5. Passing gates in quick succession is a minimalQMS choice.*

## 7. After the first release: the cycle again, as a change request
After the first release, all further work on the product is raised as a change request (ECR,
SOP-001 section 6): a fix, a changed or added requirement, a new risk, a replaced part, a
variant for one user, an item that was left out of the first release (e.g. the software).
There is no separate kind of "iteration". **An ECR is the same cycle again, for what it
changes:**

| Stage of the cycle | In an ECR |
|---|---|
| Scope and requirements (G0, G1) | Why the change is made (`source`) and what it affects (`affects`): requirements, risks, tests, parts, documents, built units. Risk is assessed every time. |
| Design (G2) | The design change, with new revisions or part numbers (SOP-002 section 4). |
| Build and verify (G3) | What the change affects is built and tested again; nothing else is reopened. |
| Release (G4) | The result is evaluated against what changed, the release conditions (SOP-007 section 6) are met for it, and the new revision or part is released. |

**The stages are not approved one at a time.** Each ECR runs at an involvement level (section
3a), recorded on its line; the level sets how many approvals there are, as it does for the
first release. The agent proposes the level and the person may change it.

- **Agent-driven** (the default for a change): one request and one approval. The person asks
  for the change in a sentence ("this user needs imperial screws", "this part is obsolete,
  find another source"); those words, quoted on the ECR line, are the go-ahead. The agent
  raises the ECR and carries out the whole cycle: the affected list and the risk assessment,
  the design change, new revisions or part numbers, the BOM, the instructions, the checks.
  It brings everything in one pull request with a summary of every change. The person looks
  over all of it and approves once. Where something must be ordered or a unit built to show
  the change works, that approval comes before the order, and the result is closed with one
  recorded line, as for G3 + G4 in section 3a.
- **Balanced:** two approvals: why, what is affected and the design; then the verified result.
- **Human-driven:** each stage on its own, with formal design reviews (SOP-003) and the gate
  checklists (SOP-004-A06) for what the change affects.

Several ECRs may be released together as one new revision. Inputs to an ECR are the future
improvements list (section 11), nonconformances (SOP-008), feedback from use and review
findings deferred to a later revision. A different product is a new project.

*Basis: ISO §8.3.2, §8.3.6. Running a change as the same cycle, sized to the change, is a
minimalQMS choice.*

## 7a. Adopting an existing design
A design that already exists (a CAD model, built hardware, or both) is brought under
minimalQMS so that it can be rebuilt and released. It passes the same gates, and `plan.yaml`
records `origin: existing`. The aim of the first release is a package the unit can be
rebuilt from, not a better design: improvements are noted as future improvements (section 11), unless the
unit cannot be rebuilt without them.
- **Keep what was found.** Before anything is changed, the existing state is recorded and
  kept unedited in `02_design/as_found/`: the CAD as found (a copy, or a marked version in
  the CAD tool) and any documents that came with it. Photos of the built unit are
  recommended where one is available.
- **G0, scope:** what exists and where (CAD, units, documents, who built it), what is missing,
  and what done means (how many units are rebuilt). The as-found inventory (SOP-004-A07) is
  started: every part of the unit and every component in the CAD, each marked as modelled,
  missing from the CAD or not yet identified.
- **G1, requirements:** written from what the existing unit does and is used for, with the
  source `as built`. A requirement the unit is not known to meet says so. Risks as in
  section 5, including parts that can no longer be bought.
- **Design stage, in this order:**
  1. Complete the CAD: model what is missing (off-the-shelf parts from supplier models, custom
     parts measured from the unit) and bring the model to the CAD skill's standard.
  2. Identify everything that must be bought: the manufacturer's part, a supplier, whether it
     is still available, and a substitute where it is not. Allocate part numbers (SOP-002).
  3. Export the make files and the BOM from the CAD.

  Each inventory line ends as a BOM line, a make file, or "not needed" with a reason. Where
  the unit and the CAD differ, the difference is recorded with the decision on which is right.
- **G2:** the package is reviewed as for a new design. Parts still not identified are listed;
  the build is not approved while one of them is needed to rebuild the unit.
- **Build and verify:** one unit is rebuilt from the CAD, make files and BOM alone, and the
  assembly instruction is written from that rebuild, with the original unit beside it where
  needed. Anything that had to be asked, or taken from the original unit, is a finding against
  the package. The rebuilt unit
  is tested against the requirements, beside the original where there is one.
- **Revision:** the first released revision is A. The as-found state has no revision.

*Basis: ISO §8.3.2, §8.3.3 (earlier designs as an input), §8.3.5. The adoption path is a
minimalQMS choice.*

## 8. Scorecard
Each project has a scorecard (`00_planning/scorecard.csv`, SOP-004-A05), compiled by the
agent at G4 from the time entries in `worklog.md`. Its first column (`work`) names the piece
of work a row belongs to: `first release`, or `ECR-nnn` for a change request, whose rows are
added when it is released. A change request's approval is quoted on its line in `ecrs.csv`. For each activity it shows the agent's
time, the human's hands-on time, and the human's estimate of the time the activity would
have taken without agents. Only time spent on the product counts: time spent on the QMS
itself is entered apart in `worklog.md` (SOP-003 section 7) and is not a scorecard row. The
scorecard is reviewed with the future improvements at G4.
*Basis: minimalQMS choice. Supports ISO §9.1 (monitoring and measurement).*

## 9. Build package
The build package (`03_build_package/`) holds the design outputs needed to buy, make,
build and test the product, as one build document per in-house assembly (SOP-006 section 4),
flat, with no subfolders:
- the build document `<PN>_assembly_instructions_rev_<X>.pdf`: the assembly instruction, carrying the assembly's PN
  and revision;
- its appendices as separate files: A01 BOM for ordering (SOP-002), A02 make files (STL or 3MF
  for printed parts, PDF drawings where a dimension or finish matters, PCB fabrication and
  assembly files such as Gerbers; each with the CAD version it came from), A03 inspection and
  test procedures (SOP-006, SOP-007), A04 build traveller and A05 incoming inspection record
  (SOP-006), A06 software or firmware with its version, once released;

The make files and the BOM are exported before the G2 review, so the approver reviews the
actual outputs; approval freezes those versions for the first builds, and the CAD versions are
marked after approval. The assembly instruction, A03 and A04 are written from the first build,
while the unit is built and tested, and are reviewed at G3. A fix found while building is made in the build document and its make files and
re-exported (SOP-002 section 5); the revision is released at G3 with the versions that
passed. G2 freezes
the hardware: what must be bought and made. Software and firmware that only run on the
finished unit stay a versioned draft in `02_design/software/` through G2 and are released
(appendix A06) once they pass their tests, at G3 at the latest; a change before then is a
version bump, not an assembly revision. From G3, A02 also carries the sliced plates (e.g. 3MF) that the verified units were printed
from, with their printer model, material and profile in the A02 README, so a later build
prints the parts the same way. A02 also carries a backup of the CAD in its native
format (e.g. Fusion `.f3d` for each custom part) and the top assembly as STEP, so the design
survives losing access to the CAD tool's cloud; the CAD versions are recorded in the A02
README and the review minutes. Design sources remain in `02_design/`. Large binary files are stored with Git LFS. The
package is complete when the product can be bought, made, built and tested from it alone.
Its BOM and make files are approved for build at G2, and the whole package is released at G3.
*Basis: ISO §8.3.5, §8.5.1. The folder and its contents are a minimalQMS choice.*

## 10. Operating and service guide
Each product has one short guide for the person who uses and looks after a unit
(`04_user_documents/<PN>_operating_and_service_guide_rev_<X>.md`, SOP-004-A08). It is a design
output, like the build document, but it is not part of the build package: the build package
is for whoever makes the unit, and the guide goes with the unit. It carries the product's
revision and is reviewed in the existing gate reviews; it has no gate or approval of its own.
- **G2, no guide yet:** every warning a risk control relies on is stated in the control column
  of `risks.csv` before the design is approved, and the design review checks that each part
  expected to need service can be reached.
- **G3, written:** from the first build and its tests: what the product is for and not for, the
  limits from the requirements, every warning from `risks.csv`, the software the unit needs, the
  conditions of use that building and testing showed (e.g. a settling time, a pinch point, a
  reading that is only relative), each with a label on the unit where one is needed, what
  normal operation looks like, and the service steps as tried on a unit.
- **G4, issued:** released with the units, under the product's revision.

**Redlines.** A correction to a build document found while building or testing is a redline:
one line in `02_design/build_document/redlines.csv` (SOP-004-A10, `RL-nnn`) with the date, where
it is, the old text, the new text, the reason and who raised it. The corrections are collected
during the build and the documents are regenerated once, at its end. The redline is delivered
as a marked-up PDF of each document as the build started from it, every correction in red with
its number and date, beside the released document that includes them
(`tools/redline_pdf.py`). A name or value that a released document states (e.g. a hostname
format) and that changes afterwards is a redline too.

Something found in a build or test goes to one of three places. What must change before
release is corrected through the record that already exists for it: an ECR (SOP-001), a fix to
the build document (SOP-002 section 5), or a nonconformance (SOP-008). What is acceptable
provided the user knows about it is a condition of use, and goes in this guide (and in
`risks.csv` where it concerns safety). What would be better but can wait goes in the future
improvements list (section 11).
*Basis: ISO §8.3.5 (design outputs include what is needed for the product's safe and proper
use), §8.5.1, §8.5.5. The single short guide is a minimalQMS choice.*

## 10a. After the last gate: status and what is next
When G4 is passed, `plan.yaml` gets `next`: one to three plain sentences on what comes next
(the release tag, the change requests that are planned, or nothing planned). The project page
and the tracker then state "Released: <PN> revision <X>, <date>", what the release covers, and
what is next. A record that was decided at the release review but is closed by later work (a
nonconformance corrected at the next build, a finding for the next revision) has the status
`later: <what closes it>`. It is carried forward; it is not an open problem and does not need
a decision.
*Basis: ISO §8.3.2, §8.3.5. The status words are a minimalQMS choice.*

## 11. Future improvements
`02_design/future_improvements.csv` (SOP-004-A09) lists changes that are not critical: what
the product could do better that does not have to change now. One line each (`FI-nnn`) with
what was observed, where, and the suggestion. Lines are added whenever they come up, in a
build, a test or in use. A future improvement does not start a change by itself. The list is
read at G4 and whenever a change request is raised (section 7): lines that fit are taken up
while the product is being changed anyway. A line that is taken up names its ECR, and one
that is dropped says why. It has no classes or priorities.
Findings from a design review stay in the findings list (SOP-003 section 6a).
*Basis: ISO §10.1, §8.3.6. The list is a minimalQMS choice.*

## Appendices
Appendices are forms and templates that belong to this SOP. They carry the SOP's revision
and change only through a revision of this SOP.

| ID | Title | File | Used in product repos as |
|---|---|---|---|
| SOP-004-A01 | Development plan | [SOP-004-A01-plan.yaml](SOP-004-A01-plan.yaml) | `00_planning/plan.yaml` |
| SOP-004-A02 | Gate requirements | [SOP-004-A02-gates.yaml](SOP-004-A02-gates.yaml) | `00_planning/gates.yaml` |
| SOP-004-A03 | Requirements | [SOP-004-A03-requirements.yaml](SOP-004-A03-requirements.yaml) | `01_requirements/requirements.yaml` |
| SOP-004-A04 | Risk list (simplified FMEA) | [SOP-004-A04-risks.csv](SOP-004-A04-risks.csv) | `01_requirements/risks.csv` |
| SOP-004-A05 | Scorecard | [SOP-004-A05-scorecard.csv](SOP-004-A05-scorecard.csv) | `00_planning/scorecard.csv` |
| SOP-004-A06 | Gate checklists | [SOP-004-A06-gate-checklists.md](SOP-004-A06-gate-checklists.md) | Used by agents and reviewers (`qms/forms/`) |
| SOP-004-A07 | As-found inventory (adopted designs) | [SOP-004-A07-as-found-inventory.csv](SOP-004-A07-as-found-inventory.csv) | `02_design/as_found/inventory.csv` |
| SOP-004-A08 | Operating and service guide | [SOP-004-A08-operating-and-service-guide.md](SOP-004-A08-operating-and-service-guide.md) | `04_user_documents/<PN>_operating_and_service_guide_rev_<X>.md` |
| SOP-004-A09 | Future improvements | [SOP-004-A09-future-improvements.csv](SOP-004-A09-future-improvements.csv) | `02_design/future_improvements.csv` |
| SOP-004-A10 | Redlines | [SOP-004-A10-redlines.csv](SOP-004-A10-redlines.csv) | `02_design/build_document/redlines.csv` |
