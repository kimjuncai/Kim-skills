---
name: fix-design-system-finding
description: Fix approved design-system findings in a Figma design after an audit. Use when the user provides a Figma link and wants targeted repairs for component usage, tokens, layout structure, states, accessibility, or consistency issues.
---

# Fix Design System Finding

Use this skill after an audit has identified specific design-system issues in a Figma design.

This skill is currently Bee-scoped in practice: its default repair guidance comes from the Bee design system. If another system is intended, that guidance source must be explicitly replaced or overridden.

## Goals

- repair approved findings with minimal unnecessary churn
- move the design closer to the intended system
- preserve the product intent while improving structural correctness

## Inputs

Expected inputs include:

- Figma link
- findings from `audit-design-system`, or an equivalent issue list
- target nodes, frames, or screens when available
- the intended design-system source of truth

If the user does not provide a formal audit list, derive a compact fix list from the visible issues before editing.

If no alternate source of truth is provided, assume Bee guidance is the active standard for evaluating fixes.

## Fix Priorities

Work in this order unless the user asks otherwise:

1. library and component correctness
2. token alignment
3. layout structure and auto layout behavior
4. state coverage and accessibility
5. polish and consistency cleanup

## Fix Workflow

1. Confirm which findings are in scope.
2. Map each finding to the smallest reliable repair.
3. Reuse published components, tokens, and semantic structure where possible.
4. Avoid rebuilding working sections unless the current structure blocks a correct fix.
5. After changes, verify that the repaired design still matches the intended product behavior.

## Fix Patterns

Common repairs include:

- replacing detached elements with library instances
- swapping hardcoded values for design tokens
- rebuilding broken layout using auto layout
- normalizing spacing and type hierarchy
- restoring missing component states
- tightening contrast, labels, or touch-target issues

## Output Format

Return:

- a brief summary of what was fixed
- findings addressed, grouped by screen or pattern
- any unresolved blockers
- any follow-up audit or manual review still recommended

## Guardrails

- do not broaden scope into a redesign unless the user asks
- do not trade design-system compliance for obvious usability regressions
- do not hide uncertainty; call out ambiguous cases
- prefer reversible, explainable fixes
- do not treat normal fix work as permission to redefine Bee components, tokens, or system rules

## Working With Audit Results

When receiving findings from `audit-design-system`, keep the wording aligned so the user can compare:

- finding
- repair taken
- remaining status

This makes the combo easy to review and repeat.
