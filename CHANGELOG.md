# Changelog

What each release of minimalQMS contains. A release is a tag on this repository
(`QMS-rev-A`, with the version number `1.0.0` that the template tool reads) and the same tag on
the playbook (SOP-001 section 5). Projects run under a release, never under `main`.

## Unreleased (toward QMS-rev-B)

- **Findings are only what a person must decide** (SOP-003 section 6a, AGENTS.md hard rule 8).
  Everything else an agent or a check notices goes in a new list, `agent_notes.csv`
  (SOP-003-A05), with no decision; it is read for the lessons at release. A review package shows
  at most five findings, blockers first. On the photoreactor, 70 of 135 findings had never needed
  a person.
- **OTS library stores the pack price** (INTERFACES, purchasing columns). `pack_price` is what
  one orderable item costs, as the supplier shows it; the unit price is worked out from it.
  `pack_qty` `A/R` marks a part used as required (threadlocker, glue, tape): its unit price is
  0, so it adds nothing to a BOM cost, and one is still ordered when none is on hand. BOM sources
  keep `unit_price`.
- **Part classes A to C by risk** (SOP-002 section 6, SOP-005 sections 4 and 5a). A critical
  (safety: mains wiring, protection devices, power supplies; new), B key (the old A), C standard
  (the old B and C). Consumables are not a class. Class A is bought from an approved supplier
  only, with its ratings, certification mark and datasheet kept. The OTS library gives each part
  its `match`, writes words instead of blank cells (`none`, `not given`, `on request`, `not
  checked`), shows no model as `none`, and reads a BOM quantity `A/R` as one pack per build
  (`docs/INTERFACES.md`). Product BOMs take the new letters when they update to this release.
- **The project tracker follows the work, on every branch** (template `lifecycle.yml`, new
  `tools/tracker_site.py`, `README.md`, `AGENTS.md`). It was published only from `main`, so it showed the
  released state while gate work and change requests sat on branches, and Pages was left for the human to turn
  on, so two of three projects never had one. kc, 2026-12-14: "If it's just in main, it's only in released
  state ever; that makes zero sense. The point is to assist it during the lifecycle." Now every push to any
  branch publishes one tracker per branch (`main` and every unmerged branch changed in the last 30 days), the
  front page is the branch that changed last, a bar on each page links to the others, the link is the first
  line of the README, and the agent turns Pages on when the repository is first pushed. Replaces the `ecr/**`
  trigger in #82. In use on the lab sensor node, the photoreactor and the plate resort.
- **The organization's purchasing system may be the purchase list** (SOP-005 section 4a, SOP-006
  sections 3, 5, 6 and 9, SOP-004-A01 `purchase_list`). A product keeps no `purchases.csv` when the
  organization's system already holds each line's PN, quantity, supplier, link, order date, order
  reference and what it is for, searchable by build. Builds then list order references in
  `build.yaml`; incoming inspection and trace records name the order reference and PN; receipt is
  recorded only by the incoming inspection of critical parts; the organization keeps a copy of each
  order outside its system. Copying every purchase line into each product repo duplicated the
  organization's purchasing system (an Airtable base whose lines carry the build and internal PN).

- **One folder per assembly, and a purchasing BOM** (SOP-004 section 9, SOP-002 section 9,
  SOP-006 section 4). `03_build_package/` and `02_design/build_document/` hold one folder per
  in-house assembly, `<PN>_<short-name>/`, with that assembly's build document, appendices and
  sources, so a sub-assembly's document is reused unchanged by another variant. Each assembly BOM
  lists its direct parts; a sub-assembly is one line. The top assembly also issues a purchasing
  BOM, `<PN>-A01_bom_flat_rev_<X>.csv`, flattened from the assembly BOMs: every part of one unit
  with its total quantity and where it is used. First used by the plate resort (base, tower, top).

- **New OTS parts go straight onto the library's `main`** (SOP-002 section 5, SOP-001 section 6,
  `AGENTS.md` hard rule 1). The OTS library is a shared register that ties an internal number to
  a supplier's part, like a shared spreadsheet, and needs no review: a new part, or a correction
  to its supplier data, is pulled, added with `new_pn.py`, checked and pushed at once, by anyone,
  an agent included. Marking a part obsolete still follows SOP-001. Parts held on branches until
  their product's review were taking the same numbers: the lab sensor node and the plate resort
  both took ECJ-0005 to ECJ-0007, ECS-0001 and HWB-0037, and the plate resort and the
  photoreactor both took ECJ-0012.

- **Circuit boards have their own BOM categories** (SOP-002 sections 3 and 9): `PCBA` for a custom board
  ordered assembled, the usual case, and `PCB` for one ordered bare, beside `Custom (part)`, `Custom (assembly)`
  and `OTS`. A board ordered assembled was `Custom (assembly)` and its bare board `Custom (part)`, the same as a
  printed housing, so a BOM did not say which lines are boards. Tools that pick custom lines by a category starting
  with `Custom` also take `PCBA` and `PCB` (parts library `lib.py`). Found on the lab sensor node's HAT (ECR-006).
- **A custom part redesigned with its assembly takes a new revision** (SOP-002 section 4). A custom part used in
  one assembly only, redesigned for the same job in a new revision of that assembly, keeps its PN and takes the next
  revision even when it no longer fits the earlier one; interchangeability is judged at the assembly, and a spare is
  made from the release of the unit's own assembly revision. A shared part, or one stocked as a spare on its own,
  still takes a new PN. Revision or new PN is decided before the design starts, and a revision is drawn in the
  existing CAD design. Found on the lab sensor node rev C: the new housing base and lid were drawn as new designs
  with new PNs (LSN-0007, LSN-0009), then made rev B of LSN-0001 and LSN-0002 under a deviation (kc: "It really
  should just be a rev of the first sensor pod, rev B, for the housing lid and base.").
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
- **Tracker: the released revision comes from the released files** (`tools/lifecycle.py`). The
  tracker read the revision from the last build record, so a revision released without a build
  (documents only) never showed: the lab sensor node read "revision A released" after rev B. It
  now takes the latest revision with released files in `03_build_package/`
  (`<PN>..._rev_<X>_<YYMMDD>`) and that release's date, and falls back to the build record.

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
