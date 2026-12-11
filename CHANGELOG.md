# Changelog

All notable changes are recorded here. Versions follow Semantic Versioning, including prerelease identifiers for beta candidates.

## [Unreleased]

### Added

- Add the opt-in `obsidian.sinks.stderr.StderrSink` for text and JSONL on NOX 2.9.0, with sanitized write failures.

### Verification and tooling

- Pin NOX 2.9.0 in CI, release SBOM generation and benchmark tooling. Keep the NOX 2.1.0 consumer lane.
- Store registry metadata in the NOX package manifest and validate it with a dry run. Verify local path dependencies, worker events, task timeouts and the corrected `trace` method name with NOX 2.9.0.

- Pin the NOX 2.2.126 release archives in CI and SBOM generation. Verify that two dependency aliases for the same Obsidian revision share the record type on LLVM and QBE.
- Pin NOX 2.2.107 for CI, release SBOM generation and benchmark provenance. Keep the NOX 2.1.0 consumer lane.
- Recheck async cancellation and worker capabilities on NOX 2.2.107. Async dispatch remains disabled while non-blocking send and timed worker completion are unavailable.

## [1.2.0] - 2026-11-26

### Verification and tooling

- Add strict project-local RTK/Graphify hooks for trusted Codex agents, including subagents.
- Verify post-open file write rejection with a zero POSIX file size limit.

### Added

- Add an opt-in NOX 2.2.70 stdout terminal sink with raw writes, explicit flush and sanitized write failures.

### Changed

- Use an in-place ring cursor for bounded `MemorySink` storage. Saturated writes replace the oldest slot without shifting retained records. Preserve logical FIFO indexing, owned copies and the synchronous sink lifecycle.
- Use checksum-pinned NOX 2.2.70 in CI and release tooling while retaining the 2.1.0 core consumer lane. Probe blocked task receive cancellation and stable list aliases after growth.

### Verification and documentation

- Document worker-owned synchronous dispatch and external serialization for shared logger graphs. Exercise isolated real-worker dispatch with exact ordering, context and redaction checks.
- Compare saturated `MemorySink` writes with a benchmark-only ring prototype at three capacities and validate eviction accounting.
- Record async upstream acceptance criteria, release provenance strategy and the nested-fields security design. Point the README badge at the latest stable release.

## [1.1.0] - 2026-11-21

### Build and release

- Use checksum-pinned NOX 2.2.38 for development and release tooling, and retain 2.1.0 consumer compatibility checks across the hosted matrix.
- Check async, shared-spawn, path and clock capabilities on 2.2.38 and attach a deterministic package SBOM to tagged GitHub releases.
- Verify the immutable release ref and canonical package metadata from the public registry.

### Added

- Canonical noxpkg publication metadata for the package description, search tags and pure-NOX source declaration.
- A token-free operator wrapper that applies the same registry metadata to branch and immutable tag submissions.

### Documentation

- Record the NOX 2.2.38 compatibility and benchmark evidence, the async dispatch decision and the package SBOM policy.

## [1.0.0] - 2026-11-11

### Added

- Credential-free public-registry install verification that pins the expected repository, release ref, resolved commit, package version and LLVM/QBE compatibility contracts.
- Phase 12 stable-readiness evidence policy binding source, tests, benchmarks, registry resolution and release artifacts to one immutable commit.
- ADR-0019 freezes the documented synchronous core and `obsidian.log.v1` unchanged as the `v1.0.0` candidate while keeping ecosystem adapters preview.

### Changed

- GitHub Release automation no longer reads, generates or stores noxpkg credentials; registry submission is performed explicitly from the trusted local operator session.
- Hyphenated release tags are published as GitHub prereleases instead of being marked as the latest stable release.
- Async capability audits now use an isolated temporary `NOX_HOME` so cache permissions or developer state cannot replace the expected compiler capability evidence.
- The beta API contract program is now the non-duplicated stable-candidate contract and is also executed against the published beta ref during registry verification.

## [0.9.0-beta.1] - 2026-11-10

### Added

