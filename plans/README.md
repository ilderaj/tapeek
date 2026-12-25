# Improvement plans

Written against `ec61642`. Run was non-interactive at the user's request ("优化更新本App + 优化分发"), so the top findings were planned by default.

| # | Plan | Effort | Depends on | Status |
|---|------|--------|------------|--------|
| 001 | Reproducible release packaging (DMG + zip + SHA256SUMS, version bump to 0.2.0) | M | — | DONE — final ZIP/DMG independently verified; version/build/minOS/arm64/signatures match |
| 002 | Improve ZipArchiveReader readability (behavior-preserving) | S | — | DONE — control flow preserved; combined strict 68-test suite passed |
| 003 | Preserve fenced code when chunking large Markdown | S | — | DONE — 12 focused tests, independent baseline/fixed checks, combined 68 tests passed |
| 004 | Integrate changes, sync installation instructions and publish 0.2.0 | M | 001, 002, 003 | DONE — published latest stable v0.2.0; GitHub asset digests and remote refs independently verified |

001, 002 and 003 are independent (disjoint files). 004 follows lead review of all three. User explicitly authorized implementing, packaging, pushing and publishing; no additional feature-selection pause is required.

## Scope and vetted findings

This pass focuses on Markdown/ZIP correctness and GitHub distribution. The Core tests, fixture checks, build scripts, package metadata and production website download copy were inspected. It is not a full dependency/security/accessibility audit; no new compatibility promise is made for Intel or older macOS.

| Finding | Impact / effort / risk | Evidence (baseline) | Confidence |
| --- | --- | --- | --- |
| Fence tracking toggles on mismatched/shorter fence markers and can split code in long Markdown | Broken code rendering / S / low | `Packages/TapeekCore/Sources/TapeekCore/Markdown/MarkdownChunker.swift:26`, `:39` | high |
| Release process has no reproducible packaging script, drag-install DMG or distributed checksum manifest | Repeated manual packaging and installation friction / M / low | `scripts/build.sh:7`, `README.md:25` | high |
| ZIP parsing helpers use dense one-line code and trigger line-length lint errors | Difficult review of untrusted-file parsing / S / low when formatting only | `Packages/TapeekCore/Sources/TapeekCore/Archive/ZipArchiveReader.swift:203` | high |

## Considered and rejected

- A 234→597-line ZIP parser decomposition to eliminate all lint errors was rejected as excessive for this release. Plan 002 retains parsing control flow and narrows its lint criterion to formatting.
- Existing no-network rendering, no ZIP extraction, and macOS 27 arm64 requirements are documented product decisions, not defects.
- A new CI workflow was deferred: Xcode 27 hosted-runner availability was not verified, so the release should not introduce an unverified build pipeline.

## Publication receipt

Published 2026-11-12: [Tapeek 0.2.0](https://github.com/ilderaj/tapeek/releases/tag/v0.2.0), latest stable, not draft/prerelease. Commit `b8aa31984212608296cbad8db38f833c74cd8d8d`; remote main, release/v0.2.0 and peeled annotated v0.2.0 tag all point to it. Lead independently read GitHub API asset states/sizes/digests and verified all three against approved local artifacts. Release worktree is clean. Original local main stays at ec61642; original pre-existing edits remain. Production website source is published, but the live Cloudflare site was not redeployed. Default ad-hoc signature is retained; no Apple notarization was performed.

## Verified final artifacts

Release worktree: `.claude/worktrees/agent-a772b8075b1f6a243`; artifacts remain in its `dist/`. Original source worktree and pre-existing edits are preserved. Advisor plans are local handoff records and are not included in the release commit.

| Artifact | Bytes | SHA-256 |
| --- | ---: | --- |
| `Tapeek-0.2.0.dmg` | 2,202,698 | `caccab1141bc9d439924659260222a7d394f0d2c9f2c5914cb84361e8d1e77e4` |
| `Tapeek-0.2.0.zip` | 1,841,752 | `fa5c6efe91189bcde5304a08f5c3b86e192904e5381cd52ad17cba2af081d0ec` |
| `SHA256SUMS` | 166 | `2ee2aac102f6b2b345d837b04955b4ef785845ec66da3ec409c6bd6f3cdeacb8` |

Lead independently verified the final ZIP-extracted and DMG-mounted app/extension signatures, version 0.2.0/build 2/minimum macOS 27/arm64, manifest hashes, original-vs-fixed fence regressions and integration source hashes. Strict combined suite: 68 tests, 0 failures; all required large fixtures verified. Existing SwiftLint complexity/length diagnostics remain nonblocking, including noise from dependency/generated directories; no claim of lint-clean status is made.

## Not planned / notes
- Notarization needs the owner's Apple credentials (no `notarytool` profile exists on this machine); 001 only adds an opt-in path.
- Bundle id `com.local.*` left unchanged on purpose: changing it would break existing installs' extension registration.
- Direction options (not planned): Markdown syntax highlighting, in-document search, Homebrew cask.
