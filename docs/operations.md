# Operations

The synchronous operations contract applies to the stable core. The optional stderr sink is available in development on NOX 2.9.0.

## Dispatch mode

Only synchronous dispatch is supported. A `True` logger result means every selected route completed; `False` can mean global threshold rejection, redaction failure, filter failure or sink write failure. Per-sink threshold/filter rejection alone is not an infrastructure failure. Success does not imply stable-storage durability. There is no background queue, overflow policy or timeout-based async flush/close. Do not wrap logger calls in unjoined fire-and-forget tasks: their failures would be unobserved and logger shutdown could not prove completion. See ADR-0011.

Within one logger call, selected sinks are invoked in registration order. Sequential calls made by one caller complete in call order because dispatch is synchronous.

Give each worker its own logger, sinks, clock and mutable callbacks. A `BoundLogger` uses its parent dispatcher, so several views of the same logger share the same ownership boundary. When an application shares a dispatcher or mutable sink, it must serialize access externally, including emission, bind, reads and snapshots, configuration, flush and close. Join producers before closing a shared dispatcher, and prevent callbacks from re-entering the application lock. Independent workers have no common delivery order. A shared file path or stdout stream needs its own coordination.

The concurrent dispatch probe starts two real workers with independent logging graphs, requires overlap, and checks each sink's count, FIFO order, request context, redaction and close lifecycle. The probe runs on both 2.2.38 backends and on 2.1.0 LLVM. The 2.1.0 QBE code generator rejects this fixture. That lane still checks task-context isolation and the synchronous package contract.

Inspect `logger.diagnostics_snapshot()` for bounded sanitized failure counts. The default policy continues after a filter or sink failure. Flush and close also continue across sinks; close remains idempotent. Recursive log/flush/close calls from callbacks terminate and are counted. Route mutation or reconfiguration from a callback is rejected so the active traversal cannot grow or change underneath itself. Enable `raise_on_error` only when a caller explicitly wants a fixed `SinkError` category. Callback exception messages and record data are never copied into diagnostics.

## Logger construction and context lifecycle

Prefer `factory.build_logger` when constructing a logger from typed configs. It does not return a partially configured logger; a sink construction failure closes resources opened by that attempt and raises a sanitized category. Runtime `Logger.reconfigure` changes only name, threshold and redaction policy and never mutates the installed sink set.

Direct construction can call `add_sink_with_filter` for per-sink thresholds and exact logger filters. A logger accepts at most 64 active routes. Removing a route transfers lifecycle responsibility back to the caller; the logger no longer flushes or closes that sink. Typed factory routing is deferred on the pinned compiler. Exact names are case-sensitive; prefix/wildcard matching and sampling are not supported. Filters run after redaction on clones and are never called under an internal logging lock.

`Logger.bind` returns a context view that does not own sinks and therefore has no close operation. Close the parent logger exactly once. Pass a bound view explicitly to request-handling code; Obsidian does not read or install global/task-local request context.

## Console sink

Construct `ConsoleSink(name, CONSOLE_STDOUT, FORMAT_TEXT)` or select `FORMAT_JSON`. The target is mandatory. For this compatibility sink, `CONSOLE_STDERR` raises `SinkError` during construction.

Each legacy console write is synchronous and adds exactly one newline through the selected formatter. Its `flush()` is logical and keeps the NOX 2.1.0 contract. `close()` is idempotent, and write or flush after close raises a stable `SinkError`.

For NOX 2.2.70, import `TerminalSink` from `obsidian.sinks.terminal` and add it directly to a logger. This opt-in stdout sink uses unbuffered `nox.terminal.write_raw`, which flushes preceding `print` output to preserve ordering. Its own `flush()` flushes NOX's buffered `print` output. On a write failure it raises a fixed `SinkError` and leaves the write counter unchanged.

For stderr on the tested NOX 2.9.0 toolchain, register `StderrSink(name, format_kind)` from `obsidian.sinks.stderr`. It writes text or JSONL through unbuffered `nox.os.write_stderr` and follows the same lifecycle and sanitized error contract. A shared stderr stream needs application-level coordination when writers require total ordering.

## File sink

`FileSink(name, allowed_root, relative_path, format_kind, create_parent)` opens one append-only handle. The allowed root must already exist and be a directory. `relative_path` must be portable and relative; `create_parent=True` creates missing directories one component at a time inside the canonical root.

The sink rejects control characters before calling path or secret-pattern helpers, then rejects lexical traversal, absolute paths, existing symlink escapes, non-file targets and missing parents without opt-in creation. Component confinement also fails closed for direct non-canonical `.`/`..` candidates. Use an application-owned root that untrusted users cannot modify. The pinned filesystem API cannot safely identify a dangling final symlink or prevent concurrent path replacement.

Every `write` is an unbuffered operating-system write according to `nox.fs`. `flush()` is therefore a logical no-op and is not `fsync`; neither it nor `close()` claims stable-storage durability. Plain `FileSink` storage remains unbounded; select `RotatingFileSink` for an explicit storage budget.

Open, validation and write failures surface as sanitized `SinkError` categories. Error messages do not include the configured path, record or secret-bearing field values.

## Rotating file sink

`RotatingFileSink` accepts the same root/path/format inputs plus `RotationPolicy(max_bytes, max_archives)`. Rotation is checked before each write using encoded UTF-8 byte length. Exact-boundary writes remain in the active file. Records larger than `max_bytes` are rejected without writing.

Owned archives are named `<basename>.00000001` and increase monotonically across restarts. Retention keeps the newest configured count and removes only validated older files matching the exact owned pattern. `retention_candidates` provides a non-mutating oldest-first dry run. With valid owned files, maximum storage is `max_bytes * (max_archives + 1)`.

Only one process may own an active rotating path. Use a trusted, application-owned directory; the pinned filesystem API cannot eliminate hostile concurrent replacement or dangling-symlink races. Time-based rotation is deferred. Recovery categories and operator actions are documented in `recovery.md`.

Use a dedicated log directory. The pinned `read_dir` API materializes all names at once; Obsidian refuses directories above 10,000 entries but cannot prevent the stdlib's initial list allocation.

For bounded lifecycle validation, run `bash scripts/run-file-stress.sh <llvm|qbe> full`. Each full run uses three fresh processes; each process appends 40,000 records and sends another 40,000 records through size rotation while reopening both sinks every 1,000 writes. The host watchdog fails a round after 120 seconds and checks exact JSONL, masking, archive order, storage budget and unexpected files. This is a development/release test, not an application runtime dependency or durability proof.

## Unsupported evidence

- legacy console broken-pipe/write failure: `print` exposes no recoverable error channel. The optional terminal sink exercises a closed stdout descriptor as a write-failure case.
- Full disk and partial-write simulation: the package harness uses a zero POSIX file size limit to exercise a real write failure after open. It checks fixed errors, counters, continued masked fan-out, clean close and an empty output file. This covers a rejected write with no bytes committed. It does not simulate a full filesystem or a short successful write followed by failure.
- race-free hostile-directory handling: requires a public no-follow/open-relative primitive or an approved native boundary.
- cross-process rotation, time-based rotation and durable sync: unsupported/deferred.
