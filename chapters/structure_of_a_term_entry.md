---
title: Structure of a Term entry
status:
  content: reducing
  form: not started
---

The previous sections decide **which** concepts get an entry. This section fixes **what an entry looks like** once it has been selected.

The rules below are taken from _ISO 10241-1:2011_, Clause 5 (organization and data categories), Clause 6 (content and drafting) and Annex A (layout and presentation); from the _ISO/IEC Directives, Part 2_, Annex D.4, which restates those rules for ordinary (non-terminology) documents such as a Building Block specification; from _ISO 704:2009_, Clause 6, which governs how a definition is written; and from _ISO 10241-2:2012_, Clause 3, which governs what a Working Group may and may not change when it adopts an entry from elsewhere. GovStack adopts them with the adaptations recorded in each subsection.

The single most important point is this: **a terminological entry is a structured record, not a dictionary paragraph.** It has a fixed set of data categories, a fixed order and a fixed presentation. Working Groups SHALL NOT invent a per-specification layout.

## Data categories of a GovStack terminological entry

_ISO 10241-1_ Table 1 enumerates the data categories a standardized terminological entry may carry. Adapted to GovStack, the entry is as follows. The order in the table is also the order of presentation.

| # | Data category | Status in GovStack | Repeatable | ISO 10241-1 |
|---|---|---|---|---|
| 1 | Entry number | Mandatory | No | 6.1 |
| 2 | Preferred term(s) | Mandatory | Yes | 6.2.2.1 |
| 3 | Admitted term(s) | Optional | Yes | 6.2.2.2 |
| 4 | Deprecated term(s) | Optional | Yes | 6.2.2.3 |
| 5 | Grammatical and usage information attached to a term | Optional | — | 6.2.3, A.1.3.2.4 |
| 6 | Subject field | Optional; **mandatory** where the term is a homograph (see 7.6) | No | 6.4.2, D.4.5 |
| 7 | Definition | Mandatory | No | 6.4 |
| 8 | Non-verbal representation (figure, table, formula) | Optional | No | 6.5 |
| 9 | Example | Optional | Yes | 6.6 |
| 10 | Note to entry | Optional | Yes | 6.7 |
| 11 | Source indication | Optional; **mandatory** where the entry is adopted or adapted from another source (see 7.8) | Yes | 6.8 |

GovStack adaptations to Table 1:

- **Language, script and geographical-use codes are not used.** GovStack publications are single-language, so the multilingual apparatus of _ISO 10241-1_ Clause 7 and the slot-holder sign for a missing equivalent term (`·····`, 6.2.2.1 b) do not apply.
- **Letter and graphical symbols** (6.3) remain available as an optional data category and follow the same rules as terms, but they are rare outside quantity-bearing specifications.
- **Footnotes SHALL NOT be used anywhere inside a terminological entry** (_ISO 10241-1_, 5.3; Directives Part 2, D.4.8). Anything that would have been a footnote becomes an example or a note to entry.

## The template

_ISO 10241-1_ Figure A.1 gives the canonical layout of an entry carrying every data category. Stripped of the multilingual and pronunciation apparatus, the GovStack template is:

```
<entry number>
preferred term, grammatical information
admitted term
DEPRECATED: deprecated term
<subject field> definition
non-verbal representation

EXAMPLE   text of the example

Note 1 to entry: text of the note

[SOURCE: reference, entry number, modified — explanation of the modification]
```

Rendered in Markdown for GovStack publications, with the preferred term in bold and each designation on its own line:

```markdown
**3.1**
**container**
credential container
&lt;wallet&gt; technical medium or environment in which *verifiable credentials* (3.4) are stored,
managed and accessed by the *holder* (3.2)

EXAMPLE   A secure element on a mobile device, an operating-system keystore, or a
server-side vault operated on behalf of the holder.

Note 1 to entry: A container is not itself a Building Block; it is the storage substrate a
Wallet implementation relies on.

[SOURCE: GovStack Common Terminology 2.1, modified — "securely" deleted, because
the security properties are stated as requirements rather than as characteristics of the concept.]
```

