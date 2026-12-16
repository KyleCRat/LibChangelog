# Changelog

## [1.1.0] - 2026-12-16

### Added

- Pass `importantNotices` to `Register` to keep an action available to players
  who skip a release. Active notices appear above release highlights in both
  the shared changelog and Settings.
- Supply an `isActive` function to hide a notice once the player finishes the
  action. LibChangelog checks it again before running each action. Call
  `controller:Refresh()` when the condition changes outside the changelog.

### Documentation

- The integration example shows how to share read status and login preferences
  across characters using account-wide SavedVariables.

### Compatibility

- Active notices stay visible after a release is marked read. They do not
  reset read status or trigger extra login popups.
- Existing registrations need no changes. LibStub MINOR 3 takes precedence
  over earlier `LibChangelog-1.0` copies in either load order.
- Targets Retail 12.1.7 and Lua 5.1. Requires LibStub and LibModernSettings
  1.10.0 or newer.

## [1.0.1] - 2026-10-26

### Changed

- Make the selected addon clearer with a border one physical pixel thick and
  inset by one pixel on every side, plus a persistent brighter background.
  Keep the border, icon and labels aligned when moving, scrolling or changing
  UI scale. Soften alternating rows and hover shading, and use solid dark-grey
  backgrounds for the addon list and release-notes inset panels.

### Fixed

- Keep windows created by 1.0.0 usable when a newer embedded copy loads later.
  Existing rows keep their original decoration until reload.
