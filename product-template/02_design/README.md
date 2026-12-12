# Design

Design sources and history:
- `build_document/<PN>_<short-name>/`: sources of each in-house assembly's build document
  (instruction steps, pictures, `bom.csv` with its direct parts, `inspection_checks.csv`, CAD
  and ECAD exports).
  The starter `bom.csv` and `inspection_checks.csv` sit directly in `build_document/` until
  the assembly PNs are allocated (after G1); then make one folder per assembly, copy them in, and
  remove the starters.
- `test_procedures/`: test procedure and analysis sources, and test tools.
- `software/`: software and firmware source.
- `reviews/DR-nnn/`: formal reviews.

The build documents generated from these go in `03_build_package/`, one folder per assembly with the same name (SOP-004 section 9).
