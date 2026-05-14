# Foundations

Foundations define the core design decisions that shape how Paytm interfaces look and feel.

They are the source of truth for:
- color
- typography
- spacing
- gaps
- margins
- padding
- radius
- layout rhythm
- token-first usage

Every component, pattern, and screen must inherit from these foundations instead of creating one-off styles.

## Source of truth

Use these foundation pages before creating or reviewing UI:

- Color: semantic color variables and role-based usage
- Typography: type scale, weights, hierarchy, and text color pairing
- Spacing, gaps, margins, and radius: number tokens for layout rhythm and shape

## Core rule

Always use documented tokens instead of raw values.

Use:
- semantic CSS variables for color
- typography scale and weight tokens for text
- number tokens for margin, padding, gap, and radius

Do not use:
- one-off hex colors
- arbitrary pixel spacing
- custom font sizes
- custom radius values
- copied values from static mocks when tokens exist

## For Figma Make

When generating UI, Figma Make must first read the relevant foundation page.

Figma Make must:
- use semantic variables for color
- use typography tokens for text
- use spacing, gap, margin, padding, and radius tokens
- use existing published components wherever available
- avoid recreating tokens or components manually

If a token or component exists, do not approximate it visually.
