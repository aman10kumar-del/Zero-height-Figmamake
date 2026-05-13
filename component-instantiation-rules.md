# Component Instantiation Rules

## Mandatory component usage

When generating UI in Figma Make:

- Always instantiate published Figma library components.
- Never recreate components manually.
- Never draw substitute rectangles/text when a PODS component exists.
- Prefer existing component variants over custom composition.
- Use real Figma variables for:
  - color
  - typography
  - spacing
  - radius

## Required components

Use:
- `PODS/Header/Default`
- `PODS/Search`
- `PODS/SectionHeader`
- `PODS/Card`
- `PODS/ListItem`
- `PODS/FAB`

Do not recreate these visually.

## Forbidden behavior

Do not:
- draw fake cards,
- create local text styles,
- use detached components,
- create local color fills,
- create manual spacing values,
- duplicate typography manually.
