# Design

## Context

AVInput is split into a thin Thunder plugin (JSON-RPC, caching, event fan-out) and an out-of-process implementation that reaches the platform only through the DeviceSettings plugin. `AVInput.md` is generated from the interface header and is not authoritative for wire values. See proposal.md - Why.

## Goals / Non-Goals

**Goals:**
- Produce one `avinput` capability spec that reviewers can check against `plugin/AVInput*.cpp` line by line.
- Keep requirements behavioral: wire values, error handling, event semantics.

**Non-Goals:**
- Specifying DeviceSettings behavior.
- Changing plugin code, tests, or `AVInput.md`.

## Decisions

- **Single capability `avinput`.** Methods, events, and the device cache share the same input-type and port-id rules, so splitting would duplicate those requirements. Alternative: one capability per area (EDID, game features, events), rejected as catch-all fragmentation with shared cross-references.
- **Code is the source of truth.** The spec records actual wire values (`HDMI1.4`, `2.1`) and quirks (`writeEDID` no-op, `contentProtected` constant) so later changes can modify them explicitly. Alternative: follow `AVInput.md`, rejected because it would describe behavior the plugin does not have.
- **Quirks stated as requirements, not hidden.** Questionable behavior stays visible and testable. Mixer-level clamping and `typeOfInput` `ALL` in `getInputDevices` are omitted because their behavior is inconsistent or accidental.
- **Delta spec in the change.** The spec lands in `openspec/specs/avinput/spec.md` through sync, keeping the normal change workflow.

## Risks / Trade-offs

- [Spec encodes bugs as contract] → Quirks are isolated in their own requirements so a follow-up change can modify them.
- [Spec drifts from code] → Tasks include a spec-to-code review and L1 test cross-check.
