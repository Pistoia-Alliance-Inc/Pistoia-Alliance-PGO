# PGO version 2.0.1, release notes

Release date: December 2026. Build date: 2026-12-18. Patch release of version 2.0 (Steering Group decision on granular patch releases, December 3, 2026).

## What is new

1. **New concept `PGO-00000034`, digital therapeutic product.** Approved by the Steering Group in September 2026. Its definition comes from ISO/TR 11147:2023, clause 3.5. The definition of Digital_Therapeutic_Product (`PGO-00000034`) is reproduced from ISO/TR 11147:2023 with permission: "©ISO. This material is reproduced from ISO/TR 11147:2023 with permission of the American National Standards Institute (ANSI) on behalf of the International Organization for Standardization. All rights reserved." This concept is a license exception: the definition is not under CC BY 4.0. Version 2.0.1 contains **36 core concepts**.
2. **Top concept relabelled.** `PGO-00000000` is now labelled "PGO concept" (was "PGO-ROOT"), in the lower-case style of the other labels. Its identifier and IRI are unchanged.
3. **Prefix in the SKOS files.** The Turtle, RDF/XML and JSON-LD files now use the prefix `pgo:` for the PGO namespace (was `ns1:`). The data is the same.
4. **Spelling.** The license statements in the SKOS files use "license" (North American English).
5. **Version address.** `https://spec.pistoiaalliance.org/PGO/ontology/releases/2026-12-18/pgo-skos`. The concept tables are `PGO_V2.0_concepts_2026-12-18.csv` and `.xlsx`.

## What did not change

- The identifiers, labels, definitions, sources and mappings of the 35 concepts of version 2.0.

---

# PGO version 2.0, release notes

Release date: November 25, 2026

## What is new

1. **35 core concepts** (version 1.0 had 17): `PGO-00000001` to `PGO-00000036`, without `PGO-00000034`.
2. **A SKOS vocabulary** for annotation, search, and cross-system mapping, with one technical top concept so the list can be loaded into terminology portals.
3. **Concept pages rewritten** with a common structure: definition, source and license, preferred sources, examples, synonyms, external mappings, and contributors.
4. **PGO is now in the Pistoia Alliance namespace** `https://spec.pistoiaalliance.org/PGO/ontology/`.
5. **Sources and instances verified** for all concepts through expert recommendation, review and a systematic check of the example links.
6. **Consent-based acknowledgment.** Experts are named on the concept pages they contributed to only when they agreed. Everyone else appears as "Anonymous" with the role kept. The list of experts in `experts/` follows the same rule. Contributors to version 1.0 remain on the list.

## What did not change

- The identifiers of the 17 concepts from version 1.0.

## Not included

- `PGO-00000034` (Digital_Therapeutic_Product) was approved but not published in version 2.0, pending permission to reuse its ISO definition. It is published in version 2.0.1.
- Relations and axioms between concepts. They are planned for Phase 3.

## License notes

CC BY 4.0, except where a concept states another license. Molecular_Target uses a Drug Target Ontology definition under CC BY-SA 4.0.

## Earlier versions

Version 1.0 stays available as an archive, with one release page per tag:

| Version                      | Date          | Release page                                                                                                       |
| ---------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------ |
| 1.0.2 (last 1.0 release)     | October 2026  | [docs-public-V1.0.2](https://github.com/Pistoia-Alliance-Inc/Pistoia-Alliance-PGO/releases/tag/docs-public-V1.0.2) |
| 1.0.1                        | June 9, 2026  | [docs-public-V1.0.1](https://github.com/Pistoia-Alliance-Inc/Pistoia-Alliance-PGO/releases/tag/docs-public-V1.0.1) |
| 1.0.0 (first public release) | April 3, 2026 | [docs-public-V1.0.0](https://github.com/Pistoia-Alliance-Inc/Pistoia-Alliance-PGO/releases/tag/docs-public-V1.0.0) |

## Thanks

To all experts, reviewers, Steering Group members, and the Pistoia Alliance team who contributed. See `experts/`.