Two mechanical points for Markdown authors: each designation must be separated by a **hard line break** (two trailing spaces, or `<br>`), otherwise the renderer collapses the designations into one line; and the angle brackets of the subject field must be escaped (`&lt;…&gt;`) or written as `<span>`-safe text, otherwise the renderer treats them as an HTML tag.

A blank entry for Working Groups to copy:

```
<entry number>
<preferred term>
<definition — single phrase, no leading article, no final full stop>
```

Entries 2, 5, 6, 8, 9, 10 and 11 are added only when the concept needs them. An entry consisting of an entry number, one preferred term and one definition is complete and conformant.

## Entry number

Within a publication the entry number SHALL be unique, and it SHALL be part of the clause numbering of the document (_ISO 10241-1_, 6.1; Directives Part 2, D.2). It is what every cross-reference elsewhere in the specification points at, so it SHALL NOT be reassigned between versions of a publication; a retired concept keeps its number.

Where the Terminology section is arranged in systematic order — the order GovStack prefers, because it is the concept system built at step 6 of Section 5 made visible — the entry numbers are serial numbers reflecting the position of the concept in that system, so that `3.2.1` and `3.2.2` are subordinate to `3.2`. Ordering is covered in Section 8.

## Terms and their normative status

Every designation in an entry carries exactly one normative status.

| Status | Meaning (_ISO 10241-1_, 6.2.2) | Presentation |
|---|---|---|
| **Preferred term** | The primary designation of the concept. It is the form used throughout the body of the specification. | Bold, on a new line after the entry number |
| Admitted term | An accepted synonym: it only partly meets the criteria for a preferred term but is in common use in the domain. | Regular, each on a new line after the preferred term(s) |
| Deprecated term | A synonym whose use is discouraged: obsolete, superseded, archaic, slang, or otherwise detrimental to communication in the domain. | Regular, each on a new line, prefixed `DEPRECATED:` |

Rules:

