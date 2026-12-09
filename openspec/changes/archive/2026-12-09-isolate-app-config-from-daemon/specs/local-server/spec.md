## ADDED Requirements

### Requirement: Daemon subprocesses use the daemon configuration lookup
**ID**: local-server-daemon-subprocesses-use-the-daemon-configuration-lookup
Tilr SHALL omit the app's `TILR_CONFIG` from the daemon subprocess environment, while preserving the daemon's `TILR_CONFIG_DIR` when set.

#### Scenario: Update with an app configuration directory
- **WHEN** Tilr is launched with `TILR_CONFIG` naming a directory and runs `tilrd update`
- **THEN** the updater uses its daemon configuration lookup with no app configuration directory override
