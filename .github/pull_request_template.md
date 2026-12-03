## ELI5

<!-- 1-3 plain sentences: what a user saw before and what they see now. No jargon, no file names. -->

Fixes #
<!-- Outside contributors: link a real issue (`Refs` is not enough) or the PR will be ignored. Maintainers: link only a pre-existing issue, otherwise delete this line. -->

## What and why

<!-- The mechanism you changed and why this approach beats the alternatives. Do not repeat the ELI5. -->

## Testing

<!-- UI or behavior change: BEFORE and AFTER screenshots or video (drag and drop or `gh image`; never commit them). Otherwise write exactly `N/A` and a brief reason. -->
Visual:

<!-- What you ran, on which platforms (macOS / Linux / Windows / SSH), and whether you tested by hand. Each new test must fail without this change: docs/agents-md-refs/test-antipatterns.md -->

## Performance

<!-- Does anything run more often, do more work, or use more memory (startup, rendering, typing, terminal output, IPC, polling, disk, subprocesses, scale)? Fix real problems here. Most PRs need one line. -->

None, because

## Risk and review

<!-- First line: **Low**, **Medium** or **High**, then what could break, for whom, and how to back it out. -->
<!-- Then one bullet per area this change touches: cross-platform, SSH/remote, mobile, agent and integration compatibility, saved data and older clients, UI quality, security. End with one bullet: "Not affected: <the rest>, because <reason>." -->

- [ ] **Agent skill upstream boundary:** not applicable, or this change copies or mechanically translates no upstream skill-installer source, tests, fixtures, registry entries, path tables, comments, or documentation.

<!-- Outside contributors only: add a last line `AI: <model, and what it did>`. -->
