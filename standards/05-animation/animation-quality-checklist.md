# Animation Quality Checklist

**Standard ID:** FGDS-ANIM-003  
**Version:** 0.1.0  
**Status:** Draft — assessment aid

Use this checklist during animation reviews. A checked item should be supported by a note, test, or observation when used in a formal assessment.

## Intent and style
- [ ] Animation matches the approved art direction.
- [ ] The action and character state are understandable.
- [ ] Silhouette remains readable at gameplay scale.
- [ ] Exaggeration or realism is consistent with the project style.

## Motion quality
- [ ] Timing and spacing support the intended action.
- [ ] Movement communicates appropriate weight and momentum.
- [ ] Poses and movement paths are deliberate.
- [ ] Secondary motion supports rather than distracts.
- [ ] Contact, impact, and recovery are coherent where applicable.

## Interactive behavior
- [ ] Inputs trigger the expected animation or state.
- [ ] Interruptions and cancels behave as designed.
- [ ] Animation does not create unintended gameplay advantage or disadvantage.
- [ ] Animation and gameplay events are synchronized.
- [ ] State transitions do not pop, snap, or become stuck.

## Technical quality
- [ ] Root motion or code-driven movement authority is clear.
- [ ] Rig and deformation defects are checked.
- [ ] Retargeted animation is reviewed on the target skeleton.
- [ ] Performance is profiled on representative hardware.
- [ ] Regression tests are run after relevant changes.

## Evidence record

Record:
- Build/version tested.
- Character and animation states tested.
- Device/platform and frame rate conditions.
- Reviewer and date.
- Defects found and severity.
- Evidence links or filenames.
- Final outcome and accepted limitations.

## Important

This checklist does not create an automatic numeric pass score. Critical functional defects must be resolved or explicitly handled under the project's release policy.
