# Figma Make component rules

Always instantiate published PODS Figma library components.

Never recreate components visually using custom rectangles, frames, text, or local styles when a PODS component exists.

Use:
- real Figma Variables,
- published component instances,
- existing variants,
- existing auto-layout structures.

Do not:
- detach components,
- create local fills,
- create local text styles,
- recreate Card, Header, ListItem, Search, FAB, or SectionHeader manually.

If unsure, prefer an existing component instance over a custom approximation.
