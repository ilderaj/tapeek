# Plan 003: Preserve fenced code blocks when chunking large Markdown

## Status
- Priority: P1
- Effort: S
- Risk: LOW
- Category: bug
- Planned at: `ec61642`, 2026-11-12
- Depends on: none

## Why
MarkdownChunker uses a single Boolean and toggles on any trimmed line beginning with three backticks or tildes. In a four-backtick block containing literal three backticks, or a backtick block containing tildes, it incorrectly exits the fence and splits code at following headings/blank lines. Large Markdown renders with broken formatting. Correct fence tracking without changing chunk sizing or renderer dependencies.

## Current state
`Packages/TapeekCore/Sources/TapeekCore/Markdown/MarkdownChunker.swift` (59 lines) uses:
```swift
var inFence = false
for line in lines {
    let trimmed = line.trimmingCharacters(in: .whitespaces)
    let isFence = trimmed.hasPrefix("```") || trimmed.hasPrefix("~~~")
    let isHeading = !inFence && isMarkdownHeading(line)
    let isBlank = line.trimmingCharacters(in: .whitespaces).isEmpty
    if !inFence, currentBytes >= targetBytes, isHeading || isBlank {
        flush()
    } else if !inFence, currentBytes >= targetBytes * 2 {
        flush()
    }
    current.append(line)
    currentBytes += line.utf8.count + 1
    if isFence { inFence.toggle() }
}
```
Public function `chunks(_ text: String, targetBytes: Int = 12_000) -> [String]` must stay unchanged. Joining output with `\n` reproduces original input (the doc comment currently omits separator; clarify it).
Tests use XCTest with `@testable import TapeekCore` and 4-space indentation. Existing `MarkdownChunkerTests.swift` contains 4 tests; the fenced-code test is too weak to catch boundary splits.

## Scope
Only `Packages/TapeekCore/Sources/TapeekCore/Markdown/MarkdownChunker.swift` and `Packages/TapeekCore/Tests/TapeekCoreTests/MarkdownChunkerTests.swift`. Do not change ZIP code, UI, project.yml or dependencies.

## Implementation
1. Add regression tests before fixing. Construct long fenced examples and small targetBytes so the bug produces a split inside the block. Assert the ENTIRE expected opening-to-closing substring is in one chunk, and joined chunks equal input.
2. Track optional active fence (character and opening run length). An opening run is backticks or tildes, length >=3, with 0–3 leading literal spaces. For backtick openings, info string must not include backticks. A closer must use the SAME character, run length >= opening length, trailing spaces/tabs only, and 0–3 leading spaces. Shorter runs, the other marker, or closers with trailing text don't close. No need to implement full blockquote/list CommonMark parsing: preserve existing lightweight top-level scope.
3. Compute whether currently in fence before splitting; append line then update fence. Existing chunk limits/headings and empty input behavior stay the same. Use small private helper(s), no dependencies. Unclosed fence stays in one chunk through EOF. 4-space indented markers are not fences.
4. Test mismatched marker, shorter closer inside longer fence, matching longer closer, trailing-text non-closer, unclosed fence, indentation up to 3 spaces vs 4, standard fences, and content round-trip. Preserve CRLF input exactly; recognition may ignore terminal CR without changing chunk content. Include backtick info-string invalidity if practical. Keep assertions tied to intact rendered block boundaries, not helper implementation.

## Commands and done criteria
- `swift test --package-path Packages/TapeekCore --scratch-path .build/agent-perf --filter MarkdownChunkerTests` → all new + old chunker tests pass. Before fix, at least shorter/mismatched cases fail.
- `swift test --package-path Packages/TapeekCore --scratch-path .build/agent-perf` → all Core tests pass. Large fixtures in isolated worktree absent: generate `python3 -I scripts/make-fixtures.py` only if needed, and restore Samples/zip/encrypted.zip to HEAD afterwards IF generator changes it (generator has nondeterministic zip timestamps).
- `git diff --check` → exit 0.
- Report actual red/green counts. Do not commit or push.

## Stop conditions and maintenance
If a change appears to require altering the Markdown renderer or ZIP parser, stop and report. This remains a top-level chunking heuristic; nested lists and blockquotes require a separate future design. Preserve chunk order, whitespace, and exact content.
