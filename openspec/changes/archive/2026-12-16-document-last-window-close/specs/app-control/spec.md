## MODIFIED Requirements

### Requirement: Native shell window commands
**ID**: app-control-native-shell-window-commands
Control SHALL provide `shell` operations list, open, close, focus and move for native windows independently of page layout windows.

#### Scenario: Manage a duplicate window
- **WHEN** shell open names an app and optionally a frame
- **THEN** a new host is created even if the app already has an open window, and its host ID is returned
- **AND** list reports each host ID, app, frame, screen, key state and Space membership
- **AND** frames use AppKit screen coordinates in points as x, y, width and height; sizes must be positive and all numbers finite
- **WHEN** close, focus or move names a host
- **THEN** the existing window is closed, focused without activating the application, or placed at the required frame; other hosts are unaffected
- **AND** missing or invalid arguments return errors without creating or modifying a window
- **AND** moving a native fullscreen window reports that it must leave fullscreen first; moving a screen-filling desktop window switches it to window mode
- **WHEN** `shell close` closes the last native window
- **THEN** Tilr quits and closes its Control socket
- **AND** subsequent requests cannot connect until Tilr starts again
