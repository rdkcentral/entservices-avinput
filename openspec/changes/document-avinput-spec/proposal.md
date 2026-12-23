# Proposal

## Why

The AVInput Thunder plugin (`org.rdk.AVInput`) has no OpenSpec capability spec, so its observable behavior is only discoverable by reading the source. A baseline spec gives later changes a durable contract to modify.

## What Changes

- Document the current behavior of the AVInput plugin as a single capability spec, following the code where it differs from the generated `AVInput.md`.
- Record known quirks as behavior, not defects: `writeEDID` only validates `portId`, and `contentProtected` always reports protected content.
- No code changes.

## Capabilities

### New Capabilities
- `avinput`: JSON-RPC methods, notifications, input-type handling, device-list caching, and DeviceSettings dependency of the `org.rdk.AVInput` plugin.

### Modified Capabilities

## Impact

- Adds `openspec/specs/avinput/spec.md` once the change is synced or archived.
- No impact on `plugin/` sources, build, or tests.
