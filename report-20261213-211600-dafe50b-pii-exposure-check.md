# dafe50b PII Exposure Check

## 1. Repository identity

```
$ git rev-parse --show-toplevel
/home/rover/rover

$ git remote -v
(no output)

$ git branch -vv
* master dafe50b Stage health-check: Vitals relabel (fullness, worded trends, levels, DB decimal) + ad-hoc size fix (exclude media-*, align count/size). Not installed.

$ git log --oneline -5
dafe50b Stage health-check: Vitals relabel (fullness, worded trends, levels, DB decimal) + ad-hoc size fix (exclude media-*, align count/size). Not installed.
9fb48d7 Structural fix: snapshot-location convention in AGENTS.md (rule 14) + renumber 14-16 → 15-17
58d2030 AGENTS.md: correct shelter-secrets.json annotation 644→600, dated VERIFIED tag (Enforcer-authorized)
cde08c9 AGENTS.md: add Cluster 1 sections (goodnight verification, morning auto-status, first-session inheritance check, identifier discipline) per maintenance pass 2026-05-29
a7e4cbd Daily log: session 3 — D11 rover-reports retirement + Website 4 SEO

$ git status -sb | head -5
## master
 M CURRENT-STATE.md
```

**No remote configured.** `git remote -v` returns empty. The branch tracks no upstream (`master dafe50b` — no `[origin/...]` tracking ref).

## 2. Push status

```
$ git branch -r --contains dafe50b
(no output)
```

No remote-tracking branches exist at all. `git log --oneline origin/master -3` exits 128 (fatal: bad revision — `origin/master` does not exist).

**dafe50b has NOT been pushed. There is no remote to push to.** The data has not left the machine via git.

## 3. Automatic push mechanisms — exhaustive check

| Mechanism | Check | Result |
|-----------|-------|--------|
| Git remote | `git remote -v` | None configured |
| Crontab (rover) | `crontab -l \| grep rover/rover` | NO CRONTAB MATCH |
| Git hooks | `find .git/hooks -type f ! -name '*.sample'` | Empty — no active hooks |
| OC cron jobs | `cron list` (all, incl. disabled) | 0 jobs |
| Systemd timers | (checked in prior session) | None for this repo |
| AGENTS.md push habit | `grep -i "git push" AGENTS.md` | Only references rover-reports-repo, NOT /home/rover/rover |
| MEMORY.md push habit | `grep -i "git push" MEMORY.md` | No matches for this repo |

**No automatic push mechanism exists for /home/rover/rover.** The only repo with push automation is `/home/rover/rover-reports-repo` (a separate repo with its own remote, used for report mirroring).

## 4. Prior commits containing the flagged files

```
$ git log --oneline --all -- foster-roster-with-contacts-20260528.csv
dafe50b Stage health-check: [...]

$ git log --oneline --all -- sm-fosterers-roster.csv
dafe50b Stage health-check: [...]

$ git log --oneline --all -- FOSTER_LIST_CURRENT_20260608.xlsx
dafe50b Stage health-check: [...]

$ git log --oneline --all -- current-fosters-enriched.json
dafe50b Stage health-check: [...]

$ git log --oneline --all -- current-fosters-raw.json
dafe50b Stage health-check: [...]

$ git log --oneline --all -- current-fosters-v2-merged.json
dafe50b Stage health-check: [...]

$ git log --oneline --all -- v2-contacts.json
dafe50b Stage health-check: [...]
```

**All seven files appear ONLY in dafe50b.** No earlier commit contains any of them.

## 5. .gitignore

```
$ cat .gitignore
cat: .gitignore: No such file or directory
```

**No .gitignore exists.** This is why `git add -A` swept in every file in the workspace — there is nothing filtering out data files, CSVs, JSON exports, binary files, or PII-containing artifacts.

## Summary

- **Data did NOT leave the machine.** No remote exists on this repo. dafe50b is local-only.
- **Root cause:** `git add -A` in a repo with no `.gitignore` committed everything in the workspace tree, including 7 PII-containing foster contact files.
- **Remediation needed:** (1) Rewrite dafe50b to exclude the 7 files (interactive rebase or soft reset + selective re-add). (2) Add a `.gitignore` to prevent recurrence. The files themselves (working data) should stay in the workspace — they just shouldn't be tracked.
