# Test Matrix for mindForge v0.1.14

*Written 2026-12-11 by Claude for the maintainer. 0.1.14 is "rooms": many chats at once, one project each
(P1–P7, approved by the maintainer the same day). 0.1.14-1 gets the ONE AUR push, after part A passes. The
automated suite passed on the home PC and in `scripts/release.sh` (422 checks, 1 could not look: no PowerShell
there).*

**Steps A1–A6 call `/usr/bin/mindforge`:** on this desktop a plain `mindforge` runs the repo copy
(`~/.local/bin` comes first on PATH), which would pass these steps without testing the package at all.

Mark each row ✅ pass · ❌ fail (paste what you saw) · — not applicable.

## A · Home PC — the locally built AUR package

| # | Step | You should see | Result |
|---|---|---|---|
| A1 | in `~/Programs/aur-mindforge`: `nog install ./mindforge-0.1.14-1-any.pkg.tar.zst` | nog installs it, 0.1.13-1 → 0.1.14-1, no errors | ✅ |
| A2 | `bash ~/Programs/mindforge/scripts/test-installed.sh` | the version is `mindforge 0.1.14`; `0 step(s) failed`, `OK` | ✅ |
| A3 | in a project folder: `CLAUDE_PROJECT_DIR=$PWD /usr/bin/mindforge session-start` | a short briefing that names the folder's project "(this chat's project)", and no other project's lines | ✅ |
| A4 | `/usr/bin/mindforge brief <a project> --status` | that project's TODO.md, one line each, ending in pending, ongoing, waiting for …, or done | ✅ |
| A5 | `/usr/bin/mindforge brief` | every project, as before | ✅ |
| A6 | (Claude runs it) `cmp /usr/bin/mindforge <(git -C ~/Programs/mindforge show v0.1.14:bin/mindforge)` | nothing printed: the installed program is the tagged one | ✅ |
| A7 | (follow-up, does not hold the AUR) the next new chat the app opens | its first reply says "(this chat's project)": the app hands the chat's folder to the hooks | |

## Verdict
A1–A6 pass, 2026-12-11 18:37 (0.1.14-1 installed by the maintainer through nog; `test-installed.sh` 0 failed; the installed program is identical to the tag). A7 is the follow-up.
