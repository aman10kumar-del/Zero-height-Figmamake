# QA Checklist

Figma Make output checklist:

- Did it use PODS components instead of custom approximations?
- Did it use semantic CSS variables instead of hex colors?
- Did it use number tokens for gap, padding, margin, and radius?
- Did it avoid duplicating page titles with `SectionHeader`?
- Is `SectionHeader` directly followed by `Card` without extra margin/gap?
- Are `Card`s using the correct surface, padding, and radius?
- Are `ListItem` separators omitted on the final row?
- Are `TextField`s inside `Card`s using parent `gap.3xl` between fields?
- Are `BottomSheet`s attached to the mobile preview shell portal when inside a framed device preview?
- Does the output follow the documented mobile shell and gutter ownership rules?
