# Animation Principles

**Standard ID:** FGDS-ANIM-001  
**Version:** 0.1.0  
**Status:** Draft — not yet approved  
**Domain:** FGDS-05 Animation

## 1. Purpose

This document establishes foundational principles for planning, creating, integrating, and reviewing animation in interactive games.

## 2. Scope

Applies to 2D, 2.5D, and 3D animation, including character, creature, object, UI, and environmental animation. Techniques must be selected according to the game's visual style and interaction requirements.

## 3. Core principles

### 3.1 Clarity and intent
An animation should communicate a recognizable action, state, or response. Important gameplay information must remain readable.

### 3.2 Timing and spacing
Timing describes duration; spacing describes how movement is distributed over time. Both should support the action's intent, weight, style, and responsiveness.

### 3.3 Anticipation
Preparatory movement may communicate an upcoming action. It should not introduce unnecessary input delay or make controls feel unresponsive.

### 3.4 Follow-through and overlapping action
Parts of a character or object may continue moving after the main action. Secondary motion should remain coherent with the primary movement and should not obscure gameplay.

### 3.5 Arcs and path quality
Where appropriate to the style and mechanics, body parts and objects should follow deliberate, readable paths rather than unintended mechanical motion.

### 3.6 Weight, force, and momentum
Movement should communicate an appropriate sense of mass and force. Stylized exaggeration is valid when it is consistent with the game's design.

### 3.7 Pose and silhouette
Key poses should be readable at the camera distance and display size used in gameplay.

### 3.8 Ease and acceleration
Acceleration and deceleration should support the action. Linear motion is valid when intentionally required, such as mechanical movement or specific gameplay cues.

### 3.9 Secondary action
Supporting motion may enrich the primary action but should not compete with critical gameplay communication.

### 3.10 Appeal and style consistency
Animation should fit the character, world, tone, and art direction. Appeal does not mean every game must use realistic anatomy or movement.

## 4. Interactive animation considerations

Game animation differs from linear film animation because it must respond to player input and changing game state. Systems should consider:
- Interruptibility and cancel windows.
- Input buffering where appropriate.
- State transitions and transition priorities.
- Root motion versus in-place movement.
- Network authority and replication where applicable.
- Animation update rate and frame pacing.
- Camera framing and readability.
- Gameplay-critical timing and hit windows.

## 5. Requirements

- **FGDS-ANIM-001-R01 — MUST:** The project MUST define the intended animation style and its relationship to the game's art direction.
- **FGDS-ANIM-001-R02 — MUST:** Gameplay-critical animations MUST have documented triggers, expected states, and interruption rules.
- **FGDS-ANIM-001-R03 — MUST:** Teams MUST validate animation readability at representative gameplay camera distances and target display sizes.
- **FGDS-ANIM-001-R04 — MUST:** Animation defects that cause unintended gameplay outcomes, such as incorrect hit timing or broken state transitions, MUST be treated as functional defects.
- **FGDS-ANIM-001-R05 — SHOULD:** Key actions SHOULD use deliberate poses and timing that communicate preparation, action, and recovery when appropriate.
- **FGDS-ANIM-001-R06 — SHOULD:** Secondary motion SHOULD reinforce rather than obscure the primary action.
- **FGDS-ANIM-001-R07 — MAY:** Teams MAY use exaggerated timing, squash and stretch, or stylized physics when consistent with the intended style.

## 6. Implementation guidance

A practical review sequence:
1. Confirm the action's gameplay purpose.
2. Identify start, anticipation, action, impact, follow-through, and recovery phases where relevant.
3. Review key poses and silhouette.
4. Review timing and spacing.
5. Test transitions and interruption behavior.
6. Test at gameplay speed, not only in an animation editor.
7. Check the animation under representative camera, resolution, and performance conditions.
8. Record defects and evidence.

## 7. Validation

Use a combination of:
- State and transition tests.
- Timing checks for gameplay-critical events.
- Visual review at representative camera distances.
- Input responsiveness tests.
- Regression tests after animation or controller changes.
- Playtests with representative users where game feel is important.

## 8. Common failure modes

- Animation looks good in isolation but fails at gameplay camera distance.
- Anticipation makes controls feel sluggish.
- Root motion and controller movement fight each other.
- Secondary motion creates visual noise.
- Hit effects and animation timing disagree.
- Transitions pop, snap, or enter invalid states.
- Animation evaluation causes avoidable performance costs.

## 9. References

The classic 12 animation principles are useful historical and educational foundations. They should be adapted thoughtfully for interactive systems rather than copied as rigid rules. Engine manuals should be cited in engine-specific implementation documents.

## 10. Changelog

- 0.1.0 — Initial draft.
