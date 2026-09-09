---
title: Process on crafting the Terminology section
---
<!-- This section will be condensed as some of this will go into the "Crafting GovStack Specifications" and sections will become part of the general specification template -->
Terminology work should be the starting point for a Working Group defining a specification, because it prompts teams to define the target audience and delimit the scope of the document, as well as identifying canonical sources for the specification to be based-off on.

Good guidance on the activities recommended to define a terminology is given on _ISO 10241-1:2011, Terminological entries in standards — Part 1: General requirements and examples of presentation_, clause __4 Preparation of terminological entries__ — specifically __4.3 Organization of preparatory work__, __4.4 Implementation phase__ and __4.5 Selection of concepts__. We have abstracted them into seven steps to be included within the larger process of specification writing.

The main takeaway of this procedure is that **Working Groups don't need to start by deciding term by term what belongs in the Terminology section**. Rather it gives a list of activities that will conduce them to set the ground work for setting the scope for the specification, while at the same time identifying the important sections that the Terminology section will cover.

The list of condensed steps for is as follows:

| Step | Activity | ISO 10241-1 clause | Deliverable |
|---|---|---|---|
| 1 | Define the target group | 4.3.2 | Statement of intended readers |
| 2 | Delimit the domain and its subdivisions | 4.3.3 | Domain delimitation with subdivisions |
| 3 | Identify and evaluate sources | 4.3.5, 4.3.6 | Ranked, evaluated source list |
| 4 | Collect candidate concepts | 4.4.2 | Raw candidate collection |
| 5 | Establish the term-candidate list | 4.4.4 | Candidate list, classified by origin |
| 6 | Structure the concept system | 4.4.5 | Concept fields and concept system |
| 7 | Select the entries to publish | 4.5, 4.1.1 | The specification's Terminology section |

### 5.1 Define the target group

ISO 10241-1 clause 4.3.2 requires that the target group of the document be clearly defined, because it governs, among other things, *the delimitation of the domain to be studied*, *the number of concepts to be included*, *the formulation of definitions*, *the number of synonymous terms and their normative status*, and *the number and type of examples*.

Working Groups SHALL state who the specification is written for before collecting terms. For most GovStack publications the target group is a combination of: government implementers and system integrators adopting the Building Block; procurement officers citing requirements in tender documents; solution vendors seeking compliance; and adjacent Working Groups consuming the Building Block's interfaces. 

As a general rule, tecnical documents such as Building Block Specifications are directed at implementators and practitioners, while procurement guidance or digital strategy documents PAERA are directed at decision-makers.

Annex A: Preparatory work contains a starter list of target audiences that can help the Working Group define them. 

### 5.2 Delimit the domain and its subdivisions

Clause 4.3.3.1 states that a careful delimitation of the domain SHALL be the starting point of the work, because it enables the collection and evaluation of documentation, the breakdown of the domain into subdivisions, the distribution of work across contributors, the structuring of concepts, and the coordination of activities with groups working in related fields.

Clause 4.3.3.2 gives the procedure. Adapted for GovStack, the scope of the domain SHALL be ascertained by consulting:

1. The scope of the Working Group and of the publication itself. For a Building Block, it should describe the System Under Test (SUT).
2. The GovStack Architecture, which fixes the boundary between what a Building Block defines and what the surrounding architecture already defines.
3. Existing GovStack publications in adjacent domains, to identify where this document's domain touches theirs.
4. General and special subject classifications used in the domain.
5. Domain literature: international standards, national legal instruments, reference architectures, and academic or practitioner sources.
6. Existing terminological collections (see step 3).

The subdivisions of the domain SHALL then be selected in light of the purpose of the publication and the needs of the target group identified in step 1. For a Building Block specification, the Key Functionalities are the natural subdivisions: each one delimits a portion of the domain whose concepts must be nameable.

The output of this step is a written scope showing the subdivisions covered. This section is meant to be the reference for whenever the Working Group from asks whether a concept or function is in scope, and saves from scope discussions down the line.


