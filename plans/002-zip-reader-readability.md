# 002 — Improve ZipArchiveReader formatting (behavior-preserving)

Written against commit `ec61642`. Effort: S. Risk: low–medium (touches parsing code; guarded by 60 tests).

## Why
`swiftlint` (run non-blocking by `scripts/run-tests.sh`) reports an **error** (line > 200 chars) and many warnings in `Packages/TapeekCore/Sources/TapeekCore/Archive/ZipArchiveReader.swift` (lines ~205–233: `decodeName`, `countLikelyMojibake`, `countCJK`, `dosDateTime`, `saturatingAdd` are dense one-liners; trailing whitespace at ~218; `String(decoding:as:)` on optional Data flagged at ~205/208). This is the security-sensitive ZIP parser; dense one-liners hide bugs.

## Context
- Tests: `./scripts/run-tests.sh` runs `swift test` for `Packages/TapeekCore` (60 tests) + fixture check; currently all pass. Encoding tests live in `Packages/TapeekCore/Tests/TapeekCoreTests/ZipEncodingTests.swift`, entries/dates in `ZipListingTests.swift`.
- Conventions: Swift 5 mode, 4-space indent, one statement per line elsewhere (see `Packages/TapeekCore/Sources/TapeekCore/Archive/ZipTree.swift` for the target style).

## Steps
1. Run `./scripts/run-tests.sh` first; record pass count (expect 60, 0 failures). If it fails before any edit, STOP and report.
2. In `ZipArchiveReader.swift` only, reformat the helpers listed above to one statement per line, wrapping lines to ≤120 chars, removing trailing whitespace, and extracting the two inline encoding constructions in `decodeName` into small private static helpers (`cp437String(from:)`, `gb18030String(from:)`) — pure refactor: identical logic, identical return values, identical thresholds (`countLikelyMojibake >= 2`, `countCJK >= 2`, no U+FFFD).
3. Do not change any public API, thresholds, limits, or error cases.

## Boundaries
- In scope: `ZipArchiveReader.swift` only (plus adding test cases to `ZipEncodingTests.swift` ONLY if a branch of `decodeName` has no coverage — optional).
- Out of scope: every other file; behavior changes; renaming public symbols.
- No git commit/push.

## Verification
- `./scripts/run-tests.sh` → same pass count, 0 failures.
- `swiftlint lint --quiet Packages/TapeekCore/Sources/TapeekCore/Archive/ZipArchiveReader.swift` → no line_length / trailing_whitespace findings. Existing complexity/body-length errors may remain; do not refactor parsing flow to satisfy unrelated lint rules. This criterion was narrowed during review after a broad 597-line rewrite was rejected.
- `git diff --stat` shows only `ZipArchiveReader.swift` (and optionally the one test file).

## Escape hatch
If any test changes outcome, revert the offending hunk and report; do not alter tests to make them pass.
