# Changelog

All notable changes to _Crafting GovStack Terminologies_ are recorded in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Version numbers are the ones in `metadata.yml`.

This changelog was reconstructed on 2026-12-07 from the repository's single commit and the uncommitted work on branch `chore/terminology-format`. Changes made before the first commit are not recorded.

## [Unreleased] — 1.0-draft.1

### Added

- `.github/CODEOWNERS`: changes to `metadata.yml` add, change or release a version of the publication, so they need the approval of `@GovStackWorkingGroup/editorial-committee`.
- `status` front matter (`content`, `form`) on two chapters, to track drafting progress: _What goes and doesn't in a terminology section_ (content complete, form incomplete) and _Structure of a Term entry_ (content reducing, form not started).
- _Structure of a Term entry_, Non-verbal representations, examples and notes to entry: a note to entry is not a continuation of the definition. A sentence the definition cannot be read without belongs in the definition. Two GovStack examples of well-used notes (`extension`, `software`).
- _Structure of a Term entry_, Machine-readable form: a table mapping each `terminology.yml` field to its ISO 10241-1 data category and saying whether it is required.
- _Structure of a Term entry_, Machine-readable form: the data categories that have no field yet (entry number, admitted and deprecated terms, subject field, non-verbal representations, examples) and how to carry them until they do.
- _Structure of a Term entry_, Machine-readable form: a migration note from the earlier `entry:` shape (`designation`, `description`, `designated_at`, `urn`) to `term`, `definition`, `source` and `urn`.
- `metadata.yml`: empty `release_date` and `short_description` fields on the version entry.

### Changed

- _Structure of a Term entry_, Machine-readable form: the `terminology.yml` shape is now a requirement (SHALL) for every GovStack publication, the Building Block template included, instead of a recommendation (SHOULD) to Working Groups. The GovStack compiler reads the file in every publication.
- _Structure of a Term entry_, Machine-readable form: new entry schema under a top-level `terms:` list, with the fields `term`, `abbreviation`, `definition`, `urn`, `origin` (`adopted`, `adapted` or `govstack`), `source`, `notes` and `related`. It replaces the fields `id`, `preferred`, `admitted`, `deprecated`, `subject_field`, `examples` and `source.correspondence`/`source.modification`. An adapted entry now states its modification in a note instead of a `modification` field.
- _Structure of a Term entry_, Machine-readable form: the mechanical checks now look for a `source` and a note wherever `origin` is `adapted`, instead of a `modification` wherever `correspondence` is `modified`. The check for a subject field on homographs was dropped, as the schema no longer has that field.
- `metadata.yml` aligned with the current publication metadata format: `description` renamed to `abstract`, `publication_id: govstack:core:terminologies` replaced by `urn: govstack:terminology`, `working_group` renamed to `owner_group`.
- `metadata.yml`: version `1.0-draft` renamed to `1.0-draft.1`.

### Removed

- `metadata.yml`: `url_suffix`. The compiler derives the version URL from `url` and `version`, and warns about the key (`metadata_parser#req-18`).

### Fixed

- `toc.yml` now lists the files that exist: `process_for_crafting_terminologies.md`, `structure_of_a_term_entry.md`, `disambiguation_and_ordering_techniques.md` and `requirements.yml`.
- "Disimbiguation" corrected to "disambiguation" in the chapter title, its file name (now `chapters/disambiguation_and_ordering_techniques.md`) and _Scope_.
- "stardadization" corrected to "standardization" in _Overview_.

## [1.0-draft] — 2026-09-09

First commit (`936e199`). Initial draft of the specification.

### Added

- Publication scaffolding: `metadata.yml` (version `1.0-draft`, owned by the Technical Committee), `authors.yml`, `toc.yml`, and empty `ADR/` and `assets/` folders.
- Introduction: _Overview_, _Scope_, _Informative References_ (ISO 704, 860, 10241-1, 10241-2, 1087, ISO/IEC 2382, ISO/IEC/IEEE 24765, ISO 29383 and ISO/IEC Directives Part 2, 6th and 9th editions) and a placeholder _Terminology_ section.
- Chapter _What goes and doesn't in a terminology section_, adapted from ISO/IEC Directives Part 2 (6th ed.), Annexes D.1.4 and D.1.5.
- Chapter _Process on crafting the Terminology section_: seven steps from defining the target group to selecting the entries to publish.
- Chapter _Structure of a Term entry_: data categories, the template, entry numbers, terms and their normative status, definitions (form, content, the substitution test, deficient definitions), subject field, notes to entry, source indication and degrees of correspondence, cross-references, a checklist and the machine-readable form.
- Chapter _Disambiguation and ordering techniques_: selecting terms and candidates for the Common Terminology.
- Stubs with headings only: chapter _Governance of Terminologies_.
- Empty placeholders: `chapters/requirements.yml`, `resources/skills.md`, `resources/template.md`, `resources/template.yml`.

[Unreleased]: https://github.com/GovStackWorkingGroup/terminologies/compare/936e199...HEAD
[1.0-draft]: https://github.com/GovStackWorkingGroup/terminologies/commit/936e199