### 5.3 Identify and evaluate sources

Clause 4.3.5.2 lists the source types to be considered and states that **authoritative sources shall be given preference**. Clause 4.3.6 requires that all sources be evaluated, taking into account whether the source is out of date, whether its author is a recognized authority in the domain, and whether it reflects a specific school of thought not widely accepted as the state of the art.

Working Groups SHALL consult sources in the following order of precedence, and SHALL adopt an existing definition in preference to writing a new one wherever a suitable one exists:

1. **GovStack Common Terminology**: definitions already shared across GovStack publications (see Section 6).
2. **Other GovStack publications**: the GovStack Architecture and published Building Block specifications.
3. **GovStack foundational vocabularies**: ISO/IEC 2382:2015, *Information technology — Vocabulary*, and ISO/IEC/IEEE 24765:2017, *Systems and software engineering — Vocabulary* (SEVOCAB).
4. **Other international standards and specifications**: ISO, IEC, ITU-T, IETF, W3C, OASIS and comparable bodies.
5. **Legal and regulatory instruments**: relevant to the domain. Note that ISO 10241-1 warns that definitions in laws and regulations are sometimes broader or narrower than the use of the concept in domain communication (4.3.5.2 a), NOTE).
6. **Domain literature**: textbooks, reference architectures, and peer-reviewed work.
7. **Working Group expert judgment**: used to write a new definition only where steps 1 to 6 yield none.

Per clause 4.3.6.2, a list of all sources SHALL be compiled, including the bibliographic data needed to retrieve them. This list is retained with the specification: it is what allows a later Working Group, or a reader disputing a definition, to see what the definition was based on.

Find on Annex A §3.2 an example for how to collect references

### 5.4 Step 4: Collect candidate concepts

Clause 4.4.2 is explicit that collection is deliberately over-inclusive:

> "Initially, any term or concept description that seems relevant to the domain or subject shall be included even though it may later be determined that it belongs to a different domain or subject."

Working Groups SHOULD therefore collect first and filter later. Narrowing at collection time is the most common way a Terminology section ends up with silent gaps, because a concept that is never written down cannot be found missing in step 6.

Clause 4.4.2 also requires that **all information provided by a source be recorded at the time the source is consulted** — the definition, the term and any synonyms, antonyms, and the context in which the term was used — not just the definition sentence. Recording the context is what later makes it possible to detect that two sources are using one term for two different concepts.

Where a source describes a concept for which the domain has no established term, the concept SHALL still be recorded, with the absence of a term noted explicitly; a term is then formed in step 6 or 7 following the term-formation principles of ISO 704.

**EXAMPLE — Trust Framework Reference Architecture.** The working notes for the Trust Framework Reference Architecture collect roles and artefacts across seven areas of concern, including *Wallet Solution*, *Wallet Unit* and *Wallet Instance*. Some of these will turn out to belong to the Wallet Building Block's domain rather than to the Reference Architecture's, and will be dropped or referenced rather than defined when step 7 is reached. Collecting them now is correct: clause 4.4.2 anticipates exactly this, and a concept that was never written down cannot be reassigned to the right document later — it simply goes missing.

**EXAMPLE — a concept with no settled term.** The same working notes record an open decision about whether to keep eIDAS 2 role names or move to regime-neutral ones. Several of those roles — the issuer of person identification data, the issuer of a public-body attestation — have an accepted designation only inside the European regime (*PID Provider*, *PuB-EAA Provider*) and no established regime-neutral term. This is the situation clause 4.4.2 describes: the concept SHALL be recorded with its absence of a term noted, and a term formed later following ISO 704, rather than the concept being dropped because nobody could name it yet.

### 5.5 Step 5: Establish the term-candidate list

Clause 4.4.4.1 groups candidates into three kinds. Working Groups SHALL classify each collected candidate as one of:

- **(a) Specific to this document's domain** — the concept belongs to this Building Block or publication and to no other. These are the core of the Terminology section.
- **(b) Common to several domains** — the concept is needed by more than one GovStack publication. These are the candidates for Common Terminology and SHALL be handled under Section 6, not defined unilaterally.
- **(c) Borrowed** — the concept is taken from another domain, another standards body, or another language, and is used here largely unchanged.

