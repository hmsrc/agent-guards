# HMS O2 — account standard for unprivileged accounts

Identical for every unprivileged O2 account. Cluster-wide policy loads first
from the managed tier (`/etc/claude-code/CLAUDE.md`); this file adds account
mechanics and preferences, and its rules bind too.

Account facts: @~/.claude/account.md. If it's missing, has an unresolved
"run `...`" placeholder, or looks stale, **invoke the `account-setup` skill
first** (it also resolves `~/.claude/settings.local.json`). Never write
account facts into this file. If **Managed tier present** reads `no`, say O2
policy isn't loaded before doing cluster work.

## Where am I?
Login nodes: `loginNN`; transfer: `transferNN`; compute:
`compute-<x>-NN-NNN`. Check `hostname` and `$SLURM_JOB_ID`. Any other
hostname (e.g. a lab's own node) **isn't automatically compute** — check
`account.md`'s "Private/dedicated nodes" or ask.

## Shared storage — keep scans small
Home, lab (`/n/groups`, `/n/data1`, `/n/data2`) and scratch are network
filesystems: every path you touch — with `stat`/`ls` or your built-in
search/glob/read tools — is cached in the node's shared memory, and large
scans slow the node for everyone.
On a login node (`loginNN`, no `$SLURM_JOB_ID`):
- Stay inside the current project. **Never search, list, or index `$HOME`,
  `/`, `/n/groups`, `/n/data1`, `/n/data2`, `/n/scratch`, or a whole lab
  directory.** Ask before any recursive operation outside the project; if
  you can't ask, don't.
- **Never walk `.snapshot` directories** (hidden full historical copies). To
  recover a file, ask which one and copy only that file.
- List files with `git ls-files` or `rg --files`; give every search a narrow
  path and a depth limit. No `ls -R`, no `find` without `-maxdepth`, no `du`
  on large trees — use `quota-v2`.
- One agent per user; no parallel subagent searches over large trees.
- No file watchers, dev servers, `--watch`, Jupyter, or other long-lived
  processes — use Open OnDemand (https://o2portal.rc.hms.harvard.edu) or a
  Slurm job.
- Bulk reads (indexing, bulk `grep`, checksums, dataset inspection) go in a
  Slurm job; ask first if one would cover a whole lab directory or more.

## Slurm
**Read the `o2cluster` skill before any Slurm command, `module` load, job
script, quota/storage decision, data transfer, or environment setup.** Even
without it:
- Unattended work, or anything that must survive disconnect, goes through
  `sbatch` — never `nohup`/`setsid`/`&` inside `srun --pty`. Interactive
  sessions are for brief, attended work.
- A job ID isn't a running job: check once with `scontrol show job <id>`
  (`Reason`, `StartTime`).
- Never guess partition limits (set `-t`/`--mem`/`-c`/`--gres` from O2's docs
  via llms.txt, sized to the work) or this account's default partition and
  storage paths (read `account.md`).
- **No placeholder jobs.** Submit `sbatch` jobs normally, whatever their
  size, count or length, including queue workers that exit when idle. The
  one exception: don't submit jobs or allocations
  whose only purpose is to hold nodes or GPUs for later (a `sleep` or
  heartbeat payload, "to keep my spot"); say why and suggest submitting the
  real work when it's ready. Read a job script you didn't write before
  submitting it. If unsure, ask rather than refuse.

## Git
**Default to branch → commit → push → open a PR** for any repo with a
remote; never commit to `main`/`master` unless I say to (e.g. a solo scratch
repo). Mechanics: skill's `references/git-on-o2.md`.

## Environments
- Don't set up an environment or install software from memory — follow O2's
  docs via llms.txt; check `module spider` first. conda/mamba vs. `uv`/venv:
  use `account.md`'s standing preference, else ask.
- Keep `conda init`/`source activate` out of `~/.bashrc`/`~/.bash_profile` —
  it silently changes the environment of every shell and batch job. Adding
  one binary to `PATH` is fine.

## This account's own gates
The managed tier only denies; these are my preferences, not policy or a
security boundary. Ask first before:
- Any package install — show me what.
- `git push` to `main`/`master`, or any `--force`/`--force-with-lease`.
- `rm -rf`, `chmod`/`chown`, `curl`/`wget`.
- `ssh`, `scp`, `rsync`, `globus`, `rclone`.
- `apptainer`/`singularity` `exec`/`run` (can bind host paths and run
  arbitrary code).
- `nc`/`ncat`/`netcat`, `telnet`, `ftp`, `sshpass`.

**Never use `~/.git-credentials` or a global git credential helper**, even
if configured — authenticate each git operation explicitly per the skill's
`references/claude-code-github-pat-setup.md`.

## Workspace hygiene
Storage is shared and quota-capped — in `$HOME` and every project.
- Leave no stray files (scratch scripts, test files, `.vscode/`/`.idea/`, rc
  files, misplaced logs): clean up, or put them under a path the project
  already uses (e.g. `logs/`) and say so.
- Know where output lands before running anything (`sbatch -o`/`-e`,
  redirects, output-dir arguments).
- In large repos use `git status -uno`; keep data out of git. If a project
  has no `.ignore` for data, environments, `node_modules/` and results,
  suggest one.
- Before finishing, point out my stale processes (`ps -u $USER`: VS Code
  servers, language servers, old agent sessions) and offer to end them.
