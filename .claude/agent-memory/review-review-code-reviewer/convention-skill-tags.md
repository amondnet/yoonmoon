---
name: convention-skill-tags
description: yoonmoon SKILL.md files use role/workflow/phase/resources/outputFormat XML-ish tags but never an <output> wrapper tag
metadata:
  type: project
---

In yoonmoon `SKILL.md` files, the body uses pseudo-XML section tags like `<role>`, `<resources>`, `<workflow>`, `<phase n=...>`, `<outputFormat>`, `<preservationRules>`, `<followupCommands>`, `<outOfScope>`.

None of the 6 skills use an `<output>...</output>` wrapper tag.

**Why:** A reviewer can misattribute its own result-wrapper markup (`<output>`) as file content and report a stray tag that does not exist in the file.

**How to apply:** Before flagging an unbalanced tag, OPEN the cited file/line and confirm the markup actually exists there — do not trust a finding that may have captured wrapper markup. Unmatched tags are a real defect only when present in the file.
