## Why

The retired itsaplan service can no longer authorize specification changes. wf now checks the task permission before merge.

## What Changes

Remove the spec-change workflow and its requirements for pull request authorization, merge diagnostics and merge queue reporting.

## Impact

Desktop CI no longer needs the itsaplan token or the shared checker scripts. The mac check and release workflows are unchanged.
