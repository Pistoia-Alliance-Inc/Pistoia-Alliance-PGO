# PGO SKOS validation report

Folder: `../8-PGO-T-public-RDF/SKOS/merged`
Concepts (root excluded): 36  |  Triples: 3047  |  Version 2.0.1  |  Build date 2026-12-18

| # | Check | Result | Detail |
| --- | --- | --- | --- |
| 1 | Turtle, RDF/XML and JSON-LD hold the same graph | PASS |  |
| 2 | One skos:ConceptScheme with skos:hasTopConcept | PASS | 1 scheme(s), 1 top concept(s) |
| 3 | owl:Ontology with versionIRI and versionInfo | PASS | 1 ontology node(s); versionIRI https://spec.pistoiaalliance.org/PGO/ontology/releases/2026-12-18/pgo-skos |
| 4 | Scheme header complete | PASS |  |
| 5 | Every concept: label, definition, scheme, broader; no cycles | PASS |  |
| 6 | Preferred labels are unique | PASS | {} |
| 7 | Concept IRIs end with PGO-<8 digits> | PASS |  |
| 8 | No persons, no placeholders or internal IDs | PASS | 0 person(s); found: [] |
| 9 | CSV matches the concepts | PASS | csv 36, rdf 36 |
| 10 | Labels are atomic (no dash markers, no qualifiers) | PASS |  |
| 11 | Every concept states a licence or rights text | PASS |  |
| 12 | Source values are IRIs, not free text | PASS |  |
| 13 | Scheme IRI is also the owl:Ontology (BioPortal main scheme) | PASS | 1 owl:Ontology node(s) |
| 14 | Creator and publisher are IRIs | PASS |  |

**Overall: PASSED**
