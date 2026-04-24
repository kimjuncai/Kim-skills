# Combo Overview

## Purpose

This combo joins two related skills into one practical workflow for Figma design-system maintenance:

- `audit-design-system` finds problems
- `fix-design-system-finding` resolves them

The point is to turn design review into a loop that is inspectable, prioritized, and repairable.

## Why The Combo Exists

A standalone audit often stops at commentary. A standalone fix request often starts without a clear issue list.

Combining the two creates a cleaner flow:

1. identify the issues
2. agree on scope
3. repair the issues
4. verify the result

## Best Fit

Use this combo for:

- large product screens with visible consistency drift
- libraries that are partially adopted
- teams migrating from custom UI to shared components
- implementation readiness checks before engineering handoff
- cleanup passes after rapid exploration or one-off edits

## Inputs

Strong inputs include:

- Figma URL
- named target frame or page
- known design system or library
- audit scope such as spacing, type, accessibility, component usage, or mobile behavior

## Expected Outputs

From the audit stage:

- summary of overall health
- high-priority findings
- evidence and recommended fixes

From the fix stage:

- changes made
- findings addressed
- unresolved issues and blockers

## Boundaries

This combo is not meant for:

- open-ended visual redesign
- brand strategy exploration
- subjective style critique without a system target
- implementation code generation by itself

It is specifically for design-system alignment work.
