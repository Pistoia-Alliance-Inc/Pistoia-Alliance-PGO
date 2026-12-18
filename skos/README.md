# PGO SKOS release files

Pharma General Ontology (PGO), version 2.0.1, build date 2026-12-18.
A controlled vocabulary of 36 core pharmaceutical R&D concepts with approved definitions,
preferred sources, examples and external mappings, developed by experts in the Pistoia Alliance PGO project.

| File | Content |
| --- | --- |
| `pgo-skos.ttl` | Whole vocabulary, Turtle (use this one for BioPortal) |
| `pgo-skos.rdf` | Same content, RDF/XML |
| `pgo-skos.jsonld` | Same content, JSON-LD |
| `pgo-concepts.csv` | One row per concept: ID, IRI, label, definition, source, license, synonyms, mappings |

Structure: one `skos:ConceptScheme` with one top concept, `PGO-00000000` (label "PGO concept", a technical root).
The list is flat: every concept has `skos:broader` pointing to the root.

License: CC BY 4.0, except where a concept states another license (for example a definition adopted
from a source under CC BY-SA 4.0, or the ISO definition of `PGO-00000034`, reproduced with permission of ANSI
on behalf of ISO, all rights reserved). Check `dcterms:license` and `dcterms:rights` on the concept.

Contact: info@pistoiaalliance.org or https://github.com/Pistoia-Alliance-Inc/Pistoia-Alliance-PGO/issues

These files are generated. Do not edit them by hand. Validation: `pgo_validate_skos.py` (see `validation-report.md`).
