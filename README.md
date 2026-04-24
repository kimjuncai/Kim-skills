# Kim-skills

Agent skills, Codex skills, and Figma-oriented workflows.

## Audit + Fix Design System Combo

This repository currently packages two related Codex skills for Figma design-system review work:

- `audit-design-system`
- `fix-design-system-finding`

At the moment, the fix workflow is guided by Bee design system guidance. That means the combo can be described as generally useful for design-system audit and repair, but the current fix behavior is evaluated against Bee as the default source of truth.

Together they support a simple workflow:

1. inspect a Figma screen or component against design-system expectations
2. report clear findings with evidence and priority
3. apply targeted fixes for the approved findings
4. re-check the result when needed

## What These Skills Target

This combo is meant for teams working with:

- Figma screens that should follow an existing design system
- shared libraries, tokens, and component usage rules
- audit-and-repair workflows between design and engineering

It is especially useful when a prompt starts from a Figma URL and the goal is not just to "review the design" but to make the review actionable and repairable.

## Included Skills

### `audit-design-system`

Use this skill to inspect a Figma screen, flow, or component and identify design-system issues such as:

- detached or local-only components where library instances are expected
- token drift in color, spacing, radius, or typography
- inconsistent layout structure
- missing states, accessibility concerns, or hierarchy issues

Primary output:

- a structured list of findings
- severity, impact, and evidence
- a recommended fix path

### `fix-design-system-finding`

Use this skill after the audit step to resolve selected findings in the Figma file or to produce a fix plan for implementation.

Current default scope:

- uses Bee design system guidance during the fix step
- evaluates fixes against Bee patterns, constraints, and expected structure
- should be treated as Bee-guided unless a different guidance layer is explicitly substituted

Primary output:

- fixes grouped by finding
- updated structure aligned to design-system usage
- notes about tradeoffs, blockers, or anything still needing manual review

## Recommended Combo Prompt

Use Audit Design System [audit-design-system] and Fix Design System Finding on this Figma link: `<FIGMA_URL>`. Audit the target against the intended design system, report the highest-signal findings, then fix the approved findings without expanding into unrelated redesign work.

You can also split the flow into two passes:

1. `Audit this Figma link with [audit-design-system]: <FIGMA_URL>`
2. `Fix the approved findings with [fix-design-system-finding]: <FIGMA_URL>`

## How To Use

### Input

Provide:

- a Figma link
- the target screen, frame, or node if relevant
- any known design-system source of truth
- optional focus areas such as spacing, typography, component usage, accessibility, or mobile layout

### Output Expectations

For audits:

- concise summary
- prioritized findings
- evidence tied to specific nodes or patterns
- recommended next steps

For fixes:

- what was changed
- which findings were addressed
- what remains open

## Fix Constraints

The fix step is intentionally narrow. By default it should not expand into unrelated redesign or system-authoring work.

Out of scope unless explicitly requested:

- creating brand-new design-system components or component sets
- redefining the source library architecture
- inventing new tokens, naming schemes, or governance rules
- broad visual redesign of the screen
- product requirement changes unrelated to the findings
- rewriting healthy sections just for stylistic consistency

In addition, the current fix scope is not meant to define or invent a new system standard beyond Bee guidance. If a finding requires changing Bee itself, that should be handled as design-system authoring work, not as a normal fix pass.

## Repository Layout

```text
README.md
skills/
  audit-design-system/
    SKILL.md
  fix-design-system-finding/
    SKILL.md
docs/
  combo-overview.md
  figma-workflow.md
```

## Notes

- These skills are strongest when used with Figma-aware tooling.
- Audit and fix should stay scoped to real design-system issues, not personal style preferences.
- The combo works best when the target library, tokens, and intended component set are known.
- `fix-design-system-finding` currently uses Bee guidance as its default repair standard.
