# Clause-to-phase map

RFC 6454, December 2011, The Web Origin Concept. Standards Track. No erratum is in force. Erratum 3249 is rejected and is not part of the edition. The tracked copy is `references/rfc6454.txt`.

Normative documents incorporated by reference. The subject text is the only pinned file, so the provision index stays the subject's.

| Document | Cited edition | Ontology and modeled edition | Row |
|---|---|---|---|
| RFC 3986, STD 66 | January 2005 | `https://hiltonroscoe.com/ns/gufo/uri#` models RFC 3986, STD 66, January 2005 | T5, same construct. Import. Use `uri:URI`. No second URI class. An origin is not a URI. |
| RFC 5234, STD 68 | January 2008 | `https://hiltonroscoe.com/ns/gufo/abnf#language` models RFC 5234, STD 68, January 2008 | T5, same construct for the notation. Import. Do not declare an ABNF class. `origin:OriginSyntax` is not that notation and is not a subclass of `abnf:AugmentedBnf`. |
| RFC 2119, BCP 14 | March 1997 | keyword convention; no class in gufo-markup | T4. Citation. |
| RFC 20 | October 1969 | none | T4. Citation. |
| RFC 2616 | June 1999 | none of that edition | T4. Citation. HTTP role words and the HTTP message stay there. |
| RFC 3864, BCP 90 | September 2004 | none | T4. Citation. |
| RFC 4790 | March 2007 | none | T4. Citation. Host case-mapping is recorded with clause 4. |
| RFC 5890 | August 2010 | no ontology of that edition | T4. Citation. Do not import `https://hiltonroscoe.com/ns/gufo/idna#`. |
| RFC 5891 | August 2010 | no ontology of that edition | T4. Citation. |
| Unicode 6.0.0 | 2011 | none of that edition | T4. Citation. |

gUFO and markup are imported and are not rows of this table.

## How this ontology refers to others

The rows above are copied into the comment of `ontology/foundational.ttl` before the class axioms.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine. Not a reference-table row. |
| markup | Import | The spine. Not a reference-table row. |
| URI | Import `uri:URI` | T5. The input of an origin computation. |
| ABNF notation | Import `abnf:AugmentedBnf` | T5. The notation. Not the origin grammar. |
| Origin | New class `origin:Origin` | Abstract individual. Not a subclass of `uri:URI`. |
| Tuple origin | Narrowing `origin:TupleOrigin` of `origin:Origin` | No owner axiom is false. Scheme, host, and port are functional, so differing parts are not the same individual. |
| Globally unique origin | Narrowing `origin:GloballyUniqueOrigin` of `origin:Origin` | Disjoint with the tuple. |
| Origin grammar | Narrowing `origin:OriginSyntax` of `markup:FormalLanguage` | Not a subclass of `abnf:AugmentedBnf`. |
| Origin computation and serializations | Recorded | Clauses 4, 6.1, and 6.2. The relation `origin:hasOrigin` names the result, not the steps. |

How a class uses gUFO is recorded in `gufo-harness/docs/gufo-use-rules.md`. This spine has no `gufo:Kind` of `gufo:Object`.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | 2.2, 2.3, 3.2, 3.2.1, 5, and 7.1 encoded. Every other leaf recorded with a rationale that names the limit. |

Section openings are leaves when they state a normative definition: 3.1 trust, 3.2 origin, and 3.3 authority. Signposts that only point at their children (2, 3, 3.4, 6, 7, 8, and 10) are not leaves.

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

## Leaf rules

- A numbered section with no child section is a leaf.
- The opening of a section that has children is its own leaf when that opening states a normative definition.
- Status is `encoded`, `shacl-encoded`, `term-encoded`, `regex-encoded`, `recorded`, or `not-applicable`.
- `recorded` needs `nonAxiomatizationRationale`. A normative production is not closed by a boilerplate rationale.
- `not-applicable` is only a numeric limit, and the manifest leaf sets `numericLimit true`.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML, XHTML, XML, and text file there. `ontology/extracted-manifest.txt` is that extraction, including section ids and production ids. `ontology/provisions.tsv` is the requirement rows. A `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, or `SHALL NOT` sentence cannot be closed by "not an axiomatizable concept", "not axiomatized as an ontology element", "motivational/informative", or "recorded elsewhere".
- Competency questions live in `cq/foundational-cq.ttl` and use `https://hiltonroscoe.com/ns/gufo/cq#`. A negative is `cq:form` `inconsistency` or `disjoint`. An expected count of 0 does not pass.

## Type / token

`origin:Origin` is the type. `origin:exampleCom80` is one tuple token. `origin:freshOrigin` is one globally unique token. `origin:originSyntax` is the one grammar individual of `origin:OriginSyntax`. The publication `origin:rfc6454` defines that grammar. The publication is an object. The grammar is not that object. An origin is not a quality and does not carry the URI as a part.