1. **One preferred term per concept.** More than one is permitted but SHOULD be avoided; where a single term represents the concept, that term is automatically the preferred term (Directives Part 2, D.1.4). Where more than one preferred term is unavoidable, they SHALL be given in order of preference.
2. **Selecting the preferred term.** _ISO 10241-1_ 6.2.1 says the choice is made on the purpose and target group of the document (Section 5.1), on whether the designation has already been harmonized, on its frequency of use, and on whether it is up to date — and then on the seven term-formation criteria of _ISO 704_ 7.4.2: transparency (the term reveals the delimiting characteristics), consistency (it reveals the concept's position in the concept system), appropriateness (it follows established usage in the community), linguistic economy (it is as concise as possible), derivability, linguistic correctness, and preference for the native language. These criteria conflict routinely — transparency and consistency pull against appropriateness and economy — and the standard says so; the Working Group resolves the conflict and records the resolution in a note to entry where it is not obvious.
3. **Trademarks, obsolete, archaic and colloquial terms SHALL NOT be preferred terms** (_ISO 10241-1_, 6.2.2.1). If they must appear at all, they appear as deprecated terms.
4. **Abbreviated forms.** Where both a full form and an abbreviated form exist, either may be the preferred term and either may be admitted or deprecated; both may be preferred, in which case they may be used interchangeably in the text. Where the abbreviated form is made the preferred term, the reason SHOULD be given in a note to entry (Directives Part 2, D.1.4; _ISO 10241-1_, 6.2.2.1). This is the normal GovStack case for `API`, `PII`, `VC` and similar.
5. **Written form** (_ISO 10241-1_, 6.2.3; Directives Part 2, D.4.2, D.4.3, D.4.7):
   - the term is written as it is conventionally written in running text, starting with a lower-case letter except where the normal written form requires a capital;
   - nouns in the singular, verbs in the infinitive without "to", adjectives uninflected, adverbs non-comparative;
   - **no article** before the term;
   - the natural word order of a multiword term is retained — `drift rate`, never `rate, drift`;
   - parentheses and square brackets are used only where they are part of the normal written form of the term, and **never to show alternative terms**;
   - where useful, grammatical information follows the term on the same line after a comma: `noun`, `verb`, `adj`, `adv`.
6. **Use of the preferred term elsewhere** (_ISO 10241-1_, 6.2.5). Once fixed, the preferred term SHALL be the designation used wherever the concept appears in the specification, in exactly the written form given in the entry. This is the point at which terminology work starts paying for itself: a requirement that uses an admitted or invented synonym instead of the preferred term is, by the criteria of `crafting_requirements.md` §5.2, ambiguous.

**EXAMPLE — a preferred term, an admitted term and an abbreviated form.**

```
3.1.3
special language
language for special purposes
LSP
language used in a domain (3.1.2) and characterized by the use of specific linguistic means of expression
```

**EXAMPLE — a deprecated term.**

```
3.1.9
relative density
DEPRECATED: specific gravity
ratio of the mass in air of a solid particle of a given volume to the mass of an equal volume of water
```

## The definition

The definition is the substance of the entry, and it is where most GovStack terminology fails today. _ISO 10241-1_ 6.4 and _ISO 704_ Clause 6 give the rules.

### Form

A definition SHALL:

- **be a single phrase, not a sentence** (_ISO 10241-1_, 6.4.4). It completes the predicate of an implied sentence whose subject is the entry term and whose verb is an understood "be";
- **start with a lower-case letter** except where the normal written form requires a capital, and **carry no final full stop** (Directives Part 2, D.4.2);
- **carry no leading article** — an indefinite article is implied but not written;
- **have the same grammatical form as the term** (_ISO 10241-1_, 6.4.5 a): a verbal phrase defines a verb, a singular noun phrase defines a singular noun;
- **not begin with a formula such as** "term used to describe", "term denoting", "*term* is …", "*term* means …" (_ISO 10241-1_, 6.4.5 b);
- **not take the form of, or contain, a requirement** (_ISO 10241-1_, 6.4.3; Directives Part 2, D.1.6.2). In GovStack this rule bites hard: a definition SHALL NOT contain `SHALL`, `SHOULD`, `MAY` or their RFC 2119 equivalents. Obligations belong in the requirement sections, where they carry an identifier and a classifier line (`crafting_requirements.md` §4.3).

### Content

A definition SHOULD be an **intensional definition** (_ISO 10241-1_, 6.4.4; _ISO 704_, 6.2 and 6.3.5): a first part naming the **superordinate concept** to which the concept belongs, followed by the **delimiting characteristics** that distinguish it from its **coordinate concepts** — the sibling concepts sitting beside it in the concept system.

This makes the definition **systemic** (_ISO 704_, 6.3.2): a reader can reconstruct the concept system built at step 6 of Section 5 by reading the definitions alone. It is also what keeps definitions short. As _ISO 704_ 6.1 puts it, a definition's purpose

> "is not to provide a means for a complete understanding of a given concept but rather to provide enough understanding so as to avoid confusing the concept in question with other related concepts."

Where the concept is a part of a larger whole rather than a kind of a broader class, a **partitive** definition is used instead: it opens with `part of`, `component of`, `element in` and so on, names the comprehensive concept, and then gives the delimiting characteristics (_ISO 704_, 6.3.5).

A definition SHOULD also be **general enough to be reusable** — general enough to cover the term's use outside this one specification and to be appropriate for adjacent GovStack publications (_ISO 10241-1_, 6.4.2). A definition written so tightly around one Building Block that no neighbouring Working Group can adopt it has failed the test that Section 6 depends on.

### The substitution test

The definition SHALL be able to replace the term in a sentence of the specification, **in both directions**, without loss or change of meaning (_ISO 10241-1_, 6.4.5; _ISO 704_, 6.3.4). This is the mechanical check introduced in Section 5.7, and it is the cheapest quality gate available to a Working Group: any member can run it on any entry in under a minute, and it catches encyclopedic definitions, definitions containing requirements, definitions written as complete sentences, and circularity.

### Deficient definitions

_ISO 704_ 6.5 enumerates the failure modes. A Working Group SHALL check each entry against all of them.

| Deficiency | Rule | Failing form | Corrected form |
|---|---|---|---|
| **Circular (inner)** | The designation, or an element of it, SHALL NOT be repeated to introduce or carry the definition (_ISO 704_, 6.5.2) | *tree height* — "tree height measured from the ground surface to the top of a tree" | "distance between the ground surface and the top of a tree" |
| **Circular (outer)** | Two concepts SHALL NOT be defined by means of each other; the substitution test reveals this immediately (_ISO 704_, 6.5.2) | *virgin forest* — "forest constituted of a natural tree stand" / *natural tree stand* — "stand of trees grown in a virgin forest" | *natural tree stand* — "stand of trees grown without interference by man" |
| **Too broad** | The characteristics SHALL NOT admit objects that do not belong to the concept (_ISO 704_, 6.5.3) | *optomechanical mouse* — "computer mouse that uses a ball to control the pointer" (admits mechanical mice) | add the light sensors as a delimiting characteristic |
| **Too narrow** | The characteristics SHALL NOT exclude objects that do belong (_ISO 704_, 6.5.3) | *optomechanical mouse* — "…composed of a rubber ball … and an LED infrared emitter" (excludes metal balls, non-LED emitters) | drop the incidental characteristics |
| **Negative** | A definition SHALL describe what a concept is, not what it is not (_ISO 704_, 6.5.4) | *deciduous tree* — "tree other than an evergreen tree" | "tree that loses its foliage seasonally" |
| **Encyclopedic** | A definition SHALL NOT accumulate knowledge about the concept beyond its delimiting characteristics (_ISO 704_, 6.4.4) | a paragraph on the history, properties and typical uses of the concept | the intensional definition; the rest becomes a note to entry, or is dropped |
| **Explanatory** | An account of how a concept operates or is applied is not a definition (_ISO 704_, 6.4.5) | "*X* is a piece of hardware which is commonly used for …" | the intensional definition |

A negative definition is permitted in exactly one case: where the concept is the **opposite** of a concept already defined, formed by the absence of an essential characteristic — `conformity` / `nonconformity`, `fulfilment` / `non-fulfilment` (_ISO 704_, 6.5.4).

**EXAMPLE — applying the rules to a GovStack entry.** The Wallet entry for *Container* currently reads: "A Container refers to the technical medium or environment in which Verifiable Credentials (VCs) are securely stored, managed and accessed by the Holder." It fails four rules at once: it is a complete sentence (6.4.4), it opens with "A Container refers to" (6.4.5 b), it carries a leading article and a final full stop (D.4.2), and "securely" is a requirement smuggled into a definition (6.4.3). Rewritten as an intensional definition:

```
3.7
container
technical medium or environment in which verifiable credentials (3.4) are stored, managed
and accessed by the holder (3.2)
```

Superordinate concept: *technical medium or environment*. Delimiting characteristics: *stored, managed and accessed*; *by the holder*; *verifiable credentials*. The security properties move to the requirements, where they can be tested.

### Subject field

A definition given without an indication of its applicability is read as the general meaning of the term. A special meaning in a particular context is signalled by naming the **subject field in angle brackets, immediately before the definition, on the same line** (_ISO 10241-1_, 6.4.2 and A.1.3.4; _ISO 704_, 6.3.3; Directives Part 2, D.1.6.5 and D.4.5).

The subject field is the mechanism for **homographs** — one term, two genuinely different concepts. The rules (_ISO 10241-1_, 6.2.6) are:

1. Where a homograph can be avoided by choosing a different term for one of the concepts, it SHOULD be avoided.
2. Where it cannot, the two concepts SHALL be given **separate terminological entries**, each with its own entry number and its own subject field. They SHALL NOT be crammed into one entry.
3. A note to entry in each SHOULD cross-reference the other.
4. Numbering the term to distinguish the entries — `1 claim`, `2 claim` — is explicitly listed by _ISO 10241-1_ A.2.13 as an **incorrect** form of presentation. So is appending a digit to the term itself.

**EXAMPLE — a genuine GovStack homograph.**

```
3.4
claim
<payments> assertion of an amount owed by one party to another

Note 1 to entry: The term "claim" also represents the concept defined in 3.5.

3.5
claim
<identity> assertion made about a subject

Note 1 to entry: The term "claim" also represents the concept defined in 3.4.
```

Within GovStack, the subject field is normally the domain of the Working Group that owns the concept — `<payments>`, `<identity>`, `<consent>` — and it SHALL be drawn from a single, consistent set across publications, so that the same subject field never appears under two spellings (_ISO 10241-1_, 6.4.2). Only one subject field occurs in any one definition.

### Non-verbal representations, examples and notes to entry

These three data categories carry everything that is true about the concept but is not a delimiting characteristic. They follow the definition, in this order, each starting on a new line preceded by a blank line (_ISO 10241-1_, A.1.3.5 to A.1.3.7).

**Non-verbal representation** (6.5). A figure, table or formula. It normally complements the definition and SHALL NOT replace it. Where the same representation serves several entries, it may be given once and referenced from the others by `SEE:` followed by the location.

**Example** (6.6). Illustrates the concept; preceded by the word `EXAMPLE`. A single example is **not** numbered; where an entry carries several, they are numbered.

**Note to entry** (6.7). Provides additional information that explains the terminological data. It is designated `Note 1 to entry:` and numbered from `1` within each entry; unlike examples, **a single note to entry is still numbered** (Directives Part 2, D.4.8). A note SHOULD make clear which data category it refers to — the term, the definition, the example. Typical uses in GovStack:

- recording why an abbreviated form was chosen as the preferred term (7.4, rule 4);
- recording why a term was deprecated;
- cross-referencing a homograph (7.6);
- carrying non-delimiting characteristics or optional parts commonly associated with the concept (_ISO 704_, 6.4.2);
- pointing the reader at the clause of the specification where the concept is used, since the definition itself may not reference other parts of the document.

**A note to entry is not a continuation of the definition.** A note clarifies: it tells the concept apart from one it could be confused with, advises against a synonym, records a choice of term, or says how an adapted definition differs from its source. It does not supply part of what the definition needs to be understood. Where a definition cannot be read without a sentence that follows it, that sentence is part of the definition: rewrite the definition so that it holds the delimiting characteristic, rather than moving the sentence into a note. Two GovStack examples of notes used well:

```
extension
a named set of one or more functionalities of a GovStack specification that a software
solution may claim in addition to the core

Note 1 to entry: Not to be confused with `extends`, by which one specification inherits another.
```

```
software
set of instructions or commands that tells a computer how to perform a specific task

Note 1 to entry: Avoid stand-alone usage of ambiguous synonyms like: "solution"; "candidate"; "system".
```

**GovStack adaptation — no provisions in notes to entry.** _ISO 10241-1_ A.2.26 permits a note to entry to carry a requirement, a recommendation or a permission. GovStack does not. A provision that appears only in a note to entry has no requirement identifier and no classifier line, so it is invisible to the compliance tooling that reads them (`crafting_requirements.md` §4.3), and it cannot be tested. Notes to entry in GovStack publications SHALL be descriptive; any obligation the note is carrying SHALL be restated as a numbered requirement in the appropriate section, and the note may then cross-reference it.

### Source indication, adoption and modification

Where an entry — or its definition, example or note — has been taken from another document, the source SHALL be indicated (_ISO 10241-1_, 6.8). It goes at the **end of the entry, on a new line, preceded by a blank line, enclosed in square brackets and introduced by `SOURCE:`** (A.1.3.8):

```
[SOURCE: ISO 20252:2006, 2.18]
```

Where the entry has been changed, the source indication is followed by `modified` and an explanation of what was changed (A.1.3.8; _ISO 10241-2_, 3.2.3), using plain verbs — *adding*, *replacing*, *deleting*:

```
[SOURCE: ISO/IEC Guide 2:2004, 5.2, modified — "usually" has been deleted before
"accompanied by their definitions", for consistency with the other entries in this document]
```

Two prior rules govern whether a Working Group should be citing at all:

- **Reference, do not repeat** (_ISO 10241-1_, 6.4.6.1 and 6.9.1). Where a concept is already defined in another GovStack publication, the entry SHALL reference that definition rather than restate it. Where restating is judged necessary for readability, the citation SHALL be **verbatim**.
- **Do not silently redefine** (_ISO 10241-1_, 6.9.2). A definition that deviates from, or contradicts, an existing GovStack definition SHALL NOT be drafted unless the existing one has become partly or wholly outdated, and then only in consultation with the group that owns it. That consultation is the process in Section 6.

### Degrees of correspondence

_ISO 10241-2_ 3.2 classifies the relationship between an adopted entry and the entry it came from. Adapted to GovStack, this classifies the relationship between an entry in a Building Block specification and the Common Terminology entry it adopts.

| Degree | Condition | Consequence for the Working Group |
|---|---|---|
| **Identical** | Same concept, same data categories, same wording, save for the editorial changes listed below | Cite the source plainly. Track revisions of the source entry and take them up promptly (_ISO 10241-2_, 3.3) |
| **Modified** | A technical deviation, or a change to which data categories are present, that is **clearly identified and explained** | Cite the source with `modified — …`. Report the modification to the owning group, so it can be considered for the next revision of the Common Terminology entry (_ISO 10241-2_, 3.3) — this is the upstream path of Section 6 |
| **Not equivalent** | The changes go beyond the above, **or have not been clearly identified** | **This is not an adoption.** The entry SHALL NOT cite the source as though it were one; it may reference it for information only |

Changes that keep an entry **Identical** (adapted from _ISO 10241-2_, 3.2.2 b, dropping the items that concern translation and measurement systems): correcting a misprint; changing the entry numbering; deleting text that does not change the technical content; taking up a corrigendum or amendment to the source entry; adding informative material that neither alters, adds to, nor deletes from the technical content, such as an additional example or note to entry; adding grammatical information; deleting a leading article or a trailing full stop from the definition; deleting "to" from a term that is a verb.

Everything else — a definition that is more restrictive or less restrictive than the source, a different set of data categories, a different normative status assigned to a designation — makes the entry **Modified**, and SHALL be explained.

### Cross-references inside an entry

A term used inside a definition, example or note to entry, and defined elsewhere, SHALL be cited **verbatim in its preferred form**, and SHOULD be marked so the reader can follow it (_ISO 10241-1_, 6.4.7 and A.1.3.9):

- rendered in *italic* on its first occurrence within the entry;
- followed by the entry number in parentheses where the concept is defined **in the same publication** — `verifiable credential (3.4)`;
- followed by the source and, where known, the entry number where the concept is defined **in another publication** — `data bank (ISO 1087-2:2000, 6.7)`.

Cross-referencing is where inconsistencies surface, so _ISO 10241-1_ 6.9.3.2 asks for particular care on three points at this stage: that no homograph has crept in (7.6), that the preferred term is used consistently throughout the specification (7.4, rule 6), and that terms and symbols inside definitions are referenced correctly.

### Checklist for a GovStack terminological entry

| # | Check | Clause |
|---|---|---|
| 1 | The entry has a unique entry number, part of the document's clause numbering | 7.3 |
| 2 | Exactly one preferred term, in bold, on its own line, lower case, base grammatical form, no article | 7.4 |
| 3 | Admitted terms follow; deprecated terms follow those, each prefixed `DEPRECATED:` | 7.4 |
| 4 | No trademark, obsolete, archaic or colloquial term is a preferred term | 7.4 |
| 5 | A subject field in angle brackets is present wherever the term is a homograph, and homographs sit in separate entries | 7.6 |
| 6 | The definition is a single phrase — not a sentence — with no leading article and no final full stop | 7.5.1 |
| 7 | The definition contains no `SHALL`, `SHOULD` or `MAY`, and no requirement in any other form | 7.5.1 |
| 8 | The definition names a superordinate concept and then the delimiting characteristics | 7.5.2 |
| 9 | The definition survives the substitution test in both directions | 7.5.3 |
| 10 | The definition is not circular, too broad, too narrow, negative, encyclopedic or explanatory | 7.5.4 |
| 11 | Everything that is not a delimiting characteristic sits in an example or a note to entry, in that order | 7.7 |
| 12 | No note to entry carries a provision | 7.7 |
| 13 | No footnote appears anywhere in the entry | 7.1 |
| 14 | Every borrowed element carries `[SOURCE: …]`, with `modified — …` where it was changed | 7.8 |
| 15 | The adoption is honestly classified as Identical or Modified; if neither, the source is not cited as an adoption | 7.8.1 |
| 16 | Cross-referenced terms are italicized on first occurrence and carry their entry number | 7.9 |
| 17 | The preferred term is the designation used everywhere else in the specification | 7.4 |

### Machine-readable form

GovStack maintains terminology as data (`terminology.yml`) as well as prose, and the GovStack compiler reads that file in every publication. Every GovStack publication, the Building Block template included, SHALL record its entries in the following shape, from which the presentation of 7.2 is generated:

```yaml
terms:
  - term: container
    abbreviation:
    definition: >-
      technical medium or environment in which verifiable credentials (3.4) are
      stored, managed and accessed by the holder (3.2)
    urn:
    origin: adapted
    source: GovStack Common Terminology 2.1
    notes:
      - >-
        Adapted from the source by deleting "securely", because the security properties
        are stated as requirements rather than as characteristics of the concept.
    related: [verifiable credential, holder]
```

| Field | Data category (7.1) | Required |
|---|---|---|
| `term` | 2, preferred term | Yes |
| `abbreviation` | 2 or 3, the abbreviated form of the term | No |
| `definition` | 7, definition | Yes |
| `urn` | Identifier of the concept across GovStack | Yes, and left empty until the form of term identifiers is defined |
| `origin` | 11, the degree of correspondence (7.8.1): `adopted` (Identical), `adapted` (Modified) or `govstack` (written by GovStack) | No; omitted, it is `govstack` |
| `source` | 11, source indication: the identifier of a GovStack publication, such as `govstack:spec`, or a citation of another document | No; yes if `origin` is `adopted` or `adapted` |
| `notes` | 10, notes to entry, in order. Where `origin` is `adapted`, one note says how the definition was modified | No |
| `related` | Cross-references (7.9) to other terms of the same file | No |

The entry number (1), admitted and deprecated terms (3, 4), the subject field (6), non-verbal representations (8) and examples (9) have no field yet. Until they do, an entry that needs them carries them in prose in the publication, and the entry number follows the position of the entry in the file.

Earlier GovStack publications wrote each entry as `entry:` with `designation`, `description`, `designated_at` and `urn`. Those fields become `term`, `definition`, `source` and `urn`.

Keeping the entries as data is what makes the checks in 7.10 enforceable mechanically rather than by review: the absence of a final full stop, the absence of RFC 2119 keywords in a definition, and the presence of a `source` and a note wherever `origin` is `adapted`, are all decidable from this structure.
