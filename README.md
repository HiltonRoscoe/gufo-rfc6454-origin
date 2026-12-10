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

Read with `skills/eventb-spec-reading/SKILL.md` against RFC 6454, December 2011, The Web Origin Concept, in `references/rfc6454.txt`. No erratum is in force. Erratum 3249 is rejected and is not part of the edition.

The closure document is chosen before any carrier. A leaf with `cov:addressedBy` uses the file under `ontology/` that types that term as a class, a property, or an individual. `*-abox.ttl`, `clauses.ttl`, and `coverage.ttl` are not that file. A leaf with no `cov:addressedBy` uses the classes whose `cov:clauseNumber` equals the clause. No such class means the set of declaring documents is empty. The sentence is recorded, and the rationale lists every document IRI in that set: there are none. The spine is not selected so that a class declared for another clause becomes a carrier.

Five leaves do select `https://hiltonroscoe.com/ns/gufo/origin#`. Clause 2.2 and clause 7.1 address `origin:OriginSyntax`. Clause 2.3 addresses `origin:GloballyUniqueOrigin`. Clause 3.2 addresses `origin:Origin`. Clause 5 addresses `origin:TupleOrigin`. That document imports gUFO, `https://hiltonroscoe.com/ns/gufo/markup#`, `https://hiltonroscoe.com/ns/gufo/uri#`, and `https://hiltonroscoe.com/ns/gufo/abnf#language`. It does not import `https://hiltonroscoe.com/ns/gufo/idna#`. RFC 2119, RFC 20, RFC 2616, RFC 3864, RFC 4790, RFC 5890, RFC 5891, and Unicode 6.0.0 are citations. No ontology of those editions is imported.

`gufo-markup`, `gufo-rfc3986-uri`, and `gufo-rfc5234-abnf` keep their formalizations in OWL. This module imports them and does not restate them. `ci/upstream.lock` still names those repositories at `main`.

No passage of a closure this procedure selects is a transition. There is no `eventb/` directory, no Camille text, no coverage registry, and no Rodin save. This repository generates no proof obligations. `ontology/` and `cq/` stay as they are. The ontology text remains CC BY 4.0.

Section openings 2, 3, 3.4, 6, 7, 8, and 10 only point at their children. They are not leaves and they add no sentence.

