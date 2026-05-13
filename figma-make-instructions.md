# Figma Make Instructions

When generating screens in Figma Make:

Use this design system as the source of truth. Always prefer documented PODS components, semantic CSS variables, typography tokens, spacing tokens, and radius tokens.

Do not invent colors, spacing, type sizes, shadows, card padding, or component variants.

## For layout

- Use `Header Default` for page chrome.
- Use `SectionHeader` only for section labels, not duplicate page titles.
- Put `SectionHeader` directly before `Card` with no extra gap.
- Use `Card` for grouped content on a neutral wash.
- Use semantic variables such as `--surface-level-1`, `--surface-level-4`, `--text-neutral-strong`, `--text-neutral-moderate`, `--background-primary-medium`.
- Use number-semantics for margin, padding, gap, and radius.
- Follow the mobile preview shell and overlay rules when generating framed mobile flows.

Before creating UI, check the relevant zeroheight pages for tokens, components, layout, and pattern rules.
