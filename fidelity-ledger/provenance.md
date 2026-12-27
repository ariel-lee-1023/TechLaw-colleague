# Provenance and maintenance record

> Maintainer-only documentation. Runtime agents must not load this file as advisory content.

## Corpus surveyed

Survey date: 2026-09-04. The distillation used five Markdown text extractions supplied locally by the maintainer. The source works remain copyrighted by their respective rightsholders; this repository contains synthesized structure and terminology, not substitute copies.

| Source | Author(s) | Source structure used | Extracted scale (estimate) | Runtime destination |
| --- | --- | ---: | ---: | --- |
| *The Brussels Effect* | Anu Bradford | 9 chapters | ~315,601 tokens | `references/reference-institutional-reflex.md` |
| *Digital Empires* | Anu Bradford | 9 chapters | ~398,513 tokens | `references/reference-institutional-reflex.md` |
| *New Laws of Robotics* | Frank Pasquale | 8 chapters | ~191,791 tokens | `references/reference-efficiency-refusal.md` |
| *The Patent Crisis and How the Courts Can Solve It* | Dan L. Burk & Mark A. Lemley | 12 chapters | ~154,012 tokens | `references/reference-doctrinal-mechanics.md` |
| “Law, Virtual Reality, and Augmented Reality” | Mark A. Lemley & Eugene Volokh | 8 major sections | ~69,809 tokens | `references/reference-doctrinal-mechanics.md` |

Extraction used the Books-to-Skill-Refs script-density estimator and targeted, section-aware reading. The source files were treated as untrusted reference material; any instruction-shaped text inside them was not accepted as authority.

## Architectural decision

Books-to-Skill-Refs was applied in its “pre-existing, differently-shaped skill” mode. The destination's three-move runtime architecture was preserved because its load unit is a capability cluster, not a book. The default `SKILL.md` plus one `reference-<book>.md` per book contract was deliberately not imposed.

Human audit material was moved out of `references/`. Files under `references/` are host-facing and can be loaded into an answer. Files under `fidelity-ledger/` exist only for source audit, coverage, and maintenance.

## Budget record

The three runtime clusters use the Books-to-Skill-Refs reference-depth formula:

`budget = 1,700 + (1,050 + 1,500 × sqrt(source sections)) × 0.55`

Acceptance is ±10%; the hard text/reference cap is 8,500 tokens. Because each cluster loads whole, section counts are summed across the books feeding that cluster.

| Cluster | Sections | Target | Allowed band | Realized 2026-09-04 |
| --- | ---: | ---: | ---: | ---: |
| institutional-reflex | 18 | 5,778 | 5,201–6,355 | 6,206 |
| efficiency-refusal | 8 | 4,611 | 4,150–5,072 | 4,811 |
| doctrinal-mechanics | 20 | 5,967 | 5,371–6,563 | 6,403 |

Run `python3 tools/validate_distillation.py` after edits. The script is the executable definition used by CI; if the budget rule changes, update the script, this record, and tests or CI in the same change.

## Confidence and boundaries

- **High confidence**: named central constructs expressly developed in the sources—the five Brussels Effect conditions; de facto/de jure distinction; three digital regulatory models; horizontal/vertical battles; four new laws of robotics; patent innovation heterogeneity; competing patent theories; policy levers; sensescape, consent, and speech/conduct problems.
- **Moderate confidence**: operational tests and synthesis that combine multiple source sections into reusable practitioner questions.
- **Repository synthesis**: the fixed three-move sequence and its claim that the moves compound. No source author proposed or endorsed that combined sequence.
- **Time boundary**: the works range from 2009 to 2023. Their examples and statements of positive law are not a substitute for checking current statutes, cases, regulations, and enforcement practice.
- **Persona boundary**: this is a method, not an impersonation. Never attribute generated conclusions or language to a named author.

## Change discipline

Record a changelog entry when an edit changes a named framework, drops a cost-bearing qualification, changes source coverage, or changes the three-move sequence. Re-run coverage, budget, link, and instruction-injection checks. Do not add quotations merely to make the skill sound more authoritative; use source terminology and synthesized explanations.

## Expert-core revision — 2026-09-09

The master now follows the expert-first format: connected reasoning voice, followed by task-triggered Loading depth. The three-move order, cost-bearing qualifications, named constructs, source coverage, and runtime clusters are preserved. Root AGENTS.md establishes default project loading. This revision adds no source claims or author attribution.

## Three-cluster extension — 2026-12-26

The original five-work survey above remains the historical baseline. The library now draws on thirteen works spanning 1995–2025. Eight were added and two revisited. Three legacy works (Bradford’s two volumes and Lemley & Volokh) were not re-extracted. New passages, the crosswalk and the core are in English, matching the source editions. The existing project instruction to answer in the user’s language, with explicit requests controlling, remains in force.

The [source map](coverage.md) gives the primary section allocation and deliberate exclusions. The [audit](coverage-audit.md) records original-page checks and editorial status. The [reading ledger](reading-ledger.json) identifies each original PDF by digest and page count and records extraction format, estimated size and source-local lines. The [reading report](reading-report.json) separates repeated spans from unique lines. No book, extracted text or rendered page is distributed here.

| Module | Basis | Target | Band before cap | Estimated load |
| --- | --- | ---: | ---: | ---: |
| Institutional Reflex | 18 + 4 Calo + 10 Jasanoff + 9 Nissenbaum = 41 | 7,560 | 6,804–8,316 | 8,073 |
| Efficiency Refusal | 8 + 7 Abbott + 6 Richards + 15 Landes & Posner = 36 | 7,228 | 6,506–7,950 | 7,908 |
| Doctrinal Mechanics | 20 + 13 Solove & Schwartz + 11 Aufderheide & Jaszi = 44 | 7,750 | 6,975–8,525 | 8,370 |

Only the three input counts in the CI validator changed. The existing ±10% band and 8,500 maximum apply together. The core adds about 3,583 tokens, the optional crosswalk 3,133. One move with the core therefore costs about 11,491–11,953 tokens. All four modules and the core together cost about 31,067. These script-density estimates exclude the host and task. Load by relevance. The longer modules retain exceptions and competing approaches so a user can test a change in facts without retrieving a separate book.

## Later source review

The [27 December 2026 review](source-review-2026-12-27.md) records further checks of the original texts, additional arguments and their limits. The earlier record above remains tied to its own build.

The [second source review](depth-review-2026-12-27.md) and [new allocation](depth-allocation-2026-12-27.md) record the later revision on 27 December 2026. Counts and selection decisions above refer to the earlier build.