Clause 4.4.4.2 constrains the last two categories: a published document should include **only a limited number** of borrowed terms and of concepts taken from another domain. A Terminology section that is mostly category (c) is a signal that the domain delimitation in step 2 was drawn too wide, or that the terms should be incorporated by reference to their source vocabulary instead of being restated.

**EXAMPLE — Wallet Building Block, version 1.0.0.** Its 36 published entries classify as follows.

- **(a) Specific to the Wallet domain** — *Digital Credential Wallet*, *Content List*, *Holder Binding*, *Porting*, *Low Tech Wallets*. These belong in the specification and nowhere else.
- **(b) Common to several domains** — *Credential*, *Credential Issuer*, *Credential Holder*, *Credential Verifier*, *Selective Disclosure*, *Pseudonymity*, *Unlinkability*, *Repudiation*. These concepts are needed by the Identity, eSignatures and Consent specifications as well, which makes each of them a Common Terminology candidate under Section 6 rather than something the Wallet Working Group settles alone.
- **(c) Borrowed** — 16 of the 36 entries name an external standard, protocol or technology: *BLE*, *NFC*, *QR Code*, *ICAO*, *eIDAS*, *ISO mDL*, *OpenID Connect*, *OpenID4VC*, *OpenID4VCI*, *OpenID4VP*, *SD-JWT VC*, *W3C VC*, *PII*, *Self-Sovereign Identity*, *Verifiable Credentials* and *Verifiable Presentations*.

Category (c) accounting for nearly half of a Terminology section is the signal clause 4.4.4.2 warns about. The remedy is not to delete the concepts but to change how they are carried: a term such as *OpenID4VP* or *ISO mDL* is better incorporated by a dated reference to the specification that owns it than restated in a GovStack document that will not track its revisions.

### 5.6 Step 6: Structure the concept system

This is the step that determines completeness, and it is the one most often skipped.

Per clause 4.4.5.1, once the candidate list exists, related concepts SHALL be arranged into **concept fields**, the relations between the fields established, and the concepts within each field structured into a **concept system** so that each concept is allocated a specific place in the system. Concept systems are established in accordance with ISO 704.

Clause 4.4.5.2 then requires the Working Group to answer two questions once the system is built:

> — Is the position of each concept correct?
>
> — Are any concepts missing?

These two questions are the acceptance test for the Terminology section. A gap in the concept system is a concept the specification relies on but has never named, and it will surface later as an ambiguous requirement.

Building the concept system is also a precondition for the two sections that follow this one:

- Section 7 depends on it, because a definition must state the **superordinate concept** and the characteristics that delimit the concept from its **coordinate concepts**. Neither is knowable without the system.
- Section 8 depends on it, because the preferred arrangement of a Terminology section is systematic order — general concepts before less general ones — with alphabetical order the least preferred (ISO/IEC Directives Part 2:2021, 16.4).

**EXAMPLE — Wallet Building Block, version 1.0.0.** Two clusters in the published Terminology section show what the concept system is for.

The first is *Container*, *Digital Credential Wallet*, *Digital Locker* and *Digital Vault*. All four are defined as some form of secure storage for credentials — a container is "the technical medium or environment in which Verifiable Credentials are securely stored, managed, and accessed by the holder", a digital locker "a secure online repository for storing and managing digital copies of official documents", a digital vault "a secure storage system for safeguarding digital credentials". No definition states the characteristic that delimits it from the other three. Read as a concept system, the question is unavoidable and answerable: is there a superordinate concept of credential storage with these as coordinate concepts distinguished by some characteristic — where the credential is held, who controls it, what it may hold — or are some of them synonyms that clause 4.1.1 a) requires be collapsed into one entry with admitted terms? Either answer is fine. Leaving the question unasked is what produces four entries a reader cannot tell apart.

