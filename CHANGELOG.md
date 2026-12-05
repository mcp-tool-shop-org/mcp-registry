# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- New and refreshed MCP server catalog entries, including full tool inventory and GA description for the Okta MCP server.
- `readme.md` for servers whose details are sourced from the linked upstream repository README.
- CI policy enforcing an `ignore-scripts` setting for Node package managers.

### Changed

- Updated pinned image digests for numerous catalog servers (AWS Labs, Grafana, MongoDB, SonarQube, Temporal, CircleCI, and others).
- Migrated the context7 entry to a hosted remote MCP server.
- Bumped `source.commit` for the Okta MCP server and removed "MCP" from its title.
- Server entries now derive their details from `server.yaml` and `tools.json` rather than a dedicated readme, where applicable.

### Fixed

- Renamed `README.md` to `readme.md` for the CircleCI remote MCP server so the catalog generator picks it up.
- Moved `.npmrc` into the Docker build context directory.

### Removed

- Removed the `genai-toolbox` server entry.
