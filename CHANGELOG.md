# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-01-08

### Added

- Initial public release
- Full Hevy REST API client
- CLI commands:
  - `status` - Check API key configuration and connection
  - `workouts` - List recent workouts
  - `workout <id>` - Show detailed workout
  - `routines` - List all routines
  - `routine <id>` - Show detailed routine
  - `exercises` - List/search exercise templates
  - `history <id>` - Show history for an exercise
  - `folders` - List routine folders
  - `count` - Show total workout count
  - `create-routine` - Create routine from JSON
  - `create-folder` - Create routine folder
  - `update-routine` - Update existing routine
  - `create-exercise` - Create custom exercise template
- JSON output support (`--json` flag)
- Weight unit toggle (`--kg` flag, defaults to lbs)
- Color control (`--no-color` flag, `NO_COLOR` env var)
- Proper exit codes (0=success, 1=failure, 2=invalid usage, 3=auth failure)

### Notes

This is the first public release. Requires Hevy Pro for API access.
