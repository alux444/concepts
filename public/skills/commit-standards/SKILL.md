---
name: commit-standards
description: Plan, implement, and review complete changes that can be merged or cherry-picked. Use when splitting work across commits or pull requests in any language.
---

# Commit and pull request standards

## Make each change complete

- Give each commit one logical change. Each commit should build and pass the
  checks relevant to its change.
- Give each PR a complete outcome on its intended base. If a proposed split
  leaves an unfinished flow, narrow it to one working path or keep the required
  pieces together.
- Add a model, type, schema, configuration field, or abstraction with its first
  real consumer in the same change. Include only what that consumer needs.
  Keep placeholder data, empty stubs, and speculative fields in local drafts
  until they serve real code.
- Trace the new contract through a supported entry point, such as a screen,
  endpoint, command, job, or public library API. Verify that path with a focused
  check. A dummy caller or test fixture alone cannot establish real use.

## Make each change portable

- Keep the implementation, first use, and relevant checks together so the
  change can be cherry-picked onto a compatible base without unrelated work.
- For a stacked PR, name its prerequisite and merge order. Verify the PR
  against that base with the prerequisites applied and no later PRs.
- A standalone refactor or migration can be a complete change when it solves
  a current problem and its result can be verified on its own.

For example, introduce a new model in the PR that uses it to validate one
existing endpoint. Add a second consumer in a follow-up PR once the first path
works. In review, point to the first consumer and describe how to verify it.
