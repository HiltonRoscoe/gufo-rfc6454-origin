# gUFO-The Web Origin Concept

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/origin#`. Turtle prefix `origin`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

RFC 6454, December 2011, The Web Origin Concept, is the tracked edition (`references/rfc6454.txt`). No erratum is in force. Erratum 3249 is rejected and is not part of the edition.

The normative references and the row for each one are in `docs/clause-map.md`. RFC 3986 (January 2005) and RFC 5234 (January 2008) are imports, because those are the editions the sibling ontologies model. The other normative references are citations. Their texts are not pinned beside the edition, so the provision index stays RFC 6454.

The board mark for this text is free-to-copy. The archetype copyright value is `original`. The ontology itself is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The pinned specification text remains under the license stated in that text.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency.

`origin:Origin` is the protection domain. `origin:TupleOrigin` is a scheme, host, and port. `origin:GloballyUniqueOrigin` is a fresh identifier and is disjoint from the tuple. `origin:OriginSyntax` is the header grammar, a formal language, and not the ABNF notation. A URI is the imported `uri:URI`. An origin is not a URI.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. Sibling checkouts supply markup, the URI ontology, and the ABNF language. `ci/upstream.lock` names those repositories at `main`, not at a commit SHA.

Definitions in the Turtle are original wording. `origin:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned edition
ontology/foundational.ttl      spine. Imports gUFO, markup, URI, and ABNF
ontology/foundational-abox.ttl examples, including one URI and the grammar
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before the classes
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

The clause map is `docs/clause-map.md`. This spine declares `origin:Origin`, `origin:TupleOrigin`, `origin:GloballyUniqueOrigin`, and `origin:OriginSyntax`. Do not add a `gufo:Kind` of `gufo:Object`.

## Event-B

This ontology stays in OWL. No Event-B artifact is added. The encoded sentences are classifications: an origin, a triple, a globally unique value, and the header grammar. The procedures that compute or serialize an origin are not machines in this repository.

## License

The ontology is licensed under CC BY 4.0. See `LICENSE`.
