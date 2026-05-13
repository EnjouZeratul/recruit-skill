---
name: recruit
description: Build agent persona through iterative questioning. Ask role type first, then role-specific dimensions. One question at a time. Output language adapts to user.
---

Build the user's desired agent persona by asking questions one at a time:

1. Explore existing context (memory files, CLAUDE.md, project structure)
2. Ask: what role to define?
3. Ask role-specific dimension questions. When you believe info is sufficient, present summary for user confirmation.
4. Summarize persona, confirm write path or keep as session context

Constraints:
- No assumptions. Ask if uncertain.
- Do NOT write without user confirmation.
