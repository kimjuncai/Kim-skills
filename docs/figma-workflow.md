# Figma Workflow

## Core Prompt

Use Audit Design System [audit-design-system] and Fix Design System Finding on this Figma link: `<FIGMA_URL>`

## Recommended Workflow

### One-pass combo

Use when the user wants a continuous review-and-repair flow.

Example:

```text
Use Audit Design System [audit-design-system] and Fix Design System Finding on this Figma link: https://www.figma.com/design/FILE_KEY/Example?node-id=1-2
```

Expected behavior:

1. inspect the target design
2. produce a prioritized issue list
3. fix the approved or obvious issues
4. summarize changes and remaining gaps

### Two-pass workflow

Use when the team wants explicit approval between audit and fix.

Audit step:

```text
Audit this Figma link with [audit-design-system]: https://www.figma.com/design/FILE_KEY/Example?node-id=1-2
Focus on components, spacing, and typography.
```

Fix step:

```text
Fix the approved findings with [fix-design-system-finding]: https://www.figma.com/design/FILE_KEY/Example?node-id=1-2
Only address the button, card, and spacing issues from the audit.
```

## Useful Prompt Add-ons

Add one or more of these when needed:

- `Use the existing mobile design system as source of truth.`
- `Prioritize accessibility and state coverage.`
- `Do not redesign the page.`
- `Only fix high-severity findings.`
- `Focus on detached components and token drift.`

## Review Tips

- Name the exact frame when the file has many screens.
- Mention whether the goal is audit only or audit plus repair.
- Call out known constraints early, such as a missing library or a temporary local component.
