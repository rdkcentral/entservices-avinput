# Tasks

## 1. Author spec

- [x] 1.1 Write `specs/avinput/spec.md` covering plugin lifecycle, all JSON-RPC methods, and all notifications; verify `openspec validate document-avinput-spec --strict` passes
- [x] 1.2 Cross-check each requirement against `plugin/AVInput.cpp` and `plugin/AVInputImplementation.cpp`; verify no requirement contradicts the code
- [x] 1.3 Cross-check scenarios against `Tests/L1Tests/tests/test_AVInput.cpp`; verify every method has at least one corresponding L1 test or a noted gap (gap: `getARCPortId` has no L1 test)

## 2. Publish main spec

- [x] 2.1 Sync the delta into `openspec/specs/avinput/spec.md`; verify `openspec validate --specs --strict` passes and the file exists

## Workflow follow-up

- Archive the change after review.
