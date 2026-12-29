# FARISHADMADE GAME DEVELOPMENT STANDARD (FGDS)

**An open, engine-independent framework for game production.**

- **Project:** FARISHADMADE GAME DEVELOPMENT STANDARD
- **Abbreviation:** FGDS
- **Current development stage:** Architecture baseline
- **Target stable release:** 1.0.0
- **Primary documentation language:** English
- **Additional language:** Indonesian
- **Scope:** 2D, 2.5D, and 3D games across supported platforms

> FGDS defines a structured way to plan, design, produce, validate, optimize, release, and maintain games. It standardizes production expectations and quality evidence—not a single art style, engine, workflow, or technology stack.

## Project status

This repository begins as an architecture and documentation baseline. The repository structure and policies are established here, but individual standards must be researched, reviewed, tested where applicable, and explicitly approved before being described as normative or stable.

**Do not describe the entire FGDS as a completed or certified standard until the release criteria in `docs/release-process.md` are met.**

## What FGDS covers

FGDS is organized into 16 domains:

| ID | Domain |
|---|---|
| FGDS-00 | Foundation & Governance |
| FGDS-01 | Concept & Pre-Production |
| FGDS-02 | Game Design |
| FGDS-03 | Art Direction |
| FGDS-04 | Asset Production |
| FGDS-05 | Animation |
| FGDS-06 | Physics & Simulation |
| FGDS-07 | Lighting & Rendering |
| FGDS-08 | Visual Effects |
| FGDS-09 | Audio Engineering |
| FGDS-10 | Game Engineering |
| FGDS-11 | Input & Interaction |
| FGDS-12 | UI/UX & Accessibility |
| FGDS-13 | Networking & Services |
| FGDS-14 | Performance & Optimization |
| FGDS-15 | QA, Release & Maintenance |

Cross-cutting requirements—security and privacy, localization and internationalization, and platform compatibility—apply across relevant domains.

## Who can use FGDS?

- Students and beginner developers who need a structured learning path.
- Independent developers and small teams.
- Professional developers and studios seeking a reusable checklist framework.
- Technical artists, designers, engineers, QA practitioners, and production teams.
- AI coding agents operating under human direction and project-specific authorization.

## Core principles

1. **Fit-for-purpose quality:** Requirements must match the game's genre, style, platform, audience, and risk.
2. **Engine independence:** Core requirements describe outcomes; engine-specific documents explain possible implementations.
3. **Verifiability:** Requirements should have observable evidence or a defined review method.
4. **Accessibility and inclusion:** Accessibility is considered from concept through release.
5. **Security and privacy by design:** Risks are assessed early, not only after implementation.
6. **Maintainability:** Projects should remain understandable and changeable.
7. **Performance awareness:** Performance targets are defined for the intended hardware and experience.
8. **Transparent limitations:** Known gaps, assumptions, and unverified claims are documented.
9. **Responsible asset use:** Asset ownership, permissions, attribution, and provenance are tracked.
10. **Continuous improvement:** Standards evolve through documented review and versioning.

## How to use this repository

1. Read `docs/introduction.md` and `docs/terminology.md`.
2. Select the domains relevant to your game.
3. Identify applicable requirements and their priority.
4. Define project-specific targets before implementation.
5. Use the implementation guidance appropriate to your engine and platform.
6. Validate requirements and retain evidence.
7. Record exceptions, risks, and known limitations.
8. Revisit requirements when the game or its target platforms change.

FGDS is a framework, not a substitute for professional judgment, platform-holder rules, applicable law, or specialist security, accessibility, legal, and safety review.

## Repository map

- `docs/` — Overview, lifecycle, compliance, and release policies.
- `standards/` — Domain standards and requirements.
- `cross-cutting/` — Requirements that span multiple domains.
- `implementation/` — Engine-specific implementation notes.
- `assessment/` — Evaluation methods, checklists, and test procedures.
- `ai-integration/` — Rules for AI-assisted development.
- `templates/` — Reusable project and review templates.
- `reference-projects/` — Demonstration projects that apply FGDS.
- `assets/` — Original diagrams and supporting material.

## Contributing

Read `CONTRIBUTING.md` before opening an issue or pull request. Proposed requirements must include rationale, scope, validation approach, and references where relevant.

## Licensing

Unless a file states otherwise:
- Original documentation is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
- Original source code and software tools are licensed under the **MIT License**.
- Third-party assets and references retain their own licenses and terms.

See `LICENSES/` and `docs/licensing.md`. The FARISHADMADE name and logo are not granted for unrestricted trademark use by these licenses.

## Disclaimer

FGDS is an independently maintained community-oriented framework. It is not an official standard issued by ISO, IEEE, W3C, a game-engine vendor, a platform holder, or a regulatory authority. Referencing an external standard does not imply certification or compliance with it.
# farishadmade-game-development-standard.
