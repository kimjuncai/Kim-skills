---
name: audit-design-system
description: Audit a Figma screen, flow, or component against an intended design system. Use when the user provides a Figma link and wants structured findings about component usage, tokens, spacing, typography, hierarchy, accessibility, or consistency before implementation or cleanup.
---

# Audit Design System

Use this skill when the task is to inspect a Figma design and report where it diverges from an expected design system.

## Goals

- identify concrete design-system violations
- separate objective findings from subjective taste
- produce an actionable audit, not vague commentary

## Inputs

Gather as much of this as the prompt provides:

- Figma link
- target frame, page, or node
- source design system or library
- focus areas such as layout, typography, spacing, color, components, or accessibility

If some context is missing, continue with reasonable assumptions and clearly label them.

## What To Check

Prioritize the highest-signal issues:

- component usage: detached copies, local wrappers, ad hoc variants, inconsistent states
- tokens: color, type, spacing, radius, shadows, borders, opacity
- layout: broken auto layout, alignment drift, uneven spacing, incorrect sizing behavior
- hierarchy: weak emphasis, poor scanning, inconsistent headings, unclear grouping
- interaction coverage: missing hover, focus, selected, disabled, error, or loading states
- accessibility: contrast risk, small hit areas, ambiguous labels, weak state differentiation
- cross-screen consistency: similar patterns implemented in incompatible ways

## Audit Workflow

1. Resolve the target Figma frame or screen.
2. Inspect the structure and visible output.
3. Compare the design against the intended system or best available evidence.
4. Group issues by pattern rather than listing repetitive noise.
5. Prioritize findings by user impact and repair value.

## Output Format

Return:

- a short summary of the overall state
- findings ordered by severity
- for each finding: what is wrong, why it matters, and how to fix it
- assumptions or missing context at the end

Keep findings concrete. Prefer:

- "Primary button instances are detached and use custom fills"

over:

- "Buttons feel inconsistent"

## Good Findings

Good findings are:

- specific
- observable in the Figma structure or screenshot
- mapped to a design-system concept
- phrased so another person can act on them

Avoid:

- taste-only critique
- repetitive micro-comments with no priority
- implementation detail that is unsupported by the design evidence

## Handoff To Fix Skill

When the next step is repair, hand off:

- prioritized findings
- any node references or screen references
- the preferred design-system source of truth
- whether to fix all findings or only approved ones
