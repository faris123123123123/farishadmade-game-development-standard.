# FGDS Philosophy and Principles

**Document ID:** FGDS-DOC-002  
**Status:** Draft baseline  
**Version:** 0.1.0

## Mission

Help game creators produce experiences that are coherent, responsive, accessible, reliable, maintainable, and appropriate to their creative intent.

## Principles

### 1. Intentional design
Every major visual, audio, interaction, and technical choice should serve a documented creative or functional purpose.

### 2. Quality is contextual
Realism is not the universal goal. A pixel-art game can be high quality when its motion, readability, feedback, and technical execution are coherent with its style.

### 3. Player experience matters
Technical correctness is necessary but not sufficient. Evaluate clarity, responsiveness, comfort, feedback, and usability with representative playtesting.

### 4. Evidence over assertion
Do not claim a requirement passed without evidence. Evidence may include automated test output, profiling captures, build logs, structured review notes, or reproducible test cases.

### 5. Performance is a design constraint
Set targets based on target devices, frame pacing, memory budgets, loading expectations, thermal behavior, and the game's intended experience. Avoid universal numeric targets without a platform and context.

### 6. Accessibility is built in
Consider readable text, control alternatives, sensory settings, color use, subtitles, difficulty options, and motion comfort from early design.

### 7. Security and privacy are proportionate to risk
Assess data collection, accounts, networking, purchases, user-generated content, and third-party services. Collect only what is needed and protect it appropriately.

### 8. Build for change
Use clear architecture, version control, reviewable changes, documentation, and automated checks appropriate to project scale.

### 9. Respect creative diversity
FGDS defines quality practices, not a mandatory art direction, genre, camera, control scheme, or engine.

### 10. Improve openly
Record defects in the standard, accept reasoned community proposals, publish changes, and preserve a clear history.

## Decision hierarchy

When requirements conflict, resolve them in this order:
1. Applicable law, safety, privacy, and platform obligations.
2. Player safety and accessibility needs.
3. Project-specific product requirements.
4. FGDS requirements applicable to the project.
5. Team conventions and preferences.

Document the resolution and its rationale.