The second is *Credential*, *Digital Credential* and *Verifiable Credentials (VCs)*, where *Digital Credential* is glossed as "also known as a verifiable credential" while *Verifiable Credentials* holds a separate entry of its own. A concept system makes it explicit whether this is one concept with three designations or three concepts in a generic relation, and Section 8 then depends on that answer to order the entries.

**EXAMPLE — concept fields in the Trust Framework Reference Architecture.** Its working notes already group roles and artefacts into seven areas of concern — governance and accreditation; registration and trust-status publication; identity and attribute provision; wallet provision and assurance; relying-party interaction; signature and seal services; and the PKI and cryptographic trust layer — with the accompanying note that the terminology should be grouped "since they would cover different aspects". Those seven groups are concept fields in the sense of clause 4.4.5.1. What remains is to establish the relations between the fields and to structure the concepts within each one, so that the two acceptance questions can be answered.

### 5.7 Step 7: Select the entries to publish

Only now are the entries to be published selected. Clause 4.5 directs that the principles of clause 4.1.1 a) to c) apply in addition to the rules in Section 4 of this document. Adapted for GovStack, a Working Group SHALL, for each candidate:

1. **Apply the inclusion and exclusion rules of Section 4.**
2. **Enforce one designation, one concept** (4.1.1 a) — a single term SHALL NOT be used for multiple concepts, and multiple terms SHALL NOT be used for a single concept, within one publication. Where the domain genuinely uses one term for two concepts, the entries are differentiated by subject field (see Section 8).
3. **Check for contradiction with other GovStack publications** (4.1.1 b, 4.5 b) — the same concept designated differently, the same concept defined differently, or a very similar concept introduced with a slightly different definition. Any of these SHALL be resolved under Section 6 before publication, not left standing.
4. **Confirm relevance to scope** (4.1.1 c) — only concepts relevant to the domain and scope delimited in step 2 are defined, plus any additional concepts needed to understand those definitions.
5. **Apply the substitution test** (4.1.1 d) — the definition SHALL be able to replace the term in a sentence of the specification without loss of meaning. This is a mechanical check any Working Group member can run, and it catches encyclopedic definitions, definitions containing requirements, and definitions written as complete sentences.

Finally, clause 4.5 gives the rule that governs every candidate classified as (b) in step 5:

> "If a concept is needed in several standards within the same family of standards, it shall be defined in the most general of those standards in order to keep additional specifications in other standards to a minimum."

Within GovStack, the most general publication is the Common Terminology, or failing that the GovStack Architecture. Category (b) candidates SHALL therefore be routed to the process in Section 6 rather than defined in the Building Block specification.

**EXAMPLE — routing a shared concept.** *Credential* is a category (b) candidate: the Wallet, Identity, eSignatures and Consent domains all need it. Clause 4.5 says it belongs in the most general publication, and the GovStack Architecture says the same thing in its own words — "if a Building Block introduces terms that are relevant across multiple Building Blocks or GovStack in general, those terms should be defined in this common terminology document instead". The Wallet Working Group's task at this step is therefore not to write the best definition of *Credential*, but to propose it to Common Terminology under Section 6 and then use what that process settles.

**EXAMPLE — a genuine homograph.** Where two GovStack domains use one term for two different concepts and neither usage is wrong, the entries are kept apart by a subject field rather than by inventing an artificial term:

> **claim** \<payments\>
>
> **claim** \<identity\>

Section 8 covers the notation and the placement of the subject field.

**EXAMPLE — applying the substitution test.** The Wallet entry for *Container* reads "A Container refers to the technical medium or environment in which Verifiable Credentials (VCs) are securely stored…". Substituted into a sentence of the specification, this yields "a Container refers to the technical medium… is presented to the Verifier", which does not parse. The definition is written as a complete sentence about the term instead of as a substitutable phrase naming the superordinate concept. Rewritten to pass the test it becomes "technical medium or environment in which Verifiable Credentials are securely stored, managed and accessed by the holder", which substitutes cleanly. Section 7 covers this form in full.
