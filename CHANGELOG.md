# Changelog

All notable changes to this project are documented in this file.

## [1.2.0]

### Added

- New `maxMinutes` option: arrivals later than this many minutes are hidden (for example `maxMinutes: 30` shows only the next 30 minutes). Leave it out, or set it to `0`, to show all arrivals as before.

### Changed

- Trolleybus detection now uses the list of trolleybus lines categorized by OASA (1, 2, 3, 4, 5, 6, 10, 11, 12, 14, 15, 16, 17, 18, 19, 19B, 20, 21, 24, 25) instead of the 1–16 range. Lines 7, 8, 9 and 13 are no longer shown with the trolleybus badge.
- Lines with a trailing asterisk (for example `5*`) are recognized as trolleybuses and get the trolleybus badge.
- `19B` is recognized whether the B is a Latin or a Greek letter.

## [1.1.1]

### Fixed

- An invalid (non-JSON) response from the OASA API, such as an HTML error page, was treated as "no arrivals" and cleared the screen. It is now handled like a timeout: the last known arrivals stay on screen and the module retries on the next interval.

### Added

- Invalid API responses are logged (first 120 characters) to make such problems easier to diagnose.

## [1.1.0]

### Added

- `package.json` with module metadata.
- `CHANGELOG.md`.
- "Update" section in the README.

### Changed

- `node_helper.js` now imports the scoped `node:https` module.
- Removed unused variables flagged by ESLint (`cfg` in `buildRouteMap`, unused `catch` binding).
- README config example now ends with a trailing comma so it can be pasted into `config.js` as-is.

## [1.0.0]

### Added

- Live bus and trolleybus arrivals from the OASA Telematics API for any stop, configured by `stopCode`.
- Automatic stop name lookup (`getStopNameAndXY`), overridable with `stopDescrEng`.
- Filtering by `lineID` and `routeType` (direction), or all arrivals at the stop.
- Automatic bus (blue badge) vs trolleybus (amber badge, lines 1–16) detection.
- `full` and `compact` display modes (`displayMode`).
- Native MagicMirror `header` support, defaulting to "OASA TELEMATICS".
- 10 second request timeout; on API failure the last known arrivals stay on screen and the module retries on the next interval.
