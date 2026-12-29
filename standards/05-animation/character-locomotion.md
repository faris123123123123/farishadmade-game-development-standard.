# Character Locomotion

**Standard ID:** FGDS-ANIM-002  
**Version:** 0.1.0  
**Status:** Draft — not yet approved

## 1. Purpose

Provide a reviewable framework for character locomotion such as idle, walk, run, sprint, start, stop, turn, jump, fall, and land.

## 2. Scope

Applies to player-controlled and AI-controlled characters. Exact locomotion states depend on genre and control model.

## 3. Requirements

- **FGDS-ANIM-002-R01 — MUST:** The project MUST define the locomotion states used by each relevant character.
- **FGDS-ANIM-002-R02 — MUST:** State transitions MUST have defined conditions and MUST NOT leave the character in an unintended or unrecoverable state.
- **FGDS-ANIM-002-R03 — MUST:** The relationship between visual movement and actual gameplay movement MUST be defined, including whether root motion or code-driven movement is authoritative.
- **FGDS-ANIM-002-R04 — MUST:** Locomotion MUST be tested at minimum, typical, and maximum supported movement speeds where those speeds exist.
- **FGDS-ANIM-002-R05 — SHOULD:** Start, stop, and turning animations SHOULD communicate acceleration and deceleration appropriate to the game's style.
- **FGDS-ANIM-002-R06 — SHOULD:** Foot sliding SHOULD be minimized when grounded locomotion is intended to show planted foot contact.
- **FGDS-ANIM-002-R07 — SHOULD:** Jump, fall, and landing transitions SHOULD respond to actual movement state rather than animation timing alone.
- **FGDS-ANIM-002-R08 — MAY:** Locomotion MAY use blend spaces, motion matching, procedural adjustment, or other techniques where justified.

## 4. Implementation guidance

Define a locomotion state model. A simple example:

`Idle -> Start -> Walk/Run -> Stop -> Idle`

Additional branches may include `Turn`, `Jump`, `Fall`, `Land`, `Crouch`, `Climb`, or `Swim`.

Avoid assuming a single universal state machine. Use the simplest architecture that can represent the project's movement requirements reliably.

## 5. Validation checklist

- [ ] All intended locomotion states are documented.
- [ ] Transitions are tested in both expected and unexpected input sequences.
- [ ] Movement and animation do not visibly contradict each other.
- [ ] Ground contact is reviewed at representative speeds.
- [ ] Turning and stopping are reviewed from gameplay camera angles.
- [ ] Airborne and landing states respond to gameplay physics.
- [ ] Low frame rate and variable frame time are considered.
- [ ] Controller, keyboard, and touch inputs are tested where supported.

## 6. Changelog

- 0.1.0 — Initial draft.
