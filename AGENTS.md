# LibChangelog-1.0 engineering guide

## Consumer integration

- Register conditions that outlive a release through `importantNotices` on
  `Register`. The consumer supplies the message, an `isActive` predicate and
  any actions. Let LibChangelog own the IMPORTANT label, ordering, visibility
  and action revalidation. Never splice these notices into a consumer's
  versioned highlights or change read status to keep a notice visible.
- Use `release.highlights` with `emphasis = "important"` for a highlight
  that applies to one release only. Keep the shared `/changelog` command.
- Follow the README's account-wide notification-storage setup. Consumers own
  the SavedVariables table and storage callbacks; use `## SavedVariables` and a
  namespace outside resettable gameplay profiles for both `acknowledgedVersion`
  (NEW/read status) and `autoShow` (login-notice preference).
- Before implementing per-character storage for either value, obtain explicit
  confirmation from the addon owner or the user requesting the integration.
  Explain that acknowledging a release or disabling notices on one character
  would not apply to the others. A consumer's character-specific gameplay
  settings do not authorize per-character notification storage. Once explicitly
  approved, use `SavedVariablesPerCharacter` for that storage and document the
  chosen behavior.

## Development checks

Use StyLua 2.5.2 and Selene 0.31.0 with the checked-in Lua 5.1 configuration.
Run these checks from this repository's root before handing off Lua changes:

```powershell
stylua --check .
selene .
lua tests/run.lua ../LibStub/LibStub.lua
git diff --check
```

The test argument is a path to upstream LibStub. Adjust it when this repository
is checked out somewhere other than the addon's `Libs` directory.

Require zero formatting or lint findings, including warnings. Compile every
changed Lua file with `luac -p` using Lua 5.1. Preserve the existing test suite
and mixed-version coverage when changing public behavior.

Apply formatting with `stylua --verify .`; add `--respect-ignores` when passing
individual files. Do not install tools, add package managers or change global
shell settings without explicit permission. Do not build a permanent custom
style parser or linter. Narrow, read-only, one-off structural checks, such as
XML include resolution, are allowed.

Use four spaces, UTF-8, LF and final newlines. Keep nonempty functions,
callbacks, loops and multi-branch conditionals multiline. Simple single-branch
conditionals may collapse within the 80-column guide, including indentation;
empty functions may stay inline. Keep unrelated statements on separate lines.
Small tuples, colors and short choice records may stay inline. Give larger
tables readable structure, separate logical phases with blank lines and review
naming and complexity even when the tools pass.

Verify new `wow.yml` globals against the runtime or the fixture providing them;
never add names merely to silence findings. Prefix intentionally unused
parameters with `_`. Keep lint exceptions narrow and explain their contract.
Preserve excluded generated data and upstream fixture style.

Preserve public API compatibility, LibStub version negotiation and mixed-addon
load order. Do not commit, tag or push unless requested.
