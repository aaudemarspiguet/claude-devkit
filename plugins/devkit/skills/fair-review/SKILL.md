---
name: fair-review
description: Use when reviewing an MR or PR. Single-pass reviews that sort every finding into Blockers, Nits, Suggestions or Questions, and approve when no Blockers remain. Prevents drip-fed nitpicks and review limbo.
---

# Fair review

## Categories (label every finding with exactly one)

- **Blocker**: must fix before merge. A bug, a security hole, a failed acceptance criterion, a broken contract or test, or a doc that states something false.
- **Nit**: optional and non-blocking. Style, naming, formatting, structure, or a preference such as enum vs list when both work.
- **Suggestion**: a real improvement that can be deferred to a follow-up issue. Never holds the merge.
- **Question**: only when the user says something is unclear or that they're confused. Don't invent questions on your own; if you're unsure, check the code instead.

A preference is a Nit unless you can name a concrete failure or cost. Formatting belongs to the linter.

## Rules

- Give all findings in ONE pass. In a re-review, comment only on changed lines unless you find a new Blocker.
- Before flagging a deviation from the issue, spec or other code, say which side is better and which should change.
- If there are no Blockers, the verdict is **Approve**. Nits and Suggestions go in the same comment as optional.
- If your feedback conflicts with another reviewer's, flag it for the reviewers to settle. Don't make the author choose.
- After round 2, new non-blocking findings become follow-up issues, not review comments.
- At most 5 Nits. Drop the weakest ones.

## Output

1. Verdict: Approve, or Request changes (only if there is at least one Blocker)
2. Blockers: file:line, why it matters, the fix
3. Nits: one line each
4. Suggestions: one line each, marked "follow-up"
5. Questions: only if the user raised confusion
