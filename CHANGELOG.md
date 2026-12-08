# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for Navimow and Segway in the README, docs and third-party notices

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-28

### Fixed

- Plain string labels for the select options of the run mode, so Discovery lists
  the devices (the Gladys core refused the whole publication because of
  `{ en, fr }` labels).

## [0.1.1] - 2026-10-16

### Added

- Segway Navimow robotic mowers through the Navimow cloud, signed in with the
  account of the Navimow app: a **Connect** button (the OAuth2 flow of
  Segway's Home Assistant integration), or the address of the sign-in page
  pasted by hand. The session is kept in Gladys and renewed by itself; an
  ended session asks to connect again.
- One device per mower: operational state (Gladys vacuum-cleaner states:
  running, paused, returning to dock, charging, docked, error, stopped),
  battery, activity, error code and text, online, mowing progress (%) and
  area mowed in the session (m²); a mow / pause select and a return to the
  station button.
- Live updates over MQTT (secure WebSocket) while the mower works, and the
  state read every 5 minutes (configurable, every 2 minutes while the live
  updates are down).
- Scene triggers "error", "activity changed", "mowing finished" (complete,
  interrupted or unknown, session length, progress, area) and "back in its
  station".
- Scene actions "start mowing", "pause", "resume" and "back to the station",
  for one mower or all of them.
- A "Robotic mower" dashboard widget: battery, progress, activity, error,
  online, live updates, and Start / Pause / Resume / Station buttons.
- A "Test Navimow" button.
- Feature names and texts in French or English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-navimow/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-navimow/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-navimow/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-navimow/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-navimow/releases/tag/v0.1.1
