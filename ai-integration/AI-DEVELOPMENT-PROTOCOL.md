# FGDS AI-Assisted Development Protocol

**Document ID:** FGDS-AI-001  
**Status:** Draft baseline  
**Version:** 0.1.0

## 1. Purpose

Define safe, reviewable expectations for AI systems assisting with game production. AI tools are assistants; project owners and human reviewers remain responsible for decisions, authorization, and release approval.

## 2. Required workflow

1. **Read:** Inspect relevant FGDS documents and project instructions.
2. **Understand:** Inspect the existing architecture, assets, tests, and constraints before changing files.
3. **Plan:** State the intended changes, affected systems, risks, and validation plan.
4. **Implement:** Make focused, reviewable changes.
5. **Validate:** Run available tests and inspect the result in the target context.
6. **Review:** Check regressions, performance, accessibility, licensing, and visual consistency as applicable.
7. **Report:** Summarize changes, tests actually run, results, limitations, and unresolved issues.

## 3. Rules

- AI MUST NOT claim a test passed unless it was actually run and its result observed.
- AI MUST distinguish assumptions from verified facts.
- AI MUST inspect relevant existing code before replacing or restructuring it.
- AI SHOULD prefer minimal changes over broad rewrites.
- AI MUST preserve project-specific art direction and supplied references.
- AI MUST identify third-party assets and license uncertainty.
- AI MUST NOT expose secrets, credentials, private user data, or sensitive logs.
- AI MUST NOT push commits, publish releases, spend money, change production services, or deploy unless the user/project owner explicitly authorizes that action.
- AI MUST request human review for security-sensitive, privacy-sensitive, destructive, or irreversible changes.
- AI MUST document known limitations and untested areas.

## 4. Visual and animation work

For visual tasks, AI should:
- Identify target camera, resolution, aspect ratios, and platform.
- Review existing visual references and style rules.
- Avoid adding effects solely for spectacle.
- Test transitions and gameplay readability.
- Compare before/after behavior when possible.
- Report if it cannot run the game or inspect the rendered result.

## 5. Definition of done

A task is done only when:
- The requested scope is implemented.
- Relevant tests are run or explicitly marked unavailable.
- Known regressions are addressed or documented.
- Documentation is updated where needed.
- The final report accurately states what changed and what remains.

## 6. Human authority

AI output is not approval. A human project owner or designated reviewer decides whether a change is accepted, merged, released, or deployed.
