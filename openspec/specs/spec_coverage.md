# OpenSpec Coverage Report

- Date: 2026-12-23
- Scope: `plugin/` (AVInput plugin), specs in `openspec/specs/`
- Specs scanned: `avinput` (1)
- Total score: **85.0 / 100** (previously 60.8)

## Score Summary

| Category | Weight | Score | Previous | Notes |
| :-- | --: | --: | --: | :-- |
| Code to Spec Coverage | 40 | 40.0 | 38.8 | 126 of 126 methods covered |
| Architecture HLA Specification | 10 | 10.0 | 5.0 | Diagram, component map, code traceability |
| Performance Specification | 10 | 5.0 | 0.0 | Three bounds defined, no tests |
| External Interface Specification | 10 | 9.0 | 7.0 | Type tables and examples added |
| Security Specification | 10 | 8.0 | 0.0 | Threat analysis added, access control open |
| Versioning & Compatibility Specification | 10 | 7.0 | 4.0 | Scheme, compatibility surface, migration |
| Conformance Testing Automation and Validation | 10 | 6.0 | 6.0 | CI test execution gated off, no results |
| **Total** | **100** | **85.0** | **60.8** | |

## Code to Spec Coverage (40 / 40)

Method counts: 91 function definitions in `.cpp` files (12 in `AVInput.cpp`, 77 in `AVInputImplementation.cpp`, 2 in `AVInputUtils.cpp`) plus 35 inline methods in headers, 126 in total. A class-level entry in `## Covered Code` is counted as covering that class's inline methods. No `// Spec:` comments exist in code, so only the spec-driven mapping is used.

| Sub-criterion | Weight | Score | Basis |
| :-- | --: | --: | :-- |
| Reference Coverage | 20 | 20.0 | 126 / 126 = 100% |
| Spec Existence | 10 | 10.0 | The one referenced spec (`avinput`) exists |
| Spec Completeness | 5 | 5.0 | 1 / 1 spec has Overview, Description, Requirements |
| No Orphaned Code | 5 | 5.0 | 126 / 126 covered by at least one spec |

### Orphaned Code
None. Previously orphaned and now listed in `## Covered Code`:
- `AVInputImplementation::AVInputImplementation`, `AVInputImplementation::~AVInputImplementation`
- `AVInputImplementation::DispatchJob::DispatchJob`, `~DispatchJob`, `Create`, `Dispatch`

These are also traced to requirements "Asynchronous event delivery" and "Implementation shutdown".

### Not Counted
- `AVInput::RegisterAll` and `AVInput::UnregisterAll` are declared in `plugin/AVInput.h` but have no definition.
- `plugin/Module.cpp` and `plugin/Module.h` contain no methods.

## Architecture HLA Specification (10 / 10)

| Sub-criterion | Score | Basis |
| :-- | --: | :-- |
| Presence of HLA Spec (3) | 3 | `## Architecture / Design` section exists |
| Clarity of Architecture Diagrams (3) | 3 | ASCII diagram of client, plugin, implementation, dispatch worker and DeviceSettings |
| Component/Module Mapping (2) | 2 | Table of nine components including cache, subscriber registry, dispatch worker and delegates |
| Traceability to Code (2) | 2 | Each component maps to named classes and methods |

## Performance Specification (5 / 10)

| Sub-criterion | Score | Basis |
| :-- | --: | :-- |
| Presence of Performance Spec (3) | 3 | `## Performance` section with a metrics table |
| Defined Performance Metrics (3) | 2 | Three measurable bounds (5000 ms activation, 0 platform calls on cached reads, non-blocking callbacks); no latency or throughput targets |
| Test Coverage for Performance (2) | 0 | No performance tests |
| Results & Validation (2) | 0 | None |

## External Interface Specification (9 / 10)

| Sub-criterion | Score | Basis |
| :-- | --: | :-- |
| Presence of Interface Spec (3) | 3 | `## External Interfaces` |
| Defined Inputs/Outputs (3) | 3 | Tables give every method's parameters, result fields and types, and every notification payload |
| Documentation Completeness (2) | 2 | Includes `getInputDevices`; documentation mismatches with `AVInput.md` and `plugin/README.md` are recorded |
| Validation/Examples (2) | 1 | Six JSON examples and L1 tests; most methods have no example |

## Security Specification (8 / 10)

| Sub-criterion | Score | Basis |
| :-- | --: | :-- |
| Presence of Security Spec (3) | 3 | `## Security` section |
| Threat Model/Analysis (3) | 3 | Six-row threat table |
| Security Requirements (2) | 1 | Validation and bounded-buffer mitigations specified; access control left to Thunder and logged as an open query |
| Validation/Testing (2) | 1 | L1 negative-path tests exist; no security-specific tests or fuzzing |

## Versioning & Compatibility Specification (7 / 10)

| Sub-criterion | Score | Basis |
| :-- | --: | :-- |
| Presence of Versioning Spec (3) | 3 | Section and requirement "Plugin metadata" (API 1.7.1) |
| Versioning Scheme Defined (3) | 2 | `major.minor.patch` metadata and labeled `CHANGELOG.md` entries described; bump rules not defined |
| Backward/Forward Compatibility (2) | 1 | Compatibility surface named; no formal guarantee |
| Migration/Upgrade Path (2) | 1 | Thunder 5.x path for `getInputDevices` described; no client migration steps |

## Conformance Testing Automation and Validation (6 / 10)

| Sub-criterion | Score | Basis |
| :-- | --: | :-- |
| Presence of Conformance Tests (3) | 2 | 94 L1 tests exist, but `L1-tests.yml` sets `RDK_SERVICES_L1_TEST` to `OFF`, so test, valgrind and coverage steps are skipped; the L2 test is a placeholder |
| Test Coverage (3) | 2 | Nearly every method and notification covered; `getARCPortId`, DeviceSettings subscription, device cache and mixer reset on `stopInput` have no test |
| Test Documentation (2) | 2 | Spec explains how to run tests and how to read case names |
| Validation Results (2) | 0 | No results tracked in the repository |

## Missing or Mismatched Specs
- No spec is referenced that does not exist.
- `openspec/changes/document-avinput-spec/specs/avinput/spec.md` carries the same 37 requirements but not the template sections; the main spec is already synced, so archive with `--skip-specs` rather than re-applying the delta.
- `AVInput.md` and `plugin/README.md` disagree with the code (recorded in the spec).

## Suggestions to Reach Higher
1. Enable L1 test execution (`RDK_SERVICES_L1_TEST` `ON`) and record results (up to +4 conformance).
2. Add L1 tests for `getARCPortId`, the device cache and the `stopInput` mixer reset (+1).
3. Define latency targets for the main methods and add a timing test (up to +5 performance).
4. Decide on access control for control methods and specify it (+1 security).
5. Add examples for the remaining methods (+1 interface).
6. State version bump rules and compatibility guarantees (up to +3 versioning).