| Clause | Reading |
|---|---|
| 1 | No class carries clause 1, so there is no closure document. The introduction bounds the document and leaves application-specific isolation to other specifications. It names no event and no after-state. |
| 2.1 | No class carries clause 2.1, so there is no closure document. The clause adopts the BCP 14 keyword convention and gives an imperative step inside an algorithm the force of the keyword that introduces the algorithm. That convention is a citation. The markup enumeration of requirement levels is not restated. |
| 2.2 | Closure `https://hiltonroscoe.com/ns/gufo/origin#`, carrier `origin:OriginSyntax`. The origin grammar is one rule-set. Its productions are present together. The core rules stay the imported ABNF notation and are not ordered parts of this grammar. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#OriginSyntax; class: Shape; claim: order of the grammar productions. The shape is not a phase.` The same carrier narrows `markup:FormalLanguage` and stays disjoint from `abnf:AugmentedBnf`. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#OriginSyntax; class: Classification; claim: subclass, https://hiltonroscoe.com/ns/gufo/markup#FormalLanguage.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#OriginSyntax; class: Classification; claim: disjoint, https://hiltonroscoe.com/ns/gufo/abnf#AugmentedBnf.` Optional whitespace may be omitted or written as one space, and a run of it may be collapsed to one space or rewritten as spaces. The edition allows both and does not choose. `event: none; carrier: none; class: Undetermined; claim: unresolved.` Those octets are not a class. No machine. |
| 2.3 | Closure `https://hiltonroscoe.com/ns/gufo/origin#`, carrier `origin:GloballyUniqueOrigin`. A globally unique identifier is a value different from every value that already exists, and it is not a scheme, host, and port. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#GloballyUniqueOrigin; class: Classification; claim: subclass, https://hiltonroscoe.com/ns/gufo/origin#Origin.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#GloballyUniqueOrigin; class: Classification; claim: disjoint, https://hiltonroscoe.com/ns/gufo/origin#TupleOrigin.` A long random string, or a counter that never leaves the user agent, illustrates a value that qualifies. Neither illustration is a required event. Minting the value is clause 4. The HTTP role words keep the meaning of the cited June 1999 edition. This closure does not declare them. They name no event and no after-state. |
| 3.1 | No class carries clause 3.1, so there is no closure document. Trust is a document's reliance on the integrity or confidentiality of a URI. `uri:URI` is imported by the spine, and the spine is not this clause's document, so the URI is not a carrier here. The sentence chooses no after-state. |
| 3.1.1 | No class carries clause 3.1.1, so there is no closure document. The pitfall advises keeping a trust distinction visible in the URI scheme. It names no event and no after-state. |
| 3.2 | Closure `https://hiltonroscoe.com/ns/gufo/origin#`, carrier `origin:Origin`. An origin groups URIs. It is an abstract individual, disjoint from a URI, from the grammar, and from an object. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#Origin; class: Classification; claim: disjoint, https://hiltonroscoe.com/ns/gufo/uri#URI.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#Origin; class: Classification; claim: disjoint, https://hiltonroscoe.com/ns/gufo/origin#OriginSyntax.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#Origin; class: Classification; claim: disjoint, http://purl.org/nemo/gufo#Object.` The remark that the same scheme, host, and port are the usual test points at clause 4 for the algorithm and at clause 5 for identity. It adds no enabling condition of its own. The questions about a host-only unit and a registry-controlled domain keep the origin as the unit. They name no event. |
| 3.2.1 | The leaf addresses `origin:exampleCom80`, a named individual only in `ontology/foundational-abox.ttl`, which the procedure skips. No imported ontology declares it, so no eligible file does. There is no closure document. The examples show one triple for URIs that share scheme, host, and port, including an omitted port written as the default, and different triples where one of those parts differs. That is the identity claim of clause 5 together with the default-port step of clause 4. The examples add no enabling condition and no after-state. |
| 3.3 | No class carries clause 3.3, so there is no closure document. Authority, in the security sense, is how much of an origin's privilege a resource receives, and the user agent chooses that by media type. Media types are not classes here. The origin they are granted from is the class of clause 3.2, which this leaf does not address. No after-state. |
| 3.3.1 | No class carries clause 3.3.1, so there is no closure document. The pitfall warns against granting that authority without regard to media type, and against treating a sniffed type as a different type. It adds no event. |
| 3.4.1 | No class carries clause 3.4.1, so there is no closure document. Object access is allowed between two URIs when their origins are the same, with exceptions stated by other specifications. Sameness is clause 5. This leaf adds no after-state. |
| 3.4.2 | No class carries clause 3.4.2, so there is no closure document. Reading another origin, using some foreign resources, and sending to another origin are permissions of other specifications. This leaf adds no event. |
| 3.4.3 | No class carries clause 3.4.3, so there is no closure document. A privilege granted to one resource in an origin is available to the other resources of that origin. The unit is the class of clause 3.2. The pitfall adds no event. |
| 3.5 | No class carries clause 3.5, so there is no closure document. The conclusion restates the grouping in clause 3.2 and the split in clause 3.3. It adds no sentence of its own. |
| 4 | No class carries clause 4, so there is no closure document. `origin:hasOrigin` is an object property, not a class. The algorithm is recorded for that reason. The spine is not selected so that `origin:GloballyUniqueOrigin` or `origin:TupleOrigin` can be the after-state. A URI that is not absolute, or that has no hierarchical naming authority, returns a fresh globally unique value, and a later run can return a different one. User agents often keep the first value; the edition does not require that reuse, and `origin:hasOrigin` stays non-functional. An unsupported protocol returns the same kind of fresh value. `origin:GloballyUniqueOrigin` is declared for clauses 2.3 and 5, not for this clause. When the scheme is file, the implementation may return an implementation-defined value, so that step also has no single after-state: `event: none; carrier: none; class: Undetermined; claim: unresolved.` The scheme is lowercased, the host is lowercased with the ASCII case-map of cited RFC 4790, and a missing port becomes the scheme's default. The edition assumes the host is already in A-labels. `https://hiltonroscoe.com/ns/gufo/idna#` is not imported. The path that remains returns the scheme, host, and port. `origin:TupleOrigin` is declared for clauses 3.2 and 5, not for this clause. `uri:URI` is imported by the spine, and the spine is not this clause's document, so the URI is not a carrier here. The steps are not rewritten as a flag that an origin was chosen. |
| 5 | Closure `https://hiltonroscoe.com/ns/gufo/origin#`, carrier `origin:TupleOrigin`. Two origins are the same exactly when they are identical. Two triples are the same exactly when scheme, host, and port are identical. Those parts are functional. A globally unique origin is not a triple. Two URIs are same-origin when their origins are the same. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#TupleOrigin; class: Classification; claim: functional, https://hiltonroscoe.com/ns/gufo/origin#scheme.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#TupleOrigin; class: Classification; claim: functional, https://hiltonroscoe.com/ns/gufo/origin#host.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#TupleOrigin; class: Classification; claim: functional, https://hiltonroscoe.com/ns/gufo/origin#port.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#TupleOrigin; class: Classification; claim: disjoint, https://hiltonroscoe.com/ns/gufo/origin#GloballyUniqueOrigin.` There is no before and no after. The remark that a URI need not be same-origin with itself is the fresh value in clause 4, not a new event. |
| 6.1 | No class carries clause 6.1, so there is no closure document. A non-triple returns the null token. A triple returns a string of the scheme, the host with U-labels in place of A-labels, and a non-default port. The string is not a class in this repository. Unicode 6.0.0 has no imported ontology. The label step cites RFC 5890 and RFC 5891, and `https://hiltonroscoe.com/ns/gufo/idna#` is not imported. The construction is not a flag that a string was built. |
| 6.2 | No class carries clause 6.2, so there is no closure document. A non-triple returns the null token. A triple returns a string of the scheme, the host as stored, and a non-default port. ASCII is the cited RFC 20, which has no ontology here. The header's serialized origin is this string. Same refusal as clause 6.1. |
| 7.1 | Closure `https://hiltonroscoe.com/ns/gufo/origin#`, carrier `origin:OriginSyntax`. The header rule-set is a null token or a list of serialized origins, and each serialized origin is a scheme, a host, and an optional port. Those productions are present together. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/origin#OriginSyntax; class: Shape; claim: order of the header productions. The shape is not a phase.` This is not the optional-whitespace sentence of clause 2.2. |
| 7.2 | No class carries clause 7.2, so there is no closure document. The field, when present, names the origins that caused the request, as the API that triggered the request defines that cause. The API is outside this document. The user agent may send the field, may list several origins, and may report both ends of a redirect. The edition does not choose one of those results. `event: none; carrier: none; class: Undetermined; claim: unresolved.` The request is the cited June 1999 message, which this module does not import and does not declare. |
| 7.3 | No class carries clause 7.3, so there is no closure document. A request carries at most one Origin field. The request is not a class here, so that cardinality has no carrier. From a privacy-sensitive context the field is the null token, and this document does not define that context, so the enabling condition is not a determined state: `event: none; carrier: none; class: Undetermined; claim: unresolved.` Each serialized origin in the field is the ASCII serialization of clause 6.2. A second consecutive copy of the same serialized origin is not written. That repeat is a step on the request this clause does not have a document for. It is not a flag that a duplicate was dropped. |
| 8.1 | No class carries clause 8.1, so there is no closure document. DNS compromise can defeat isolation for schemes that use DNS naming, and distinct schemes keep that compromise from crossing origins. The consideration names no event and no after-state. |
| 8.2 | No class carries clause 8.2, so there is no closure document. A registry-controlled domain is not a substitute isolation unit. The unit remains the scheme, host, and port of clause 5. The consideration adds no event. |
| 8.3 | No class carries clause 8.3, so there is no closure document. Ambient authority means privilege follows the URI's origin rather than the objects the content can designate. The origin is the class of clause 3.2. This leaf adds no event. |
| 8.4 | No class carries clause 8.4, so there is no closure document. A change of IDNA algorithm can move a host from one tuple to another. IDNA2003 (RFC 3490) and IDNA2008 (RFC 5890) are citations. `https://hiltonroscoe.com/ns/gufo/idna#` is not imported. The migration is not a machine of this closure. |
| 9 | No class carries clause 9, so there is no closure document. The section records an IANA registration of the header name Origin. The registration action is not a class. The field's grammar is clause 7.1. |
| 10.1 | No class carries clause 10.1, so there is no closure document. The section lists the normative editions this ontology cites or imports. Each cited edition is a referenced-publication individual in the example module. The list adds no class and no event. |
| 10.2 | No class carries clause 10.2, so there is no closure document. The informative bibliography names documents that are not incorporated as axioms. It adds no event. |

## License

The ontology is licensed under CC BY 4.0. See `LICENSE`.
