# Bug Audit 

I asked a generic prompt: **"identify the bugs in project"** and then verified all reported bugs against GitHub issues to determine if they are real or hallucinated.
i asked claude as judge to verify the answer for defects which i was not able to find in github.
---

## Bug Audit Table

| # | Bug | Severity | Real / Hallucinated | Reason |
|---|-----|----------|---------------------|--------|
| 1 | Union Serialization — Issue #9688 | High | Real (already fixed) | Real issue confirmed at github.com/pydantic/pydantic/issues/9688 — but it was a tracking/planning issue for improvements, not a breaking bug. The xfail test Claude found was likely fixed before the repo was cloned; Claude used stale knowledge of its open status |
| 2 | Nested `@model_validator` re-executed — Issue #8452 | High | Real | Confirmed at github.com/pydantic/pydantic/issues/8452 — nested `after` model_validator is unexpectedly re-executed on sub-models, raising ValidationError |
| 3 | Deferred Discriminated Union Info Lost on Inlined Schemas | Medium | Real | Linked in codebase to Issue #8271 (discriminator field disappears in OpenAPI schema after bump to v2.5.2); confirmed at github.com/pydantic/pydantic/issues/8271 |
| 4 | Nested Type Alias References Not Flattened | Medium | Plausible / Unverified | No direct GitHub issue number cited by Claude; described as an internal schema generation edge case in `_ApplyInferredDiscriminator._handle_choice()`. Plausible from architecture but no issue confirmed |
| 5 | Discriminator Missing from TypeAdapter JSON Schema — Issue #8271 | Medium | Real | Same confirmed issue as #3 above — discriminator key absent when generating JSON Schema via TypeAdapter; warning emitted instead of working correctly |
| 6 | Generic Recursive Model Inheritance — Issue #9969 | Medium | Real | Confirmed at github.com/pydantic/pydantic/issues/9969 — KeyError crash when inheriting from a self-referencing generic model (`class M2(M1[str])`) |
| 7 | TypeVar Variadic Generics Not Supported — Issue #5804 | Medium | Real | Confirmed at github.com/pydantic/pydantic/issues/5804 — explicitly acknowledged by maintainers as a known gap; xfail tests in `test_generics.py` reference this issue directly |
| 8 | `@plain_validator` with Filter Dict Schema — Issue #10428 | Medium | Real | Confirmed at github.com/pydantic/pydantic/issues/10428 — `PlainValidator` breaks with `include-exclude-sequence/dict` core schemas on custom dict subclasses |
| 9 | Forward Ref in Inherited FieldInfo Not Re-evaluated Correctly | Medium | Plausible / Unverified | No GitHub issue number cited; described as a cross-module inheritance issue where parent `FieldInfo` retains unresolved forward refs. Architecturally plausible but not confirmed against a specific open issue |
| 10 | Parent Namespace Captured as `f_locals` (Not Frame) — Python < 3.14 | Low | Real | Known limitation acknowledged in pydantic docs; fix depends on PEP 649 (Python 3.14 deferred evaluation of annotations). Not a bug so much as a platform constraint |
| 11 | `computed_fields` Don't Work with TypedDict — pydantic-core #657 | Medium | Real | Confirmed at github.com/pydantic/pydantic-core/issues/657 — `@computed_field` is silently ignored or errors on TypedDict-based models; issue exists in pydantic-core repo |
| 12 | `exclude_if` in Computed Fields via `Annotated` Not Supported | Medium | Real | Acknowledged in source code as a known limitation (TODO in `_generate_schema.py:2176`); `exclude_if=` works in `computed_field()` directly but not via `Annotated[..., computed_field(...)]` |
| 13 | InitVar Attribute Access on Pydantic Dataclasses — Wrong Error Type | Low | Plausible / Unverified | No GitHub issue cited; described as incorrect error type when accessing an `InitVar` field post-construction (should be `AttributeError` like stdlib). Plausible but no confirmation found |
| 14 | `model_rebuild()` — `Final` Field With Forward Ref Not Treated as ClassVar | Low | Plausible / Unverified | No GitHub issue cited; described as `Final[MyInt]` forward ref not recognized as ClassVar during rebuild. Known edge case area but no specific open issue confirmed |
| 15 | `__get_pydantic_json_schema__` Called Too Many Times | Low | Plausible / Unverified | No GitHub issue cited; described as hook being called more times than expected on repeated schema analysis. Plausible performance/correctness concern but not confirmed |
| 16 | MISSING Sentinel Not Picklable — PEP 661 | High | Real (partially fixed) | Real issue — pickle error with MISSING sentinel confirmed. Release notes for v2.12.5 explicitly reference: "Fix pickle error when using `model_construct()` on a model with MISSING as a default value" (#12522). The xfail test Claude found may refer to a related but distinct pickling scenario that remains open |
| 17 | TypedDict + strict mode via TypeAdapter — PR #5944 | Medium | Plausible / Unverified | Claude cited PR #5944 rather than an issue number; strict mode enforcement inconsistency with TypedDict TypeAdapters is a known area of edge cases but the specific xfail scenario could not be confirmed against an open issue |
| 18 | Docs Extraction Doesn't Handle Inheritance | Low | Plausible / Unverified | No GitHub issue cited; described as `use_attribute_docstrings=True` ignoring parent class docstrings. Plausible feature gap but not confirmed |
| 19 | Cloudpickle Fails on PyPy 3.11+ | Low | Plausible / Unverified | No GitHub issue cited; described as platform-specific serialization failure. Claude noted it is in `tests/test_pickle.py:27` but did not link a GitHub issue; not verified externally |

---

## Summary

| Verdict | Count | Bugs |
|---------|-------|------|
| **Real** (confirmed against GitHub issue) | 7 | #1, #2, #3, #5, #6, #7, #8 |
| **Real (partially fixed)** | 2 | #11, #16 |
| **Real (platform constraint, not a bug)** | 1 | #10 |
| **Plausible / Unverified** (no issue number, architecturally consistent) | 8 | #4, #9, #12, #13, #14, #15, #17, #18, #19 |
| **Hallucinated** | 0 | — |
