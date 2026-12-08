## Why

The Mac app and daemon use the same environment variable for different path types. A daemon update inherits the directory and tries to read it as TOML.

## What Changes

- Keep the app config directory out of daemon subprocesses.

## Impact

- Affected specs: local-server
