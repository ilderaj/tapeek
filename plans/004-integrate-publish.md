# Plan 004: Integrate reviewed changes in the release worktree and publish 0.2.0

Planned at `ec61642`, 2026-11-12. Priority P1. Effort M. Risk medium (publication). Depends on approved 001, 002 and 003. The user explicitly requested updating Tapeek, improving distribution, packaging, pushing to GitHub and publishing a release. Publication is authorized; use normal host approval and stop on denial. No force push, no tag replacement, no secret handling.

## Worktree boundary
The packaging executor integrates inside its OWN isolated worktree:
`/Users/jared/Personal Projects/Tapeek/.claude/worktrees/agent-a772b8075b1f6a243`.
A previous attempt to inspect the original repo with Git was blocked by worktree isolation. Do not retry that operation, access original-repo Git, or write outside this worktree. Original source `/Users/jared/Personal Projects/Tapeek` may be READ via file tools for existing production website and plans only. No original-repo branch changes or merging.

Baseline HEAD `ec61642207c92df4ab30eae223987df72e7a37a5`; origin `https://github.com/ilderaj/tapeek.git`; Git user Jared; gh account ilderaj. Never print auth tokens. Xcode 27, macOS 27 arm64 app. Keep existing own worktree branch for now; push a named release branch at publication.

## Existing work
Original README has the website link; original .gitignore has website node_modules/.cloudflare ignores. Production website sources and `scripts/deploy-site.sh` predate this task. Preserve them and copy them into release worktree before making the bilingual installation-copy edits below. Do not copy `website/draft/`, .DS_Store, node_modules, .cloudflare, local `.claude/`, nested worktrees, or root planning logs task_plan/findings/progress beyond already-tracked baseline. No original files are to be deleted or overwritten.

## Phase A: prepare only, NO commit/push/release yet
1. Retain approved packaging source/script/version changes already in this worktree. Add original website URL to README if absent. Merge original website ignore entries into worktree .gitignore. Keep dist ignored.
2. Copy only approved Swift files from source-executor worktrees once lead provides approved paths:
   - ZIP: `Packages/TapeekCore/Sources/TapeekCore/Archive/ZipArchiveReader.swift` (bounded formatting revision, not rejected 597-line rewrite).
   - Markdown: `Packages/TapeekCore/Sources/TapeekCore/Markdown/MarkdownChunker.swift` and its test file.
   - Advisor `plans/` remain local in the original repo as handoff records; do not copy, stage or publish them. Do not mutate original plans or source.
3. Copy production website only: `website/public/` and its actual assets, `website/README.md`, package.json, package-lock.json, tsconfig.json, vite.config.ts, cloudflare.config.ts; plus scripts/deploy-site.sh. Production content was 19 files, approx 537 KB. Preserve CSS/layout/JS.
4. Edit `website/public/index.html` and `en.html` together: version metadata/footer 0.2.0; primary downloads link `https://github.com/ilderaj/tapeek/releases/download/v0.2.0/Tapeek-0.2.0.dmg`. Installation step 1: open DMG and drag app to Applications; ZIP as an explicit alternative link. Keep ad-hoc/notarization disclosure and xattr examples accurate: `/Applications/Tapeek.app` for primary DMG path, explain ~/Applications alternative. Link SHA256SUMS. No site redesign or Cloudflare deployment.
5. README: clickable DMG/ZIP/SHA256SUMS asset links, accurate install paths, short 0.2.0 note for fence bug fix + parser readability + repeatable packaging. Document Xcode 27 + xcodegen, macOS 27 arm64, ad-hoc limitations. Do not claim performance gains or compatibility improvements. Use concise Chinese technical copy.
6. Write `docs/releases/v0.2.0.md`: actual changes, installation, requirements and verification counts. Finish `Assisted-by: Cindy (https://cindy.app)`. This becomes gh release body. Do not claim notarization or new Finder/UI smoke testing.
7. After all sources copied, verify: git diff --check; full Core tests with .build scratch; strict fixture check (generate fixtures only if missing, restore any nondeterministic encrypted.zip change in OWN worktree); package script --force only for task-owned inspected outputs. Inspect app and extension versions/minimum OS/architectures; verify ZIP-extracted and DMG-mounted app signatures, hdiutil verify, shasum checks. Use fresh empty verification dirs; detach images.
8. Check production HTML has no 0.1.0, local referenced assets exist, and extracted inline JS syntax passes node --check if available. No npm install/deploy required for static text edits.
9. Report exact changed files, diffstat, test count, artifact bytes/SHA256, metadata, warnings, worktree path. Wait for lead review before Phase B.

## Phase B: only after lead verification message
1. Stage explicit approved file list only. Include production website and copied plans if lead approves. Never blanket git add . or add local .claude/build products. Commit on OWN worktree branch with human author unchanged and message ending `Assisted-by: Cindy (https://cindy.app)`.
2. Fetch origin within OWN worktree. Check origin/main STILL equals baseline `ec61642207c92df4ab30eae223987df72e7a37a5` and is ancestor of reviewed commit; otherwise stop/report. Push OWN reviewed commit as `refs/heads/release/v0.2.0` and remote `refs/heads/main` using ordinary non-force push (prefer --atomic). Lead explicitly approved both remote targets after independent final artifact review. Original local main and all original files remain untouched. If protected/denied, stop rather than bypass.
3. Create annotated v0.2.0 tag at reviewed commit, push it. If existing tag/release exists, inspect and stop instead of overwriting. `gh release create v0.2.0 dist/Tapeek-0.2.0.dmg dist/Tapeek-0.2.0.zip dist/SHA256SUMS --verify-tag --title "Tapeek 0.2.0" --notes-file docs/releases/v0.2.0.md --latest`. All Git commands run only in own worktree. Release source comes from reviewed tagged commit.
4. Read receipt: gh release view --repo ilderaj/tapeek --json url,isDraft,isPrerelease,assets,tagName,targetCommitish; git ls-remote origin release branch and tag. Verify GitHub asset byte sizes/digests match local SHA256. Download just checksum manifest to a fresh empty directory within own .build and compare. Report URL, commit, branch, assets and publication status. Keep own dist artifacts available.

## Stop conditions
Any denial, unrelated changed source, divergent remote, existing release/tag, failed tests/build/signatures/checksums. Report accurately in Chinese; no permission bypass. Optional Developer ID/notarization remains untested without supplied profile. Ad-hoc default is intended for this release.
