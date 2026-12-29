# FGDS Evaluation Framework

**Document ID:** FGDS-ASSESS-001  
**Status:** Draft baseline  
**Version:** 0.1.0

## 1. Purpose

Provide a repeatable method to assess a project against applicable FGDS requirements.

## 2. Assessment scope

Before assessment, record:
- Project name and build/version.
- Target platforms and hardware classes.
- Game type and visual style.
- Domains and requirement IDs in scope.
- Requirements marked not applicable and rationale.
- Assessor(s), date, and evidence location.

## 3. Assessment methods

Use the method suited to the requirement:
- Inspection of source, configuration, assets, or documentation.
- Automated test.
- Manual functional test.
- Profiling or measurement.
- Visual and audio review.
- Accessibility review.
- Playtest or user research.
- Security review where risk warrants it.

## 4. Findings

Each finding should include:
- Requirement ID.
- Result.
- Severity.
- Reproduction steps or rationale.
- Evidence.
- Owner.
- Corrective action.
- Due date or accepted disposition.

## 5. Outcomes

Use PASS, CONDITIONAL PASS, NEEDS REVISION, or FAIL as defined in `docs/compliance-levels.md`.

## 6. Limitations

An assessment is limited to the stated build, scope, devices, test coverage, and evidence. It must not imply universal compatibility or independent certification.