- Phase 0 repository scaffold and evidence-based roadmap.
- Pinned and audited NOX compatibility baseline.
- Minimal module, example and test used to verify package resolution on LLVM and QBE.
- Reproducible downstream dependency-alias import probe with exact lock resolution.
- Initial numeric level model with canonical names, `WARN` alias handling and fail-closed threshold checks.
- Tagged scalar field values and caller-isolated log record snapshots with reserved-key validation.
- Explicit clock injection, bounded memory sink and synchronous multi-sink logger with baseline pre-sink redaction and recursion rejection.
- Deterministic end-to-end memory logging example with a synthetic secret proving pre-sink masking.
- Cross-platform LLVM/QBE CI, professional repository templates and a gated tag-driven release workflow.
- Automated noxpkg submission with `noxc publish` after release preflight and the complete CI matrix succeed.
- Canonical RFC 3339 text and JSONL formatters with stable field ordering, scalar type preservation and exact golden fixtures.
- Bounded record messages/string fields, bounded field counts, duplicate-key rejection and fail-closed non-finite float validation.
- Hermetic downstream-package test harness covering the complete suite and examples on LLVM and QBE.
- Explicit stdout console sink with deterministic text/JSON encoding and idempotent lifecycle.
- Append-only file sink with opt-in parent creation, canonical-root checks for trusted roots and sanitized error categories.
- Real filesystem integration coverage for append/reopen, UTF-8 byte size, permissions, traversal and existing symlink escapes.
- Case-insensitive redaction policy with validated application-specific sensitive keys.
- HTTP header, bearer-token, URL-userinfo, query credential and quoted assignment masking.
- Fail-closed logger redaction with dropped-event accounting and security acceptance coverage across memory, custom, console and file sinks.
- Immutable explicit context views with nested binding, event-field precedence and bounded request/trace/span identifiers.
- Typed logger, redaction, formatter and sink configuration with an all-or-nothing synchronous factory.
- Explicit threshold environment override with missing-variable handling and sanitized invalid-value errors.
- Overlapping-task context isolation coverage on LLVM and cooperative QBE.
- Single-process size-based rotating file sink with deterministic fixed-width archive names.
- Oldest-first dry-run retention selection, bounded archive count and restart sequence recovery.
- Sanitized rename/reopen recovery paths and strict owned-archive regular-file validation.
- Executable async capability probes for record transfer, non-blocking queue operations, worker lifecycle and genuine overlap.
- Exact logger filters and per-sink numeric thresholds through explicit route registration.
- Saturating sanitized diagnostics for redaction, filter, sink lifecycle and recursion failures.
- Framework-neutral safe HTTP completion metadata normalization.
- Optional Nyx v0.24.0 request lifecycle adapter with task-local monotonic duration and validated request IDs.
- Optional Aether v0.9.0 interceptor with request-scoped timing and explicit sanitized route names.
- Optional Quartz v0.9.15 bounded capture/assertion adapter for test projects.
- Isolated LLVM/QBE ecosystem probes, compiling integration examples and a core dependency-direction audit.
- Reproducible Phase 10 benchmark harness for disabled DEBUG, equivalent `nox.log` baseline, JSONL encoding and logger construction/close.
- Benchmark environment/schema documentation with fixed warm-up, sample, variance and dirty-tree reporting.
- Initial clean-commit macOS arm64 LLVM/QBE observation with explicit timer-quantization and non-guarantee caveats.
- Redirected stdout INFO benchmark with exact output accounting and synthetic-secret leak detection.
- Maximum-length Unicode JSONL workload reporting encoded bytes per event.
- Clean-commit macOS arm64 observations for redirected console and maximum-length Unicode JSONL workloads.
- Temporary-root JSONL file throughput and forced size-rotation pause workloads with exact output, retention and sentinel checks.
- Clean-commit macOS arm64 observations for JSONL file append and forced size rotation.
- Prebuilt empty-process and Logger-process startup workloads with silent-exit validation and host Python version reporting.
- Clean-commit macOS arm64 observations for LLVM/QBE empty and Logger process startup.
- Seven-process peak-RSS workloads for empty runtime, bounded MemorySink, repeated sink failures and deterministic slow callbacks.
- Clean-commit macOS arm64 peak-RSS observations for LLVM/QBE bounded, failing and slow sink workloads.
- Deterministic Phase 10 property corpus covering UTF-8/control encoding, maximum-size values, scalar field boundaries and malformed typed configuration on LLVM/QBE.
- Deterministic rotation/path property corpus covering portable and hostile paths, every C0 control plus DEL, archive ownership and component-boundary confinement.
- Bounded multi-process file/rotation stress harness with repeated reopen/close cycles, timeout, peak-RSS observation, exact JSONL/retention accounting and sentinel scans.
- Reproducible seeded NOX fuzz corpus covering 2,048 JSON/text encoding, scalar field, mixed-case redaction, path/archive and configuration cases.
- Phase 10 safety closeout audit and ADR for bounded callback lifecycle, route registration and context snapshots.
- Phase 11 beta-candidate public API inventory, JSONL schema compatibility policy and migration guide.
- Downstream beta API and schema-v1 compatibility contract tests.

### Changed

- Pinned NOX toolchain installation in CI and release preflight now uses the GitHub Release API with bounded retries while retaining SHA-256 verification.
- Baseline message masking now avoids calling the stdlib assignment masker when no sensitive key candidate is present, preserving arbitrary control characters for safe formatter escaping.
- Package-internal, test and example imports now use the manifest package name so installed dependency graphs resolve transitively.
- Stderr selection now fails explicitly instead of falling back silently because the pinned NOX API exposes stdout only.
- File names containing recognized credential-key components are rejected before opening a handle.
- Recognized credential-key directory components are rejected before opening a file, including mixed-case names followed by a path separator.
- Logger route mutation and recursive lifecycle calls from callbacks now fail closed; active routes are capped at 64 and registration identifiers cannot wrap.
- Context views are capped at 256 fields and observable sink counters saturate instead of overflowing.
- JSONL records include optional top-level correlation identifiers; text records render them in fixed request/trace/span order.
- Rotating output rejects oversized records/preexisting files rather than exceeding the configured storage budget.
- Async dispatch remains disabled after the Phase 7 audit, revalidated on NOX 2.1.0, found no portable non-blocking overflow or timeout-aware worker shutdown contract.
- Hermetic package and import harnesses accept an explicit `NOXC` binary override for pinned local verification.
- Sink/filter failures now default to non-raising observable diagnostics while explicit strict mode raises fixed sanitized categories.
- The pinned compiler baseline is now NOX 2.1.0 so Phase 9 can test current ecosystem releases; the complete existing suite remains green locally on LLVM and QBE.
- Request adapters collect only allowlisted method/status/duration and optional explicit route metadata; raw targets, queries, headers and bodies remain excluded.
- File path validation rejects control characters before invoking native path or regex helpers, and component confinement rejects non-canonical `.`/`..` inputs directly.

### Security

- Security fixtures use synthetic sentinels; redactor exceptions are dropped before fan-out and their messages are not emitted.
- Custom filters receive only sanitized clones; exceptions, mutation and re-entry cannot expose an unsafe record or block later safe routes.
