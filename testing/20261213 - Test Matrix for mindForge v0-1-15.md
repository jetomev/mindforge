# Test Matrix for mindForge v0.1.15

*Written 2026-12-13 by Claude for the maintainer. 0.1.15 is two fixes found in daily use of the rooms (#81, #82).
0.1.15-1 gets the ONE AUR push, after part A passes. The automated suite passed on the home PC and in
`scripts/release.sh` (426 checks, 1 could not look: no PowerShell there).*

**Steps A2–A6 call `/usr/bin/mindforge`:** on this desktop a plain `mindforge` runs the repo copy
(`~/.local/bin` comes first on PATH), which would pass these steps without testing the package at all.

Mark each row ✅ pass · ❌ fail (paste what you saw) · — not applicable.

## A · Home PC — the locally built AUR package

| # | Step | You should see | Result |
|---|---|---|---|
| A1 | in `~/Programs/aur-mindforge`: `nog install ./mindforge-0.1.15-1-any.pkg.tar.zst` | nog installs it, 0.1.14-1 → 0.1.15-1, no errors | ✅ |
| A2 | `bash ~/Programs/mindforge/scripts/test-installed.sh` | the version is `mindforge 0.1.15`; `0 step(s) failed`, `OK` | ✅ |
| A3 | (Claude runs it) in a repo with no queue row: `CLAUDE_PROJECT_DIR=$PWD /usr/bin/mindforge session-start` | "(this chat's project)" with that repo's name, no other project's lines (#81) | ✅ |
| A4 | (Claude runs it) the same, in the forge-suite folder | "last session on it: 2026-12-13" or later, not 2026-10-31 (#82) | ✅ |
| A5 | (Claude runs it) `/usr/bin/mindforge brief` | every project, as before | ✅ |
| A6 | (Claude runs it) `cmp /usr/bin/mindforge <(git -C ~/Programs/mindforge show v0.1.15:bin/mindforge)` | nothing printed: the installed program is the tagged one | ✅ |

## Verdict
A1–A6 pass, 2026-12-13 19:24 (0.1.15-1 installed by the maintainer through nog; `test-installed.sh` 0 failed; A3 checked in a repo with no queue row, A4 in the forge-suite folder shows the 12-13 session; the installed program is identical to the tag).
