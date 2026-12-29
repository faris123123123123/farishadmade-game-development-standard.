# Compliance Levels and Assessment

**Document ID:** FGDS-DOC-005  
**Status:** Draft baseline  
**Version:** 0.1.0

## 1. Purpose

Compliance levels describe the depth of practices a project chooses to apply. They are not a ranking of artistic merit, team worth, or game quality.

## 2. Levels

### Essential
A proportionate baseline for small projects, prototypes, and learning projects. Focuses on core functionality, clear scope, basic validation, responsible asset use, and avoidance of critical defects.

### Professional
Adds repeatable production workflows, documented requirements, structured testing, maintainable architecture, platform-aware optimization, accessibility review, and evidence-based release decisions.

### Advanced
Adds deeper automation, specialized profiling, sophisticated simulation or rendering techniques where appropriate, extensive compatibility coverage, formal risk analysis, and advanced operational practices.

## 3. Applicability

Not every domain applies to every game. For example, networking requirements may be not applicable to a fully offline single-player game. The project must record the rationale.

## 4. Assessment outcomes

- **PASS:** All applicable mandatory requirements in the assessed scope are met and supported by evidence.
- **CONDITIONAL PASS:** No release-blocking mandatory failure remains, but explicitly accepted non-critical actions are outstanding with owners and due dates.
- **NEEDS REVISION:** Important requirements are not yet met; reassessment is required.
- **FAIL:** A critical or mandatory requirement is not met, or evidence is insufficient to support a pass.

## 5. Severity

Projects should classify findings using a documented scheme. Suggested categories:
- **Critical:** blocks release or creates unacceptable safety, security, data-loss, or core-playability risk.
- **High:** materially damages core functionality or intended experience.
- **Medium:** noticeable defect with a viable workaround.
- **Low:** minor issue or polish opportunity.

Severity must be assigned using context and impact, not solely by the person who introduced the defect.

## 6. Evidence

Evidence may include:
- Automated test reports.
- Reproduction steps and test recordings.
- Build and CI logs.
- Profiling captures.
- Device and platform test matrices.
- Accessibility review notes.
- Asset provenance and license records.
- Human playtest findings.

A checklist marked complete without evidence is not sufficient for a formal assessment.

## 7. No implied certification

An FGDS self-assessment is a project-reported result. It is not independent certification, platform approval, legal compliance, or a guarantee of defect-free software.
