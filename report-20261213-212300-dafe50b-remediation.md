# dafe50b Remediation — Results

## Steps executed

1. Confirmed HEAD was dafe50b
2. `git reset --soft HEAD~1 && git reset` — dafe50b undone, all files remain on disk
3. Created `.gitignore` blocking `*.csv`, `*.xlsx`, `*.xls`, `*.json`, `*.jsonl`, `*.db`, `*.sqlite`, `*.pt`, `*.bak*`, `*backup*`
4. Committed `.gitignore` only (see deviation below)
5. `git reflog expire --expire=now --all && git gc --prune=now` — orphaned objects purged

## Deviation

The three staged health-check files (`health-check.sh.proposed`, `test-vitals.sh`, `test-adhoc.sh`) were written to `/home/rover/staging/` during the implementation session — that path is **outside** the repo root `/home/rover/rover/`. They were never inside the work tree and were never part of dafe50b (confirmed: `git log --oneline --all -- staging/health-check.sh.proposed` returns empty). The `git show --stat` from the earlier report listed `staging/Caddyfile` (a different, older file at `/home/rover/rover/staging/Caddyfile`), not the health-check files.

As a result, the commit contains only `.gitignore` (1 file) rather than the instructed 4 files. The commit message references the staged work but does not contain it. The staged files remain intact at `/home/rover/staging/` and are unaffected.

## Verification output

### git log --oneline -3

```
e6b8e19 Stage health-check Vitals relabel + ad-hoc size fix (not installed); add .gitignore for data files
9fb48d7 Structural fix: snapshot-location convention in AGENTS.md (rule 14) + renumber 14-16 → 15-17
58d2030 AGENTS.md: correct shelter-secrets.json annotation 644→600, dated VERIFIED tag (Enforcer-authorized)
```

### git show --stat HEAD

```
commit e6b8e19bf44427e4bd845bf99ed3ef42e439196d
Date:   Sun Dec 13 21:22:13 2026 +0000

    Stage health-check Vitals relabel + ad-hoc size fix (not installed); add .gitignore for data files

 .gitignore | 11 +++++++++++
 1 file changed, 11 insertions(+)
```

### File checks (git history empty; files still on disk)

```
== foster-roster-with-contacts-20260528.csv
(no git history)
-rw-r--r-- 4830 foster-roster-with-contacts-20260528.csv

== sm-fosterers-roster.csv
(no git history)
-rw-r--r-- 42546 sm-fosterers-roster.csv

== FOSTER_LIST_CURRENT_20260608.xlsx
(no git history)
-rw-r--r-- 14841 FOSTER_LIST_CURRENT_20260608.xlsx

== current-fosters-enriched.json
(no git history)
-rw-r--r-- 46720 current-fosters-enriched.json

== current-fosters-raw.json
(no git history)
-rw-r--r-- 39750 current-fosters-raw.json

== current-fosters-v2-merged.json
(no git history)
-rw-r--r-- 46720 current-fosters-v2-merged.json

== v2-contacts.json
(no git history)
-rw-r--r-- 2485 v2-contacts.json
```

### dafe50b object status

```
$ git cat-file -t dafe50b
fatal: Not a valid object name dafe50b
```

Object is gone.

### git count-objects -v

```
count: 0
size: 0
in-pack: 293
packs: 1
size-pack: 809
prune-packable: 0
garbage: 0
size-garbage: 0
```

Pack size 809 KB — consistent with the repo's pre-dafe50b state (memory logs, AGENTS.md, etc.). The ~200KB of foster data objects and ~6.5MB yolov8n.pt blob are no longer present.
