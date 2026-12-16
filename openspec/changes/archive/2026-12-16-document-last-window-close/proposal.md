# Document what happens when the last native window closes

## Why

Control clients can lose their connection unexpectedly if they assume Tilr keeps running after they close its last window.

## What Changes

Document the effect of closing the last native window in the Control protocol comment and the duplicate window scenario.

## Impact

This clarifies existing app-control behavior. The implementation and wire format stay unchanged.
