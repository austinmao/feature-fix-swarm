# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
on a per-skill basis. Each skill in `skills/` carries its own version field in
its SKILL.md frontmatter; this CHANGELOG aggregates user-facing changes across
all skills.

## Unreleased

### Fixed (2026-10-26, run worktrees and drive resume env)

- `gsd-run.sh` created the run worktree with `git worktree add --detach`, so every
  `execute-phase` run died at gsd-executor's mandatory pre-commit assertion ("FATAL: refusing to
  commit -- HEAD is detached"). The run worktree is now created on a dedicated branch
  `ffs/runs/<run-id>`; a leftover branch of that name with no worktree fails closed (rc 78).
  An already-registered worktree is reused, and a detached one left by older code is attached to
  that branch at its current commit (if the branch exists at a different commit, rc 78).
- `drive.sh resume` dropped `GSD_PLANNING_SYNC`, `TMPDIR` and `GSD_EXTRA_WRITABLE_WORKTREE`
  (reconcile relaunches then tripped the planning-divergence guard and moved the sandbox temp
  root). They now join `RESUME_ENV_KEYS`; a key unset at `start` is saved as JSON `null` and unset on resume, while a
  key absent from an older state file leaves the caller's environment untouched, and a saved `TMPDIR` that no longer exists is dropped with a
  `DRIVE:tmpdir-missing` line; `GSD_PROJECT` was already restored from the state file.
- `GSD_PLANNING_SYNC=repo` overwrote the run worktree's phase dir on every launch, including a
  `GSD_RESUME=1` relaunch, turning committed `*-SUMMARY.md` files into working-tree deletions that
  the safe-resume gate then refused. When the worktree HEAD already contains every repo file
  byte-identical (a committed superset), the worktree phase dir has no uncommitted changes, and
  every extra committed file is an allowlisted run output (`*-SUMMARY.md`, `*-BASELINE.md`,
  `*-VERIFICATION.md`, `*-evidence.json`, `*-UAT.md`, `*-REVIEW.md`, `*-CONTEXT.md`,
  `*-RESEARCH.md`, `.continue-here.md`, `WALL-RESIDUALS.md`), worktree-only run outputs are kept
  and the copy is skipped; anything else (e.g. an extra `*-PLAN.md`) forces the copy. On a skip
  `GSD-RUN:PLANNING-SYNC direction=repo phase=<slug> skipped=worktree-superset` is printed.

### Changed (2026-11-25, a set GSD_PROJECT with no phases dir fails closed)

- `plan-wall.sh --run` exits 2, and `review-gate-command.sh` returns REVISE, when
  `GSD_PROJECT` is set but `.planning/<project>/phases` is missing or the value is not one
  path segment. Before, both used `.planning/phases`, so a wrong name checked another
  project. Unset or blank still means the root, and an explicit `--run` root still wins.

### Changed (2026-11-25, the default evidence store is checked against every enclosing checkout)

- `gates.py` refuses the default store when any checkout around it tracks something in
  the store directory, also under a folded name, and when the store directory is itself
  a checkout that tracks files. Before, only the innermost checkout was asked, so an
  outer branch could write into a nested one.
- A default store reached through a symlink (the directory or the file) is refused. To
  keep the store elsewhere, set `GATES_STORE`.
- The check no longer lets git fetch missing objects, and refuses an incomplete listing.
- If git cannot list an enclosing checkout, the default store is refused. Repair that
  checkout or set `GATES_STORE`.
- The check reads the index only; `docs/configuration.md` names what it cannot see.

### Changed (2026-11-25, review-gate --file reviews exactly the named path)

- review-gate 1.20.5 takes everything after `--file` as one path, spaces included, so
  `--file` comes last. The path is exact, not a pattern. A path git does not track now
  fails the gate. Before, `--file notes v2.sql` reviewed `notes`, `--file [test].sql`
  could review `t.sql`, and an untracked path passed with nothing reviewed.
- `review-tier.sh` sizes what the gate reviews: top-level `.planning/` and
  `spike-results/` files no longer count, so with only those staged it sizes the whole
  work tree, and a file moved out of them counts as new. A `--file` that selects no
  change, or a missing `security-surface.sh`, is `standard fail-safe`, not `light`.
- The base-tip snapshot path no longer depends on `CDPATH`, a `cd` function or a zsh
  `chpwd` hook.

### Changed (2026-11-25, review-gate never auto-closes a finding that changed)

- `review-gate-command.sh` snapshots the findings queue before the review and closes a
  residual only if its stored record still matches. Before, a finding re-opened,
  re-tagged or adjudicated during the review was closed as `fix`. With a `gates.py`
  that lacks the guards it warns and closes nothing.
- `findings-queue resolve` gains `--if-unresolved` and `--expected-record-sha256`, and
  refuses any extra positional, so a mistyped guard returns 2 instead of resolving.

### Changed (2026-11-25, review-gate covers the whole change)

- review-gate 1.20.4 covers the whole repository from any directory, in every mode
  except `--file`. Before, a run from a subdirectory covered only that subdirectory.
  Only the top-level `.planning/` and `spike-results/` directories are left out, also
  under `GIT_LITERAL_PATHSPECS` or `GIT_ICASE_PATHSPECS`.
- A `.gitmodules` `ignore` setting no longer hides a submodule bump from the diff or
  the tier.
- `review-tier.sh` checks a moved file under its old and its new name, reads file
  names unquoted and as bytes, and `--file` compares with HEAD, as the reviewed diff does.

### Fixed (2026-11-25, cloud delegation: close-out round)

- `/swarm` skill 2.2.12: every cloud command is complete in itself (no `ROOT` shell variable
  carried between commands). `plan` (now with `--run`) and `start` take
  `--root "$(git rev-parse --show-toplevel)"`, so a linked worktree is refused as
  `NOT_MAIN_WORKTREE` again and no work is started on the main worktree's branch; every
  `status` call takes the main worktree (`git worktree list --porcelain | sed -n '1s/^worktree //p'`, not the parent of the common
  directory, which is another repository's top level when the git dir is separate),
  so a first run from a linked worktree reads the right ledger, gets `LEDGER_MISSING` and
  goes local under `auto` and `prefer`. The proof now covers refusals of `start` too, and
  every answer other than `LEDGER_MISSING` (`NOT_A_REPO` and `BAD_ROOT` included) runs
  nothing and tells the operator to rerun without `--cloud` when no run with this id is active; there is no local fallback for
  `NOT_A_REPO` any more. The skill also says where the run id comes from (chosen and printed
  in step 1 with a valid example, reused on a retry or resume, asked for when unknown) and
  gives exits other than 0 and 3 of `plan`, and exit 2 of `start`, a rule: relay stderr, run
  nothing, stop.
- A no-flag test pins that the landed-base proof reads the merge base and never the branch: with
  the proof read from `HEAD`, the four golden comparisons would have been silently skipped on
  this PR (and still green with `CI=1`); now one test fails.
- The no-flag comparison's tests of the fail-in-CI arm name the outcome (`fail`, `skip` or
  `ok`) instead of `pytest.raises(pytest.fail.Exception)`, which let a skip escape and
  report the test as skipped. Turning the arm into a skip now fails three tests.
- The macOS sandbox step's skip guard fails on any skipped test, not only on a reason that
  names the sandbox, except four allowlisted host conditions (no pasteboard, no node, no
  terminal device, running as root), and it fails when no test ran at all (an empty or
  foreign report, or one whose only tests are allowlisted skips). A test checks the allowlist
  against the literal skip reasons in the three cloud test files; a skip written in another
  form (a variable, `importorskip`) is not seen by that test, but the guard still fails on it
  in CI.
- `resolve_root` refuses an explicit empty `--root` (`BAD_ROOT`, exit 2) instead of reading it as the working
  directory, so an empty `--root "$(git rev-parse --show-toplevel)"` outside a repository can no longer reach another
  repository's run.
- Cloud review no longer obeys the repository's rung breaker. Once `cloud-review.sh`
  pins the repository store, 20 recorded failures of the requested rung in any other
  review made it skip that rung and answer with another model, which a cloud review
  never accepts (`review-model-downgraded`, one retest spent). The script now treats
  no rung as tripped; the rows are still recorded and the breaker still serves local
  reviews.

### Fixed (2026-11-24, cloud delegation: round 8)

- Grant checks read the grant store of the `--root` repository, not the caller's
  working directory. Every `gates.py` call of the dispatcher (`plan --run`, `start`,
  the orchestrator, `resolve --action accept-deps`, `cleanup --remote`) and the
  `loop-round` of the review now run with `--root` as the working directory, so
  a grant recorded in another checkout no longer authorizes `cleanup --remote` or
  a push for this one. An absolute `GATES_STORE` works as before; a relative one
  is relative to `--root`. `cloud-review.sh` pins the store it resolved before it
  enters its scratch directory. Grant from the `--root` repository; `/swarm`
  skill 2.2.8 says so.
- A scanner-positive task id is `SECRET_IN_PROMPT` however it is reached. `plan` and
  `start` scan the ids as written before normalization, so a flagged id that is also
  a duplicate or an invalid id no longer ends as `TASK_ID_DUPLICATE` or
  `TASK_ID_INVALID` (exit 2, which the skill had no rule for, so a retry that added an invalid id left the decision to the model; `TASK_ID_DUPLICATE` is an exit-3 refusal that `/swarm` answered by running every task locally). A benign
  duplicate id is still `TASK_ID_DUPLICATE`. `/swarm` skill 2.2.9: a refusal from
  `plan` falls back to local only when `status --run <run>` reports
  `LEDGER_MISSING`; otherwise the run may already be active and nothing runs.
- A `needs-secret` entry that is not a valid name is refused as `TASK_INVALID` without
  echoing it: the message gives the task id and the entry position only. It used to
  quote the whole entry, and a pasted value that the scanner has no pattern for
  reached stderr through `plan` and `start`. The `est` annotation error no longer
  quotes its value either, and neither do the two `tier` errors (a free-text `tier`
  next to a valid `model_request` used to be quoted in the conflict message). The
  remaining messages are fixed text, except `TASK_ID_INVALID` and `DEP_UNKNOWN`, which quote an unflagged task id or
  dependency name because they must name the task (a flagged id is refused before any message is built). A `tier` or a
  `model_request` name that is not a string is a `TASK_INVALID` error instead of an uncaught `TypeError`.
- Admission never moves an existing remote task branch. The admit push is leased to
  an absent ref (`--force-with-lease=<ref>:`), so when two clones reuse a run and task
  id and one branch is an ancestor of the other's base, the second no longer
  fast-forwards it. A remote branch at exactly the wanted OID is still accepted on
  retry (no push, no creation credit); one at another OID is `branch-conflict`.
- `cloud-review.sh` reports `UNAVAILABLE` (exit 3), not `cap`, when the round accounting
  fails for a store reason, such as a default evidence store that became tracked by git.
  Exit 1 of `loop-round` is a cap only when `gates.py` also printed its `LOOP-CAP:` line.
  The script prints one sanitized `CLOUD-REVIEW-REASON:` line and the dispatcher shows it
  in the `review-unavailable` detail.
- The no-flag test (`tests/test_swarm_cloud_noflag.py`) resolves its baseline from
  `origin/main` only. It no longer reads the obsolete stacked remote-tracking ref, so
  a checkout that kept that ref and one that pruned it compare against the same text.
  When the cloud work is already on the base the comparison items retire only if the
  base tree itself carries the dispatcher and the skill's cloud block; a CI run
  without that proof fails instead of skipping.

### Changed (2026-11-25, review-gate diffs and finds helpers by exact name)

- review-gate 1.20.3 `--all` diffs, and picks its tier, against `origin/main` (else
  the branch `main`) by exact ref name. Before, it used whatever `main` resolved to,
  so a local `main` ahead of `origin/main` no longer hides commits.
- In every mode the gate ends with `GATE: FAIL` when git cannot compute the diff (no
  base branch, no common history, no commit yet, a path outside the repository);
  before, that read as "Nothing to review".
- `adversary-host.sh` resolves its directory once when it is sourced, so `gates.py`
  and `model_requests.py` are found from any working directory, also in zsh.

### Changed (2026-11-24, review-gate takes its runtime from the base tip)

- review-gate 1.20.2 loads its helpers from the tip of `origin/main` (else the
  local `main`) instead of the merge-base. A branch that has not been rebased now
  gets main's current helpers; fetch first if `origin/main` is stale. `origin` must
  be the repository the change merges into, with a protected `main`. If that tip has
  no FFS runtime, the gate uses the user-scope install (`bash setup.sh --scope user`)
  and is blocked without one, even when the fork point had a runtime.

### Changed (2026-11-24, the ship seam is described as advisory)

- gsd-core 1.15 runs `workflow.code_review_command` after the PR exists and
  continues whatever it returns. feature-implement 2.23.2, `docs/commands.md` and
  the seam's comments no longer say that it walls ship; feature-implement checks
  the `ship:gsd` grant itself, like every other operator-gated action.

### Changed (2026-11-24, review-gate stops when the evidence store is refused)

- review-gate 1.20.1 ends with `GATE: FAIL` when `gates.py` refuses the evidence
  store, instead of trying another runtime or continuing without the skip-list,
  review meter and intent check. A runtime without `findings-queue` still falls
  back. The queue is listed once instead of twice.

### Changed (2026-11-21, review-gate keeps the reviewed branch out of its own runtime)

- review-gate 1.20.0 reuses one base-ref runtime snapshot per commit, kept under
  `<git-common-dir>/ffs-trusted/`, instead of extracting a new temporary copy in
  every block. Snapshots unused for 7 days are removed; a read-only git dir falls
  back to a temporary copy (#293).
- The user-scope install now ships `adversary-host.sh`, `run-bounded.sh`,
  `review-tier.sh` and `security-surface.sh`, and `adversary-host.sh` finds
  `gates.py` and `model_requests.py` in that layout, so the fallback runtime works
  when the base ref has no FFS runtime (#292). Existing unmanaged copies are
  reported as collisions; rerun `setup.sh` with `--adopt-collisions` to replace them.
- The Claude reviewer runs from an empty directory with `--setting-sources user`,
  so the reviewed repository's `.claude/settings.json` and `CLAUDE.md` do not load.
- Inline Python in the gate path runs with `python3 -I`, so modules in the
  reviewed repository root are never imported.
- The review diff and `review-tier.sh` ignore the reviewed branch's
  `.gitattributes` (`GIT_ATTR_SOURCE` set to the empty tree, git 2.40 or later), and
  the diff skips textconv and external diff drivers. `review-tier.sh` never picks the
  light tier when a changed file is binary.
- `gates.py` refuses a default evidence store that is tracked by git, including a
  committed symlink or a case variant of `.feature-fix-swarm`. The manifest and `vendor/`
  files a project-scope install commits there are allowed.
- The tracked-store check also covers Unicode spellings of the directory, checkouts whose
  git dir is not named `.git` (bare-repository worktree, submodule, `--separate-git-dir`)
  and inherited `GIT_DIR`-style variables. It stops when git cannot answer inside a
  checkout, and its message no longer suggests `git rm --cached`, which kept the file.
- `clean_code_metrics.py` runs `crapper` and `dryer` only from absolute paths
  outside the reviewed checkout.

### Fixed (2026-11-21, cloud delegation: round 7)

- `start` now always prints `CLOUD:local tasks=<ids>`, with an empty value when
  no task is local. `/swarm` skill 2.2.6 runs locally only the ids that line
  names, never the groups of the earlier plan: `start` routes again, and under
  `auto` host pressure can move a task between the two calls, which would run it
  both locally and in the cloud. With no line, or one it cannot parse, it runs
  no local task and reports. Without `--cloud` nothing changes.
- `cleanup` deletes a task branch (local or `--remote`) or the integration ref only
  when the ledger proves the run created it: the admit journal records `created`
  once the push of a branch it saw absent is confirmed, and the initialization
  record carries `integration_ref_created`. The admit intent (recorded before
  the scan and the push) no longer counts. Any other ref, such as a branch that
  existed before the run or one left by an abandoned, scan-refused task, is kept
  and printed `CLOUD:cleanup-kept ref=... (creation not confirmed)`; cleanup does
  not fail. `start` no longer adopts an existing integration ref: it refuses with
  `INTEGRATION_REF`, or `INTEGRATION_REF_UNCONFIRMED` (exit 78) when an identical
  retry of a crashed start finds one. Runs started by an earlier build have no
  proof, so `cleanup` keeps their refs.
- The admit journal now records that the run created the local task branch right
  after the update-ref and before the push, and a retry after a failed push keeps
  that proof, so `cleanup` removes the branch instead of printing `creation not
  confirmed`. The remote proof still needs a push that reports a new ref
  (`git push --porcelain`, flag `*`): another clone that created the branch first
  makes the push "up to date" and leaves the ref to its owner. A remote branch
  whose creation acknowledgement was lost is still kept. `/swarm` skill 2.2.7.
- The `INTEGRATION_REF_UNCONFIRMED` (exit 78) message no longer suggests
  `git update-ref -d <ref>`, which follows a symbolic ref and deletes its target.
  For a symbolic ref it says to inspect the target and remove only the symbolic
  ref (`git symbolic-ref --delete <ref>`); for a plain ref it prints
  `git update-ref --no-deref -d <ref> <inspected-oid>`.
- An identical retry of `start` whose orchestrator restart fails (the spawn raises
  `OSError`) adds `orchestrator=restart-failed` to the `RUN_EXISTS` refusal
  instead of silently dropping the error; the ledger and the local claims are
  unchanged and the same retry tries again. The token now carries the errno name
  (`orchestrator=restart-failed cause=ENOENT`, or `OSERROR` when the exception has
  no errno; never the message, which can hold a path). `/swarm` skill 2.2.7 reports it and ends there: no
  `reconcile.sh` (the run has no lifecycle record to restart), no task, and the
  identical `start` may be repeated once the cause is fixed.
- `/swarm` skill 2.2.7: `CLOUD-REFUSED: SECRET_IN_PROMPT` from `plan` (or `start`)
  ends the invocation. The skill relays the redacted refusal and dispatches
  nothing, cloud or local, under `auto`, `prefer` and `required` and under
  `--dry-run`; the local fallback of the other refusals no longer applies. A
  retry of an already started run with an edited batch is refused by `plan`
  before `start` can say `RUN_EXISTS`, and its unchanged tasks may be running in
  the cloud.
- `/swarm` skill 2.2.7 handles `start` exiting 78 (`CLOUD-ERROR` on stderr, for
  example `INTEGRATION_REF_UNCONFIRMED`): it relays stderr, runs no task, cloud or
  local, and stops for the operator to inspect before another `start`.
- `plan` scans every task id right after normalization, as `start` does: a
  scanner-positive id is `SECRET_IN_PROMPT` (exit 3) and is never printed, so
  the required plan step no longer exposes one.

### Fixed (2026-11-20, cloud delegation: round 6)

- A retried `start` for an existing run id ends `RUN_EXISTS ... batch=same`,
  `batch=other` or `batch=unknown`, and no longer offers `local=<ids>`: the
  local tasks the first attempt claimed are reported as `local-claimed=<ids>`,
  because that caller may already have started them. `/swarm` skill 2.2.6 must
  not start a claimed local task again without the operator's confirmation, and
  runs none of the local groups that contain one until the operator says which.
- The batch digest covers the ordered input, `depends_on` included. A changed
  order, a changed dependency or `--sequential` is `batch=other`.
- An identical retry that finds an active run with no orchestrator starts one
  and adds `orchestrator=restarted` to the refusal. `/swarm` runs `reconcile.sh`
  only when that token is absent and the orchestrator is dead.
- `start` holds the orchestrator lock while it reserves the run, creates the
  integration ref and commits an initialization record. A start that loses a
  race gets `RUN_EXISTS`. `orchestrate` on a run with no initialization record
  (also one made by an earlier build) refuses with `RUN_NOT_INITIALIZED`; an
  identical retry of `start` finishes a run this build left uninitialized.
- `start` scans every task id, local ones included, before it stores or prints
  one. A match is `SECRET_IN_PROMPT` and names the scanner class, never the id.
  Route errors that quote a flagged task id or dependency name also print the
  class instead.
- `cleanup` deletes only refs the run ledger accounts for, each at its recorded
  OID (a compare-and-delete). A ref with no recorded OID is kept and printed as
  `CLOUD:cleanup-kept ref=... (reason)`. A ref that moved gives
  `CLEANUP_INCOMPLETE` and keeps the ledger. `--remote` deletes task branches
  with a lease on the recorded OID and never deletes a remote `integration`
  branch. A ref name the scanner flags prints as `[withheld sha256:<12 hex>]`.
- The fixed launch clone is built in a private staging directory
  (`.ffs-cloud-new-*`) and published by a no-replace rename. It is retired by a
  rename into `.ffs-cloud-old-*` and a device and inode check before it is
  deleted. The marker is written atomically and exclusively. A launch killed
  part-way is recovered without operator action: only empty own staging
  directories, an empty own marker and own marker temporary files are removed.
  A non-empty `.ffs-cloud-new-*` directory left by a killed clone is kept and
  needs manual removal. New refusal reasons: `MARKER_UNRECOGNIZED`,
  `MARKER_EXISTS`, `MOVED_AWAY`. A libc without `renameat2` falls back to a
  check followed by a plain rename.
- Replay parks the task (`merge-conflict`) when an older process already moved
  the integration ref and the approval has no reviewer-model evidence, instead
  of recording the move. Reset the ref to the ledger tip, then
  `resolve --action retest`.
- The candidate import fetches objects only (no destination ref), then installs
  the ref with `update-ref --no-deref` as a compare-and-swap. A symbolic ref or
  a moved ref ends `candidate-ref-conflict` and is never written through.

### Fixed (2026-11-20, cloud delegation: round 5b review)

- A failed stale re-review (even a transient reviewer outage) no longer ends
  `resolve --action retest` when both operator retests were already spent
  before it. The first `review-stale` records the retests used so far
  (`review_stale_base`) and the limit of two counts from there, still on the
  bounded stale meters (attempt 3 to 5). Older ledgers default the base to 0.
- The rollback of a failed `start` (no integration ref, or a failed `tasks.json`
  write) frees the run id last. Under the run lock it removes only what that
  invocation created, `tasks.json` first and the ledger last, and it keeps the
  lock file, so a concurrent start of the same run id can no longer lose its
  `tasks.json` or lock.
- A retried `start` for an existing run id reports `batch=same` only when the
  whole batch matches the first attempt: `start` now stores the first attempt's
  full task id set (cloud and local) and a content digest in the run ledger
  (`batch`). A superset, subset or edited batch is `batch=other`, so extra
  cloud-eligible tasks can no longer be sent to run locally (even under
  `--policy required`). A ledger written before this field gives
  `batch=unknown`. `/swarm` skill 2.2.6 describes the exact-match rule.
- A `git clone` killed at its transfer timeout no longer wedges every later
  fixed-clone launch with `CLONE_PATH_INVALID`. The dispatcher now creates the
  clone directory itself (a plain exclusive `mkdir`; the round 6 entry above
  replaces it with a staged claim) and writes an ownership marker beside it, `<parent>/ffs-cloud-launch-claude.ffs-owned`, naming the directory's
  device and inode, before it clones. Stale-clone cleanup and the exit-path
  delete accept a directory only with that proof; an unmarked directory still
  ends `CLONE_PATH_INVALID` and is never deleted. **Operator action:** the
  marker moved out of `.git/`, so an existing clone at that path (hand-made, or
  from an earlier release) must be removed once with
  `rm -rf <parent>/ffs-cloud-launch-claude`.

### Fixed (2026-11-20, cloud delegation: external review findings)

- `start` removes the run ledger it reserved when it cannot create the
  integration ref (for example a symbolic ref sits there), so a retry is a fresh
  start and no longer reports a run that never got an orchestrator as started.
- `review-stale` (an old approval without reviewer-model evidence goes back
  through review) no longer spends one of the operator's two review retests. It
  counts in its own `review_stale` field and runs on its own bounded review
  meters (attempt 3 to 5).
- The candidate import refuses (`candidate-ref-conflict`) when the candidate ref in
  your repository is a symbolic ref, so `fetch` can no longer create the branch
  a dangling symref points at.
- A secret-scanner failure while listing `claude/*` refs no longer flags every
  ref name as secret-shaped. The launch ends `SNAPSHOT_FAILED` and starts
  nothing (so a hash-only snapshot cannot turn old refs into candidates later);
  a poll returns `unknown` (`REF_SCAN_REFUSED`) and retries without parking the
  task.
- The fixed launch clone is deleted on exit only with the ownership proof
  described below; a directory that appears at the path before `git clone`
  runs is left alone.
- The fixed launch clone (`FFS_CLOUD_CLONE_PARENT`) can no longer delete the
  operator's checkout. The resolved child `<parent>/ffs-cloud-launch-claude`
  is compared, real path and case-folded, against the repository root and every
  `git worktree list` entry in both directions; an overlap, an unknown root or
  an unreadable worktree list ends `CLONE_PATH_INVALID`. An existing child is
  deleted only when the ownership marker beside it names it (see the
  killed-clone entry below); any other existing directory also ends
  `CLONE_PATH_INVALID`.
  The `INSIDE_REPO` parent check is case-folded as well. **Operator action:**
  an existing unmarked clone at that path (made by hand for the trust dialog,
  or by an earlier release) must be removed once by the operator.
- The launch clone is made with `--no-checkout`. The pinned branch OID is
  verified first (`BRANCH_OID_MISMATCH` leaves nothing checked out), then that
  commit is checked out with `core.hooksPath` disabled and with user and system
  git config disabled, so no hook or filter driver runs.
- `SCANNER_VERSION` is now 4 (the `SECRET KEY` armor rule landed without a
  bump): history verdicts cached as clean by version 3 are rescanned, so an
  ancestor cached before `PGP SECRET KEY BLOCK` was recognised can no longer
  reach the launch clone.
- The ancestry scan refuses a shallow repository (`shallow-repository`) before
  it accepts or writes any cache verdict: it could not see history that the
  fresh clone from origin contains.
- Incoming `claude/*` ref names go through the secret scanner before the launch
  snapshot, a bind or any ledger write. A matching name is dropped from the
  candidate pool and stored in the snapshot as a hash only; a new matching
  result ref parks the task as `needs-operator` / `ambiguous-candidates` with a
  fixed reason that never carries the name.
- Dispatcher-owned refs are never written through a symbolic ref. Creating the
  integration ref or a task branch uses `update-ref --no-deref` against an
  absent ref (an existing symbolic ref makes `start` fail); moving the
  integration ref refuses a symbolic ref (`git-error`) and uses `--no-deref`;
  cleanup deletes refs with `--no-deref`, so a symbolic ref can no longer move
  or delete another branch such as `main`.
- Dependency-file detection (`_dep_kind`) folds case on file names and
  patterns: `Package.json`, `PACKAGE.JSON` or `Requirements-Dev.TXT` in a new
  directory is a dependency file (a case-insensitive checkout opens it as the
  real manifest, install scripts included) and stops at `dependency-change`.
- `fence-data.sh` propagates read, transform and write failures: `fence_neutralize`
  returns 1 and `fence_data` returns non-zero without the closing delimiter.
  `cloud-review.sh` treats any prompt-assembly failure as `UNAVAILABLE` (exit 3)
  and never calls the reviewer, so a review can no longer approve a diff the
  reviewer did not receive.
- `start` on an existing run id ends `RUN_EXISTS ... batch=same [local=<ids>]`,
  `batch=other` or `batch=unknown`. (Superseded: the round 5b entry above makes
  the match cover the whole first batch, so a superset is `batch=other`, and the
  round 6 entry above replaces `local=` with `local-claimed=`.)
  `/swarm --cloud` (skill 2.2.2) reconciles a `batch=same` run and, on any other
  answer, stops and never starts those cloud tasks again under a new run id.
- `/swarm --cloud` (skill 2.2.1) no longer treats `CLOUD-REFUSED: RUN_EXISTS` as
  "run every task locally". A retried `start` whose first acknowledgement was
  lost now reads `status --run <run>`, reports the existing run, runs
  `reconcile.sh` once if the orchestrator is dead, and runs no task of that run
  locally; a run id that belongs to other work stops and asks the operator.
- Resume no longer trusts an approval recorded before the reviewer-model check.
  A task found in `reviewed` or `verified` whose `review` record lacks matching
  `model` and `requested_model` goes back to `collected` (new ledger event
  `review-stale`, a fresh round meter, `review` and `verify` cleared) and is
  reviewed and verified again; an unfinished `integrate` journal entry for such
  a task is re-planned instead of applying the ref move. An integration that
  already moved the ref is only recorded, never undone.
- The merged-tree retest result (`test_rc`, `test_log_sha`) is persisted in the
  `integrate` journal entry. Crash recovery records it in the integration
  history instead of the candidate's own verify log (older journal entries
  without it keep the old fallback).

### Fixed (2026-11-20, cloud delegation: four verified gaps)

- `/feature-implement` and `/task-swarm` now refuse `--cloud` (any form:
  `--cloud`, `--cloud=auto|prefer|required`) and `FFS_CLOUD`. A marked
  `ffs:cloud-deferred` block ahead of the init gate prints one line saying cloud
  delegation for that skill arrives in a later release and that `/swarm --cloud`
  is available now, then stops. Nothing else in either skill changes
  (versions 2.23.3 and 3.3.2; 2.23.3 is the merge bump over main's 2.23.2, which carries main's own change; originally 2.22.3). The no-flag test now compares both files with the
  base outside that block and the version line.
- The cloud review no longer passes a downgraded reviewer silently.
  `adversary-host.sh` records which model answered
  (`ADVERSARY_LAST_REQUESTED_MODEL`, `ADVERSARY_LAST_ANSWERED_MODEL`);
  `cloud-review.sh` prints it on a `CLOUD-REVIEW-MODEL:` line and the ledger
  `review` record carries `model` and `requested_model` (older records without
  them stay valid). An `APPROVE` from a model other than the requested
  judgment-tier model ends in `needs-operator` with `review-model-downgraded`;
  an unreported model ends with `review-model-unknown`. Both clear with
  `resolve --action retest` or `reject`. The opposite-vendor rule and
  `FFS_CROSS_VENDOR_FALLBACK=off` are unchanged.
- A blank (empty or whitespace-only) verify command can no longer reach
  `verified`. The router refuses the task (`VERIFY_CMD_MISSING`: a typed refusal
  under `required`, stays local under `auto` and `prefer`) unless a non-blank
  `config.verify.cmd` exists, and `cloud_collect.verify` refuses a blank command
  with `needs-operator` / `verify-cmd-missing` instead of running `bash -c ''`.
- A candidate on the task's own result branch
  (`claude/ffs-<run>-<task>-<nonce8>`, or a manifest carrying the task's nonce)
  whose manifest is present but invalid now ends in `needs-operator` with
  `manifest-invalid` and the validator's error code in the detail, instead of
  being polled until the 12 hour deadline. Only `abandon` clears it. A foreign
  `claude/*` ref that merely is new, and a branch with no manifest, still go back
  to polling.

### Changed (2026-11-20, cloud delegation: first live runs of the Claude backend)

- Live runs with Claude Code 2.1.329, one trivial docs task, Claude backend only.
  A result passed every gate and reached `ffs/cloud/<run>/integration` in under
  3 minutes. `docs/cloud-delegation.md` has a "Live verification" section with
  what was and was not checked.
- `claude --cloud` refuses to run without an interactive terminal, so the Claude
  backend starts it on a pseudo-terminal. This is undocumented provider
  behaviour and can break on a client update.
- The client shows its folder trust dialog for the launch clone. FFS never
  answers it; a launch that meets it ends `failed` (`CLI_EXIT BLOCKED_DIALOG`).
  Set `FFS_CLOUD_CLONE_PARENT`, clone the repository to
  `<parent>/ffs-cloud-launch-claude` and accept trust once in a real terminal.
  `cloud-dispatch.sh probe-claude --dir <path>` shows the first screen without
  creating a session. The quick start now lists these steps in order.
- The worker contract states the `tests_run` item shape,
  `{"cmd": ..., "rc": ...}`. A live worker wrote strings and failed the
  manifest check.
- A candidate branch with the right name and nonce but an invalid manifest was
  logged and polled again until the deadline. That gap is closed above.
- Not verified live: the Codex backend, whether `--model` and `--effort` take
  effect under `--cloud`, more than one task, dependencies between tasks, the
  installed `/swarm --cloud` skill path, secrets modes, restart driven by
  `reconcile`, and a client stuck on a screen other than the trust dialog.
- `cleanup --remote` does not delete the provider-created `claude/ffs-*` branch;
  delete it by hand. A run whose task never binds stays `active` and `cleanup`
  refuses it until the task is abandoned. The review output is not kept in the
  run directory; only the verdict record is in the ledger.

### Fixed (2026-11-21, model-fallback legacy 5-1 pins)

- `model-fallback.sh` now decides availability and recovery per pinned model id: a config still pinned to a dead `claude-fable-5-1` is demoted to opus even when `claude-fable-5-2` answers, and a marker's 5-1 original is held (not restored) until 5-1 itself is available.

### Fixed (2026-11-19, reconcile relaunch on macOS bash 3.2)

- The launchd reconcile job could not relaunch runs on stock macOS bash 3.2 (`mapfile` is missing there, so the relaunch failed after the budget was charged). It now relaunches stale runs as designed, a behavior change for anyone with the agent installed.

### Changed (2026-11-20, review-gate runs helpers from the base ref)

- review-gate 1.19.0 no longer executes FFS helper code from the tree it reviews.
  Each fence evaluates the new `scripts/gsd/trusted-runtime.sh` as committed on the
  merge-base with `origin/main` (else local `main`), which copies `lib/`, `scripts/` and
  `skills/` from that commit into a temporary directory. `adversary-host.sh`,
  `review-tier.sh`, `socratic-slice.sh`, `gates.py` and `clean_code_metrics.py` then
  run from that copy, so a branch that edits them cannot change its own review. The
  `gates.py` ladder is now the base-ref copy, then `~/.claude/lib/feature-fix-swarm/`.
  Without an FFS runtime on the base ref, the pre-check stops the review.
- The Pass 3 metrics advisory is computed and printed in the Capture-diff block,
  so it no longer depends on shell variables surviving between blocks (#284).
- `setup.sh --reconcile-consumer` now ships `lib/clean_code_metrics.py` (#290).

### Added (2026-11-19, clean-code metrics advisory)

- `lib/clean_code_metrics.py`: review-gate Pass 3 now gets an advisory block when
  the optional `crapper` and `dryer` tools are installed. It reports functions whose
  cyclomatic complexity is new or grew to 10 or more, and duplicate blocks
  (similarity at least 0.8) that touch the diff. Tool output goes to a temporary
  directory, and one 90-second budget bounds the whole run. Findings are at most
  MEDIUM and never block. Absent tools print nothing.
- `scripts/gsd/deps.sh` lists both tools as optional; `docs/dependencies.md`
  documents where FFS finds them (`PATH`, `FFS_UB_TOOLS_DIR`, `~/.local/share/ub-mode`).

### Changed (2026-11-19, write-time clean-code rules)

- gsd executors now load `testing-policy` through `agent_skills.gsd-executor` in
  `templates/gsd-config.base.json` (gsd-core self-load; user- and project-scope paths,
  resolves on Claude and Codex). Only newly seeded projects get it: spec-decompose
  skips seeding when `.planning/PROJECT.md` exists, so an existing
  `.planning/config.json` needs the `agent_skills` entry added by hand (#286).
  New `testing-policy` §7 gives the executor five rules before it writes: one decision
  in one place, subtract before adding, check data where it enters, fix the cause,
  and keep new functions under cyclomatic complexity 10. The "mock-call counts"
  anti-pattern now reads "would still pass if the code returned nothing".
- `/feature-implement --adhoc` appends the §7 rules to the `/gsd-quick` task string,
  because adhoc runs have no seeded config.
- The plan wall also flags steps that add a new path beside an old one without
  naming the old path they retire.
- Removed duplicated helpers found by a duplication scan: authority table checks and
  decision enumeration (`run_state/state.py`), the duplicate-key JSON hook
  (`gsd_wave_bridge.py`), review-output parsing (`spec_review.py`), the retained-event
  lookup (`repair_integration.py`) and the test-seam hold (`gates.py`). Behavior is
  pinned by `tests/test_dedupe_characterization.py`.

### Changed (2026-11-19, model tier refresh)

- Tier table moved to the GPT-6 family releases (6.2 frontier and judgment, 6.1
  execution, 6 volume). Codex: frontier `gpt-6.2-astra`/xhigh,
  judgment `gpt-6.2-sol`/xhigh, execution `gpt-6.1-terra`/medium, volume
  `gpt-6-luna`/low. Claude: frontier `claude-fable-5-2` (was `claude-fable-5-1`);
  opus/sonnet/haiku unchanged. Live pins moved in `lib/model_requests.py`,
  `lib/dispatch.py`, the `scripts/gsd/` levers, `prompts/decompose-spec.md`,
  README and docs.
- Previously pinned ids are kept as pinned: `gpt-6-astra`, `gpt-6-sol`,
  `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-5.6-sol` and `claude-fable-5-1` are not
  rewritten by `model-equivalents.sh` or `codex-model-sync.sh`.
  `model-fallback.sh` probes `claude-fable-5-1` itself and demotes it to Opus
  only when that id is unavailable; both Fable ids stay fenced to Opus for
  security work.
- Upgrade note: rewritten agent TOMLs change `role_config_hash`, so in-flight
  runs hit "resume tuple drift". Resume them with
  `GSD_FRESH_START_REASON=role-pin-compat-sync`.
- Skills whose "GPT-5.6 tiers" phrase became "GPT-6 tiers" each got a patch
  version bump.

### Added (2026-11-19, opt-in cloud delegation for /swarm)

- `/swarm --cloud[=auto|prefer|required]` offloads eligible, well-scoped tasks to
  Claude Code on the web or Codex cloud sessions. Routing is per connected task
  group, by `[owns]`, `[est]`, `[verify]` and `[needs-secret]` annotations. Review,
  verify, exact-model, frontier-tier and `[local]` tasks always stay local. See
  `docs/cloud-delegation.md`.
- `scripts/gsd/cloud-dispatch.sh` (`lib/cloud_dispatch.py`): a deterministic,
  LLM-free orchestrator with verbs `plan`, `start`, `orchestrate`, `status`,
  `doctor`, `env init`, `env-spec`, `cleanup`, `adopt`, `abandon` and `resolve`.
  It registers with the lifecycle layer, parks when only you can unblock a run,
  and resumes after a restart.
- Gates on every cloud result before it reaches the local integration branch
  `ffs/cloud/<run>/integration`: quarantine fetch and secret scan, structure and
  manifest checks, `owns` and denylist paths, a dependency-change gate, review by
  the opposite model family (`scripts/gsd/cloud-review.sh`), and tests under
  macOS `sandbox-exec` with no network. FFS never merges into your branch.
- `templates/cloud/*` (`config.json`, `setup.sh`, `env-check.sh`,
  `session-start.sh`) and `cloud-dispatch.sh env init [--register-hook]`, which
  writes them to `.ffs/cloud/` and can register an optional `SessionStart` hook
  that acts only in cloud sessions on `ffs/cloud/*` branches.
- Secrets providers `none` (default), `provider-env`, `doppler` and `command`.
  FFS handles names only, and the whole provider environment counts as exposed.
- New grant keys: `cloud-dispatch:<provider>`, `push:origin/ffs/cloud/<run>`,
  `secret-use:<NAME>`, `install:<pkg>` and `install:unattributed:<digest12>`
  (for dependency changes that cannot be attributed to named packages).
- `scripts/hooks/operator-only-guard.sh` also blocks agent calls to
  `claude --cloud`, `codex cloud exec|apply|diff` and
  `cloud-dispatch.sh adopt|abandon|resolve`. Anti-accident only.
- The installer ships the cloud modules, scripts and templates (as
  `cloud-templates/*`) to the managed and consumer lib directories.
- Without the flag, `/swarm` behaves as before. The exceptions are the new guard
  deny patterns, the files the installer ships, and the `network: true`
  permission on the swarm skill. The `/spec-status` facts output gains a
  read-only `== CLOUD ==` section only when a cloud run ledger exists, so a
  repository that never used `--cloud` sees no change there.
- Gate details. A changed path with a Unicode format or control character is
  refused as `denylist`. Case-colliding paths are `denylist` at collect and
  `merge-conflict` at integration. Binary changes always stop at
  `binary-change`; there is no allowlist. The dependency gate treats a changed
  repeated declaration, a removal-only change and more manifest types (for
  example `pom.xml`, `build.gradle`, `Package.swift`, `mix.exs`) as
  unattributed, and a change that touches no dependency declaration (for
  example only `version`) passes. A secret leak found at review ends as
  `rejected` with `secret-leak`. Review scripts and lifecycle scripts come only
  from the dispatcher's own install location, never from the target repository.
- Sandbox and recovery details. The process sweep kills only the launched
  process, its observed descendants and their group or session, and re-checks
  pid and start time before each signal. `/dev/tty*` is not readable. Integrate
  replay accepts only the open intent's OID or an OID the ledger recorded as
  published (else `integration-ref-foreign`). A task left in `submitting`
  becomes `uncertain` on the next tick. A recovered live task always holds a
  slot. `cleanup` holds the run ledger lock for its whole duration. A scan cache
  entry carries the allowlist signature.
- Known limits. A double-fork child not observed while its parent chain was alive
  is not swept. One Mach service (`com.apple.system.opendirectoryd.libinfo`)
  stays allowed, and whether it can carry DNS lookups is not tested. A JWT
  directly after `-` is not matched by the scanner. A lone parked run keeps an
  expired slot until an orchestrator resumes or `cleanup` runs. `cleanup` during
  a concurrent `start` of the same run id can delete that run.
- Experimental. Tested with mock CLIs. The Claude backend also had live runs on
  2026-11-20; see the entry above and `docs/cloud-delegation.md`, "Live
  verification". The Codex backend has not run live.

### Added (2026-11-17, operator-only guard hook, #253)

- `scripts/hooks/operator-only-guard.sh`: a PreToolUse `Bash` hook that blocks
  agent tool calls running `findings-queue resolve --disposition issue|descope`,
  `findings-queue retag --in-spec` or `intent-check --repin`. These were
  operator-only by skill prose alone. Anti-accident only; gates.py is unchanged.
- `setup.sh` (user and project scope) merges one FFS-owned entry into the Claude
  and Codex hook files, records it in the manifest, and removes only that entry
  on uninstall. Headless Claude and Codex staging register it. A live `codex exec`
  run blocked a deny command from a `CODEX_HOME/hooks.json` entry, with the headless
  `--dangerously-bypass-hook-trust` flag. Not yet proven: interactive Codex hook trust
  review, and Codex stdin without a trailing newline (the hook reads one line).
- The intent-drift half of #253 is not built: #252 already removed the step it
  would have replaced, so it would be a net new gate.

### Fixed (2026-11-15, Ubuntu 26.04 uutils coreutils)

- `run_bounded` uses `timeout`/`gtimeout` only when `--version` reports GNU coreutils.
  Ubuntu 26.04 ships uutils `timeout`, which kills only the direct child, so a
  TERM-ignoring grandchild outlived the bound and the bats job hung at
  `run-bounded.bats` RB-009 until the 30-minute CI limit. Other builds now take the
  python3 rung, which kills the whole process group. New test RB-005b.
- `retro.bats` check-consent purity test reads mtime with GNU `stat -c '%Y'` first.
  uutils `stat -f '%m'` prints volatile filesystem stats before failing, which made the
  BSD-first form flaky on busy runners.

### Fixed (2026-11-15, security fence covers the current Fable ID)

- `security-model-fence.sh` now also fences `claude-fable-5-2` → `claude-opus-5-5`. Before, a
  consumer override that pinned the current Fable ID on `gsd-planner` or `gsd-plan-checker`
  slipped past the fence on a security-touching spec. The `fable`, `claude-fable-5-1` and legacy
  `claude-fable-5` entries are unchanged.
- Tests: `security-model-fence.bats` gains a case that pins both planning roles to
  `claude-fable-5-2` and asserts both become `claude-opus-5-5` while the executor stays `sonnet`.
- Docs: `docs/model-tiers.md` lists the new fenced ID.

### Changed (2026-11-14, an Intent block replaces the scope-drift gate)

- Specs carry an Intent block (`prod_delta`, `prod_budget_lines`, `delete_targets`, optional `inherit`). `/feature-spec` and the `plan-decompose` synthetic spec write it.
- New `gates.py intent-check --stage plan|finish`. The plan wall pins the block at admission. `/review-gate` and `review-gate-command.sh` check the candidate's production line delta before any `review:spec` round is spent; a breach is `INTENT-FAIL`.
- Removed the advisory `scripts/gsd/scope-drift-gate.sh`, its three call sites and `GSD_DRIFT_MODEL_REQUEST`.
- A finding whose fix needs a new requirement (`SCOPE: needs-new-requirement` in `/review-gate`, `[needs-requirement]` at the plan wall) is recorded with `--needs-requirement` and cannot close as `fix` until the operator amends the spec and runs `findings-queue retag <sig> --in-spec`. Security findings keep `fix`. The review-gate failure text no longer says "fix all CRITICAL and HIGH".
- Hardening: a malformed `FFS_SPEC_ID` fails closed; the rollout-skew tolerance matches only `unknown command: intent-check`; `intent-check --repin` may only narrow a pinned intent; the finish base resolves like `base-branch.sh` and refuses an `FFS_BASE` outside the default branch; an exhausted spec gets no free seam pass; a descoped finding reopens when re-reported as security HIGH/CRITICAL.

### Changed (2026-11-14, exhausted review budgets end the work)

- **Removed: review budget renewal.** The `--autonomous` rc-3 wall auto-continue (`_gsd_run_wall_gate`, `PLAN_WALL_AUTO_RESET_MAX`, `wall-reset:<phase-slug>` grants), the `dispatch-budget` grant, the `review:renew` prose, the plan-decompose fresh-budget recipe, and the run-finalizer `loop-round --reset-all` step are gone. Their tests `tests/bats/wall-auto-continue.bats` and `tests/bats/int-dispatch-budget.bats` were deleted with the features.
- **One review meter per spec.** `review:spec` (max 2) replaces the ship seam's `review:diff` counter. It is spent by `/review-gate` (`--site skill`) and by `scripts/gsd/review-gate-command.sh` (`--site seam`). The same production candidate reviewed at both sites costs one round.
- **Candidate token.** `gates.py loop-round <id> <loop> --durable --max N --site skill|seam [--token T]` derives the token from the production-classified candidate when `--token` is omitted (merge-base `${FFS_BASE:-<default branch>}` to working tree; tests, docs, specs, and `.planning` excluded). A token spent at one site is free once at the other.
- **Spec identity.** `gates.py spec-id` prints the spec identity from `FFS_SPEC_ID`, then the branch `NNN` prefix, then `GSD_RUN_ID` (stderr `SPEC-ID:unbound`). A disagreement between `FFS_SPEC_ID` and the branch prefix exits non-zero (`SPEC-ID:mismatch`). `gsd-run.sh` and `drive.sh` export `FFS_SPEC_ID`, and `drive.sh` records `spec` in its state file. The plan wall's `review:wall:<phase>` allowance is keyed on it, so a new drive or run id gets no fresh allowance.
- **Exhaustion contract.** A spent `review:*` budget prints `BUDGET-EXHAUSTED <loop> spec-NNN: stopped. ...` with a ready prompt and records it under `_exhausted[spec-NNN]`. The run's only automatic action is stop; an exhausted spec never reaches APPROVED at the seam. `LOOP-CAP:` messages no longer suggest `--max` or `--reset`.
- **`drive.sh`.** rc 3 (wall budget exhausted) is terminal: the step is quarantined after one attempt, with no retry.
- **Findings.** `findings-queue add` gains `--security` and `--spec <id>`. `findings-queue resolve --disposition` gains `issue` and `descope` (operator choices, refused for security HIGH/CRITICAL findings). The ship seam persists its BLOCK findings (`FINDING: <SEV> <file>: <issue>` lines) with `--spec`.
- **`/spec-status`.** The collector prints a `RUNS:` section: runs and launches per spec, `review:spec` and `review:wall:*` used/max, and the exhausted count.

### Changed (2026-10-25, never-stop continuation after driver death)

- An autonomous run (spec-443) ended with "STOP — step 3 used two attempts. Driver attempt 2
  killed by Claude Code memory reap. Harness forbids auto-restart." Neither rule was FFS code:
  the two-attempt limit was operator prose in the run's handoff and the driver was a hand-written
  loop that died as a child of the Claude session. FFS now owns both.
- **Three failure classes, counted apart.** Step failures (`FFS_STEP_ATTEMPTS=5` per step in
  `drive.sh`; `FFS_RESPAWN_MAX` default raised 1→2 inside one `gsd-run`), environment deaths
  (rc 129/137/143 — signal, OOM, memory reap; `FFS_ENV_DEATH_MAX=8` with 60s→900s backoff;
  never a step failure, never a stop) and user-input blocks (rc 78; zero retries, typed
  `pending`). Runaway guards: `FFS_NO_PROGRESS_MAX=3` identical no-commit failures quarantine
  the step; `FFS_STEP_LAUNCH_CEILING=12`; bounded plan-wall waits.
- **`lifecycle.sh`**: new `env_deaths` budget (defaults to `FFS_ENV_DEATH_MAX` on new and
  legacy records, so pre-existing records keep validating and stale recoveries are not refused),
  new verbs `launch <run> <argv-json> <budgets-json> <pid>` (idempotent launch-time running
  record; terminal records answer rc 3) and `defer <run> <wake-at> <reason>` (budget-neutral
  `waiting(time)`), and `relaunch --charge <respawns|env_deaths>`.
- **`gsd-run.sh`**: writes a `running` lifecycle record at launch when `GSD_RUN_ID` is explicit
  (`FFS_LIFECYCLE_LAUNCH=off` suppresses it under a supervisor), settles it on exit (rc 0 →
  `done`, step failure → `failed rc-N`, signal/78/coord-abort → left `running` for reconcile,
  session-wake checkpoint untouched), and relaunches a signal-killed child drive in-process
  (`GSD-RUN:ENV-DEATH n=k/M rc=`) after backoff and `host-pressure.sh wait` without spending a
  respawn attempt.
- **`reconcile.sh`**: a stale-running record is relaunched as a resume (`GSD_RESUME=1`) and
  charges `env_deaths` instead of `--no-charge`; every relaunch is detached into its own
  session via python `os.setsid` (macOS has no `setsid`), so a pass run from a Claude Code Bash
  call cannot take the relaunched run down with it; under host memory pressure the record is
  `defer`red (`RECONCILE:deferred-pressure`) instead of relaunched into the reap.
- **New `scripts/gsd/drive.sh`** — FFS-owned detached supervisor for multi-step drives
  (`start --verb plan-phase|execute-phase --phases A-B [--project NNN] [--after-step CMD]
  [--on-blocked next|park] --detach`, `resume`, `status`, `stop`). Owns the budgets above,
  reuses one gsd run id per step so retries resume from `.planning` state, writes its own
  lifecycle record so `reconcile.sh` relaunches it, charges a supervisor death to the
  interrupted step's `env_deaths`, and on a blocked/quarantined step appends
  `drive-<id>.pending.md` then continues to the next phase or parks as `waiting(manual)`.
  Replaces hand-written driver loops such as spec-443's `plan-phases-driver.sh`.
- **New `scripts/gsd/host-pressure.sh`** — memory-aware admission (`check` rc 75 when swap ≥85%
  AND free <10%, or free <5%; `wait` with backoff, capped, then launch anyway). Observes only.
- **New `scripts/gsd/reconcile-agent.sh install|uninstall|status`** — opt-in per-user launchd
  agent running `reconcile.sh` every 300s outside every Claude process tree (Linux: prints the
  cron line). `docs/healing.md` stance changes from "FFS never installs a scheduler" to
  "installs only on explicit opt-in"; `/ffs-init` offers it; `/feature-implement --autonomous`
  requires it or falls back to a session `CronCreate`.
- **Skills**: `feature-implement` 2.19.0 (folds the previously uncommitted 2.18.1 wall-renewal
  text; headless execute-phase goes through `drive.sh start --detach`, never a
  `run_in_background` child; never-stop rule; `drive.sh status` liveness; the gap-round
  "STOP and report" becomes pending + continue), `spec-decompose` 2.9.0 (headless multi-phase
  planning via `drive.sh`), `ffs-init` 1.2.0 (reconcile-agent offer).
- Review fixes: restore the selected project and explicit non-secret host/model/network/timeout
  settings on resume, retain stale-recovery intent
  across repeated memory-pressure deferrals, run phase gates in the owned runner
  worktree, preserve failed gate exit codes, and wait
  for detached-child identity without racing its state writes.
- Tests: `tests/bats/{drive,host-pressure,reconcile-agent}.bats` new; `lifecycle`, `reconcile`
  and `gsd-run` suites cover the new verbs, env-death accounting, launch records and the
  raised respawn default (existing "exactly once" cases pin `FFS_RESPAWN_MAX=1`).

### Changed (2026-10-14, Codex CLI 0.162.1 exact compatibility pin)

- Codex CLI `0.162.1` is admitted as an eighth exact compatibility pin in the installer,
  doctor and `gsd-run`. The adjacent `0.162.0` and `0.162.2` releases, prerelease/dev forms,
  shortened forms and zero-padded spellings remain refused.
- Native final-review preparation binds `rust-v0.162.1` at commit
  `092d3acd6bec3e3a14bdc7e7a2810ab628ab759d`, with audited source digests
  `db040c0c...` (`spec_plan.rs`), `7933a705...` (`config.schema.json`) and
  `88d0f8df...` (`openai_models.rs`). The launcher digest remains byte-identical to the
  previously audited launcher.
- The audited tool-registration changes can advertise environment tools without a selected
  environment and add code-mode search, strict third-party, and model-catalog branches. For
  `0.162.1` only, strict config explicitly disables `stable_environment_tools`,
  `code_mode_tool_search`, `code_mode_only_strict_3p_tools`, and `model_catalog_in_context`,
  in addition to the existing closed tool set and async-message gate. Removing any required
  config or argv gate, changing the claimed CLI version, or mixing provenance rows is refused.
- Automated compatibility coverage exercises the exact pin and rejection boundary in Python
  and Bats. Native outer readiness remains controlled by the managed canary qualification and
  retained-evidence verifier; preparing material alone does not qualify a review run.

### Fixed (2026-10-14, feature-implement and the runner follow GSD_PROJECT planning isolation)

- A repo can hold several gsd projects: the root one (`.planning/ROADMAP.md`) and per-spec ones
  (`.planning/<project>/ROADMAP.md`) that gsd-core selects through `GSD_PROJECT`. `feature-implement`
  read only the root ROADMAP, phases and config, so a spec that plans under its own project ran
  another project's open phase. In one consumer every spec worktree's root `.planning/` belonged to
  an unrelated project with an unchecked phase.
- New `scripts/gsd/planning-scope.sh <spec-id>` prints `<project|-> <planning-root> <mode>`. Mode
  `session` means `GSD_PROJECT` is set and valid; `derived` means the spec has `.planning/<NNN>/` (or
  `.planning/<NNN-slug>/`) but the session was not started with `GSD_PROJECT`; `root` means no
  per-spec project. Exit 2 when `GSD_PROJECT` is not one path segment, has no ROADMAP, or contradicts
  the spec's own project. It never falls back to the root project.
- `feature-implement` 2.18.0 adds Step 1.2, which resolves the scope before any gate reads
  `.planning`. Model fallback, the security-model fence, the ROADMAP and config checks, the
  ceremony tier, the phase-directory lookup, `verify-done` keys and the scope-drift plan glob all
  use `$PLANNING`. The headless command passes `GSD_PROJECT`. Interactive execution in `derived`
  mode is a STOP: `/gsd-execute-phase` and its executors call gsd-tools in fresh shells that inherit
  only the session environment, so the operator relaunches with `GSD_PROJECT=<project>` or runs
  `--autonomous`.
- `gsd-run.sh` validates `GSD_PROJECT` once after `cd "$REPO_ROOT"` (exit 2 when unsafe; exit 78 for
  `gsd-execute-phase` or `gsd-plan-phase` when `.planning/<project>/ROADMAP.md` is missing). The wall
  phase resolver, the scope-drift plan glob, `resolve_phase_slug` and the planning divergence guard
  now use the project's phases root. Before, the guard compared `.planning/phases/<slug>` copies
  while gsd-core ran under `.planning/<project>/phases/`, so it found no divergence to refuse.
- `requirement-ownership-gate.sh` checks the project's ROADMAP and phases when `GSD_PROJECT` is set
  and fails closed (exit 2) when that project does not exist or the value is not one path segment.
- `security-model-fence.sh` writes its run marker to the root `.planning/run-state/` when given a
  per-project planning dir, because `plan-wall.sh` reads it there. `plan-adversary.sh` reads the
  Fable fallback marker beside the project config that `model-fallback.sh` rewrote.
- Tests: `tests/bats/planning-scope.bats` (derived, slugged, exact-slug preference, root fallback,
  session, contradiction, missing ROADMAP, foreign valid project, unsafe values);
  `requirement-ownership-gate.bats`, `gsd-run.bats`, `security-model-fence.bats` and
  `plan-adversary.bats` cover the project paths; `int-plan-wall-skill.bats` pins Step 1.2 before
  every gate and the scoped Step 4 commands; `setup-install.bats` pins install.

### Added (2026-10-14, deterministic plan-probe gate before execution)

- New `scripts/gsd/plan-probe-gate.sh <phase>` re-runs gsd-core's deterministic plan probes
  (`check verify-command-paths` and `check verify-failure-directions`) at the execution boundary.
  gsd-plan-phase runs them before its checker, but phases planned or revised outside that workflow
  (hand-orchestrated checker loops, hand-amended plans) reached the executor unprobed. In one
  multi-spec program, phases that had passed checker review still carried 15 to 38 `<automated>`
  commands with no `<fails_when>`, so executors would have improvised what "failed" means
  (gsd-core #3172). Exit 1 lists each blocking command; exit 78 means no gsd-tools answered both
  probes (gsd-core 1.15+). The gate honors `GSD_PROJECT` and resolves gsd-tools from the consumer's
  `node_modules`, the FFS runner layout, then `~/.claude` and `~/.codex` installs, using the first
  that answers both probes.
- `feature-implement` 2.17.0 runs the gate in Step 4 between the requirement-ownership gate and the
  plan wall, and `gsd-run.sh` repeats it at the same execute-phase seam, so a direct runner call
  cannot bypass it. `setup.sh` installs and reconciles the script.
- Behavior change: an unexecuted phase whose plans lack `<fails_when>` now stops at execution entry
  until the plans are fixed. The fix is a plan edit (one `<fails_when>` per runnable command); there
  is no waiver lever.
- Tests: `tests/bats/plan-probe-gate.bats` (pass, blockers, unresolvable phase, unknown status,
  fallback past a gsd-tools without the probes, no gsd-tools, usage); `gsd-run.bats` pins the
  wiring and blocks execute-phase on a probe blocker; `int-plan-wall-skill.bats` pins the skill
  order; `setup-install.bats` pins install and reconcile.

### Fixed (2026-10-12, 5.5 migration follow-up: legacy Fable pin and Claude Code CLI qualification)

- `scripts/gsd/model-fallback.sh` detected only `"fable"` and `"claude-fable-5-1"`, so a consumer
  config still pinning the legacy full ID `"claude-fable-5"` read as "not present — no-op" and was
  never rewritten. Both the literal grep and the substitution table now also cover it
  (`claude-fable-5` → `claude-opus-5`, the same legacy pairing `security-model-fence.sh` keeps);
  `claude-fable-5-1` still becomes `claude-opus-5-5` and `fable` still becomes `opus`. Matching is
  by exact quoted value, because `claude-fable-5` is a prefix of `claude-fable-5-1`.
  `tests/bats/model-fallback.bats` gains FALLBACK-031 to 033 (legacy detect, rewrite and restore;
  exact mixed-form result; the `-1` ID not shadowed by the legacy one).
- `lib/run_state/claude_host.py` `SUPPORTED_CLAUDE_VERSION` moves `2.1.274` → `2.1.296`, the Claude
  Code CLI installed on both machines. Managed-host qualification compares the version exactly
  (`claude_qualification.py`, `managed_claude_qualification.py`), so a 2.1.296 CLI failed
  qualification against the stale constant. The test fixtures that hard-coded `2.1.274` as the
  supported version now import `SUPPORTED_CLAUDE_VERSION` (or `CLAUDE_CLI_VERSION`) and track it.

### Changed (2026-10-12, model routing → Claude 5.5 / Fable 5.1)

- The Claude tiers resolve to the new lineup (`lib/model_requests.py` `CLAUDE_TIERS`): `frontier` →
  `claude-fable-5-1`, `judgment` → `claude-opus-5-5`, `execution` → `claude-sonnet-5-5`, `volume` →
  `claude-haiku-5-5`. Full IDs, not aliases, because the Claude host compares `init.model` exactly.
  The Codex tiers and the `model-equivalents.sh` case arms are unchanged.
- **Planner and plan-checker seats swapped.** Anthropic's guidance is that most workloads start with
  Opus 5.5 and that Fable 5.1 is the frontier escalation tier, so `gsd-planner` is now `judgment`/`opus`
  and `gsd-plan-checker` is `frontier`/`fable` (`templates/model-requests.json`,
  `templates/gsd-config.base.json`). `gsd-research-synthesizer` moves `volume`/`haiku` →
  `execution`/`sonnet`. The config template gains `effort.agent_overrides` (plan-checker `high`,
  research-synthesizer and codebase-mapper `medium`).
- `gsd-run.sh` (`GSD_LEAD_MODEL=fable` exact request and the alias→ID fallback), `plan-wall.sh`
  (planner default `opus`, alias→ID map, reviewer ladder, opposite-vendor Claude rung),
  `model-fallback.sh` (`FABLE`/`OPUS` constants and the full-ID grep), `fallback-rehearsal.sh`,
  `adversary-host.sh` (same-vendor fallback rungs) and `spec-panel.sh` (Claude author/refuter) now name
  the new IDs.
- `security-model-fence.sh` adds `claude-fable-5-1` → `claude-opus-5-5` and keeps the legacy
  `claude-fable-5` → `claude-opus-5` pair, so security-touching planning stays fenced to Opus
  (Fable/Opus 5.5 cyber-flagged turns fall back to Opus 4.8).
- Docs (`docs/model-tiers.md`, `docs/configuration.md`, `docs/fable-pilotfish-alignment.md`) and the
  affected comments were updated; `feature-spec` 2.9.0 and `feature-implement` 2.16.0 carry the new
  routing (version bump only).
- Tests: the tier tuples, one planner-tier assertion, and the bats expectations that pin resolved
  Claude IDs follow the new lineup. Fixtures that exercise exact pass-through of a caller-supplied
  model ID are unchanged on purpose.

### Fixed (2026-10-11, spec-014 E8: remaining load-sensitive timing checks)

- Follow-up to the 2026-10-10 entry (Codex P3 on #232). Two more single-batch latency checks
  and three tight watchdogs could still fail on a loaded host:
  - `tests/bats/path-reservation-gate.bats`: the REQ-09 off-mode (30 ms) and no-store (60 ms)
    20-rep median checks now measure up to three batches, as the 240 ms warm-path check already
    does; the budgets are unchanged and one batch must meet them.
  - `tests/bats/takeover-check.bats`: the `timeout` watchdogs on the two `--list` scans (5 s) and
    the FIFO-lock refusal (2 s) are 15 s, matching the bounded-refusal checks. A blocking read
    still never returns, so the watchdog still fails it (exit 124, not the expected 0 or 1).
  No assertion was removed.

### Fixed (2026-10-11, spec-014 E8: private coverage copy warned no-ctracer in every child)

- `tests/coverage/cross_interpreter.py` copies the coverage package without compiled
  extensions on purpose, so a child interpreter without sysmon (Python 3.11 and older, such
  as macOS `/usr/bin/python3` 3.9 or the 3.11 CI Linux row) falls back to the Python tracer.
  Coverage printed `Couldn't import C tracer ... (no-ctracer)` on stderr for each such child,
  which failed 147 bats and 6 pytest stderr-sensitive tests in the CI Linux Suite row.
  `tests/coverage-parallel.ini` now sets `disable_warnings = no-ctracer`; data collection is
  unchanged. `tests/test_coverage_cross_interpreter.py` asserts the warning is absent from the
  per-interpreter stderr, and forces `core = ctrace` on the private copy so the fallback is
  exercised on every host: the child still records executed lines of a first-party script
  without the warning, and a negative control without the suppression shows the warning.

### Fixed (2026-10-11, spec-014 E8: an honest aggregate PASS was unreachable)

- `aggregate` accepted results from eight gates only, yet required the union of their ids to cover
  AC-001 to AC-060 and PATH-001 to PATH-024. Eleven ACs and four PATHs had no gate that proves them
  (baseline capture, review completion, the upstream experiment, documentation and authorization),
  so a PASS needed some manifest to claim ids it does not prove. The aggregate now also requires an
  imported `review-completion:upgraded` result (no authorized repair, no blocked path) and three new
  evidence gates, `experiment` (AC-047, PATH-020), `docs` (AC-056 to AC-058) and `authorization`
  (AC-059, AC-060, PATH-024), which also gives the aggregate the authorization evidence its contract
  names. Baseline ids are credited only through the upgrade comparison's revalidated baseline input
  and only for a complete M0 capture with a verified canonical source.
- The aggregate unioned whatever ids each manifest claimed, so one docs result could claim every AC
  and PATH. Each gate is now credited only for the claimed ids in its owned set (`GATE_OWNED_IDS`,
  derived from the spec's PATH and evidence-obligation tables); AC-001 to AC-004 and PATH-001 come
  only from baseline credit.
- Baseline credit trusted the retained capture's asserted completeness flags. A capture claiming a
  complete M0 baseline is now re-derived from its own verification proof with `baseline`, so the
  full-inventory, backup and canonical-source checks run again and an edited capture is refused.
- `docs` accepted `{}` topic and dependency artifacts, any exit status and an unbound stdout digest;
  `authorization` ignored the commits and pushes in each history and let one artifact stand for all
  three evidence-index categories; `experiment` never compared the issue status with its report and
  accepted `{}` supported paths. Each now parses closed records (published as schema `$defs`): topic,
  observation (with its stdout artifact and the documented exit status), shared-dependency, guidance
  (naming repo `CLAUDE.md` and `AGENTS.md`), authorization, history rows (an authorization id or a
  fixture marker), distinct index records, and supported paths with PATH implications. Example argv
  may now repeat an argument.
- Baseline revalidation reran the live repository inventory, so any commit after the M0 capture
  removed baseline credit. It now revalidates the retained capture offline against its own
  repository observation, byte-bound artifacts and Git objects at the retained generation.
- Authorization grants are now matched to the row: a commit needs a `commit` grant scoped to its
  repository and a push a `push` grant scoped to its exact ref; `fixture: true` rows need a declared
  fixture root outside the canonical repository. Experiment execution paths must be absolute and
  implications must name PATH-001 to PATH-024. Docs topic documents and repo guidance files are
  byte-bound artifacts, and a guidance artifact must be the file it names.
- `upgrade-comparison` no longer owns AC-005 to AC-008: its ledger does not prove the changelog
  review, reader preflight, live-session preservation or profile progression, so the aggregate
  reports exactly those four as unmet. Follow-up FU-upgrade-ledger-obligations adds those checks.
- Offline baseline revalidation trusted the retained repository record. It now checks the record
  against the live common dir, requires head and origin/main to be commits with origin/main an
  ancestor, and rederives the source inventory from the committed tree. Fixture containment now
  requires normalized absolute paths and compares physical resolved paths.
- The retained source-inventory check read blobs through the canonical-source cache and its 2 MiB
  leaf limit, so a corpus the capture accepted (289 files, or one file over 2 MiB) lost credit. It
  now stream-hashes each blob under the capture's own inventory limits.
- Follow-up FU-matrix-case-criterion-mapping: `matrix` still credits its owned ids from the
  manifest's chosen case ids without a case-to-criterion mapping (pre-existing, unchanged here).
- `audit` let the manifest choose its own `required_domains`; it now refuses any set missing the
  FR-036 to FR-038 domains.
- `upgrade` and the aggregate read the retained baseline at the 2 MiB evidence file limit, but a
  real full baseline (every test row repeated in its full inventory evidence) is about 2.9 MB, so a
  correct comparison was refused `UNSAFE_INPUT`. Both baseline reads now use the 64 MiB inventory
  file limit and still count against the 16 MiB total evidence budget.
- `installation --mode private` refused every link in the fixture, but setup.sh project scope creates
  relative `.agents/skills` links by design, so a correct project install always failed
  `FIXTURE_LINK`. The scan now records a relative link that resolves inside the fixture as a `link`
  entry and still refuses absolute, escaping, dangling and looping links.

### Fixed (2026-10-10, spec-014 E8: timing-bound bats tests fail under host load)

- The darwin E8 Suite row failed its bats stage in three attempts on 336eff7 while the Python
  stage passed every time. Each attempt failed a different set of timing-bound tests, and every
  failed test passed when rerun alone; load from other processes rose to 18 to 54 during the
  3 h runs. The bounds now leave room for a loaded host without losing what each test proves:
  - `tests/bats/takeover-check.bats`: the `wait_for` harness wait defaults to 20 s instead of
    4 s (it only changes how long a broken seam takes to fail), and the four bounded-refusal and
    recovery checks allow 15 s instead of 5 s, still far above the 1 s and 1.5 s production lock
    deadlines and still catching any regression to an unbounded wait.
  - `tests/bats/review-gate-command.bats`: the two-hung-hosts test uses a 12 s overall review
    deadline instead of 6 s, so the fallback's reserved share (a third, floor 2 s) survives
    startup overhead, and asserts completion under 18 s: a correct run takes about 13 s, while a
    regression that gave the fallback a fresh full budget would take about 21 s.
  - `tests/bats/path-reservation-gate.bats`: REQ-09 keeps its 240 ms 20-rep median budget and
    measures up to three batches; one batch must meet the budget, so a real regression still fails.
  No assertion was removed.

### Fixed (2026-10-09, spec-014 test suite: host load parked the suite without bound)

- A `Supervisor` built in a test without its own coordinator inherited the live
  `LocalObservationCollector`, so production admission (`cpu_available = cpu_count - ceil(load1)`,
  `SharedResourceCoordinator.acquire` with no deadline) parked the whole suite on a loaded host
  (E8 Suite row 2026-10-08: 203 minutes inside `tests/test_final_review_resume_receipt.py` at
  load1 25 to 142). An autouse fixture in `tests/conftest.py` and `lib/run_state/tests/conftest.py`
  now gives every default `shared_resources.ManagedAdmissionQueue` a fixture observation; tests
  that pass `observation_provider` or patch the queue themselves are unchanged, and
  `tests/test_suite_host_isolation.py` pins the seam. Production admission is untouched.

### Fixed (2026-10-09, Codex runtime bundle: GSD 1.15 no longer installs the context monitor)

- GSD Core 1.15.0 deliberately stopped copying `gsd-context-monitor.js` into `~/.codex/hooks`
  (1.14 had already stopped registering it, because Codex hook payloads lack the metrics it
  reads). `scripts/gsd/codex-runtime-bundle.py` still listed it as a required Codex hook
  dependency and required a context-monitor registration for nine events, so every
  Codex-hosted `gsd-run` on a 1.15.0 install refused at the bundle step with
  `installed GSD hook dependency is missing or non-regular: gsd-context-monitor.js`. Re-running
  the installer cannot fix that. The bundle now requires only the SessionStart
  `gsd-check-update.js` registration and its dependencies, matching
  `lib/host_capabilities.py` `REQUIRED_HOOK_EVENTS` and the runtime observer's `HOOKS`. The
  `gsd-run.bats` fixture now mirrors the 1.15 Codex install (no context monitor).

### Fixed (2026-10-08, spec-014 E8 coverage gate: zero-statement production module)

- `lib/run_state/__init__.py` had no statements, so Coverage.py (`skip_empty`, docstrings not
  counted) emitted no class for it while the E8 verifier's `coverage` gate requires every
  first-party `lib/`, `scripts/` and `skills/` module in the XML inventory with a line
  inventory. On the sealed candidate the gate refused with
  `coverage production inventory mismatch: missing=['lib/run_state/__init__.py']`, which no
  coverage run could satisfy. The package now carries one coverage-countable statement
  (`__all__`), and `tests/test_coverage_contract.py` asserts, with Coverage.py's own parser,
  that no production module is statement-free. The test helper and `tests/coverage-parallel.ini`
  also dropped a stale `X` path exclusion that the verifier's inventory rule never had, so the
  three agree on which modules are production.

### Fixed (2026-10-07, spec-014 E8 prerequisite 4b: cross-family native review)

- The production native review always ran on the outer run's own host: every producer took
  the session's one host seam, so neither PATH-014 direction (`claude-codex`: a Claude outer
  reviewed by Codex; `codex-claude`: a Codex outer reviewed by Claude) could be produced.
  Operator decision D31: an explicit `--review-host*` request (shell: `FFS_REVIEW_HOST_*`;
  model `{"kind":"tier","name":"judgment"}`, sandbox `read-only` (`workspace-write` for a
  Claude reviewer, the only one its closed request admits) and network `disabled` by default)
  reuses the host request parser and its all-or-none rule (`HOST_REQUEST_INCOMPLETE`); a
  reviewer on the outer's own host refuses `REVIEW_HOST_NOT_OPPOSITE` at ingress and again in
  the managed command.
- The reviewer's seam is built with the other host's own pieces: the Codex admission (with the
  `HOST_CLI_VERSION_UNBOUND` binding), F43 reaper, private staging, qualification and launch
  binding now live in `build_codex_runtime_seam`, and the Claude qualification and binding in
  `build_claude_runtime_seam`; each outer session uses its own builder unchanged. Only the spec
  review and the final review take the reviewer seam (its model request resolved for the
  reviewer host, never the outer's) and run under the reviewer's own timeout; recovery and
  repair stay on the outer host. Session close releases the reviewer's bound material too, and a
  refused seam build (the reviewer's admission included) releases the worker channel and its
  socket directory.
- The request material gains `review_host_request` and the reviewer's typed
  `review_model_request` only when a reviewer is set, so a run without one keeps its request
  digest; a changed or dropped reviewer request on the same key, or a selector that resolves to
  the same model under other provenance, refuses `IDEMPOTENCY_CONFLICT`.
- Verifier: the hosts gate's review directions are now rows `{direction, outer_host,
  reviewer_host, artifact}` instead of bare strings. Each row must name opposite hosts that spell
  its direction, both directions are required once, and the transcript artifact is byte bound;
  the hosts result carries the rows and aggregate revalidates them. The published schema binds
  the same rows (`$defs/review_rows`), each direction exactly once.
- Fixture-proven only. Not native host qualification, not E8.

### Fixed (2026-10-07: review gate splices only the active project's wall residuals)

- `scripts/gsd/review-gate-command.sh` now resolves its phases root the same way
  `plan-wall.sh --run` does: `.planning/$GSD_PROJECT/phases` when that directory exists,
  else `.planning/phases`. Before, it always globbed `.planning/phases/*/WALL-RESIDUALS.md`.
  In a repo that namespaces planning per project, a run's own residuals were never spliced,
  and another project's residuals in the default root reached the reviewer. The reviewer
  then returned BLOCK for not resolving them, and that used up both review rounds. The
  scope-drift plan glob uses the same root.


### Fixed (2026-10-07, spec-014 E8 prerequisite 5: CLI version bound to the launcher)

- `admit_cli` now records the launcher chain it inspected (launcher, and for a `.js`
  launcher its Node and vendor executable), and refuses if that chain changes across its own
  `--version` and `exec --help` probes. A managed Codex session refuses
  `HOST_CLI_VERSION_UNBOUND` when the runtime it qualified carries any other chain, or when
  admission recorded none. Before, the version was read before qualification and nothing tied
  it to the launcher digest qualification pinned later, so bytes swapped in between could run
  under the admitted version's review provenance (F53 review r1, MEDIUM).
- Admission probes run the resolved launcher with the PATH a launch uses (the chain's Node
  first), so a `.js` launcher reports the version of its pinned Node and platform package,
  not of another `node` on the ambient PATH. They run in a closed environment (PATH, HOME,
  locale), so an ambient `NODE_OPTIONS` preload cannot change what they report.
- Fixture-proven only. Not native host qualification, not E8.

### Fixed (2026-10-07, spec-014 E8 prerequisite 4: Codex review catalog source)

- The Codex native review's model catalog now comes from the qualified binary itself:
  preparation runs the reviewer's own `debug models --bundled` (offline, from `/`, in the
  closed review environment with a fresh empty 0700 home that is removed afterwards) and
  binds that output's SHA-256 as the review material's source catalog. Before, the caller
  had to supply the catalog file (`--review-model-catalog`, `FFS_REVIEW_MODEL_CATALOG`).
- The review request now carries the launcher digest the runtime was qualified with, so a
  launcher swapped after qualification refuses before anything runs.
- A requested model (tier or exact) absent from the catalog refuses
  `NATIVE_REVIEW_MODEL_UNAVAILABLE` with no alternate slug; a catalog the binary does not
  produce (failure, timeout, empty, not JSON) refuses `NATIVE_REVIEW_CATALOG_UNAVAILABLE`.
- `--review-model-catalog` (and so `FFS_REVIEW_MODEL_CATALOG`) is retired and refuses
  `REVIEW_MODEL_CATALOG_RETIRED`; `NATIVE_REVIEW_CATALOG_REQUIRED` no longer occurs.
- A test locks `lib/model_requests.py` tier tables to `scripts/gsd/model-equivalents.sh`.
- Fixture-proven only (a scripted binary). Not native host qualification, not E8. The
  production reviewer is still the outer's own host, so cross-family review directions are
  not wired.

### Changed (2026-10-07: GSD Core 1.15.0, before the E8 candidate seal)

- Updated the exact `@opengsd/gsd-core` pin from 1.14.0 to 1.15.0 (upstream
  commit `b10ab3fd`) across package metadata, installer and runtime constants,
  fixtures, and documentation. 1.15.0 only adds files; no file FFS stages was
  removed.
- Rebased the exact-pin overlay onto the 1.15.0 sources. The RED-evidence
  overlay now extends only upstream's TAP branch (nested TAP and strict pytest
  summaries); upstream's new Surefire XML branch and every downstream guard are
  upstream's own. The safe-resume overlay carries upstream's #4748 phase-number
  split (letter suffixes such as `03A`). The executor sequential guard applies
  unchanged.
- The overlay refuses Surefire XML as RED evidence. 1.15.0's new Surefire
  parser scans tags by text search and fails open on XML quoted in TAP or
  pytest output, on comments and CDATA, and on truncated reports. FFS never
  accepted Surefire, so output carrying `<testsuite`/`<testcase` markers now
  counts as zero tests and is refused (`zero_tests_discovered`).
- Regenerated `patches/gsd-1.14-ffs-supervised-dispatch.patch` for 1.15.0 shifts.
  Its added and removed lines are unchanged; only one context hunk (the
  `gsd-tools` usage list) moved. The file name keeps its 1.14 label so installed
  layouts and manifests stay stable.

### Fixed (2026-10-05, spec-014 E8 prerequisite 3c: spec-review producer)

- The acceptance draft can now be reviewed natively before it is sealed, as an
  opt-in: a draft that carries `"spec_review": "native"` is reviewed by one
  tool-absent native reviewer child under a `spec_review` grant (tier allowance
  1, 2, 3) and is sealed only if that review accepts it. Any other value of the
  key refuses `ACCEPTANCE_DRAFT_INVALID`; a draft without the key is sealed
  exactly as before (`tests/test_spec_review_lifecycle.py` pins the unchanged
  action counts). `produce_spec_review` in `lib/run_state/frontend_producers.py`
  runs the review on the production final review's core, factored out as
  `_native_review` with an identical call sequence for the final review. The new
  module `lib/run_state/spec_review.py` (in the installer's managed lib list)
  holds the output contract (`ffs.spec-review/v1`), the context, the record and
  the seal gate.
- The review kind is derived from the hash-bound output contract, never from a
  caller flag: `native_review_supervision._review_action` returns `spec_review`
  only for the spec-review schema, and the restricted path binds such a review
  to the unsealed draft (its hash, candidate, reviewer child, contract and
  context) instead of a seal. A draft that is already sealed is refused
  `NATIVE_REVIEW_BINDING_INVALID`. `sealed_review.py` and
  `final_review_context.py` stay final-only.
- The verdict is one keyed authority event, `spec-review:<draft_hash>`, written
  in the same fenced transaction that ends the reviewer child. It is not an
  acceptance receipt (that would make the lifecycle skip the final review).
  `seal_from_draft` seals only a draft whose retained record verifies against
  that exact draft, its material, its candidate, its non-cancelled action and
  its succeeded intent and says `accept` (`SPEC_REVIEW_REQUIRED` otherwise;
  `SPEC_REVIEW_RECORD_INVALID` for a record that fails a binding). A `revise`
  verdict is retained, spends the grant and refuses `SPEC_REVIEW_REJECTED`, on
  replay too, without a second launch. A revision is a new draft with a new
  review if the tier allows, but in production it cannot continue the same run
  (see below): a revise verdict ends the run, and the revised draft starts a new
  run.
- Budget and replay. Before any workspace is captured or qualification probe
  charged, the producer refuses `POLICY_ACTION_LIMIT_EXHAUSTED` (tier allowance
  spent) or `SPEC_REVIEW_BUDGET_INFEASIBLE` (fewer than four probes plus the
  launch remain). A grant reserved and never launched, by any owner, is released
  and reserved afresh; an intent from an earlier owner fence refuses
  `INTENT_RECONCILIATION_REQUIRED` or the new
  `SPEC_REVIEW_RECONCILIATION_REQUIRED` and is never relaunched.
- A crashed spec review does not resume to `DONE` on the same request key. The
  review runs between the outer's qualification and its launch, and a retained,
  qualified, unlaunched outer is not resumable: the Codex host refuses
  `RETAINED_RUNTIME_NOT_REUSABLE` while the outer's home is staged again; the
  Claude host refuses `HOST_CAPABILITY_UNQUALIFIED` (`ADMISSION_CONFLICT`: the
  admission descriptor names the qualifying owner's generation) when
  `prepare_outer` replays its qualification. The mapped remedy for the Codex
  refusal, a new request key (`resume_with_new_request_key`), does not finish
  this run: on the same run id the fixture answers a bare new key with
  `RESUME_REQUIRED`, and with `--resume` it reaches
  `FRONTEND_COMPLETION_OBLIGATIONS_REMAIN`, because the first outer (qualified,
  never launched) stays an unsettled descendant of the run root
  (`state.py:4875-4887`). That gap predates this change for any crash between
  the outer's qualification and its launch; the review widens that window and a
  revise verdict lands in it. Recovery today is a new run. A
  crash between the seal and the lifecycle
  state is refused the same way on both hosts, so the unsealed single launch
  is not reached. Pinned by `tests/test_spec_review_production_resume.py` and
  `tests/test_spec_review_production_resume_claude.py`; the crash sweep
  (`tests/test_spec_review_crash_points.py`) pins the fixture host's own
  refusal at each point and that no second review, charge or outer launch
  follows. No re-fence of the retained outer and no seal replay exist.
- New refusal codes: `SPEC_REVIEW_REJECTED`, `SPEC_REVIEW_REQUIRED` (mapped
  `revise_acceptance_draft` / `inspect_spec_review_record`),
  `SPEC_REVIEW_RECONCILIATION_REQUIRED` (`inspect_retained_spec_review`),
  `SPEC_REVIEW_BUDGET_INFEASIBLE`, `SPEC_REVIEW_RESULT_REQUIRED`,
  `SPEC_REVIEW_OUTPUT_INVALID`, `SPEC_REVIEW_BINDING_INVALID`,
  `SPEC_REVIEW_NATIVE_PROOF_INVALID`, `SPEC_REVIEW_CONTEXT_INVALID`,
  `SPEC_REVIEW_ACTION_AMBIGUOUS`, `SPEC_REVIEW_RECORD_INVALID`.
- Review hardening (R1). Removing the key from a draft whose review was granted
  or recorded refuses `SPEC_REVIEW_REQUIRED` (the opt-in is not in the draft's
  hash, so it is read back from the review's record or grant). A sealed
  draft is refused before the reviewer is captured or qualified. The seal gate
  also verifies the finished reviewer child under the record.
- Opt-in and fixture-proven only: the reviewer is a Python host fixture with
  synthetic credentials and the crash points are injected at seams. This is not
  native host qualification and not E8. The outer's runtime receipt now has the
  review inside its 15 minute window; a host review slower than that strands the
  run the same way. In production one spec review per run is usable.

### Fixed (2026-10-05, spec-014 E8 prerequisite 3b: repair producer)

- A failed frozen check no longer hands straight back to recovery.
  `drive_managed_session` now gives the lifecycle a repair producer,
  `produce_repair` in `lib/run_state/recovery_producer.py`, beside the recovery
  producer and reusing its child, launch, settle, current-candidate and keyed
  replay plumbing. The repair child (role `worker`, receipt role `execution`)
  runs in an isolated copy of the CURRENT candidate. Its patch is harvested
  (`harvest_isolated_patch`, factored out of the recovery trial's check block) and
  retained as an `ffs.frontend-repair/v1` record, then merged through the
  journaled integration path (`integrate_retained_patch`, factored out of the
  recovery winner's) under the new `repair:<action_id>` journal key family;
  the role-`execution` receipt, `record_frontend_integration` and
  `bind_frontend_candidate` (parent = the candidate repaired) follow, and the
  lifecycle re-runs the frozen checks. An empty patch integrates nothing: the
  child settles, the grant stays spent, and the next repair or the handback
  follows. The new module `lib/run_state/repair_integration.py` is in the
  installer's managed lib list.
- The journal and the candidate chain bind a retained child record by key
  prefix, table-driven: `recovery-trial:` (unchanged) and `repair:` (schema
  `ffs.frontend-repair/v1`, action `repair`, child role `worker`, no check
  results). The repair's input must equal the LIVE current candidate of the
  shared preparation (the recovery-trial check, generalized by role), so a
  repair lands on a candidate a GSD wave advanced in place. No recovery-trial
  check was weakened.
- Budget and uncharged guard. Before any qualification the producer checks the
  remaining launch budget covers the repair (probes, launch, checks) and
  otherwise refuses `REPAIR_BUDGET_INFEASIBLE` before anything is reserved or
  charged; the lifecycle then takes the handback, so the run reaches recovery
  rather than a raw refusal. `FRONTEND_REPAIR_UNCHARGED` now fires when no NEW
  non-cancelled repair grant appeared (a set difference, not a count), so a
  stale unlaunched grant released and reserved afresh nets one grant.
- Replay. A repair resumes under a new owner fence only until its intent
  exists; from the intent on it refuses `INTENT_RECONCILIATION_REQUIRED` or the
  new `REPAIR_RECONCILIATION_REQUIRED` and never relaunches. A patch applied to
  the shared workspace but not yet bound refuses at the first existing guard
  that sees it (`WORKSPACE_INTEGRATION_PENDING`, then
  `FRONTEND_CHECK_CANDIDATE_STALE`); once the repaired candidate is bound the
  resume continues from it. A stale unlaunched
  grant is released through the new `cancel_unlaunched_repair`; the review
  release (`cancel_unlaunched_policy_review`) still refuses every repair.
  `resumable_outer_completion` also admits an `EXECUTE` stage that carries an
  issued repair (intent-bearing, not cancelled) or a failed frozen check on the
  current candidate; a bare `EXECUTE`, any other decision and an unsealed run
  still refuse `REQUEST_ALREADY_COMPLETED`.
- The tier's repair allowance counts a reserved or issued repair. So once it
  is spent, the lifecycle still gives an unfinished last repair (reserved but
  never launched, or issued but not integrated) to the producer
  (`repair_unfinished`). That repair is re-reserved, or refuses
  `REPAIR_RECONCILIATION_REQUIRED`; it is never skipped into a recovery
  handback. A finished last repair still hands back as before.
- New refusal codes: `REPAIR_BUDGET_INFEASIBLE` (consumed by the lifecycle),
  `REPAIR_RECONCILIATION_REQUIRED`, `REPAIR_ACTION_AMBIGUOUS`,
  `REPAIR_BINDING_INVALID`, `REPAIR_ACTION_INVALID`, `REPAIR_RECORD_INVALID`,
  `REPAIR_EVIDENCE_INVALID`, `REPAIR_WORKSPACE_INVALID`, `REPAIR_STAGE_INVALID`,
  `REPAIR_INPUT_INVALID`, `REPAIR_CANDIDATE_CHANGED`.
- Fixture-proven only: crash points are injected at seams over a Python host
  fixture with synthetic credentials. This is not native qualification and not
  E8; the spec-review producer is still open.

### Fixed (2026-10-03, spec-014 E8 prerequisite 3a: recovery producer)

- A retained handback at stage `RECOVER` is no longer a dead end. The stub
  that refused `RECOVERY_PRODUCER_UNAVAILABLE` is replaced by
  `lib/run_state/recovery_producer.py`: one recovery cycle per handback, a
  diagnosis child and one isolated trial child, read back by the existing
  `RecoveryController`; a winner is integrated by the existing journaled path
  and the run continues from its saved stage. A failed mapped check or a failed
  final-review verdict can recover to DONE; the three M3 shapes (a final review
  refused before it recorded a receipt) now reach a typed `NEEDS_DECISION`
  after their recovery instead of a dead end. No winner stops at
  `NEEDS_DECISION`; the shared candidate is never touched by a trial.
- The cycle is bound to the current candidate (its live base and the digest
  the handback froze), so a candidate advanced before the handback is the one
  recovered. The diagnosis child is captured, qualified and its launch
  material bound and validated before the cycle is reserved, and the cycle is
  reserved with the launch demand of the whole cycle, so a host, qualification,
  bind or budget refusal (`POLICY_STAGE_INFEASIBLE`) leaves the handback
  retained with no cycle spent; material bound for a refused reservation is
  released.
- Replay is keyed at every step. A retained intent is resumed only by the
  owner that issued it; under a later owner fence it refuses
  `INTENT_RECONCILIATION_REQUIRED` or the new `RECOVERY_RECONCILIATION_REQUIRED`
  and never relaunches. The controller's generation checks are unchanged.
  An unlaunched grant of an earlier owner is released and re-reserved. A new
  owner reusing a cycle qualifies a fresh child (its probes are charged
  again), so before any probe it checks the launch budget still covers the
  child and everything after it, and refuses `POLICY_STAGE_INFEASIBLE` if not.
- `resumable_outer_completion` now also admits a retained `RECOVER` stage and
  an `EXECUTE` stage that carries a recovery continuation bound to the current
  candidate; a bare `EXECUTE` stage, any other decision and an unsealed run
  still refuse `REQUEST_ALREADY_COMPLETED`. The
  Claude session rebinds a retained outer on resume, as the Codex session
  does. The qualification role checks admit `recovery`; the unlaunched-grant
  cancel set adds `diagnosis` and `recovery_trial` (never `repair`).
- A recovery winner is journaled onto a candidate a GSD wave already advanced
  in place on the shared preparation (the production shape of task-swarm). The
  journal's recovery binding compares the trial's input with the live frontend
  candidate of that preparation, not with the preparation's first input, so
  such a winner no longer refuses `WAVE_INTEGRATION_BINDING_INVALID`; the trial
  input must still equal the live candidate (until its own output is bound,
  then that output's parent), and the candidate's journals must be on that
  preparation.
- A final review refused before it recorded a receipt (the M3 attempt 33
  shape) spends its one grant and can never be recorded. After the recovery
  that follows it, the lifecycle moves `FINAL_REVIEW` to `NEEDS_DECISION`
  (`FRONTEND_COMPLETION_REVIEW_REQUIRED`) from the durable recovery
  continuation, instead of re-entering that review. A review still in flight
  (no recovery continuation) is re-entered as before.
- New refusal codes: `RECOVERY_RECONCILIATION_REQUIRED`,
  `RECOVERY_DIAGNOSIS_FAILED`, `RECOVERY_ACTION_AMBIGUOUS`,
  `RECOVERY_BINDING_INVALID`. One trial per cycle and no cached documents are
  deliberate ceilings.
- Fixture-proven only: crash points are injected at seams over a Python host
  fixture with synthetic credentials. This is not native qualification and not
  E8; the ordinary repair and spec-review producers are still open.

### Fixed (2026-10-03, spec-014 E8 prerequisite 2: Claude qualification crash replay)

- A managed Claude-host run that crashed between staging its private runtime
  and the outer launch no longer refuses `HOST_CAPABILITY_UNQUALIFIED` on
  resume. It replays its persisted qualification plan, as the Codex host
  already does. A non-secret seed (session ids, the outside-sentinel suffix,
  per-probe credential sha256/device/inode) and a binding record are written
  under `qualification-preparation:<activity_id>` before the qualification
  activity exists; any drift on replay refuses
  `QUALIFICATION_PREPARATION_CONFLICT`.
- `stage_or_reuse_private_claude_runtime` reuses a retained stage only when
  every file matches what staging would write from the present source
  (candidate closure, settings, access-only credential projection) with its
  staging mode, one link and private directories; otherwise it raises
  `RetainedClaudeRuntimeNotReusable`. Nothing retained is repaired or rewritten.
- Completed probes are not re-run; their receipts and streams are verified.
  Retained scratch, evidence and the admission file are accepted only with exact
  bytes, owner, mode and link count.
- `prepare_managed_claude_session` refuses a retained real outer launch before
  allocating anything (`INTENT_RECONCILIATION_REQUIRED` /
  `REQUEST_ALREADY_COMPLETED`), mirroring the Codex host. A retained run written
  before this change (no preparation record) stays fail-closed.
- Fixture-proven only: crashes are injected at seams. This is not native Claude
  qualification and not E8.

### Changed (2026-10-03, spec-014 Release C: Codex CLI 0.160.0 compatibility pin and native review row)

- Codex CLI `0.160.0` is admitted as a seventh exact compatibility pin,
  alongside `0.154.0`, `0.155.1`, `0.156.1`, `0.157.0`, `0.158.0` and
  `0.159.0`, on top of the unchanged `>=0.137.0,<0.148.0` range. The runner
  host moved to `0.160.0`, so `setup.sh --doctor` reported `codex-cli-version`
  as failed. The change is data only: the installer policy, the `gsd-run` range
  check, the docs and the native review pin table. `codex exec --help` is
  byte-identical to `0.159.0` (every flag FFS passes is unchanged, including
  `--add-dir`), the read-only ephemeral subscription-auth `probe_host` shape
  returned `FFS_HOST_PROBE_READY`, and the `UserPromptSubmit` hook seam and every
  hook-suppression control gave the same result as `0.159.0`. The npm launcher
  (`codex.js`) is byte-identical to `0.159.0` and the platform package layout is
  unchanged, so the F53 Node and vendor-executable bindings resolve as before.
  The full native review override set (`--strict-config`, 34 `features.*=false`)
  was run against the `0.160.0` binary and accepted; an unknown feature key is
  still rejected.
- Native final review admits `0.160.0`: `_CODEX_PINS["0.160.0"]` carries tag
  `rust-v0.160.0`, commit `a956835d020762cb2b57...`, tool digest `849ef21d...`
  (identical to `0.159.0`: `spec_plan.rs` is byte-identical), config digest
  `7ce31bde...` and model digest `961f3051...`, each recomputed from the raw
  upstream files at that tag. Versus `0.159.0` the config schema gains two
  default-off Guardian feature flags and two Guardian `auto_review` keys and the
  model protocol gains one optional serde-default field; nothing FFS sets was
  removed or retyped and no new tool registration route appears.
  `send_message_to_user_async` still exists, so its `false` override stays in the
  review argv and private `config.toml` for `0.160.0` (`_CODEX_EXTRA_DISABLED`).
  Provenance and replay use the row for the material's own version, so a
  `0.160.0` material carrying another version's row is refused as drift.
  Audit basis is the source audit plus the host probes above, not a live
  tool-absence review session. `0.160.1`, `0.161.0`, and every other untested
  0.160.x or later release stay refused.

### Fixed (2026-10-02, spec-014 Release C: 1c r1 cross-vendor review follow-up)

Seven findings on the wave helper, each with a test in
`tests/test_ffs_supervised_wave_helper.py`:

- `--dispatch-wave` could launch the same manifest twice (a repeat after a
  launch that died, or two at once); the removed template refused a
  manifest-only set. It now takes a private exclusive claim
  (`wave-<N>.dispatch-claim.json`, `0600`, created `O_EXCL|O_NOFOLLOW`, fsynced
  with its directory) before it launches, and removes it only after the result
  and receipt are published. A claim with no complete result and receipt is an
  uncertain launch: exit 78, never a relaunch, and it also makes the set
  partial for `--prepare-wave` and `--write-wave-manifest`. A complete set still
  validates its receipt and returns; a claim left beside one is ignored. A
  dispatch whose claim succeeds only after the winner released (it passed the
  result/receipt check first) re-checks after claiming, releases its own claim,
  and validates the winner's receipt instead of launching again. No
  reader enumerates the wave directory: `supervisor.py`, `wave_candidate.py` and
  `candidate_chain.py` build explicit `wave-<N>.*` paths, and the workspace
  inventory in `wave_execution.py` prunes the whole `.planning/.ffs-supervised`
  subtree.
- `--dispatch-wave` now runs the writer's manifest binding (`wave`, `admission`,
  `orchestrator_root`) on the manifest it reads, before it validates a receipt
  or launches, so another wave's retained evidence is refused.
- `.planning` must be a real directory (not a symlink, not a file): `mkdir`
  resolved the path string, so a symlink there moved the private directories out
  of the workspace. After creation the wave directory's real path must equal its
  expected path before any file is created or read. Residual: a process of the
  same user can still swap a path component between those checks and the later
  path-based opens (Node has no `openat`); the `0700` directories keep every
  other user out.
- A failing `fchmod` or `close` while preparing a private directory is a named
  refusal (78), not a raw exit 1.
- Each documented block refuses with a named exit-78 message, before it runs
  `node`, when neither `CODEX_HOME` nor `CLAUDE_CONFIG_DIR` is set.
- A wave mode is recognized only as the first argument, so a legacy form whose
  value happens to be a mode name keeps its exact former behavior.
- `--write-wave-manifest` refusing a lone result or a lone receipt is pinned by
  a test instead of by a prose match in the doc.

### Fixed (2026-10-02, spec-014 Release C: 1c shipped supervised-dispatch wave helper)

- Live M5b (`e2e-m5b-phase02`, FFS `1ebe2a3`): the outer GSD orchestrator
  hand-wrote the admission-binding and wave-directory script that the patched
  `executor-isolation-dispatch.md` shipped as a bash+node template, read an
  unexported `FFS_ROOT` carried from an earlier tool call, `set -e` aborted
  silently, and FFS refused `WAVE_EXECUTION_UNPROVEN` at EXECUTE. Each tool
  call of the outer model is a fresh shell, so no documented step may depend on
  a variable from another.
- The shipped adapter `gsd-core/bin/ffs-supervised-dispatch.cjs` now owns that
  binding through three modes that take only the wave number and re-derive the
  rest from `FFS_SUPERVISED_ADMISSION_FILE`,
  `FFS_SUPERVISED_DISPATCH_COMMAND_JSON` and the current directory, one shared
  resolver for all three:
  - `--prepare-wave <N>` reads and validates the admission exactly as
    `gsd-tools` `dispatch-ffs-supervised` does (plus the exact admission key
    set a manifest embeds), requires `git rev-parse --show-toplevel` to equal
    the admission workspace byte for byte, validates `activity_id` and the wave
    number, creates the three private `0700` directories without following a
    symlink, classifies retained evidence, and prints one JSON object (`wave`,
    `admission`, `mode`, `commit_mode`, `apply_between_waves`, `manifest_path`,
    `result_path`, `receipt_path`, `retained` = `none` or `complete`).
  - `--write-wave-manifest <N>` re-runs the binding, refuses unless `retained`
    is `none`, requires the manifest's `wave`, `admission` and
    `orchestrator_root` to be the bound ones, and writes through the unchanged
    `writeManifestFromStdin` path.
  - `--dispatch-wave <N>` re-runs the binding and then runs the unchanged
    `--manifest`/`--output` logic on the resolved paths, including the detached
    re-spawn and the retained-complete receipt validation that never relaunches.
  Every refusal (missing or malformed admission, workspace mismatch, bad
  `activity_id` or wave number, a symlinked private directory or retained file,
  a partial retained set, no manifest to dispatch) exits 78 with one named
  reason on stderr and writes nothing. The `--write-manifest <file>` and
  `--manifest <file> --output <file>` forms and the
  `.planning/.ffs-supervised/waves/<activity_id>/wave-<N>.*` layout read by
  `supervisor.py`, `wave_candidate.py` and `candidate_chain.py` are unchanged.
- The doc section now has three fenced blocks (prepare, write, dispatch). Each
  runs alone in a fresh `bash -euo pipefail` with only the host environment
  (`FFS_SUPERVISED_*`, `CODEX_HOME` or `CLAUDE_CONFIG_DIR` to locate the
  adapter) plus `FFS_WAVE_NUMBER` and, for the write step,
  `FFS_WAVE_MANIFEST_JSON`; the `dispatch-ffs-supervised` descriptor block and
  the `FFS_ADMISSION_BINDING` `node -e` block are gone. `_managed_gsd_prompt` is
  unchanged.
- The pinned patch digest and the doc and adapter output digests are updated in
  `lib/ffs_installer.py` and `tests/verification/test_gsd114_compatibility_patch.py`.
  `test_doc_writer_step_uses_write_manifest_and_drops_raw_buffer_writer` pins
  the new `--write-wave-manifest` block in place of the removed
  `--write-manifest "$FFS_WAVE_MANIFEST"` template lines. Tests:
  `tests/test_ffs_supervised_wave_helper.py`.

### Fixed (2026-10-01, spec-014 Release C: F51c every final-review crash point resumes or refuses typed)

- Live M5 (`e2e-m5e-phase02`): `frontend-start` died while the final
  reviewer's workspace was `preparing` (generation N-1, no reviewer
  activity). The same-key resume took the retained not-ready preparation and
  ran `prepare_workspace` on it, which refused `FENCE_REVOKED` (rc 4) in
  `_guarded_workspace_effect`. `_current_reviewer` now leaves a reviewer
  workspace an earlier owner began but never made READY exactly as retained
  (row, worktree and branch kept as evidence; nothing finished, nothing
  deleted) and captures a fresh one under the next attempt key. A READY
  workspace with no reviewer is still revalidated and reused.
- A crash after `settle` (outer succeeded) and before `DONE` refused
  `FENCE_REVOKED`: the resume could neither re-fence the settled outer nor
  re-capture the candidate from it. `rebind_retained_child` leaves an
  activity this run already settled `succeeded` as it is, and
  `drive_frontend_lifecycle` skips `FINAL_REVIEW` checks only when a succeeded
  review receipt binds the current candidate (the review ran after those
  checks passed; the `DONE` gate re-verifies checks, receipt and candidate
  bytes). An ancestor's review never skips the checks.
- Crash points between `FINAL_REVIEW` and `DONE`, with their resume outcome:
  stage entered, reviewer workspace begun, worktree created before its
  native identity, overlay interrupted, overlay applied but unpublished,
  READY but locked, READY with no reviewer, reviewer activity created, probes
  released with a dead group or completed, reviewer promoted, review recorded,
  reviewer settled, everything settled: `DONE` with one review. A probe
  reserved and never spawned or with a live child or group member:
  `INTENT_RECONCILIATION_REQUIRED`. A review grant reserved, or a review
  launched by an earlier owner: `REVIEW_RECONCILIATION_REQUIRED`; a review
  intent never acknowledged or permitted: `INTENT_RECONCILIATION_REQUIRED`.
  Tests: `tests/test_final_review_crash_points.py` plus the F51 resume files.

### Fixed (2026-10-01, spec-014 Release C: F51b a resume keeps the workspace row a sealed receipt hashed)

- Live M5 (`e2e-m5c-phase02`, after F51 rolled out): the same-key resume of a
  run killed at `FINAL_REVIEW` refused `ACCEPTANCE_RECEIPT_BINDING_INVALID`
  (rc 5) at the lifecycle's first candidate resolution. The outer's execution
  receipt, recorded by `bind_wave_execution_candidate` before the crash,
  hashes the outer workspace's full `context_workspaces` row, generation
  included; F51's `rebind_retained_child` re-fenced that row through
  `revalidate_ready_fence`, so the re-verified receipt no longer matched. The
  F51 tests used a host that runs no supervised GSD wave, so no execution
  receipt or frontend candidate existed for the resume to re-verify.
- `rebind_retained_child` no longer writes a child's workspace row when the
  child has an activity: `revalidate_ready_fence(..., rebind=False)` runs the
  same READY, worktree, snapshot and unsettled-launch proofs without a write,
  and only the bound pending or active activity moves to the current
  generation. A preparation with no activity yet is rebound as before. The
  preparation-hash formula and what a receipt binds are unchanged.
- Readers of that row take the bound activity as its fence: prelaunch and
  wave capture (`_capture_bound_snapshot`) accept a child row of an earlier
  generation only through a current-generation active activity bound to it
  (the root row must still be current), and
  `resolve_current_frontend_candidate` checks the row's binding without its
  generation and keeps requiring the selected activity at this generation.
  An activity reaches a new generation only through a launch on a current
  row or this revalidated resume. Tests:
  `tests/test_final_review_resume_receipt.py` (the receipt recorded through
  the real wave path, the resume runs the F51 seam and the real lifecycle to
  `DONE` with the hashed row unchanged).

### Fixed (2026-10-01, spec-014 Release C: F51 a crash after the settled outer launch resumes to DONE)

- M5 (`e2e-m5a-phase02`) killed `frontend-start` at policy stage
  `FINAL_REVIEW` while the native reviewer's qualification probes ran. The
  outer orchestrator's launch had settled `completed_succeeded`, so the
  same-key resume refused `REQUEST_ALREADY_COMPLETED` before the lifecycle
  could continue, and the run could never reach `DONE`.
  `prepare_managed_codex_session` now asks `resumable_outer_completion`
  first: a settled, succeeded outer launch whose completion evidence still
  verifies, under a sealed lifecycle already at `FINAL_REVIEW` (entered only
  after the execute producer bound the candidate and its wave proof), is
  retained input. The session skips outer staging, re-qualification and the
  outer contract (its `prepare_outer` refuses), and `drive_managed_session`
  binds the retained outer completion as before. Any other settled launch,
  including `completed_failed`, `closed_dead`, a legacy unsealed run and a run
  at `EXECUTE` or `RECOVER`, keeps its refusal.
- A resumed owner holds a new fence generation, and capture, child workspaces
  and qualification require the current one. `rebind_retained_child` puts the
  retained outer's READY workspace through the existing
  `revalidate_ready_fence` (which refuses `INTENT_RECONCILIATION_REQUIRED`
  while any launch on it is unsettled) and only then moves the outer activity
  to the current generation. The final review producer does the same for a
  retained ready reviewer workspace that has no reviewer activity yet.
- A reviewer qualified under an earlier owner fence is never re-qualified
  (review r1, R1-1/R1-2): its admission file, probe settlements and private
  home bind that fence, its home fails strict staging reuse once probes wrote
  evidence, and a probe released when the owner died stays unsettled.
  `_current_reviewer` abandons it instead: each unfinished probe must pass
  the new `ControlStore.close_dead_qualification_intent` (a qualification
  launch of an earlier generation whose released run owner and child both
  probe DEAD on this boot, and whose child's whole process group is gone
  (the `_launches_provably_dead` proof, now `process_identity.process_group_gone`;
  review r2, R2-1), becomes `closed_dead`, its debit retained and its
  result never adopted; anything else refuses
  `INTENT_RECONCILIATION_REQUIRED`), the reviewer is aborted, and a fresh
  reviewer (next attempt key, new activity, workspace and private home)
  qualifies on the channel-less review supervisor with standalone leases
  (F50). The dead probe's admission is reclaimed by the queue's dead-owner
  rule. The DONE gate accepts a `closed_dead` qualification probe only on a
  failed or aborted activity. A review grant already reserved against such a
  reviewer refuses `REVIEW_RECONCILIATION_REQUIRED`.
- A final review launch retained from a crashed owner is never launched again:
  reserved or acknowledged without a permit still refuses
  `INTENT_RECONCILIATION_REQUIRED`; one issued by an earlier owner fence now
  refuses the new `REVIEW_RECONCILIATION_REQUIRED`
  (`inspect_retained_review`), because native review completion proof binds
  the issuing fence. A crash after the review was recorded finishes to `DONE`
  idempotently. Tests: `tests/test_final_review_resume.py` (real store and
  CLI entry; nothing held in the admission queue after the crash or the
  resume) and `tests/test_final_review_resume_sigkill.py` (a SIGKILLed child
  process, then the real qualify_runtime closure, staging and
  qualify_managed_runtime; only the Codex observer and verify_runtime are
  scripted).

### Fixed (2026-10-01, spec-014 Release C: F54 final-review evidence ids follow the published grammar)

- The sealed final-review response grammar (`final_review_output_contract`,
  `evidence.id`) told the reviewer a criterion evidence id is a
  "rule/check/invariant" id, but `validate_native_review_evidence` pooled
  criterion evidence only under the criterion's evidence-rule ids. A reviewer
  that followed the grammar, citing the required rule id (`check-logs`) plus one
  of the criterion's mapped check ids (`version-flag`) with that check's real
  `result.json` locator and sha256, was refused
  `FINAL_REVIEW_EVIDENCE_SCOPE_INVALID`, the lifecycle handed back, and the run
  ended with no recovery producer (M3 attempt 33, Codex 0.159.0). The spec has
  no rule for criterion evidence ids, so the published grammar governs: a
  criterion evidence item may now be labelled by one of that criterion's
  evidence-rule ids (pool: the terminal receipts of all its checks, as before)
  or by one of its mapped check ids (pool: only that check's own receipt, which
  is stricter). Ids stay unique per criterion, `(locator, sha256)` must come
  from the pool, a pass still needs every required rule id
  (`FINAL_REVIEW_EVIDENCE_MISSING`), and another criterion's check id, an
  invariant id, an unknown id and a selected source stay refused. A rule and a
  check sharing one id must satisfy both pools. The grammar text now says
  exactly this and names invariant ids as finding-only. Findings evidence
  validation already matched the grammar and is unchanged.
- Follow-up: because a criterion may now label evidence with a mapped check
  id, `validate_draft_material` refuses `POLICY_DRAFT_INVALID` when a check id
  equals an evidence-rule id of a different criterion (either order), or when
  any check or evidence-rule id is `review-process-result`. Otherwise a review
  could pass evidence validation and then fail receipt recording
  (`POLICY_RECEIPT_INVALID`, non-unique evidence ids) once
  `record_final_review` flattens every criterion's evidence plus the reserved
  process-result row into one receipt. A check id equal to a rule id of the
  same criterion stays accepted.
  The refusal applies to newly created drafts only (`new_draft=True`, passed by
  `create_acceptance_draft`), so a draft or seal stored by an older build still
  reads back, and on such a seal `validate_native_review_evidence` does not
  offer a check id that equals another criterion's rule id, or
  `review-process-result`, as an evidence label for its criterion.
  The published output contract now states the same rule: a criterion carries
  `non_label_check_ids` (the mapped check ids minus `labelable_check_ids`, the
  helper the validator uses) only when that list is non-empty, so the grammar
  never permits a label the validator refuses and a collision-free seal's
  contract is no larger than before.

### Fixed (2026-09-30, spec-014 Release C: F53 native review runs the Codex JS launcher with its Node)

- The managed native final review exited within about a second on an
  npm-installed Codex (M3 attempt 31, Codex `0.154.0`): stderr read
  `env: node: No such file or directory`, then `AUTH_REVOCATION_UNPROVEN`. Every
  npm install is a `.js` launcher (`bin/codex.js`, `#!/usr/bin/env node`), but
  the native review environment hardcoded `PATH=/usr/bin:/bin`, so `env` could
  not find Node. The review process receives `native.environment` (the
  supervisor launches with `launch_environment = material.execution_environment()`);
  the separate artifact-envelope `PATH` in `produce_final_review` is never used to
  launch it, is not compared with it, and is left as it was.
  - The Codex review `PATH` is now built exactly as the host launch builds it, through
    shared helpers in `host_capabilities` (`codex_node_binary`, `codex_native_binary`,
    `codex_path_entries`) that `codex_closed_environment` also uses, so the two cannot
    drift: the verified Node's directory first, then the launcher's parent, then
    `/usr/bin:/bin`. Node goes first because `#!/usr/bin/env node` takes the first `node`
    on PATH; with the launcher's directory first, a different `node` placed beside
    `codex.js` would have run (the host launch had the same order). The resolved Node must
    be a regular file named `node`: a symlinked `node` (`node -> node20`) could be
    retargeted after verification and would run an unverified Node, so it is refused at
    prepare and again at replay (Homebrew Cellar and nvm installs have a regular
    `bin/node`; a Volta shim is refused). A native
    (non-`.js`) binary gets its own parent plus the system dirs and no Node directory,
    even when Node is ambient. Claude review material is unchanged. Because the host
    launch shares the helper, a `.js` launcher's closed environment (and so its policy hash)
    now lists Node first; a runtime qualified before this change for an npm install is
    re-qualified, while a native binary's PATH is unchanged.
  - A `.js` launcher requires both pins from the reviewer runtime's qualified chain,
    `node_sha256` and `native_sha256` (`NativeReviewRequest`, threaded by
    `produce_final_review`); a request without them refuses before any runtime
    directory exists. Preparation reads each binary once, the read whose digest is
    recorded, and compares that digest with the pin, so a swap after resolution cannot
    be recorded. The Node is located as the host launch locates it (`CODEX_NODE_BINARY`
    or `node` on PATH). The vendor executable the launcher spawns, which the review
    material previously did not bind at all, is bound the same way. It is located by
    replaying the launcher's own `findCodexExecutable` (`codex-cli/bin/codex.js`, byte
    identical at `rust-v0.154.0` and `rust-v0.159.0`): the platform package and target
    triple come from its table, keyed by `process.platform` and `process.arch` as reported
    by the verified Node itself (run by absolute path, fixed minimal environment, 10 s
    timeout; a failed probe, malformed output or an unknown pair refuses), not by Python's
    `platform.machine()`, which can differ under Rosetta or with an x64 Node on arm64. Then
    `require.resolve("<package>/package.json")` from the launcher's directory (each ancestor
    `node_modules`, nearest first, the first step of Node's order), then
    `<package>/vendor/<triple>/bin/codex`. A resolved package without the executable, or with
    an `exports` map, refuses. The previous wildcard (`codex-*/vendor/*/bin/codex`, first
    match) and an ambient `CODEX_NATIVE_BINARY` could bind a decoy, so both are gone. An
    ambient `CODEX_NATIVE_BINARY` naming any file other than the one the launcher spawns now
    refuses with a clear reason instead of being silently honoured or silently ignored. Host
    qualification (`_binary_chain`), the runtime observer (`executable_chain`) and the native
    review use the same `codex_node_binary` and `codex_native_binary` helpers, so the
    qualified chain and the review bind one executable. The Node is checked against its pin
    before it is run for the probe.
  - Limitation: the native review does not emulate the rest of Node's resolution order
    (NODE_PATH, `$HOME/.node_modules`, `$HOME/.node_libraries`, `$PREFIX/lib/node`) or the
    launcher's fallback to a local `vendor/` directory, which only applies once those fail.
    A Codex install whose platform package is found in no ancestor `node_modules` of the
    launcher, including one carrying only a local `vendor/` dir, therefore refuses native
    review (and qualification) instead of binding a guess.
  - The material records `node_binary`, `node_sha256`, `native_binary` and
    `native_sha256` in its provenance. Replay never consults the ambient environment: it
    re-hashes both stored paths, recomputes the expected `PATH` from the stored binary
    and Node, and refuses a tampered `PATH`, a swapped or forged Node or vendor
    executable, or a `.js` material that sheds either identity. Every `PATH` entry must
    be absolute and free of the separator.

### Fixed (2026-09-30, spec-014 Release C: F52 native review admits Codex CLI 0.159.0)

- Every managed native final review on a Codex 0.159.0 host refused with
  `NATIVE_REVIEW_MATERIAL_INVALID`. `native_review_runtime` pinned one audited
  Codex snapshot (`0.154.0`: release, commit and the SHA-256 of `spec_plan.rs`,
  `config.schema.json` and `openai_models.rs`) and refused any other CLI version
  in both `prepare_native_review_runtime` and `validate_native_review_material`,
  even though `0.159.0` was already admitted for ordinary runs. The pin is now a
  table keyed by CLI version with two rows, `0.154.0` (unchanged, constants keep
  their names) and `0.159.0` (tag `rust-v0.159.0`, commit `687a119f0fca...`,
  tool digest `849ef21d...`, config digest `eda7251b...`, model digest
  `4c8b5caf...`, each recomputed from the raw upstream files at that tag). The
  provenance emitted into the material and the provenance checked on replay both
  come from the row for the material's own version, so a `0.159.0` material
  carrying `0.154.0` digests (or the reverse, or any mixed row) is refused as
  provenance drift. Every other Codex version (`0.155.1`, `0.156.1`, `0.157.0`,
  `0.158.0`, `0.159.1`, ...) still refuses. Claude review material is unchanged.
  - Since `0.156.1`, `spec_plan.rs` also registers a `send_message_to_user_async`
    tool when the default-off, under-development feature of the same name is
    enabled. Nothing enables it under FFS's private `CODEX_HOME` and
    `--ignore-user-config`, but the "all tool routes are closed" claim in the
    review closure would no longer have been strictly true. For `0.159.0` the
    review argv (`-c features.send_message_to_user_async=false`) and the private
    `config.toml` now disable it too; replay rejects a `0.159.0` config or argv
    that lacks it. It is deliberately not passed for `0.154.0`, whose audited
    schema has no such key and where `--strict-config` rejects unknown features.
    The other 33 disabled features, `tools.experimental_request_user_input`,
    `tools.update_plan`, `web_search`, `mcp_servers`, `model_catalog_json` and
    `model_reasoning_effort` have identical schema shapes in `0.159.0`.
  - Audit basis: the per-version source audit, not a live model run. The
    behavioural tool-absence proof on a real `0.159.0` session is the separate
    live native-review probe; this change makes that probe (and real final
    reviews) possible.

### Fixed (2026-09-30, spec-014 Release C: F50 the final reviewer qualifies on a standalone lease)

- The managed frontend crashed at the native final review's first
  qualification probe with an uncaught
  `run_state.resource_groups.ResourceGroupRefused: RESOURCE_GROUP_NOT_AVAILABLE`
  (Python traceback, exit 1). The Codex and Claude `qualify_runtime` closures
  were bound to the outer orchestrator's supervisor, whose coordinator is the
  `ManagedParentResourceCoordinator`. That coordinator's prepaid group is marked
  `parent_ended` and then `closed` when the outer launch finishes, which is
  before any final review starts, and `claim_child` only claims from a
  `reserved` group. Sealed checks and the native review launch already ran on
  the separate channel-less review supervisor with plain standalone leases; only
  the reviewer's qualification probes were left on the outer one.
  - Routing: both `qualify_runtime` closures take an optional keyword
    `supervisor`, defaulting to the outer supervisor, and `produce_final_review`
    passes the channel-less supervisor it was given. The reviewer's probes now
    take standalone leases like the sealed checks. The `HostRuntimeSeam.qualify`
    positional contract is unchanged, and wave workers still qualify on the
    outer supervisor inside its prepaid group. The `bind` closure needed no
    change: the reviewer launch already runs on the channel-less supervisor.
  - Fail early: `ManagedParentResourceCoordinator.acquire` refuses a non-parent
    request with `RESOURCE_PARENT_GROUP_ENDED` when the group is no longer
    `reserved`. The check runs before any launch or qualification intent is
    reserved, so no orphan intent is left behind.
  - Backstop: `Supervisor._bind_shared_resource` converts `ResourceGroupRefused`
    to `SupervisorRefused` with the same code, so no path can escape as an
    untyped traceback.
  - Boundary (F50 review round 1): resource-layer refusals now surface as the
    managed-run typed envelope (exit 78, the refusal's own code, recovery action
    `inspect_managed_admission`) at the one place that already maps
    `SupervisorRefused`, `FrontendPolicyRefused` and `RunPolicyRefused`
    (`_managed_run_refusals` in `cli.py`, used by `_cmd_fixture_start` and
    `prepare_frontend_run`). That covers `ResourceGroupRefused` (a refusal
    during group close used to escape as a Python traceback),
    `ManagedAdmissionRefused` (was exit 6 with no managed cause) and
    `ControlStoreRefused` with a `RESOURCE_` code, such as
    `RESOURCE_PARENT_GROUP_ENDED` (was exit 5). A `SupervisorRefused` whose
    code starts with `RESOURCE_` (the `_bind_shared_resource` backstop, the
    spawn-safety check) is classified as a resource refusal too, ahead of the
    generic supervisor branch, so its recovery action is
    `inspect_managed_admission` and not `qualify_host_adapter`. Other authority refusals, for
    example `FENCE_REVOKED` (exit 4), are re-raised unchanged and keep their
    own contract. No caller below the boundary relies on these escaping.
  - Tests use real stores, supervisors, admission queue and coordinators. The
    lifecycle assembly runs the real Codex `qualify_runtime` closure and
    `produce_final_review` with a scripted probe launched through the
    supervisor the closure hands over: the reviewer probe takes a standalone
    lease (null `group_id`), the orchestrator stays on the outer supervisor, and
    the run reaches DONE. Further tests cover the ended-group refusal with no
    intent row, the typed backstop, a wave-worker probe that still claims its
    prepaid slot, the Claude closure routing a given supervisor, and the
    boundary envelope for a late child, a group-close refusal and a reviewer
    admission refusal, with a guard that `FENCE_REVOKED` still exits 4. The Codex
    binary, runtime staging and the observer's real probes are fixture stand-ins.

### Fixed (2026-09-30, spec-014 Release C: F49 gsd's ephemeral auto-chain flag write is no change)

- gsd-core's `execute-phase` workflow tells the orchestrator to run
  `gsd_run query config-set workflow._auto_chain_active false` before any
  config read, and `setConfigValue` (`gsd-core/bin/lib/config.cjs`) always
  rewrites the tracked `.planning/config.json` as
  `JSON.stringify(config, null, 2)`. An orchestrator that ran the step left a
  tracked modification in its workspace, the wave overlay captured it, and the
  candidate input digest no longer matched the clean preparation, so the run
  refused `FRONTEND_INTEGRATION_CHAIN_INVALID`. Orchestrators that skip the
  step never hit it, so the failure was nondeterministic. A worker that runs
  `execute-phase` in its own child workspace can do the same, which
  `harvest_scoped_patch` counts as an out-of-scope modification. gsd-core
  documents the key as "Internal: tracks whether autonomous chaining is active"
  (default false). Per operator decision D8, FFS now treats exactly that edit as
  no change. The one shared inventory (`_inventory_and_hidden`) first restores
  the base bytes of `.planning/config.json` when `workflow._auto_chain_active`
  set to the JSON boolean `false` is the ONLY difference from the base commit's
  blob. Wave and prelaunch snapshots, every `harvest_scoped_patch` inventory
  pass, the candidate chain, frontend completion, local check verification and
  recovery trial checks all read that inventory, so they agree. F40 already
  restored an undeclared config edit in a worker workspace just before harvest;
  this covers the orchestrator workspace and every other seam. The match is
  exact and fails toward "still modified". gsd-core's rewrite is
  deterministic from the base blob, so the file counts as the flag write only
  when its bytes equal `json.dumps(expected, indent=2, ensure_ascii=False)` with
  no trailing newline, where `expected` is the strictly parsed base with
  `workflow._auto_chain_active` set to `false` (appended last in `workflow`
  when absent, kept in place when present):
  - the file is exactly `.planning/config.json`, with case-exact names, a real
    `.planning` directory, and a single-link regular file (no symlink, no hard
    link), and the base commit has a blob for it;
  - the base parses as a JSON object with a `workflow` object, with no
    duplicate keys and no `NaN` or `Infinity`; the base's own flag is absent or
    exactly `false`;
  - a moved existing flag, a whitespace change, a trailing newline or any other
    edit is a different byte sequence, so it still counts;
  - Python and JS can serialize some inputs differently, so the base must not
    hold an integer-like object key (JS orders those first), any float (`1.0`,
    `1e21`, `-0.0`, `1e400`), an integer beyond 2**53, or a lone surrogate.
    Such a file is never normalized and keeps counting as modified, which is
    the safe side. Integers within 2**53 are fine, and so are the real
    configs checked (no floats, no integer-like keys);
  - the executable bit matches the base mode.
  The restore writes in place through one verified inode, with no rename and no
  temporary file, because POSIX cannot rename only if the inode still matches.
  `.planning` is opened no-follow from the workspace and `config.json` is opened
  through that directory descriptor with `O_RDWR|O_NOFOLLOW`. The same
  descriptor is read, checked (regular file, single link) and, if the bytes
  match, truncated and rewritten, so the write can only ever touch the inode
  that was read and a hard link can never make it write another path's file.
  Right before the write the open file must still be the one read (same link
  count, size and times), the path must still name it, and `.planning` must
  still be the directory under the workspace; on any mismatch nothing is written
  and the file counts as modified. A swap or move after that check leaves the
  path showing other content, which also counts. A directory that moves after
  the write, and a write that fails after the truncate, are refused with
  `SOURCE_CHANGED`. Permission bits and ownership stay as they were. Accepted
  limit: while the base bytes are written in place, a concurrent reader (only
  the workspace's own model process) can briefly see empty or partial config;
  every FFS inventory decision reads through the verified fd or re-reads after
  the write. Tests cover the inventory, a worker harvest, wave and prelaunch
  snapshots on a real orchestrator workspace (digest equal to a clean
  capture), negative cases for every rule above, and races injected after the
  read, right before the final check, at the commit call and after the write.

### Fixed (2026-09-30, spec-014 Release C: F48 final-review workspace is prepared as inventory)

- The managed native final review refused with `WORKSPACE_BINDING_MISMATCH` as
  soon as it tried to qualify its reviewer runtime, after both sealed checks had
  passed, and no reviewer activity row was created. `produce_final_review`
  prepared the reviewer workspace with `role="reviewer"`, but
  `qualify_managed_runtime` (Codex and Claude) always creates its child activity
  as `inventory`, and `create_child_activity` requires the workspace `child_role`
  to equal the role it is given. Qualification then promotes activity, binding
  and workspace to the final role, and `promote_qualified_activity` in turn
  requires the workspace to still read `inventory`. Workers already follow this
  path (they prepare `inventory` and are promoted to `worker`); the final review
  was the only caller that skipped it. `_reviewer_workspace` now prepares the
  reviewer workspace as `inventory` and accepts `inventory` (before promotion) or
  `reviewer` (a retained preparation replayed after promotion). Every other
  reader of the reviewer workspace role (`final_review_context`, the
  `child_role=b.role` joins in `cli.py`, `_assert_release_binding`) runs after
  promotion or compares the workspace with its binding, so it holds in both
  states. The producer test's `qualify` stub had created the reviewer child
  directly, a shape production cannot produce, which is why the suite never saw
  this. It now runs the real sequence against the real store (inventory child,
  four completed probes, `promote_qualified_activity`), and a focused test
  drives `_reviewer_workspace` through qualification and replay.

### Fixed (2026-09-30, spec-014 Release C: F47 sealed checks write their output through pipes)

- The supervisor opened `stdout.log` and `stderr.log` in the launch's evidence
  root and handed those regular files to the child as fds 1 and 2. A sealed
  local check runs under a Seatbelt profile that grants no `file-read-metadata`
  on the evidence root, so `fstat(1)` and `fstat(2)` failed with EPERM inside
  the check. pytest's fd capture calls `os.fstat(targetfd)`, treats the fd as
  invalid on error, dup2s `/dev/null` over fds 1 and 2 and closes them when it
  finishes, so Python then exited 120 with empty output. The F46 tests missed
  it because they ran the argv with pipes, where `fstat` is allowed. A sealed
  check (a launch that carries local check material) now gets a pipe for each
  of stdout and stderr, and the supervisor copies both into the same two log
  files, created with the same flags and mode as before. No sandbox grant was
  added. Workers, the orchestrator and qualification launches keep file-backed
  stdio unchanged. A known limit of this design: if the supervisor itself dies
  mid-check, the check loses its output pipe and its logs stay incomplete.
  Nothing certifies them, because a resumed run refuses with
  `FRONTEND_CHECK_RECONCILIATION_REQUIRED` and only a live handle reads check
  logs.
  - One selector thread reads both pipes in 64 KiB chunks and writes the bytes
    unchanged, so neither stream can stall the child while the other is read
    and nothing is buffered beyond one chunk. A failed log write is recorded
    while the pipes keep being read, so the child never blocks on a full pipe.
  - The stream evidence (locator, sha256, byte count) is still computed from
    the final log files, after the copy has finished: `_wait_admitted` now
    settles the copy once the child is reaped. The drain carries an explicit
    `complete` state, true only when both pipes reached EOF and every chunk was
    written and closed cleanly, and the settle refuses with `EVIDENCE_CHANGED`
    unless it is true. That covers a copy that never started (the selector
    could not be created), one that died, a failed log write, one still running
    after a bounded wait, and one cut off before EOF because a stray descendant
    still holds a pipe open. The thread closes the pipes and both logs when it
    ends, so a held pipe cannot keep it alive. If the copy thread cannot be
    started at all, both pipe readers are closed before the launch fails. On a
    timeout or a launch that fails after the spawn, the copy is settled with a
    bounded wait and never blocks the failure path.
  - Tests run real sealed checks through `Supervisor.launch_sealed_check`: both
    fds can be fstat'd and are pipes, a pytest-style dup and dup2 capture
    works, 2 MiB of interleaved output on each stream is copied byte for byte
    with matching sha256 and byte counts, a check stopped mid-output leaves
    complete closed logs, and a launch that fails after the spawn leaves no
    copy thread. Further tests pin that a check whose copy cannot start is
    refused with no result published, that a copy cut off before EOF is
    refused, that both pipe readers are closed, each on its own, and the
    original error propagates when the copy thread cannot be built or started,
    and that other launches keep file-backed stdio.

### Fixed (2026-09-30, spec-014 Release C: F46 sealed checks may open /dev/null)

- A sealed local check runs under `sandbox-exec` with a profile that starts
  from `(deny default)` and grants reads only under the declared roots and their
  literal ancestors. The null device was not granted, so any tool that opens
  `/dev/null` failed with `PermissionError: [Errno 1] Operation not permitted`.
  pytest does this in its output capture (`open(os.devnull)`), which made every
  pytest-based sealed check fail before it ran a single test. The artifact
  review profile now also allows `file-read-data` and `file-write-data` on
  exactly the literal `/dev/null`. The grant is data-only: `file-write*` would
  also allow unlink, mode and xattr changes on the node, so it is not used. No
  `/dev` subpath and no other device node is granted, so `/dev/zero` and
  `/dev/random` stay denied. The profile is rendered from the policy at launch
  and only `build_confined_local_argv` calls it, so the grant reaches sealed
  local checks only. No hash covers the rendered profile text (the policy hash
  covers the policy fields), so no receipt or qualification needs to be redone.
  Tests cover the rendered text, a real `sandbox-exec` run of the reviewed
  probe, and two sealed local checks that execute the argv returned by
  `build_confined_local_argv`: the probe, and the host interpreter doing what
  pytest's capture and logging plugins do (`open(os.devnull)` for reading and
  writing, `logging.FileHandler(os.devnull)`). Each has a negative control on
  `/dev/zero`.

### Fixed (2026-09-30, spec-014 Release C: F45 wave inventories honor the repository's .gitignore)

- A wave worker that ran pytest, coverage and ruff in its worktree left
  untracked `.coverage`, `.pytest_cache/`, `.ruff_cache/`, `__pycache__/` and
  `tests/__pycache__/`, all ignored by the repository's own gitignore rules.
  The wave inventory listed untracked files with no exclude options, so
  `harvest_scoped_patch` counted them as out-of-scope modifications and
  refused the wave with `WAVE_SCOPE_VIOLATION` even though the tracked changes
  matched the plan's `files_modified` exactly. The inventory now lists
  untracked files with `git ls-files --others
  --exclude-per-directory=.gitignore`. Snapshot capture, output harvest, the
  candidate chain, frontend completion, local check verification and recovery
  trial checks all read that one inventory, so they agree on which files
  count. The change is narrow on purpose:
  - only in-tree `.gitignore` files count, tracked or untracked.
    `--exclude-standard` is not used, because it also reads
    `.git/info/exclude` and the user's `core.excludesFile`, which are
    host-local and would make input digests differ between hosts;
  - an untracked `.gitignore` is honored too, because pytest and ruff each
    write one containing `*` into their own cache directory. That is safe
    because an ignore rule only hides untracked files. Hidden files are never
    harvested or integrated, and sealed checks run in a freshly prepared
    workspace that holds only manifest entries, so a rule can only leave things
    out and never inject them. A missing deliverable fails the checks. An
    untracked `.gitignore` that does not ignore itself is itself an untracked
    change and is scope-checked like any other file, and a tracked
    `.gitignore` edit is an ordinary tracked change under the scope check;
  - a declared output that an ignore rule hides is refused. The inventory is
    scope-blind on purpose, so every consumer agrees on it, and it simply
    leaves an ignored file out. `harvest_scoped_patch` therefore refuses with
    `WAVE_SCOPE_VIOLATION` when a path in `files_modified` exists on disk as an
    ignored untracked file, instead of completing the wave with an empty or
    partial patch. Declared paths need not be canonical, so the comparison uses
    normalized, NFC, case-folded keys on both sides: `build//out.txt`,
    `./build/out.txt` and `Build/Out.txt` all match a hidden `build/out.txt`,
    and any doubt refuses. The check repeats at every inventory of a harvest
    but looks only at declared paths. An ignored file the plan never declared,
    including one that appears while the harvest runs, stays harmless, while a
    declared output that becomes hidden mid-harvest is refused;
  - ignore matching is case sensitive whatever the repository's local
    `core.ignoreCase`: both untracked listings run with
    `-c core.ignoreCase=false`, so the same workspace inventories the same way
    everywhere. A case-mismatched file (`X.TSBUILDINFO` against a
    `*.tsbuildinfo` rule) stays visible and scope-checked, which fails closed.
    The tracked diff does not share that pin, so an untracked name that
    NFC-casefolds onto a tracked path but spells it differently is refused with
    `UNSAFE_SELECTION_PATH`. That is what a case-only rename of a tracked file
    (tracked `Foo.txt`, on disk `foo.txt`) looks like on a case-insensitive
    volume;
  - the safety checks still see ignored paths. An ignored `.gsd` symlink, a
    case alias such as `.GSD` and an ignored FIFO or other special node are
    still refused with `UNSAFE_SELECTION_PATH`. Only the inventory entries that
    feed snapshots, harvest, material and digests are filtered. The filtered and
    unfiltered listings are two separate git calls, so the runtime-root checks
    run on the union of both, and a filtered path the unfiltered listing does
    not contain (the tree changed in between) is refused with `SOURCE_CHANGED`;
  - an untracked file that no gitignore rule matches, such as `newfile.py`, is
    still captured, and an out of scope one still raises
    `WAVE_SCOPE_VIOLATION`.

### Fixed (2026-09-30, spec-014 Release C: F44 gsd runtime state stays out of wave snapshots)

- After gsd-core's `dispatch-isolation` step ran in the orchestrator's
  worktree, the candidate chain refused the run as
  `FRONTEND_INTEGRATION_CHAIN_INVALID`. That step writes
  `.gsd/dispatch-isolation-sentinel.json` before the first wave. The wave
  inventory exempted only FFS's own transport directories, so the untracked
  sentinel entered the wave snapshot and changed its input digest, which then
  no longer matched the clean preparation digest the acceptance receipt
  carries. The wave worker's worktree gets the same untracked `.gsd/`, so the
  file could also reach the candidate output. Snapshot capture, output harvest
  and the candidate chain all read one inventory, so it now skips untracked
  files under `.gsd/`. The exemption is narrow on purpose:
  - it covers untracked regular files only. A tracked `.gsd/` file that is
    modified or deleted stays in the inventory, the harvest and the candidate
    chain exactly as before;
  - the top-level `.gsd` must be a real directory, tracked or not. A `.gsd`
    that is a file or a symlink is refused, and so are a case alias such as
    `.GSD` or `.Gsd` (which case-insensitive volumes treat as the same name)
    and an untracked symlink or special node (FIFO, socket, device) inside
    `.gsd/`. All are refused with `UNSAFE_SELECTION_PATH` instead of being
    exempted or captured. Untracked entries under `.gsd/` must be regular
    files. Tracked symlinks inside `.gsd/` are ordinary repository content and
    are treated like any other tracked symlink;
  - anything else untracked, such as `newfile.py`, `.gsdfoo.txt` or
    `pkg/.gsd/kept.py`, is still captured.

### Fixed (2026-09-29, spec-014 Release C: F43 private TMPDIR per managed Codex launch)

- A managed Codex orchestrator ran pytest inside its workspace-write
  sandbox. Its `TMPDIR` sat in the staged runtime home, which the sandbox
  excludes, so Python fell back to the working directory and wrote
  `pytest-of-<user>/` (with a self-referencing `*current` symlink) into the
  workspace. The candidate chain then refused the run as
  `FRONTEND_INTEGRATION_CHAIN_INVALID` (live M3 attempt 17). Now every
  managed Codex launch, the orchestrator and each wave worker alike:
  - gets one private 0700 `ffs-codex-*` directory directly under the
    resolved `/tmp`. It is the launch's `TMPDIR` and its one extra sandbox
    writable root (`--add-dir`, placed just before `--cd`). Both
    `exclude_slash_tmp` and `exclude_tmpdir_env_var` stay true, so neither
    `/tmp` nor `$TMPDIR` is granted wholesale;
  - is refused with `PRIVATE_TMPDIR_UNSAFE` when that directory would
    overlap the workspace, the FFS state dir, the runtime home, `HOME`, the
    primary repository or its common Git dir. Overlap is checked by path and
    by `(st_dev, st_ino)`, so another spelling of the same directory (a
    case-insensitive volume, a firmlink) is caught too;
  - records the directory (path, device, inode, activity and the recording
    supervisor's process identity) under `<evidence>/host/private-tmp/`
    before the launch, and removes the directory and its record when the
    launch settles: the orchestrator when its session closes, as before, and
    each wave worker in `Supervisor.finish`. Before this fix a worker's
    directory was never removed. Material that was bound but never launched
    (a refusal between bind and spawn, or a session that ends first) is
    released when the session closes. A launch with an acknowledged child
    counts as over only when that child probes dead and its whole process
    group is gone (`killpg(pgid, 0)` reports no such group), whatever
    `permit_id` says: Codex runs in the auth guard's group and outlives a
    SIGKILLed guard, and a terminal activity transition clears `permit_id`
    on launches that ran. A launch without an acknowledged child counts as
    never run only when no permit was ever issued for it, proven by the
    absence of its `launch-release-clock:<intent>` event, which is written
    in the same transaction as every permit and never cleared;
  - is reaped when a later session for the run starts (resume) only if its
    record is backed by durable state: the recording supervisor probes dead,
    the reserved dispatch request of that activity (persisted with the
    launch) bound exactly this path, device and inode, every launch of the
    activity is over or never ran as above, and the path still names the
    recorded inode. Unrecorded, forged, replaced or
    undecidable directories are left alone. A record name that already
    exists is refused (`PRIVATE_TMPDIR_RECORD_UNAVAILABLE`) and left as
    found.
  Every release path (worker settle, session close including the
  orchestrator, never-launched material, resume reap) uses this one proof.
  Platform limit: a descendant that calls `setsid()` or `setpgid()` leaves
  the launch's process group, so the group check cannot see it, and macOS
  has no descendant containment; such an escaped descendant is outside
  every FFS containment and may lose its `TMPDIR` after the launch settles.
  The candidate-chain check is unchanged and stays strict.
- Compatibility: the qualified environment policy now binds `TMPDIR` under
  the private root; the qualification observer and the adapter compute it
  with the same `codex_environment_policy_hash`. An observation retained
  from an older build therefore refuses `ENVIRONMENT_POLICY_DRIFT` (surfaced
  as `HOST_CAPABILITY_UNQUALIFIED`) instead of launching. Launch material
  whose `TMPDIR` sits in the runtime home is refused on release with
  `LAUNCH_MATERIAL_INVALID` and left in place. Qualification probes keep
  their `TMPDIR` inside the worktree.

### Changed (2026-09-29, spec-014 Release C: Codex CLI 0.159.0 compatibility pin)

- Codex CLI `0.159.0` is admitted as a sixth exact compatibility pin,
  alongside the existing `0.154.0`, `0.155.1`, `0.156.1`, `0.157.0`, and
  `0.158.0` pins, on top of the unchanged `>=0.137.0,<0.148.0` range. The
  runner host moved to `0.159.0`, so `setup.sh --doctor` reported
  `codex-cli-version` as failed. `0.159.0` was admitted after the same
  host checks as `0.158.0`: `codex exec --help` is byte-identical to
  `0.158.0` (every flag FFS passes is unchanged, including `--add-dir`), the
  read-only ephemeral subscription-auth `probe_host` shape returned
  `FFS_HOST_PROBE_READY`, and the `UserPromptSubmit` hook seam and every
  hook-suppression control gave the same result as `0.158.0`. The Python
  and bats compatibility-pin suites cover the acceptance and refusal
  boundaries on fake binaries. `0.159.1`, `0.160.0`, and every other
  untested 0.159.x or later release stay refused.

### Changed (2026-09-29, spec-014 Release C: Codex CLI 0.158.0 compatibility pin)

- Codex CLI `0.158.0` is admitted as a fifth exact compatibility pin,
  alongside the existing `0.154.0`, `0.155.1`, `0.156.1`, and `0.157.0`
  pins, on top of the unchanged `>=0.137.0,<0.148.0` range. The runner host
  moved to `0.158.0`, so `setup.sh --doctor` reported `codex-cli-version`
  as failed. `0.158.0` was admitted after a live probe of a read-only,
  ephemeral Codex exec session under subscription auth, which returned the
  probe marker. `codex exec --help` is byte-identical to `0.157.0` (and to
  `0.154.0` through `0.156.1`), so every flag FFS passes is unchanged,
  including `--add-dir`. The `UserPromptSubmit` hook seam and the
  hook-suppression controls behave exactly as on `0.157.0`: hooks default on,
  `-c features.hooks=false` and `--disable hooks` turn them off,
  `--ignore-user-config` alone does not, and hooks stay untrusted without
  `--dangerously-bypass-hook-trust`. `0.158.1`, `0.159.0`, and every other
  untested 0.158.x or later release stay refused.

### Fixed (2026-09-28, spec-014 Release C: F42 declared read roots for sealed checks)

- A sealed check that runs a framework or Homebrew Python died with rc -6
  because dyld could not load the framework's `Python` dylib (blocked by
  sandbox): the check's runtime could read only the executable's directory,
  `/usr/lib` and `/System/Library`, not the framework, its standard library
  or the site-packages holding pytest (live M3 attempt 16). A `command`
  check in the acceptance draft may now declare `runtime_read_roots`, a
  list of absolute directories its runtime may also read. The list is
  sealed into the acceptance and is part of the check material and its
  hash, so a replay is bound to it. Each root must be an existing,
  canonical directory, not a symlink and not repeated
  (`LOCAL_CHECK_READ_ROOT_INVALID`; a malformed list is
  `POLICY_DRAFT_INVALID`), and must not overlap HOME, the state dir, the
  primary repository or its common git dir (`LOCAL_CHECK_CONFINEMENT_INVALID`),
  checked when the draft is sealed and again, with the check's workspace,
  at launch. Fork stays denied and exec stays limited to the exact
  executable, so a framework Python's `bin/pythonX.Y`, which only re-execs
  `Resources/Python.app/Contents/MacOS/Python`, must be named by that
  binary. The check's bound environment now also sets `TMPDIR` to its
  scratch directory, so pytest's `tmp_path` no longer falls back to the
  read-only working directory. Without the field a check's runtime roots
  and sealed material are exactly as before.
- Review round 1: root overlap is also tested by filesystem identity, so an alternate-case or symlink spelling of HOME or another protected root is refused; any registered workspace, primary or common git dir (of any run, re-read at launch) and the system temp dir are blocked too; and a RuntimeError or ValueError from path handling is `LOCAL_CHECK_READ_ROOT_INVALID`.
- Review round 2: an unusable system temp dir is `LOCAL_CHECK_CONFINEMENT_UNAVAILABLE` at seal and launch, not an untyped error, and the protected paths' identities are read once per validation, so N declared roots against M protected paths cost N + M stat walks, not N * M.

### Fixed (2026-09-28, spec-014 Release C: F41 sandboxed wave bridge is still the recorded requester)

- Under Codex 0.157.0's macOS seatbelt (workspace-write) the wave bridge
  cannot read the boot session (both the `sysctl` binary and
  `sysctlbyname("kern.bootsessionuuid")` are denied), so it could not
  capture its own process identity, sent no requester, and the channel
  recorded the orchestrator. Once the orchestrator ended its turn, F37a
  refused the wave with `WAVE_REPLY_UNCONSUMED` (live M3 attempt 15). Now
  the bridge names just its pid when its full identity is unavailable, and
  the supervisor captures that pid's identity itself, outside the sandbox.
  The captured identity is recorded, and then admitted as usual, only when
  it is a live descendant of the orchestrator; a pid that cannot be
  captured or does not descend from it is recorded as the orchestrator, as
  before. A full identity is handled as before, and a malformed pid is
  still refused.

### Fixed (2026-09-27, spec-014 Release C: F37b wave reply survives the orchestrator's exit)

- A Codex orchestrator that yielded the blocking gsd-core adapter call and
  ended its turn killed the adapter before it consumed the supervised wave
  reply, so the wave result and its no-commit receipt were never published.
  Now:
  - The adapter (`ffs-supervised-dispatch.cjs`, via the GSD 1.14
    compatibility patch) re-runs itself detached, in a new session with the
    same parent chain, and that detached copy does the whole flow: dispatch
    launch, reply wait, validation, and publishing the result and receipt.
    Its output goes to a private log beside the result whose name is
    removed as soon as the child holds it, so a killed foreground leaves no
    file behind. The foreground waits for it and relays its log and exit
    code, so a caller that stays sees the same behavior; SIGHUP, SIGTERM or
    SIGKILL sent to the caller's process group no longer stops the wave
    from landing.
  - Admission is unchanged: the wave peer must still be a live descendant of
    the live orchestrator when the wave is requested. For delivery only,
    once the registered orchestrator probes dead (not merely unknown), the
    wave consumer accepts the same admitted peer (identical recorded
    identity, start token included) while that peer still probes live, and
    refuses it otherwise with `IPC_DESCENDANT_ANCESTRY_MISMATCH` as before.
  - Over the workspace file transport that managed Codex and Claude hosts
    use, the wave bridge now names its own process as the requester. The
    channel accepts that only for the channel's own wave request and passes
    it through the same live-descendant admission as the socket path, so
    the durable request records the bridge rather than the orchestrator.
    Without it both the delivery rule above and the F37a requester check
    saw the exited orchestrator and refused. A bridge that cannot capture
    its own identity falls back to the previous behavior.
  - A file-transport request no longer waits forever. The supervisor
    creates one lock file beside its socket and holds an exclusive `flock`
    on it for its whole life, on a descriptor no spawned process inherits.
    Each file channel it registers hard-links that file in as
    `supervisor.lock`, so every channel shares one held lock (flock is per
    inode); a channel on another filesystem gets one held lock per device.
    A link is kept only if it names the very inode the supervisor holds; a
    lock path that was removed or replaced by another file gets a fresh held
    lock instead, and an old per-device lock no channel links any more is
    released. A registration whose lock cannot be created, linked or taken
    is refused with `IPC_FILE_CHANNEL_UNSAFE` and leaves nothing open.
    Closing the channel while a wave is still being served keeps the lock
    until that reply is written; the serving thread then releases it and
    removes the lock file beside the socket as it stops, so a new server at
    the same endpoint can register.
    About once a second the waiting request probes the supervisor named in
    its scope and tries a non-blocking lock on that file; it fails with
    `IPC_SUPERVISOR_GONE` once the supervisor probes dead or the lock can be
    taken. The lock covers a bridge in another PID namespace, where the
    supervisor only ever probes unknown. A channel without the lock file (an
    older supervisor) waits as before, so a detached adapter cannot outlive
    a dead supervisor indefinitely.
  The patch and adapter output hashes are re-pinned in the installer and the
  GSD 1.14 verification test.

### Fixed (2026-09-27, spec-014 Release C: F37a typed failure for an unconsumed wave reply)

- When the outer orchestrator exited before its gsd-core adapter consumed a
  recorded supervised wave reply, the wave consumer still integrated the
  plans into the outer workspace, the outer launch counted as succeeded, and
  the run failed much later when binding the wave
  (`FRONTEND_NO_COMMIT_RECEIPT_INVALID`). The worker channel drops a failed
  reply send silently. Now:
  - Before integrating, the consumer probes the requesting adapter's
    recorded process identity; if it is gone, the wave is refused
    (`WAVE_REPLY_UNCONSUMED`) and the outer workspace is left untouched.
  - The wave completion check also requires, for every wave, the adapter's
    no-commit receipt
    (`.planning/.ffs-supervised/waves/<activity>/wave-<N>.result.json.receipt.json`)
    in the outer workspace, read without following links and bound to that
    wave's manifest and reply as the candidate chain requires. A receipt
    still being written is retried within a short grace. A missing receipt
    fails the launch with `WAVE_REPLY_UNCONSUMED`; a forged one with
    `WAVE_EXECUTION_UNPROVEN`.
  - The legacy unsealed replay of a retained outer launch runs the same
    check before reporting success.
  `WAVE_REPLY_UNCONSUMED` has its own CLI cause and `inspect_wave_delivery`
  recovery action. Found by a live operator E2E run (3 of 6 wave runs).

### Fixed (2026-09-27, spec-014 Release C: F40 worker planning config and wave refusal cause)

- A supervised wave worker that ran GSD bookkeeping (`config-set
  workflow._auto_chain_active false`) rewrote `.planning/config.json`, a
  path its plan never declared, so the harvest refused the whole plan with
  `WAVE_SCOPE_VIOLATION`. GSD offers no way to redirect that write, the
  worker environment is a closed allowlist, and GSD writes through a temp
  file and rename, so no file mode stops it. Right before the scope check,
  when Git's scope view shows a change to that worker's
  `.planning/config.json` (or an index flag such as skip-worktree could hide
  one), the wave consumer compares its bytes and mode with the raw HEAD blob
  (read bounded by the blob size), records a
  `<plan request>:planning-config-restored` event, and then writes the HEAD
  blob back through a no-follow write. No `git checkout` runs, so no
  repository hook or filter runs, and an untouched checkout transform (eol,
  `working-tree-encoding`) is not treated as drift. A directory left at the
  path fails only that plan (`WAVE_SCOPE_VIOLATION`). The worker's bookkeeping edit
  is dropped; it is never plan output. A plan that declares the file, a
  selection that overlays it, or a config HEAD does not track as a regular
  file is left to the scope check as before.
- `WAVE_EXECUTION_REFUSED` and `WAVE_EXECUTION_UNPROVEN` refusals reported
  the generic cause "the selected host backend has not demonstrated managed
  admission" with recovery `qualify_host_adapter`. They now name the wave
  (`inspect_wave_outcome` / `inspect_wave_evidence`); every other supervisor
  refusal keeps its previous mapping. Found by a live operator E2E run
  (attempt 9).

### Fixed (2026-09-27, spec-014 Release C: F39 clean selected inputs in overlay form)

- A managed frontend run whose `--select-file` inputs were identical to
  their base blobs could never bind its first wave: the sealed input digest
  recorded each such file as a `copy` entry, while the wave capture records
  only the overlay against base and omits unchanged files, so the candidate
  chain's first-wave digest comparison always refused
  (`FRONTEND_INTEGRATION_CHAIN_INVALID`). `build_frontend_selection` now
  omits a selected file from the `copy` entries only when its bytes and mode
  equal the raw base blob (`git cat-file blob`, read only after the listed
  size and mode match, so no attribute, conversion or filter driver is
  consulted); it is retained as required context with the reason
  `selected input unchanged at base` (prefixed to the operator's reason when
  the path is also required context) and kept out of the digest. Snapshot
  validation holds the source to that blob, and snapshot application holds
  the prepared checkout to it, so a line-ending-only source change refuses
  `SOURCE_CHANGED` and a checkout that converts the blob (for example
  `eol=crlf`) blocks the workspace (`WORKSPACE_PREPARE_FAILED`) instead of
  running on bytes the selection did not name. A clean selected file that a
  checkout converts keeps its `copy` entry, as before. Resume maps the marked
  rows back to the explicit `--select-file` paths, so old retained runs
  (which always kept `copy` entries) and new ones both resume, and a changed
  path list still refuses. Found by a live operator E2E run (attempt 7) that
  reached the chain for the first time after F38.

### Fixed (2026-09-27, spec-014 Release C: F38 wave execution bind hashes the live preparation)

- A managed frontend run that executed at least one supervised wave refused
  at the execution bind with `ACCEPTANCE_RECEIPT_BINDING_INVALID`. The bind
  received the session's copy of the inventory workspace preparation, captured
  before qualification promoted the live row's `child_role` to the admitted
  role, and hashed that stale copy into the receipt's
  `workspace_preparation_hash`, while the authority hashes the live row.
  `bind_wave_execution_candidate` now re-reads the live preparation before
  building the receipt, as the parent-resource and final-review paths already
  do. The live row must carry the execution child binding's role and may
  differ from the caller's copy only by that promotion from `inventory`; any
  other difference, any other role, or a missing row refuses with the same
  `ACCEPTANCE_RECEIPT_BINDING_INVALID`. Found by a live
  operator E2E run (managed Codex, one wave, worker integrated) that reached
  the bind for the first time after F36; the regression test hands the bind
  the pre-promotion copy, two drifted copies, and a live row promoted to the
  wrong role.

### Fixed (2026-09-26, spec-014 Release C: F36 canonical wave-manifest writer)

- The FFS-supervised dispatch adapter rejected a wave manifest unless its raw
  bytes were already bounded canonical JSON, and the workflow doc's exclusive
  writer for that manifest wrote whatever byte order the caller supplied, with
  no canonicalizer and no definition of what "canonical" meant. A real Codex
  executor built the manifest object with keys in ordinary insertion order and
  got rejected before any worker launched. The adapter now accepts a
  `--write-manifest <path>` mode that reads a bounded raw manifest from stdin
  (bounded to 64 KiB), decodes it as strict UTF-8, parses it as JSON, requires
  its canonicalized form to fit the same 16 KiB bound the strict `--manifest`
  check enforces, and runs it through the same `validateManifest()` that check
  runs, before writing anything to disk. It writes the canonical bytes to a
  private temp file created in the manifest's own directory
  (`O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW`, mode 0600, fsynced before close), then
  publishes it at the target path with a hard link, so an already-existing
  path or a symlink there is refused (`EEXIST`) rather than overwritten or
  followed. The temp file has a short name of its own, and the writer attempts
  to remove it afterwards only if it created it. The manifest's directory is
  fsynced after any successful link, even if the temp-file removal failed.
  If, after a successful link, that fsync or the removal fails, the writer
  exits nonzero rather than reporting success, and its message names each of
  those failures, including the leftover file's path when the removal
  failed. After an earlier write or link failure, only that earlier error is
  reported. It writes nothing on invalid
  JSON, input that is not valid UTF-8, raw input over 64 KiB, a canonical form
  over 16 KiB, a manifest that fails validation, an already-existing target
  path, or a symlink target. The `--manifest`/`--output` path is unchanged,
  including its strict canonical-JSON check. The workflow doc's exclusive
  writer step now pipes the manifest into `--write-manifest` instead of a raw
  `Buffer.from(process.argv[2])` one-liner, and states plainly that the
  manifest's keys may be in any order because the adapter canonicalizes them.
  A round of review also caught two bugs in the first pass at this fix: the
  stdin reader resolved only on the stream's `close` event, which a file
  redirected onto stdin does not reliably emit, so feeding the writer from a
  file (rather than a pipe) exited 0 without writing anything; and the raw
  input bound was set to the same 16 KiB as the canonical bound, so a
  pretty-printed manifest whose canonical form fit well inside 16 KiB was
  wrongly rejected as oversize before it was ever parsed. Both are fixed and
  covered by regression tests. A second round caught three more: the temp
  name embedded the whole target basename, so a legal long target name
  failed with `ENAMETOOLONG`; cleanup unlinked the temp name even when this
  process had failed to create it, so a name collision could delete someone
  else's entry; and a failed cleanup after a successful link was swallowed,
  leaving a second hard link to the manifest while reporting success. All
  three are fixed; the long-name case has a regression test. A third round
  caught that the first cleanup fix threw before the directory fsync, so a
  linked manifest could be left without a durable directory entry; the
  fsync now runs after any successful link, before the cleanup failure is
  reported, and a failed fsync no longer hides a cleanup failure: both are
  named in one message. Pinned hashes for the patched doc, the new
  adapter file, and the patch file itself were regenerated in
  `lib/ffs_installer.py` and `tests/verification/test_gsd114_compatibility_patch.py`.

### Changed (2026-09-26, spec-014 Release C: Codex CLI 0.157.0 compatibility pin)

- Codex CLI `0.157.0` is admitted as a fourth exact compatibility pin,
  alongside the existing `0.154.0`, `0.155.1`, and `0.156.1` pins, on top of
  the unchanged `>=0.137.0,<0.148.0` range. The runner host auto-updated to
  `0.157.0`; `codex --version` and `codex exec --help` show every flag FFS
  requires. The live probe of a read-only, ephemeral Codex exec session
  under subscription auth could not run because host Codex auth returned
  401. The operator chose to admit the pin on fake-binary unit and bats
  coverage only, with no live probe and no native qualification. `0.157.1`
  and every other untested 0.157.x or later release stay refused.

### Added

- `gates.py run-gate` accepts a configurable `--timeout <seconds>` (falling
  back to env `GATES_RUN_TIMEOUT`, then the existing 1800s default), rejecting
  malformed values (non-integer, <= 0, or above the 86400s cap) with
  `GATE-REJECTED` and exit 1 rather than silently applying a default.
  `subprocess.TimeoutExpired` no longer crashes `run_gate()` with an
  uncaught traceback and no recorded evidence — a timeout is now recorded as
  `exit_code: 124` with `failure_sig: "run-gate timeout after <N>s"`, so
  `verify-done` correctly reports NOT-DONE instead of leaving the task with
  no evidence at all.

### Fixed (2026-09-25, spec-014 Release C: F34 managed project/workstream scope)

- A managed run bound to a non-default GSD project or workstream now
  propagates that scope to the qualified host process as `GSD_PROJECT` /
  `GSD_WORKSTREAM`, through the same closed GSD environment addition set
  used for `GSD_DISPATCH_MODE` and the other supervised-dispatch
  variables. Before, the scope only appeared as prompt prose the host had
  no way to honor, and every non-default run refused
  `MANAGED_PROJECT_SCOPE_UNSUPPORTED`; that refusal is retired.
- Each scope value is still validated against the resolver's own segment
  rule before it reaches the prompt or the host environment: it must
  start with an ASCII letter or digit, then contain only ASCII letters,
  digits, `.`, `_`, or `-`; it may never contain `..`; and it is at most
  160 bytes.
  An unsafe value refuses `MANAGED_PROMPT_VALUE_UNSAFE` at the prompt
  boundary, or `CapabilityError` at the host environment boundary. A
  present `GSD_PROJECT`/`GSD_WORKSTREAM` key is always validated -- a
  non-string value (including `None`) is never silently treated as an
  omitted (default-scope) key.
- `rebase_planning_root` now validates the upstream project/workstream
  fields against that same rule before composing a path (a non-string or
  unsafe field refuses typed, never raises `TypeError`), and refuses
  `PRELAUNCH_PLAN_PATH_UNSAFE` when the persisted planning root's
  relative path is inconsistent with those fields, instead of silently
  rebasing a scope the env and the frozen plan inventory would otherwise
  disagree about.
- Selecting the active phase under an unknown scoped project now refuses
  `PRELAUNCH_PHASE_SELECTION_FAILED` (the same code an ambiguous or
  failed selection already uses) instead of letting a raw
  `FileNotFoundError` escape.
- `claude_environment_policy`'s preview mode now validates scope values
  too, and `gsd_supervisor_environment_from_process` now carries an
  ambient `GSD_PROJECT`/`GSD_WORKSTREAM` from the process environment
  into the validated result instead of silently dropping it.
- The default (unscoped) run stays byte-identical: the closed GSD addition
  set's keys, its qualification preparation digest, and its policy hash
  are unchanged when no project or workstream is set.

### Fixed (2026-09-25, spec-014 Release C: F25 admission wedge and reconcile CLI)

- A legacy (writer_version=1) managed admission row kept try_admit's
  legacy-opaque gate armed forever for every run sharing the store, even
  after the row was released, and even when its owning process had died on
  a prior boot. A childless waiting v2 row whose owner died could get stuck
  the same way. Neither case had any path back to a working admission
  queue.
- An earlier waiting ticket whose owner had died could permanently shadow a
  later, live waiter of the same run, because the fairness scheduler picked
  the earliest row for a run before checking whether its owner was alive.
- While the legacy gate is armed, the resource watchdog now reports
  RESOURCE_WAIT with reason LEGACY_ADMISSION_OPAQUE instead of a misleading
  provider or local-resource guess.
- New CLI: run-state admission inspect and run-state admission reconcile.
  - Both refuse on a missing store instead of creating one. inspect and a
    plain reconcile (dry run) open the store strictly read-only: they never
    create, migrate or write, and they refuse a WAL-mode or truncated store
    before connecting. A symlinked --root is refused.
  - reconcile --apply takes the writer lock first and holds it through the
    commit. Under that lock it backs the store up from a separate read-only
    connection into an exclusively created 0600 file, verifies the backup
    (integrity check and row count), migrates if needed, applies each
    reclaim with an exact-snapshot compare-and-swap that includes child
    identity, and clears stale legacy-opaque tags once the gate disarms.
    The backup is kept only when the apply commits.
  - Each reclaimed row is proof carrying: either its owner is dead and its
    boot no longer exists, or it is a childless waiting row whose owner died
    on the same boot and can never be granted by any other path. A reclaimed
    row is terminal: no later write, including raw legacy SQL, can change
    its status or delete it.
  - Every failure is a typed JSON refusal, never a traceback. Exit codes: 0
    ok, 2 store missing or invalid request, 3 legacy rows still kept, 4 a
    snapshot changed (defensive), 5 backup failed, 6 unsafe, unavailable or
    invalid store. JSON output never includes a ticket value.
  - Operator order: inspect, then reconcile with no flags to preview, then
    reconcile --apply. Full reference, including the trust boundary:
    docs/configuration.md.

### Changed (2026-09-25, Codex CLI 0.156.1 compatibility pin)

- Codex CLI `0.156.1` is admitted as a third exact compatibility pin,
  alongside the existing `0.154.0` and `0.155.1` pins, on top of the
  unchanged `>=0.137.0,<0.148.0` range. `0.156.1` was admitted after a live
  probe of a read-only, ephemeral Codex exec session under subscription
  auth, including confirming the `UserPromptSubmit` hook still fires from
  `CODEX_HOME/hooks.json`. `0.156.0`, `0.156.2`, and every other untested
  0.156.x or later release stay refused.

### Fixed (2026-09-25, spec-014 Release C: F32 managed frontend prompt)

- A managed `task-swarm` or `feature-implement` run now asks the host to run
  the staged `gsd-execute-phase <scope>` command. Before, it named the bare
  frontend (`$task-swarm ...`), which is never staged into the private
  runtime (only `gsd-*` skills are), so the outer host did no work. The
  argument is the selected phase scope, validated as a plain ASCII phase
  token. `feature-spec`, `fix` and `code-uplift` have no staged mapping yet
  and refuse `MANAGED_FRONTEND_COMMAND_UNSTAGED`.
- The operator's invocation text is validated and never forwarded into the
  host prompt, so it cannot add GSD flags or forge prompt lines. A run whose
  invocation text carries `--dry-run` or `--adhoc` refuses
  `MANAGED_FRONTEND_MODE_UNSUPPORTED` instead of silently executing the phase.
- The prompt's planning root is the persisted upstream planning root rebased
  onto the run's own prepared workspace, not the root workspace's path.
  `freeze_managed_plan_inventory` uses the same helper.
- A run bound to a non-default GSD project or workstream refuses
  `MANAGED_PROJECT_SCOPE_UNSUPPORTED`. The qualified host environment strips
  every `GSD_*` variable, so the host could not honor that scope and would
  have run against the default planning root.
- Prompt values carrying a control character or Unicode line break refuse
  `MANAGED_PROMPT_VALUE_UNSAFE`.
- All of these refusals happen before the worker channel directory or the
  private runtime (which holds an auth copy) is created, and each one reports
  its own recovery action instead of `qualify_host_adapter`.

### Fixed (2026-09-24 — spec-014 managed run-state live E2E findings)

- A managed run no longer counts a succeeded qualification probe as the
  finished outer execution. The outer activity's four capacity-exempt probe
  intents made replay skip `session.execute`, so mapped checks ran on
  unexecuted sealed input.
- Qualification removes the probe `TMPDIR` (`.ffs-observer-tmp`) from the
  worktree after the observation is published or replayed. The observer now
  creates that directory exclusively and records its identity. Qualification
  removes only that exact directory and leaves any pre-existing directory
  alone. A pre-existing file or symlink at that path refuses qualification.
  This is hygiene only: the mapped-check inventory already ignores that
  directory, so it does not explain the `FRONTEND_CHECK_CANDIDATE_STALE`
  refusal seen in the operator E2E, whose cause is still open.
- `FrontendPolicyRefused` and `RunPolicyRefused` raised inside a managed run
  now reach `frontend-start`/`managed-start` as the typed JSON refusal
  envelope (exit 78) instead of a raw traceback.
- Private Codex staging now rewrites, and refuses to leave behind, the
  `~/.codex` and `~/.agents/skills` spellings of a symlinked source profile.
  Before this fix, the staged runtime ran the user's live, uninstrumented
  GSD hook. A source-root spelling now matches only as a complete path root,
  so paths such as `~/.codex-backup/x` and `<source>-other/x` are left alone.
  A root followed by any character that cannot continue a file name, such as
  a quote, an escape or a shell character, still matches, so the leftover
  check refuses anything the rewrite missed.
- Resuming with the same request key after only qualification consumed the
  outer runtime now refuses `RETAINED_RUNTIME_NOT_REUSABLE` with recovery
  `resume_with_new_request_key`, instead of `HOST_CAPABILITY_UNQUALIFIED` /
  `qualify_host_adapter`. A replay of a run whose lifecycle already reached
  `DONE` still returns its recorded success without relaunching anything.
  Otherwise, when the outer activity really launched, a replay never
  re-stages, re-qualifies or relaunches it, and never reports it as a
  success, because its wave proof would not be checked again. A settled
  launch (`completed_succeeded`, `completed_failed` or `closed_dead`) refuses
  `REQUEST_ALREADY_COMPLETED` with recovery `inspect_completed_launch`, never
  a new request key, because it may have done its work. An unsettled one
  refuses `INTENT_RECONCILIATION_REQUIRED` with recovery `reconcile_intent`.
  Resuming a run after its real outer launch is not supported yet. Neither
  names `qualify_host_adapter` any more. A
  wave-child or final-reviewer runtime that cannot be resumed refuses
  `CHILD_RUNTIME_NOT_REUSABLE` with recovery `inspect_retained_child`,
  because a new request key would start a new outer run. A managed-run
  refusal caused by an underlying error now carries a `detail` holding only
  the cause's type and typed `code`, never its message.
- The test suites point `FFS_MANAGED_ADMISSION_ROOT` at a per-test temporary
  directory and no longer write the per-user admission root.

### Changed (2026-09-24 — judgment tier repinned to gpt-6-sol @ xhigh)

- The Codex `judgment` tier (used by `/review-gate`, `plan-wall.sh`,
  `plan-adversary.sh`, and `spec-panel.sh`) moves from `gpt-5.6-sol` @ `high`
  to `gpt-6-sol` @ `xhigh` — `lib/model_requests.py` `CODEX_TIERS["judgment"]`
  and `scripts/gsd/model-equivalents.sh`'s `opus` alias are the two sources of
  truth; every consumer resolves through them (typed tier/alias requests) or
  was updated to match (`adversary-host.sh`'s built-in ladder fallback rung,
  `plan-wall.sh`'s same-vendor rungs and opposite-vendor pin, `spec-panel.sh`'s
  single-vendor author, `model-fallback.sh`/`fallback-rehearsal.sh`'s
  `CODEX_SOL`, `lib/dispatch.py`'s tier/cost/escalation tables).
  `gpt-5.6-sol` @ `high` remains a recognized model and a lower admission rung
  in the adversary ladder — it is no longer the default.
- The Codex `frontier` tier had already moved from `gpt-5.6-sol` to
  `gpt-6-astra` @ `xhigh` in Release B (#173). Frontier and judgment now
  resolve to different Codex models again, so a Codex-host planner and its
  judgment-tier reviewer no longer share one model.

### Fixed (2026-09-23 — spec-014 Release B cross-vendor review follow-ups)

- Prepaid resource groups: a replay after `complete_launch` succeeded but the
  release crashed now recovers the ticket and releases the slot, instead of
  holding it until a successor generation. Release is idempotent and accepts
  a concurrent replay's settlement only when the group or claim is proven
  closed or finished.
- Supervisor keeps a cached reservation until release and provider feedback
  both succeed, so a same-supervisor replay retries a crashed feedback write.
- The deferred ingress-admission tests release fixture tickets through a
  proven-dead consumer and no longer accept `ManagedAdmissionRefused`, so
  wiring ingress flips them to XPASS. Their `gsd-run.sh` child runs in its own
  session and cleanup kills the process group.
- Evidence tests fail on a missing operator report when
  `FFS_REQUIRE_ACTUAL_EVIDENCE=1`; otherwise they skip with a stated reason.

### Added (2026-09-23 — spec-014 Release B: opt-in managed run-state core)

- Managed frontend admission (`scripts/gsd/ffs-frontend.sh`, `run_state`
  CLI `frontend-start`): feature-spec, fix, code-uplift, feature-implement,
  and task-swarm can enter a controller-owned run with a registered upstream
  runtime descriptor (`describe-upstream-runtime`), dispatch and token
  budgets, and bounded worker capacity. Opt-in only: nothing is activated by
  default, and `gsd-run.sh` refuses the legacy runner only when
  `FFS_MANAGED_INGRESS` is set.
- Supervised native review dispatch for Codex and Claude hosts, sealed review
  contracts, restart monitoring, a terminal descendant fence, accounting
  settlement, and a recovery controller that fails closed
  (`RECOVERY_PRODUCER_UNAVAILABLE`) and retains handback.
- Deferred, still fail-closed: zero-plan frontends
  (`PRELAUNCH_PHASE_SCOPE_REQUIRED`), recovery/repair/spec-review producers,
  production review-model catalog wiring, `gsd-run.sh` ingress wiring, and
  global admission at managed production ingress. Their tests are strict
  expected failures, so wiring any of them fails CI until the marker goes.
  Everything here is fixture-proven; no native host qualification is claimed.
  Env vars, the entry point, and the refusal codes are in
  [Configuration](docs/configuration.md#managed-run-state-opt-in-spec-014-release-b).
- Linux portability: PID-namespace proof no longer reads the ptrace-guarded
  `/proc/1/ns/pid` and accepts only the initial namespace; unlimited
  `RLIMIT_NPROC` falls back to the kernel thread/PID cap; the recovery docs
  cache accepts a root-owned sticky ancestor such as `/tmp`; deeply nested
  review JSON is a typed refusal on Python 3.11; prepaid resource-group
  replay restores its parent ticket. Darwin-only `sandbox-exec` and
  bubblewrap confinement tests skip where the product itself fails closed.
- Restored the executable bit on `scripts/gsd/codex-model-sync.sh`.

### Changed (2026-09-23 — GSD Core 1.14.0, staged overlay)

- Updated the exact `@opengsd/gsd-core` pin from 1.13.0 to 1.14.0. The
  installer and CI now apply the compatibility overlay to a staged copy via
  `--package-root`, so `node_modules` stays pristine.
- CI registers the pristine install's runtime descriptor before the Python
  suites, so descriptor-bound tests run against the same runtime identity.

### Fixed (2026-09-22: gbrain learnings harvest and spec-status on user installs)

- `scripts/gsd/learnings-harvest.sh` now decides gbrain is reachable from the
  `[OK] connection` line in `gbrain doctor` output, not its exit code, so a
  connected brain with an unrelated failing health check is still used. It
  writes each learning to `gbrain put` on stdin: gbrain 0.50 ignores a
  positional content argument, so earlier harvests stored nothing and each
  put read the next entries out of the loop. (#172)
- The `/spec-status` collector now finds `scripts/gsd/takeover-record.py`
  through the same repo-relative lookup as `gates.py`, so it works from a
  user-level skill install, and fails closed when no copy is found. (#172)

### Fixed (2026-09-22: execute-phase safe-resume scoped to the active plan)

- The execute-phase safe-resume gate no longer refuses to redispatch because
  an unrelated older commit's scope tag matches the phase and plan numbers
  (for example `feat(03-04)`). A scope match is now only a candidate: the
  gate blocks only when that commit changes, deletes, renames, or copies a
  path the active plan declares in `files_modified` or `files_deleted`, and
  it refuses dispatch when those declarations cannot be parsed. Ships as a
  third GSD overlay target, `gsd-core/workflows/execute-phase.md`
  (overlay manifest schema v3). (#171)

### Changed (2026-09-11 — GSD Core 1.13.0 and Node 24 baseline)

- Updated the exact `@opengsd/gsd-core` pin from 1.11.0 to 1.13.0 across
  package metadata, installer/runtime constants, fixtures, and documentation.
  The supported and CI-tested Node.js baseline is now 24+, matching the GSD
  package's declared engine requirement.

### Fixed (2026-08-28 — review-gate APPROVED auto-resolves riding wall residuals)

- `scripts/gsd/review-gate-command.sh`: an APPROVED verdict now mechanically
  closes the plan-wall residuals it read as review focus (wall policy (c)) —
  each `WALL-RESIDUALS.md` sig prefix is expanded against the live
  findings-queue and resolved with `--disposition fix`, fail-soft (an
  already-resolved or unknown sig never changes the verdict or exit code).
  Previously the residuals rode into the queue forever unless an operator
  resolved them by hand; the empty-diff early-APPROVED path deliberately
  does NOT trigger this (nothing was reviewed). Found in the spec-012
  one-round wall live run.

### Fixed (2026-08-28 — feature-implement verify-done key prose)

- `skills/feature-implement/SKILL.md` Step 5 corrected the completion-authority
  example: `GATES_STRICT=1 python3 "$GATES_PY" verify-done gsd-phase` was
  wrong — the literal key `gsd-phase` never matches a real evidence record
  and always returns NOT-DONE. The evidence key is the `.planning/phases/`
  directory basename (e.g. `01-self-compare-guard`), the same key
  `gates-test-command.sh` records evidence under. Prose-only fix (2.15.0 →
  2.15.1). Found in the spec-012 one-round wall live run.

### Fixed (2026-08-28 — feature-spec ship:gsd grant auto-enumeration)

- `skills/feature-spec/SKILL.md` Step 6's grant-enumeration walk now always
  includes `ship:gsd` in the enumerated grant list. `review-gate-command.sh`
  requires a `ship:gsd` grant on every run, but it never appears in plan.md
  or tasks.md, so walking artifacts alone missed it — spec-012 needed a
  manual mid-run grant to unblock ship. (2.8.0 → 2.8.1)

### Fixed (2026-08-28 — sync-drift-check refuses a self-compare)

- `scripts/gsd/sync-drift-check.sh` no longer reports a clean `OK` when
  `GSD_SYNC_SRC` and the consumer dir resolve to the same directory — the
  natural invocation from inside a consumer with `GSD_SYNC_SRC` unset. It
  now exits 2 with a `[sync-drift-check] ERROR: SELF-COMPARE` line naming
  both paths and the working `GSD_SYNC_SRC=` recipe. Directory identity is
  realpath (`pwd -P`) equality plus a device+inode (`-ef`) check, so
  symlinked aliases, `./`/trailing-slash spellings, and same-inode bind
  mounts are all caught, not just exact string matches. The prior false
  green landed on the exact question the tool exists to answer, and its
  `STALE-ALLOWLIST` noise invited pruning real fork allowlist entries — the
  next blind sync then destroyed the fork (hit twice in the field; spec 012).

### Fixed (2026-08-28 — handoff scan chain fails CLOSED)

- `scripts/gsd/publish-scanned-handoff.sh` and `scripts/gsd/scan-handoff-credentials.sh`
  no longer warn-and-continue when the credential scanner or guard is absent.
  A missing scanner used to let unscanned bytes reach the object database or
  the publish destination — the exact outcome the copy-then-scan-then-publish
  harness exists to prevent. Now: scanner absent → `BLOCKED`, exit 3; guard
  absent → the scanner itself exits 3 instead of reporting a clean scan it never
  ran. A symlinked artifact is refused outright (exit 4) before anything is
  copied — a dereferencing copy would scan the link target's bytes, a
  non-dereferencing one would publish the link, and both are wrong. Ported from
  the openclaw consumer fork, which had carried the publish-side half since
  spec-369; the scanner-side hole was open in both repos. continue-compact
  1.0.1, spec-status 1.2.1 prose updated; CG-020/021/022 absent-guard pins
  flipped to fail-closed; CG-026/027 added.

### Changed (2026-08-27 — blocked-verdict wall idempotence)

- **plan-wall.sh never re-reviews byte-identical content, blocked plans
  included**: re-run idempotence (AC-005) previously covered pass verdicts
  only — an unchanged plan with a still-open blocking finding re-dispatched
  the reviewer every invocation. Now a sha-unchanged plan whose prior record
  is `blocked` re-emits with ZERO dispatch: CRITICAL still open → hard block
  (the driver reaches `WALL-ROUND-CAP` with no extra dispatches); CRITICAL
  adjudicated away with HIGHs remaining → policy (b) `PASS-RESIDUAL`. Edited
  plans still re-dispatch. Ports the openclaw `#1784` fork's F3 guarantee
  (`PW_ANY_DISPATCH`) upstream, closing the regression accepted in the
  openclaw re-sync (openclaw PR #1841's fork-allowlist note). Measured on a
  4-phase/15-plan fixture with an unresolved CRITICAL: 30→15 reviewer
  dispatches, repair-round re-invocation now free.
- **seed-ceremony-tier.sh warns on a directory argument**: passing a
  directory where a spec.md/plan.md file path is expected silently
  classified `light default`; it now prints a loud stderr WARN (still
  advisory — the exit code stays zero).

### Changed (2026-08-27 — FFS cycle-time cut, operator decision)

- **One-round wall** (plan-wall.sh; feature-implement 2.15.0; plan-decompose
  1.8.0): the diminishing-returns "strictly fewer NEW than last round" pass
  predicate is DELETED — NEW findings are reviewer-imagination-bound, not
  defect-bound (specs 388, 006, 381 and 385 all failed to converge, plus the
  006/007/008 cap trio the 2026-08-08 policy itself cited). Round 1 is
  terminal: HIGH-only passes immediately as `PASS-RESIDUAL` (residuals ride
  to the executed-diff review, unchanged policy (c)); a CRITICAL blocks and
  buys exactly one repair round; a CRITICAL surviving repair exits 3
  `WALL-ROUND-CAP`. `PLAN_WALL_MAX_ROUNDS` default 3→2;
  `WALL-NO-CONVERGENCE` no longer exists. gsd-run's rc-3 auto-continue
  precondition narrows to CRITICAL-only (residual HIGHs are open by design).
- **Durable plan-gate budget** (plan-decompose 1.8.0): the review budget is
  charged on `gates.py loop-round "spec-<NNN>" plangate:plan` — re-invoking
  after `PLAN-DECOMPOSE-BLOCKED` re-emits the block with zero dispatch
  instead of silently minting a fresh budget (spec-388 rounds 4–6). Open
  findings persist in `specs/<NNN>/plan-review-findings.json`.
  `PLAN_GATE_MAX_REPAIRS` default 2→1.
- **Size-aware ceremony** (new `scripts/gsd/seed-ceremony-tier.sh`;
  spec-decompose 2.8.0): specs classify at seed time (full / light / adhoc;
  `FFS_CEREMONY_TIER` override). `light` caps the ROADMAP at 2 phases and
  pays ONE run-level wall (`plan-wall.sh --run`, new mode: global `wall:run`
  round counter, per-phase records/residuals unchanged) instead of per-phase
  walls; `adhoc` recommends `/feature-implement --adhoc` (interactive STOP /
  autonomous continue as light).
- **Plan-length gate is advisory** (`plan-length-gate.sh`): WARN, non-blocking (rc 0);
  `FFS_PLAN_LENGTH_ENFORCE=1` restores blocking. The forced condense/replan
  round is deleted from spec-decompose.
- **Verifier single-run** (feature-implement 2.15.0): a verifier FAIL is
  adjudicated (fix/refute/waive) — never re-run for a second opinion on
  unchanged state; max 1 re-verify per phase.
- **Design-doc coverage ledger** (feature-spec 2.8.0; feature-implement;
  spec-status): specs seeded from a multi-slice design doc carry a required
  `## Scope ledger` (doc path + sha256, every slice CONSUMED/DEFERRED), and
  every completion report/handoff prints `DESIGN-DOC COVERAGE: N of M
  slices consumed …` — partial coverage is never silent again.
- **Typed dispatch-budget grant** (feature-implement): an exhausted
  dispatch budget refreshes only via a `dispatch-budget:<spec>:<phase>`
  grant, never plan-amendment-as-budget-reset.
- **Residual-channel guard** (review-gate-command.sh): every globbed
  `WALL-RESIDUALS.md` must splice into the reviewer prompt; unreadable
  manifests fail closed. review-gate 1.12.0 adds stale-reopen auto-refute
  (a REOPEN with no new evidence cites the prior disposition).
- **`run-finalizer.sh --archive-planning`**: sweeps the landed run's
  `.planning/phases/` dirs to `.planning/archive/<run-id>/` so later merges
  never abort on stale untracked files.

### Added

- spec-006 Phase 3 closes the autonomous landing loop: `/git-branch-consolidate --autonomous` (Step 4-A) consumes the landed queue's own evidence and stays report-only by default — deletion requires explicit `--execute` plus all four proofs (queue-derived exact-scope `consolidate:estate` grant, fresh `landed==true` estate evidence, exact target-set tuple proof, green `assert-merged` per target PR) and is delegated solely to `scripts/gsd/run-finalizer.sh` under its merged-head proof. A new monotonic autonomy posture (`zero` committed default; `FFS_AUTONOMY_POSTURE=floor` stricter-only) governs promotion privilege — see `docs/autonomy-posture.md` and promotion-protocol Rules 12a/12b.
- Installer now delivers the managed lib runtime: `setup.sh --scope user` stages
  `gates.py`, `runtime_proof.py`, and `scripts/gsd/socratic-slice.sh` under
  `~/.claude/lib/feature-fix-swarm/` (manifest-tracked — doctor flags drift,
  uninstall removes them), and `--reconcile-consumer` ships `lib/gates.py` +
  `lib/runtime_proof.py`. Previously no install path delivered `gates.py` at
  all; the managed copy went silently stale while doctor reported PASS.

- `/feature-implement --autonomous` gets a bounded, grant-gated rc-3 auto-continue: on `WALL-ROUND-CAP`/`WALL-NO-CONVERGENCE`, a phase with zero unresolved HIGH/CRITICAL wall findings, an operator `wall-reset:<phase-slug>` grant, and an unspent `PLAN_WALL_AUTO_RESET_MAX` budget (default 1) gets exactly one wall reset + re-run before quarantine goes terminal; enforced in `scripts/gsd/gsd-run.sh` (`_gsd_run_wall_gate` — the actual `--autonomous` runner seam), documented in `skills/feature-implement/SKILL.md`. `/feature-spec` Step 6 MAX-AUTH enumeration now mints one `wall-reset:<phase-slug>` grant per phase directory (autonomy-grant 1.4.0 adds the gate type). Interactive sessions never mint the grant, so their exit-3 stop is unchanged.
- Fix-round mutation contract (feature-implement 2.14.0, plan-decompose 1.7.0): a wall/plan-gate fix round must rewrite or delete the defective plan text — never append a correction block leaving the original standing, which next-round reviewers re-notice and the findings queue counts as REOPEN=NEW, tripping the diminishing-returns rule (root cause of the spec-385 no-convergence quarantines).
- `docs/configuration.md` now documents the previously missing-but-read `PLAN_WALL_TIMEOUT`, `PLAN_WALL_MAX_ROUNDS`, `PLAN_WALL_REASON`, `PLAN_WALL_AWAIT_MAX/POLL/COUNT` knobs plus the new `PLAN_WALL_AUTO_RESET_MAX`.
- spec-decompose 2.7.0 — Step 4.5 design-lineage citation gate: in repos
  carrying `docs/design-lineage/` (openclaw), decomposition hard-blocks unless
  every gstack artifact matching the spec's number is cited across the spec
  artifacts or dismissed with `<!-- lineage-dismissed: <basename> — <reason> -->`
  (operator override: `LINEAGE_GATE_BYPASS=1`); silent fail-soft no-op in repos
  without the lever. Ported from the pre-gsd-core v3.22.0 WIP.

- `plan-wall.sh --await` enforces `PLAN_WALL_AWAIT_MAX` (default 6): pending returns beyond the cap exit rc 76 `WALL-AWAIT:attempts-exhausted`; the counter is run-scoped, evaluator probes (`PLAN_WALL_AWAIT_COUNT=off`) are budget-neutral, and decided outcomes always report through and reset it.
- `digest.sh --immediate` appends schema-true retro rows to `.feature-fix-swarm/digest-<utcdate>.jsonl` for list-backed event classes — the previously missing producer for `retro.sh analyze` (`DIGEST_RETRO_SINK=off` disables).
- Documentation for the spec-007/008 feature surface, which had shipped without
  any `docs/` coverage: `docs/environment-registry.md` (the
  `config/environments.yaml` schema, `/ffs-init`'s modes, all five
  `env-registry.sh` verbs, the exit-code and leak-scan taxonomies, the detection
  heuristics, and `.ffs-init.json` decline semantics),
  `docs/ci-templates-and-tiers.md` (`templates/ci/*`, the render anti-clobber
  rule and its closed six-token placeholder set, `test-tier.sh`,
  `review-tier.sh`, `promote-emit.sh`), `docs/cross-session-messaging.md` (how
  sessions actually hand work over — claims, the pinned evidence store,
  single-flight locks, the copy-scan-then-publish handoff order, and the fact
  that no mailbox exists), and `docs/socratic.md` (what the pinned question bank
  is, why it was adopted below the star gate, the four seams it reaches, its
  containment and controls, and what `evals/socratic-ab.md` did *not* measure).
  README's documentation index gained rows for these plus the previously
  unindexed installer and digest guides.

### Fixed

- `scripts/gsd/reconcile.sh` reports terminal records (`done`/`failed`/`quarantined`) as `RECONCILE:terminal` instead of mislabeling a just-failed run `still-waiting` — including a record the ci-watch evaluator fails mid-pass; `scripts/gsd/session-wake.sh` typed failure tokens no longer embed the exit code (`SESSION-WAKE:wake-exhausted`, not `wake-exhausted 1`); `plan-wall.sh --await` now recognizes socratic-armed verdict records (folded `plan_sha:socratic_sha` keys) so `wall-decided` wakes fire for socratic-armed phases.

- Consent-gated retro filing now publishes a finite diagnostic allowlist, maintains upstream advisory labels and occurrences, and supports maintainer-only factual triage for human-reviewed specification work.
- `scripts/gsd/reconcile.sh` provides a one-pass, coord-claimed recovery path for durable lifecycle records, and `docs/healing.md` documents its operator controls and recovery boundaries.
- `README.md` advertised the socratic pin as `862b52…`; the actual pin has been
  `8c7e1fd…` since the 2026-08-08 dependency refresh. The row now carries the
  correct commit, a link to the upstream repository, and a pointer to
  `docs/socratic.md`. `docs/dependencies.md` additionally records that
  upstream's `grades/` surface is present but unmodelled by FFS's slicer, so a
  bump touching only `grades/` needs no enum amendment.

### Changed

- `@opengsd/gsd-core` exact pin `1.10.0` → `1.11.0` (constants in
  `lib/ffs_installer.py`, `scripts/gsd/stage-gsd-skills.py`,
  `scripts/gsd/codex-runtime-bundle.py`, plus lockfile, fixtures, bats
  harness, and docs). Full installer suite green against the new package.

- `scripts/gsd/gsd-run.sh` retries one failed drive by default (`FFS_RESPAWN_MAX=1`): rc 124 retries once, while other failures retry only after a zero-commit probe. A failed drive whose capture carries a vendor session-limit banner is instead checkpointed as a durable `waiting(time)` record (`FFS_SESSION_WAKE=off` disables) and left for `scripts/gsd/reconcile.sh` to relaunch.

- Dependency refresh (2026-08-08): `@opengsd/gsd-core` exact pin `1.9.1` →
  `1.10.0` (constants in `lib/ffs_installer.py`, `scripts/gsd/stage-gsd-skills.py`,
  `scripts/gsd/codex-runtime-bundle.py`, plus lockfile, fixtures, and docs);
  `pytest` `9.0.3` → `9.1.1`; vendored `socratic` pin `862b52e` → `8c7e1fd`
  (upstream added an opt-in `grades/` readiness-gate surface — additive, inert
  unless a grade is named). `npm audit fix` cleared one high (`ip-address`
  SSRF) and one moderate (`hono`) transitive advisory. The `gsd-manifests`
  doctor message now interpolates `GSD_VERSION` instead of repeating the
  literal, so it cannot drift from the pin again.
- Codex CLI supported range widened to `>=0.137.0,<0.148.0` (was `<0.147.0`),
  admitting the `0.147.x` line. Not a blind ceiling bump: `0.147.0` was
  installed to a scratch prefix and exercised against FFS's exact `gsd-run`
  invocation — `codex exec -c model=… -c model_reasoning_effort=… --sandbox
  workspace-write --color never` — inside an *unfamiliar* fresh git project,
  the precise condition upstream's new explicit-project-trust requirement
  (openai/codex#36960) would have rejected. The drive returned `PROBE_OK`
  with rc 0, and `--version` still parses. `0.147.0` also removes
  `codex exec --full-auto`, which FFS has never used (it already passes
  `--sandbox workspace-write`, the documented replacement). Both range sites
  moved together — `CODEX_MAX_VERSION` in `lib/ffs_installer.py` and the
  independent `version_in_supported_codex_range` predicate in
  `scripts/gsd/gsd-run.sh` — plus their two out-of-range test fixtures.

### Fixed

- `skills/ffs-init/SKILL.md` still described exit 3 as a "render stub" although
  `render` has been fully implemented since spec 007, and never documented the
  `seed` verb `/preflight` depends on — both corrected. `docs/dependencies.md`
  no longer credits Gitleaks or `npm audit` with covering the release surface
  (neither exists as a CI job; `npm audit` is a PR-checklist item).
- `setup.sh`/`ffs_installer.py` hard-blocked the *entire* install whenever a
  single managed skill path had an edited/unmanaged collision, with no way to
  proceed for the rest of the skills. New `--adopt-collisions` flag backs up
  the colliding path (printing the backup location) and installs the vendor
  copy for just that path, while every other skill installs normally. Default
  behavior (hard-block, fail-closed) is unchanged unless the flag is passed.
- `tests/bats/socratic-enum-drift.bats` no longer fails on upstream's
  `packs/_template` scaffold, which ships a `core.md` but is deliberately
  absent from `PACK_ENUM`. The suite is opt-in (`FFS_SOCRATIC_DIR`), so it had
  never been exercised in CI; it failed identically against both the old and
  new socratic pins, confirming a suite bug rather than vendor drift.

### Added

- `/ffs-init` is now the umbrella initialization (v1.1.0): a new Phase 0
  installs repo-scoped dependencies before the registry flow.
  `scripts/gsd/deps.sh` is the single executable dependency roster
  (`check | install`, exit codes 0/1/2; `install` runs only `npm ci` +
  `pip install --requirement requirements-dev.txt` — never a system package
  manager, never sudo) and `scripts/gsd/init-guard.sh` is the advisory
  pre-init warning every operator entrypoint skill now surfaces via a
  lint-enforced `## Init gate` section (always exits zero; `--strict` for callers
  that want a hard gate). New guide: `docs/initialization.md`; roster↔docs
  drift is blocked by `tests/test_docs_dependency_roster.py`. The README
  dependency table gains the previously undocumented rows (`gh`, `jq`, the
  POSIX tool floor, `filelock`, the optional QA lane).
- Post-spec-005 hygiene: opt-in enum-drift suite
  (`tests/bats/socratic-enum-drift.bats`) asserting
  `DOMAIN_ENUM_ORDER`/`PACK_ENUM` map 1:1 to a REAL resolved socratic vendor
  tree (skips where none resolves, so CI is unaffected); spec-005 retro note
  (`specs/005-socratic-integration/retro.md`).

### Changed

- `lib/ffs_installer.py`: `stage_prompt_master`/`stage_socratic` deduplicated
  into one `_stage_external_skill()` with a uniform env contract —
  prompt-master gains `FFS_PROMPT_MASTER_INSTALLER` for parity with the
  socratic seam; `legacy_skill_names()` now recognizes a stray legacy
  `socratic` dir as managed during migration.

### Fixed

- `scripts/gsd/plan-wall.sh`: fixed the schema-validator defect (rc=97) that
  forced every WAIVED verdict in the spec-005 run — the vendor clause in
  `_pw_validate_findings` piped into the enum array without an `as` binding,
  so `.vendor` indexed the enum array and jq errored, rejecting EVERY finding
  that carried the prompt-mandated `vendor` key as schema-invalid. Fixture
  stubs never set `vendor`, so only real model output hit it. Regression
  tests cover the full-shape finding and the out-of-enum vendor rejection.
- `scripts/install-prompt-master.sh`: `--dest`/`--source` with a missing
  value now exits 2 with a usage line (previously died via failed `shift 2`
  under `set -e`), matching `install-socratic.sh`.

- Added a fourth model-request tier, `frontier` (spec 004,
  `specs/004-model-routing/`), splitting the collapsed `judgment` tier that
  planning and review previously shared. `gsd-planner` moves to `frontier`
  (Claude Fable / Codex Sol @ xhigh); `gsd-plan-checker` and other
  review/verification roles stay on `judgment` (Claude Opus / Codex Sol @
  high) — the two now resolve to genuinely different models on Claude, and to
  a different effort on Codex, closing a same-model self-review gap in the
  plan gate. Added an always-on per-phase plan wall
  (`scripts/gsd/plan-wall.sh`, kill-switch `PLAN_WALL=off` with a durable
  waiver) that dispatches an adversarial review of each phase's plan to a
  model distinct from the planner's before that phase can execute, selected
  by a diversity-invariant algorithm (cross-vendor beats same-vendor
  different-model beats same-model different-effort); a completion backstop
  in `scripts/gsd/gates-test-command.sh` additionally refuses to let a phase
  finish without a passing wall record. `findings-queue` (`lib/gates.py`)
  gained typed dispositions (`refute|fix|waive` with a required reason) and
  reopens a finding whose signature recurs after resolution. Added
  `SECURITY_MODEL_FENCE=off` as an explicit kill-switch for the existing
  security-spec planning fence.
- Added `/git-branch-consolidate` v1.0.0 and `/git-branch-cleanup` v1.0.0, a
  repository-hygiene pair for reconciling a sprawling branch estate back down
  to one `origin/main`. Consolidate is read-only: its deterministic collector
  (`skills/git-branch-consolidate/scripts/collect-estate.py`) classifies every
  branch and worktree by whether the base branch already carries the content,
  what work is still owed, whether tests exist, and whether the
  spec/plan/tasks trail is complete, then writes an ordered merge set, cleanup
  set, and testing-gap list to `.planning/ESTATE-<UTC>.md` without ever
  checking out, fetching, merging, or deleting. Cleanup owns the acting half:
  CI-gated merges of non-gated PRs under the pinned merge protocol, then
  pruning merged refs and their worktrees. Both treat merged-PR state and
  residual-code emptiness as authoritative rather than `git branch --merged`,
  which reports every squash-merged branch as unmerged; remote deletion is
  compare-and-delete via `--force-with-lease` only. Consolidate hands its
  `delete-safe` set to cleanup and never the reverse — land before cleanup, or
  you delete the only copy.
- Added `/spec-guide` v1.0.0 to generate developer, admin, and user
  instructions for a delivered spec and verify every step through its actual
  browser, API/MCP, chat, email, CLI, webhook, worker, database, or design
  surface. Its deterministic collector inventories source and evidence names
  without reading evidence contents, and the installer ships the skill to both
  Claude and Codex discovery roots.
- Added a pinned `socratic` question bank (spec 005,
  `specs/005-socratic-integration/`), vendored via `vendor/socratic/pin.json`
  and `scripts/install-socratic.sh` and staged by `stage_socratic()` into
  `.agents/skills/socratic` as a managed external skill with fingerprint
  tracking, skippable with `FFS_SKIP_SOCRATIC=1`. Added
  `scripts/gsd/socratic-slice.sh`, the single deterministic emitter that
  turns a spec's `socratic.md` frontmatter into a delimited, domain-scoped
  slice, with two deliberately different postures: fail-soft at consumption
  time, so a missing vendor tree or an unknown domain degrades to a thinner
  slice, and fail-closed under `--validate` at authoring time, so an invalid
  spec is rejected outright. `/feature-spec` Step 1.5 now authors
  `specs/NNN/socratic.md` with zero operator prompts, routing open questions
  to typed `gates.py` PENDING actions rather than into the MAX-AUTH
  auto-grant enumeration. Three reviewer seams are armed by the resulting
  slice — `plan-wall.sh`, `plan-decompose` Step 3, and `review-gate`'s honest
  verifier, the last of which audits each ASSUME entry to held, violated, or
  unverifiable and routes violated entries into the normal findings queue at
  HIGH. Every seam is fail-soft: with no vendor tree installed, each prompt
  stays byte-identical to its pre-feature form, and `SOCRATIC=off` disables
  arming for a single run through that same path.

### Fixed

- `/spec-status NNN` now resolves the unique `spec-NNN` archive when the active
  `.planning/` tree carries several *unrelated* identities. The conflicting
  active identities check previously fail-closed on any multi-identity tree,
  which blocked status for an explicitly-requested archived spec whenever the
  root project had moved on. A conflict that includes the requested spec still
  fails closed — active planning must not be ambiguous about the spec you
  asked for. Regression test covers the live shape that exposed this: a
  `.planning/` root naming two other specs while `spec-NNN` sits in the
  archive.

### Security

- Updated the pinned pytest development tool to 9.0.3 after GitHub's
  post-merge dependency refresh identified GHSA-6w46-j5rx-g56g in 9.0.2.
- Preflight probes now require a structured `argv` array and execute without
  an implicit shell. Legacy `cmd` strings and environment placeholders fail
  closed; migrate each command to one literal argument per JSON array item and
  let invoked programs read secrets from their inherited environment.
- Remediated one high and two moderate transitive npm advisories while keeping
  the direct GSD 1.9.1 pin exact.
- CI actions are immutable-SHA pinned with least-privilege permissions; CodeQL,
  Bandit, OpenSSF Scorecard, and Dependabot coverage were added.

### Documentation

- Reframed the README around audience, problem, outcome, quick start, and the
  GSD/FFS ownership boundary; added dependency, security, contribution,
  support, conduct, issue, and pull-request guidance.
- Removed stale internal GSD planning state and superseded Ruflo spike output
  from the public source tree. Reproducible model-evaluation evidence and
  test-referenced specifications remain tracked.

## v5.0.5 — Durable finalization and archive-aware status (2026-08-01)

### Fixed

- Finalization now copies each worktree's run ledger to a durable, run-keyed
  archive before removing the worktree. The copy is containment-checked,
  symlink-safe, checksum-verified, concurrency-safe, and complete-or-refuse;
  an external in-worktree `GATES_STORE` is preserved alongside the standard
  `.feature-fix-swarm` ledger.
- `spec-status` now resolves the requested spec's active or archived planning
  state explicitly, rejects ambiguous spec/planning identities and mismatched
  run ledgers, and reports PID liveness only when it is attributable to the
  current worktree.

## v5.0.4 — Canonical symlinked backup sources (2026-08-01)

### Fixed

- Backup snapshots now support intentional symlinked configuration roots such
  as `~/.claude` by resolving the source parent once and copying exclusively
  through its pinned canonical directory descriptor.

## v5.0.3 — Canonical symlinked cache parents (2026-08-01)

### Fixed

- Private backup setup now supports an intentional symlink at `~/.cache` by
  resolving and opening its canonical directory once, while all
  feature-fix-swarm descendants remain no-follow and descriptor-anchored.

## v5.0.2 — Fail-closed review and installer races (2026-08-01)

### Fixed

- Project-scope skill, manifest, rollback, uninstall, and legacy-migration
  mutations now resolve through no-follow directory descriptors, reject
  post-preflight collisions, and preserve concurrently created destinations.
- User and project legacy migration, transactional rollback, and private backup
  creation/copy/restore now remain anchored to verified directory descriptors;
  symlink swaps fail closed without reading, chmodding, or writing their targets.
- GPT-5.6 evaluation selection now treats `CRITICAL` findings as severe and
  rejects non-boolean gate results in both the pairwise and complete-matrix
  selectors.
- Opposite-host adversarial review now receives half of the shared deadline,
  allowing substantive Claude reviews to finish while retaining a complete
  bounded fallback slice.
- Project-scope documentation now states explicitly that scope controls FFS
  discovery while the pinned full GSD profiles remain global and
  upstream-owned.

## v5.0.1 — Deterministic consumer reconciliation (2026-08-01)

### Fixed

- Project manifests now preserve `installed_at` on same-release reinstalls and
  record vendored sources relative to the project, so committed installs are
  portable and idempotent under CI verification.
- `--reconcile-consumer` now copies the complete drift-checked shell/Python
  runtime surface while preserving consumer files named in the local fork
  allowlist. Reconciliation now rejects symlinked destinations and performs
  no-follow, directory-relative atomic replacements.
- Installer cache and backup payloads now use private directory/file modes.
- Codex adversary reviews run without execution-capable tools or ambient API
  provider overrides, and isolated runs accept GSD skills only when their
  global installation matches the upstream manifest hashes.
- Nested `prompt-master` patch markers are classified as patch syntax rather
  than source whitespace by Git's diff hygiene checks.
- `model-fallback.sh` no longer uses the here-doc command-substitution quoting
  form that macOS Bash 3.2 accepted in syntax checks but rejected at runtime.

## v5.0.0 — Codex/GPT-5.6 modernization (2026-08-01)

### Added

- Native project and user installation scopes for Codex's canonical
  `.agents/skills` discovery root, plus `ffs.doctor/v1`, managed backups,
  rollback, legacy-hash migration, and shared primary/worktree locking.
- Host-neutral dispatch contracts for every FFS skill and the new
  `continue-compact` resume skill. Codex uses `$skill`; Claude Code uses
  `/skill`.
- Typed judgment/execution/volume model requests, GPT-5.6 role defaults, an
  18-case reproducible evaluation corpus, and lint that rejects unqualified
  raw model identifiers. All runtime adversary entry points use the same typed
  dispatcher; exact requests disable model ladders and cross-host fallback.
  CI also rejects skill/runtime paths that bypass the typed dispatcher or
  expand retired raw-model environment variables.
- A pinned `prompt-master` integration at commit
  `d15eabbe5d2122eedc060bae8a771381e9873d1b` with a minimal Codex GPT-5.6
  compatibility patch.

### Changed

- Exact-pinned GSD Core at `@opengsd/gsd-core@1.9.1`; setup delegates GSD's
  complete Claude and Codex profiles to the upstream installer.
- Rebuilt isolated Codex runs around manifest-complete runtime bundles,
  writable OAuth copies with compare-and-swap refresh, Codex CLI
  `>=0.137.0,<0.147.0`, custom-provider refusal, and persisted resume tuples.
- Runner and evaluation OAuth refreshes share one user-global file lock and
  race-safe CAS implementation; interrupted evaluations synchronize from a
  `finally` boundary or preserve a private recovery copy.
- Default isolation is `approval_policy=never` plus `workspace-write` and a
  binary network mode. Unsandboxed execution now requires a consumed,
  run-bound 72-hour `sandbox:danger-full-access` grant.

### Removed

- New installs no longer write `.codex/skills`; known unedited legacy files
  from v4.13.0 through v4.22.0 are migrated through the historical hash
  catalog, while edited or unknown files are preserved.

## v4.22.0 — Buildomator borrows: sync-drift check, session handoff, base-branch resolver (2026-07-31)

Three patterns adapted from `buildomator/buildomator` (MIT, the plugin cousin
of this repo's gsd lineage), each targeting pain this repo has measured.

### Added

- `scripts/gsd/sync-drift-check.sh` (+ `tests/bats/sync-drift-check.bats`):
  vendor-drift detector for the whole packaged-lever surface — generalizes
  FALLBACK-017's single-file check. Consumer copies classify IN-SYNC /
  MISSING (warn) / FORKED (allowlisted, reason printed) / DRIFT (exit 1) /
  STALE-ALLOWLIST. Allowlist = `<filename> <reason>` lines, making deliberate
  forks auditable instead of destroyable-by-blind-sync (the 2026-07-31
  six-file drift incident, hand-measured, motivates this). Validated live
  against a real consumer: correctly separated 2 known forks from true drift.
- `hooks/gsd-checkpoint.sh` + `hooks/gsd-handoff-resume.sh`
  (+ `tests/bats/gsd-checkpoint.bats`): microcompact-surviving session
  continuity. Claude Code's microcompact strips tool outputs WITHOUT firing
  PreCompact, so PreCompact-only checkpoints go arbitrarily stale; the writer
  refreshes `.planning/run-state/HANDOFF.json` (ts, branch, head, dirty count,
  STATE.md position) at most once per 60s via mtime throttle; the SessionStart
  surfacer prints it + a `/gsd-resume-work` pointer. Both ALWAYS exit 0, inert
  until wired in a consumer's settings.json. Kill-switch `GSD_CHECKPOINT=off`.
- `scripts/gsd/base-branch.sh` (+ `tests/bats/base-branch.bats`): ONE default-
  branch resolver (`GSD_BASE_BRANCH` env → origin/HEAD symref → local
  main/master → `main`; offline-only, no `git remote show` — network in a
  pre-run wall is a hang risk). `canary-gate.sh`, `qa-coverage-adversary.sh`,
  and `scope-drift-gate.sh` defaults now resolve through it (fail-soft to
  `main` on a crippled PATH) instead of hardcoding `origin/main`, which
  silently diffed against a nonexistent ref on master/trunk repos. Explicit
  `--diff-base`/`--base`/env overrides unchanged.

## v4.21.0 — Cost-discipline borrows: tested fallback, advisor budget, verify blocks (2026-07-31)

Three patterns adapted from `Neeeophytee/ai-cost-cutter-skills` (MIT), fitted
to FFS's OAuth-only constraint (nothing routes through API keys or gateways).

### Added

- `scripts/gsd/fallback-rehearsal.sh` (+ `tests/bats/fallback-rehearsal.bats`):
  "a backup you never ran is a hope" — operator-invoked bounded smoke through
  BOTH fallback rungs (claude-opus-5 via claude CLI, gpt-5.6-sol via codex CLI,
  both vendors' API keys stripped), recording `tested_on` + per-rung results to
  the probe cache (`rehearsal.json`). Exit 1 on any failed rung. Never wired
  into CI (no OAuth there). `model-fallback.sh` now WARNs at fallback-ENGAGE
  time when the rehearsal record is missing ("never run") or >30d stale —
  advisory, an unrehearsed fallback still beats no fallback.
- `gates.py delegation-audit`: advisor-call budget. Premium-tier spawns
  (model pin containing `opus`/`fable`) are counted as advisor consults —
  `ADVISOR-CALLS: n` always printed; optional `--advisor-cap N` adds
  `ADVISOR-WARN` when exceeded. Advisory: the always-exit-0 contract holds.
- `scripts/verify-skill-blocks.py` (+ `tests/test_verify_skill_blocks.py`, CI
  step): anti-rot gate for skill prose. Every ` ```bash verify` fence in
  `skills/*/SKILL.md` is extracted and EXECUTED in a fresh temp dir
  (`REPO_ROOT` exported, hermetic, 120s bound); nonzero fails the build and
  names the skill. Plain ` ```bash` fences stay prose. Seeded: autonomy-grant
  (TTL constants 72h/168h ↔ `lib/gates.py`) and feature-implement (finish-tail
  levers exist on disk).

## v4.20.0 — Anti-entanglement: run-end finalizer, drift gate, 72h grants (2026-07-30)

Prompted by a consumer-repo estate audit (2026-07-30): 95 branches (~30
orphaned `gsd/phase-*`), 38 worktrees (26 dirty) with zero run-end GC, and
run bookkeeping (`.planning/**`, `spike-results/**`) riding every PR diff —
plus two operator pain points: grants expiring mid-run on multi-day work,
and long runs drifting from the plan (tunnel vision) with no check cheaper
than a per-turn hook.

### Added

- `scripts/gsd/run-finalizer.sh` (+ `tests/bats/run-finalizer.bats`): run-end
  estate cleanup, called from the finish tail after `assert-merged.sh` passes.
  Removes the run's clean worktree (dirty → routed to `/adopt-wip`), deletes
  the landed branch local+remote (squash-safe: only under merged-`headRefOid`
  proof — never a blind force-delete), prunes `gsd/phase-*` ancestors of the
  merged head, clears `.planning/run-state/` (denylist protects the gates
  evidence ledger). Fail-soft, always exit 0. Kill-switch `FFS_RUN_FINALIZER=off`.
- `scripts/gsd/scope-drift-gate.sh` (+ `tests/bats/scope-drift-gate.bats`):
  phase-boundary (never per-turn) advisory drift check. Deterministic mode:
  diff-vs-`files_modified` classification (threshold `GSD_DRIFT_THRESHOLD_PCT`,
  default 20%) + `PHASE GOAL:` re-anchor line. `--judge`: ONE bounded
  cross-vendor verdict via adversary-host (`DRIFT-VERDICT: ON-TRACK|DRIFT`).
  Wired at three phase-frequency points: `gsd-run.sh` pre-phase wall,
  feature-implement Step 5 (with `--judge`), review-gate-command (stderr-only).
  Kill-switch `GSD_DRIFT_GATE=off`; test seam `GSD_DRIFT_JUDGE_CMD`.

### Changed

- `lib/gates.py`: `GRANT_DEFAULT_TTL_HOURS` 24 → **72** (cap unchanged at
  168h). 24h grants expired mid-run on multi-day agentic work; 72h covers the
  window while still expiring within the week. `skills/feature-spec/SKILL.md`
  **v2.4.0 → v2.5.0** and `skills/autonomy-grant/SKILL.md` **v1.1.0 → v1.2.0**
  updated to match (feature-spec's explicit `--ttl-hours 24` was overriding
  any default and is now 72).
- `skills/review-gate/SKILL.md` **v1.8.1 → v1.9.0**: reviewer-facing diff
  capture now excludes `.planning/` and `spike-results/` via git pathspecs —
  run bookkeeping is not production source and ballooned review diffs by
  hundreds of doc files on long spec branches.
- `skills/feature-implement/SKILL.md` **v2.11.0 → v2.12.0**: Step 5 gains the
  scope-drift gate (advisory, `--judge`); Step 6.5 gains the run-end finalizer
  after `assert-merged`.

## v4.19.0 — Fable-guide alignment + measurable runs (2026-07-30)

Prompted by a consumer-repo finding: gsd phases were taking 30–50 min and the
run logs carried no timestamps, so the question could only be answered by
counting the gate pipeline by hand. Two of the three time sinks were config
drift (the consumer's `.planning/config.json` had lost the fable planner pin
and was running 7 opus passes per phase against this package's own template
of 4); the third was unmeasurable. This release fixes the measurement gap and
folds in Anthropic's Fable 5 prompting-guide practices.

### Added

- `scripts/gsd/gsd-run.sh`: the on-disk run log now carries per-line
  `[YYYY-MM-DDTHH:MM:SS]` stamps (terminal stream unchanged), so phase
  durations are derivable from any run log after the fact.
- `docs/model-tiers.md` § "Fable-era operating notes": parallel dispatch,
  short-guards-over-checklists, effort-before-repin — the three guide
  practices this package relies on.
- `skills/feature-implement/SKILL.md` **v2.10.0 → v2.11.0**: drive-loop guard
  gains the guide's context-limit line ("do not stop … on account of context
  limits") and a Fable dispatch-discipline block (fan out independent work,
  never block per subagent return; plan gauntlet stays serial).

### Changed

- `templates/gsd-config.base.json`: `dynamic_routing.max_escalations` 2 → 1.
  Two escalations meant a soft-failing gate could run three times at rising
  tiers — a 3× flake tax; one escalation captures the recovery value.

## v4.18.0 — Reconcile the openclaw vendored fork; single source of truth (2026-07-29)

The `openclaw` monorepo vendors this package at `packages/feature-fix-swarm/`.
That copy had diverged in BOTH directions since v4.14.5: it was missing six
releases of upstream work, and it carried ~1,300 lines of hardening that was
never pushed back here. A one-way sync in either direction would have destroyed
real work, so every differing file was classified against the v4.14.5 baseline
and merged three-way. This release lands the openclaw side upstream so the two
trees are byte-identical again.

### Added — recovered from the openclaw fork

- **`scripts/gsd/model-fallback.sh` recovery hardening** (179 → 446 lines). The
  upstream version restored blind: it walked the config with no guard, so a
  legacy marker whose path had two valid readings (a literal dot-bearing key vs
  a nested path) could restore into the wrong node — silently and
  unrecoverably. The recovered version detects that ambiguity and skips with a
  reason, verifies the current value against what the lever actually wrote
  (CAS) before overwriting, prunes the marker to only unresolved paths so a
  restored entry is never re-applied on a later run, and skips the config write
  entirely when nothing changed (it used to truncate and rewrite a file it had
  no edits for). Test coverage went 15 → 31 cases (FALLBACK-016..030).
- **`lib/runtime_proof.py` + `lib/gates.py` hardening**, with their suites
  (`test_runtime_proof.py`, `test_gates.py`). Pytest 325 → 392.
- **bats coverage** for `adversary-host`, `int-review-gate`, `plan-adversary`.

### Fixed

- **`docs/promotion-protocol.md` genericization regression.** The openclaw copy
  had grown a vendor-specific section (a named deploy platform, tenant slugs,
  and cross-references to spec directories that do not exist in this repo). It
  failed this repo's own `test_doc_has_zero_vendor_names` guard — a red test
  sitting in the vendored tree. The genericized version is canonical here; the
  vendor-specific content belongs in the consumer repo's own docs.

### Notes

- Reconciliation was three-way against v4.14.5 (`0785e83`), not a pick-a-side
  merge. Where both trees changed a file, both sets of changes were kept.
  `tests/bats/model-fallback.bats` is the one exception to blind union: both
  trees had independently added FALLBACK-013/014/015, so a union produced
  duplicate test names that bats rejects outright — the openclaw file was taken
  wholesale after verifying it is a strict superset (all 15 upstream tests
  present, plus 16).
- Line count is NOT a direction signal, and was not used as one: several docs
  are *shorter* upstream because v4.17.0's truth pass deleted content that the
  fork still carries.

## v4.17.0 — Edge-probe + package-legitimacy gates, Codex ladder repin (2026-07-29)

Forward-ports the two techniques from the abandoned v3.22.0 "gsd-core Option-A
borrow" WIP that main never got and nothing since replaced. That WIP is archived
verbatim at `origin/archive/v3.22-option-a-wip`; the rest of it is deliberately
NOT ported — its plan-checker gate is superseded by `plan-adversary.sh`
(cross-vendor, producer≠reviewer), its honest-verifier/abstain pass already
landed in review-gate, and its `check-gsd` hard-require is moot now that
gsd-core is a pinned repo-local dependency reconciled by `install_gsd_surfaces`.

### Added

- **spec-decompose 2.5.0 — Step 2.5 spec-completeness gate (edge-probe).**
  `gsd-plan-checker` verifies a plan against the requirements that got *written
  down*; a data-shape edge the spec never surfaced is invisible to it and it
  will be confidently silent about the omission. Step 2.5 walks each `REQ-NN`
  through a closed 8-category taxonomy (boundary / adjacency / empty / encoding
  / ordering / precision / idempotency / concurrency) behind a relevance filter,
  forces each applicable edge to `resolved` / `dismissed` (reason required) /
  `unresolved`, and writes `edge-coverage.md`. Soft gate: an `unresolved`
  applicable edge WARNs before plan-phase rather than vanishing. Self-contained
  — no runtime dependency.
- **feature-implement 2.10.0 — package-legitimacy pre-install gate.** Guards
  slopsquatting: LLM-hallucinated package names that squatters pre-register.
  Registry existence proves *registration*, not legitimacy, so an
  agent-discovered package stays `[ASSUMED]` until cleared. Absent from the
  registry → BLOCK (never silently substitute a similar name). Optional
  `slopcheck` verdict: `SLOP` → hard block even under `--autonomous`; `SUS` or
  `[ASSUMED]` → operator checkpoint through the existing grant ledger as
  `install:<pkg>`. Degrades gracefully when `slopcheck` is not installed.

### Fixed

- **Docs purge of flags and machinery that do not exist.** Every documented flag
  was grepped against the skill it belongs to; the phantoms are gone.
  `/feature-implement` was documented with `--qa-loop` / `--one` / `--resume` /
  `--qa-openclaw` / `--qa-telegram` (zero of which exist) — README's flag table
  said so directly under a heading claiming it was "verified against the shipped
  SKILL.md files". `/fix`'s four documented flags were all phantom. `/feature-spec`
  was missing four real ones. `RALPH_EXECUTOR` had no consumer anywhere;
  `RALPH_MAX_RETRIES` is a `--max-retries` flag on `scripts/ralph-retry.sh`, not
  an env var.
- **Ruflo removed from the docs** (`pipeline.md`, `gbrain-optional.md`) — it was
  retired in v4.0.0 but still described as the live orchestrator, including two
  `--ruflo` / `--no-ruflo` flags listed as "available". `gbrain-optional.md`
  compared gbrain to "ruflo agentdb + results.md"; the real fallback is
  `.feature-fix-swarm/learnings-archive.jsonl`, and it is mutually exclusive with
  the gbrain write, not additive.
- **`qa-ralph-loop.md` rewritten** against what actually runs: gsd-core's gate
  ladder is what gates a phase; `scripts/qa-swarm.sh` is real but wired only into
  the narrow debounced auto-QA hook, not into a `/feature-implement` flag.
- **Dropped doc sections describing absent scripts** — `scripts/harness-eval.sh`
  and `scripts/hooks/post-spec-write.sh` are referenced throughout `pipeline.md`
  but exist nowhere in the repo. Deleted rather than given an invented successor.

### Changed

- **Codex model ladder repinned to the 5.6 family** in `lib/dispatch.py` and
  `prompts/decompose-spec.md`: `gpt-5.6-luna` / `gpt-5.6-terra` / `gpt-5.6-sol`,
  matching `scripts/gsd/model-equivalents.sh` (the source of truth) which had
  already moved. The old `gpt-5.4-mini` / `gpt-5.4` / `gpt-5.5` names are
  retained in the tier sets and cost table so a `tasks.md` written before the
  repin still resolves to its intended tier instead of silently falling through
  to mid-tier.

## v4.16.0 — `/spec-status` skill (2026-07-29)

- **New skill `/spec-status [NNN]`** — answers "where are we?" for a spec run from
  evidence rather than recall. Fans out over git, `.planning/`, the gates ledger,
  runner state, evidence store, and hygiene checks; synthesizes a status report and
  a `/handoff`. Read-only apart from the report + handoff files it writes.
  `--continue-compact` chains compact prep; `--no-handoff` skips the handoff.
  Pins `GSD_RUN_ID`/`GATES_STORE` before any ledger read so a worktree-cwd decoy
  store cannot answer for the main one.
- **`setup.sh` installs skill `scripts/` directories.** The install loop copied only
  `SKILL.md`, so any skill shipping a helper script (the first is `spec-status`, which
  calls `scripts/collect-status-facts.sh` relative to its own dir) installed in a state
  where it could not run. Now the loop copies a `scripts/` dir when one exists.

## v4.15.0 — Docs overhaul, gsd-core 1.8.0, subscription-only auth guard (2026-07-24)

- **New docs (Diataxis):** `docs/getting-started.md` (tutorial), `docs/choosing-a-command.md`
  (how-to — `/office-hours` first, then `/feature-spec` / `/feature-implement` /
  `/fix` / `/task-swarm`, each with a "wrong choice when" clause), `docs/model-tiers.md`
  (explanation — fable/opus/sonnet/haiku routing, producer≠reviewer, fallback ladder),
  `docs/configuration.md` (reference — every knob, default, and `file:line` consumer).
  README rewritten around the same map; removed documented-but-nonexistent flags
  (`--qa-loop`, `--ruflo`, `--scope=`, `RALPH_MAX_RETRIES`, `RALPH_EXECUTOR`), added
  the real ones (`--autonomous`, `--adhoc`, `--no-finish`).
- **gsd-core bumped 1.6.1 → 1.8.0** (`setup.sh`).
- **Subscription-only auth guard closed a silent-billing gap:** every `claude`
  call site already stripped `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN`, but no
  `codex` call site stripped `OPENAI_API_KEY` — and `model-fallback.sh`'s codex
  probe was stripping the *Anthropic* keys instead. Both vendor CLIs prefer an
  ambient API key over the logged-in OAuth session, so a stray key silently bills
  metered API instead of the subscription, with no error and no log line. Fixed
  in `model-fallback.sh`, `gsd-run.sh`, and `lib/run_state/audit.py`
  (`_subscription_env()` scrub before every `codex exec`/`subprocess.run` spawn).
  New `tests/bats/subscription-auth-guard.bats` (9 cases) locks in the strip at
  every call site plus blanket prohibitions on OpenRouter, metered SDK imports,
  direct model-endpoint HTTP calls, and `*_BASE_URL` overrides.
- Baseline held: pytest 325 passed, bats 296/296 (+9 new guard cases).

## v4.14.5 — Opus 5 model-pin bump (2026-07-24)

- **Opus tier repinned to `claude-opus-5`** (Opus 5 release). Every live pin
  moved off the retired `claude-opus-4-8`: `model-fallback.sh` fable→opus
  substitute, `security-model-fence.sh` security-touching planning fence,
  `gsd-run.sh` lead-model resolution, `adversary-host.sh` cross-model ladder.
  Comments in `model-equivalents.sh` and `harness-audit.py` follow.
- **No behavior change** beyond the resolved model id — tier semantics,
  fallback ordering, and the fable→opus fence are untouched. Consumer configs
  pinning the `opus` short alias need no edit; configs pinning the full
  `claude-opus-4-8` id resolve to a retired model and should be updated.
- Baseline held: pytest 325 passed, bats 287/287.

## v4.14.4 — mechanical drive liveness and credential-output guard (2026-07-13)

- **Mechanical single-flight:** `gsd-run.sh` now owns an atomic pidfile,
  machine-aware heartbeat lease, and status record for the entire probe+drive
  lifetime. A second invocation refuses with rc 75 while the owner is live; a
  dead stale owner is reclaimed safely. Codex prompts include the exact pidfile
  fallback.
- **No transcript credential dumps:** a Claude/Codex PreToolUse guard blocks
  Doppler value reads/downloads and Railway variable/config JSON output while
  preserving `doppler run` injection and `--only-names` inventory.
- **Consumer parity:** setup/reconciliation installs, registers, and byte-checks
  both runtime guards on Claude and Codex hosts.
- **Skill version:** feature-implement 2.9.4.

## v4.14.3 — exact GSD requirement ownership gate (2026-07-13)

- **No premature REQUIREMENTS completion:** before `/gsd-execute-phase`, FFS
  now rejects any phase whose PLAN frontmatter repeats a ROADMAP requirement or
  does not exactly cover that phase's requirement set. The headless runner
  checks before model probing, so rejection launches no stateful drive.
- **Preparatory plans stay honest:** `requirements: []` is explicitly supported.
  Each ID belongs only on the last plan that genuinely completes it; earlier
  invariant checks remain in `must_haves` without claiming completion.
- **Consumer parity:** setup and targeted reconciliation install and byte-check
  `requirement-ownership-gate.sh` alongside the host-native runner.
- **Skill versions:** feature-implement 2.9.3 and spec-decompose 2.4.2.

## v4.14.2 — Codex yielded-session single-flight contract (2026-07-13)

- **No duplicate long-running gates:** Codex GSD drives now receive an explicit
  two-level exec contract: a yielded orchestration cell is not command failure,
  and a returned `session_id` without `exit_code` must be polled with
  `write_stdin` until completion.
- **Single-flight by instruction:** autonomous executors are forbidden from
  launching a diagnostic replacement while the original test/build/deploy
  session remains alive. This closes the observed path where one real PG18
  gate became several concurrent disposable restores.
- **Skill version:** feature-implement 2.9.2.

## v4.14.1 — fail-closed cross-host fallback hardening (2026-07-13)

- **No stateful replay:** `gsd-run.sh` now probes the invoking CLI/model/quota
  with a fixed read-only prompt before launch. It can select the other vendor
  only at that boundary; any nonzero exit or timeout after the GSD drive starts
  returns bounded, same-host resume guidance and is never classified from task
  output or replayed across vendors.
- **Fail-closed review fallback:** ship review, plan review, QA coverage review,
  FULL-tier review, and honest verification try the opposite host first and
  allow one active-host fallback inside the original overall deadline because
  those calls are read-only. Degradation is explicit. Mandatory review blocks
  when both hosts fail, and GSD ship review requires exactly one line-anchored
  PASS/BLOCK verdict. Review prompts stream on stdin to avoid `ARG_MAX`; the
  optional `FFS_CROSS_VENDOR_FALLBACK=off` forensic switch disables both
  pre-launch host selection and the read-only retry.
- **True hard wall:** `run_bounded` arms TERM plus KILL on coreutils hosts and
  retains the Python process-group KILL rung, so TERM-ignoring descendants
  cannot turn a timeout into an indefinite wait.
- **Consumer reconciliation:** `setup.sh` verifies critical runtime bytes after
  installation, registers `cli-hang-guard.sh` for Claude and Codex, and adds
  `--reconcile-consumer <repo>` for a dependency-free targeted refresh.
- **Hang-guard parser:** token-aware, non-evaluating shell analysis replaces
  substring allowlisting. Path text, environment values, nested `sh -c`, and
  `$CODEX_BIN`/`$CLAUDE_BIN` forms no longer bypass the wall.
- **Skill versions:** feature-implement 2.9.1, review-gate 1.8.1,
  task-swarm 3.2.2, plan-decompose 1.5.1, fix 4.1.1, and spec-decompose
  2.4.1.

## v4.14.0 — bounded cross-vendor availability fallback (2026-07-13)

- **Native host remains first:** GSD starts on Codex/Terra when invoked from
  Codex and Claude/Sonnet when invoked from Claude.
- **No quota-reset stalls:** before a mutating GSD drive, a bounded read-only
  model probe checks the native host and can select the equivalent tier on the
  other vendor when the native CLI/model is unavailable.
- **Mutation safety:** vendor selection happens before execution; post-launch
  failures and timeouts are not replayed across vendors.
- **Review continuity:** review paths prefer the opposite vendor and can use a
  bounded active-host fallback when the preferred reviewer is unavailable.
- **Codex config-root selection:** unrelated project-local Codex agents no
  longer shadow the global GSD installation.
- **Large-diff-safe reviews:** adversarial prompts stream through stdin rather
  than one argv entry, avoiding host `ARG_MAX` limits.
- **Forensic control:** `FFS_CROSS_VENDOR_FALLBACK=off` disables cross-vendor
  selection when isolating one provider.

## v4.13.1 — self-healing lightweight task pipeline (2026-07-13)

- **Task Swarm now completes its own planning loop:** `/task-swarm` remains a
  DRY sequencer while `/plan-decompose` owns plan creation, task decomposition,
  opposite-host review, scoring, and bounded automatic repair.
- **No first-gate deadlock:** rejected plans and low-scoring decompositions are
  repaired and rechecked up to two times before the pipeline can stop.
- **Actionable terminal blocks:** exhausted repair budgets produce a findings
  artifact with score history and an exact resume command instead of the vague
  “mandatory plan gate” message.
- **Feature-pipeline parity without ceremony:** the lightweight path still uses
  the shared preflight, MAX-AUTH grant ledger, autonomous implementation,
  review, ship, and canary stages from the full feature pipeline.

## v4.13.0 — host-native GSD and symmetric cross-host review (2026-07-13)

- **Host-native GSD runner:** `scripts/gsd/gsd-run.sh` now detects the invoking
  harness and keeps ordinary execution on that vendor: Claude/Sonnet on Claude,
  Codex/Terra on Codex. Codex command spelling is translated from `/gsd-*` to
  `$gsd-*`; a missing native CLI fails instead of silently crossing vendors.
- **Executable model materialization:** generated Codex agent TOMLs translate
  Fable/Opus → `gpt-5.6-sol`, Sonnet → `gpt-5.6-terra`, and Haiku →
  `gpt-5.6-luna` by sourcing the existing `model-equivalents.sh` table.
- **Dual GSD surfaces:** setup reconciles both installed host runtimes even
  when the pinned GSD package was already present, closing the prior
  Claude-only install path.
- **Symmetric review:** both direct `/review-gate` and GSD's ship review use
  the opposite host with explicit models (Claude host → Codex Sol/xhigh;
  Codex host → Claude Opus).
- **Frontend routing audit:** `/fix` now spells GSD debug commands for both
  hosts, while `/task-swarm` and `/plan-decompose` keep ordinary resume,
  planning, execution, and learning commands host-native. Plan/task scoring
  gates now use the shared opposite-host adapter instead of hard-coded Codex.
- **Host detection hardening:** `FFS_HOST` is an explicit override,
  `CODEX_THREAD_ID` is recognized, ancestor executables are a fallback, and
  config roots such as `CODEX_HOME` no longer masquerade as session markers.
- **TDD coverage:** new Bats matrices cover native GSD invocation, host
  detection, model materialization, dual install wiring, and ship-review
  inversion.

## v4.12.0 — promotion evidence and fail-closed production-action gates (2026-07-12)

- **`lib/gates.py` promotion ledger:** adds validated, TTL-bounded `promote`
  records that bind an immutable artifact identity and staging evidence to an
  environment transition. Promotion evidence must come from `run-gate` and be
  bound to the same immutable artifact; caller-recorded exit codes, mutable
  tags, empty evidence, and malformed or expired records fail closed.
- **Production grant precondition:** `deploy:prod-*`, `flip:prod-*`, and
  `migrate:prod-*` actions now require both their normal operator grant and a
  fresh artifact-matching promotion record. Refusals record typed reasons for
  missing evidence, artifact mismatch, expiry, and missing staging
  counterparts; non-production grant behavior remains unchanged.
- **Auditable hotfix escape:** `hotfix:prod-*` remains operator-granted,
  requires a non-empty reason, emits a loud emergency banner, and writes a
  durable bypass record instead of relying on an environment kill switch.
  - **Preflight staging proof:** `kind: staging-proof` requirements read the
    promotion ledger and refuse empty, stale, or non-matching evidence.
  - **Parity-manifest wiring:** `check-grant --manifest` accepts both the legacy
    JSON map and the committed `surfaces:` YAML row shape without adding a
    runtime dependency, so `staging_instance: none` reaches the fail-closed
    `NO-STAGING-COUNTERPART` decision instead of failing at parse time.
- **Protocol documentation:** adds the vendor-neutral 12-rule promotion
  protocol and links it from `review-gate`, `preflight`, and
  `feature-implement`.
- **Acceptance coverage:** adds RED→GREEN unit and public acceptance tests for
  promotion recording, production refusal/approval, typed failures, hotfix
  auditing, staging-proof preflight, legacy-ledger compatibility, and protocol
  shape.

## v4.11.0 — re-port the dropped OpenWiki finish-tail ship-stage (2026-07-12)

The v3.21.0 conditional OpenWiki ship-stage (refresh + `git add openwiki/`
before the ship commit, warn+continue, silent no-op in repos without
`openwiki/`) was silently dropped in the v4.0 finish-tail rewrite and stayed
missing through v4.5 — every consumer ship since was wiki-blind unless the
spec author touched the wiki by hand (openclaw handoff
`2026-07-12-ffs-openwiki-ship-tail-handoff.md`).

### Added
- `skills/feature-implement/SKILL.md` (v2.7.0): finish-tail item 3 — OpenWiki
  ship-stage between the QA gates and `/review-gate` → ship, restoring the
  v3.21.0 semantics verbatim: diff-to-page mapping is LLM work, the marked
  bash block only stages; **best-effort by design** (FR-013/EDGE-007/008 —
  the wiki stage never blocks PR creation). Same
  `<!-- openwiki-wiring:ship-stage:begin/end -->` marker convention.
- `tests/bats/openwiki-ship-stage.bats` (OWS-001..003): drop-guard — markers
  present, block is warn+continue and stages `openwiki/`, stage ordered
  before ship. A future finish-tail rewrite that drops the stage now fails CI
  instead of drifting silently.

## v4.10.0 — dead-CLI hang guards: run-bounded lib + cli-hang-guard hook (2026-07-12)

A spec-298 "30-minute adversarial review" was a dead-process wait, not review
time: a `codex` subprocess hung and the orchestrator blocked on it forever.
Two independent defects fixed (forensics: the 2026-07-12 dead-codex handoff).

### Added

- **`scripts/gsd/run-bounded.sh`** — sourceable wall-clock bound primitive:
  `run_bounded <secs> <cmd...>` resolves `timeout` → `gtimeout` → a portable
  `python3 subprocess.run(timeout=)` rung (exits 124 on expiry, kills the
  child) → REFUSES with rc 124 without running the command. External CLIs are
  never executed unbounded, on any host shape. rc 124 feeds the callers'
  existing timeout/fail-open paths, so a refused call degrades to a logged
  skip instead of a silent forever-block. Installed into consumer repos by
  setup.sh alongside the levers that source it.
- **`scripts/hooks/cli-hang-guard.sh`** — PreToolUse (Bash) enforcement for
  the defect that actually bit: the ORCHESTRATOR invoking codex ad-hoc from
  its Bash tool, bypassing every lever guard. Blocks (exit 2) hang-prone
  execution forms (`codex exec|review`, `claude -p/--print`) that carry no
  visible bound and aren't a sanctioned lever invocation; version/status
  probes pass. Fail-open on unparseable input; kill-switch
  `CLI_HANG_GUARD=off`. Sibling of delegation-enforcer.sh; consumer repos
  register it on PreToolUse `Bash`.
- **Bats:** `run-bounded.bats` (per-rung ladder incl. refusal-without-running
  + adversary/ship-gate integration), `cli-hang-guard.bats` (block/pass/
  kill-switch/fail-open matrix), `model-fallback.bats` FALLBACK-012 (real-CLI
  probe branch is bounded).

### Changed

- **`adversary-host.sh::adversary_invoke`** — the deliberate "run unwrapped
  rather than hard-fail" branch (hit when neither `timeout` nor `gtimeout`
  exists, i.e. every stock macOS/BSD host) is GONE; all invocations route
  through `run_bounded`. The plan-adversary.bats test asserting unwrapped
  execution now asserts the bounded python3 rung.
- **`review-gate-command.sh`** — same: no-timeout branch removed; bound is
  `GSD_REVIEW_TIMEOUT` (default 600s). A hung codex now yields the fail-soft
  `APPROVED (fail-soft)` verdict instead of stalling the SHIP gate forever.
- **`model-fallback.sh`** — the worst site (no timeout on ANY branch, runs as
  a wall at the top of `/feature-implement`): both real-CLI probes now run
  under `run_bounded "${GSD_MODEL_PROBE_TIMEOUT:-120}"` with `</dev/null`;
  a reaped probe reads as "unavailable" (the lever's existing fail-soft
  direction).

### Open decision (surfaced, not silently chosen)

On a coreutils-less host the refusal rung means the adversary is SKIPPED
(logged, fail-open) — consistent with every caller's existing degrade
philosophy. But the plan-adversary bounce is MANDATORY on high-blast plans
(auth/RLS/payments): if skip-and-warn is the wrong default there, gate on
rc 124 at the caller (plan-adversary.sh) and hard-stop with "install
coreutils". run-bounded.sh stays a pure bounding primitive either way.

## v4.9.0 — review-gate v1.6.0: concurrent defect passes + reviewer context contract (2026-07-11)

- **Concurrent passes:** Pass 1/2/3 + FULL-tier extra adversary are independent
  (same `$DIFF`, no cross-reads) and now dispatch in parallel — Agent calls in
  one message + `run_in_background` bash. STANDARD wall-clock ~13–20 min serial
  → ~8 min (slowest-pass = 480s adversary timeout). Merge-and-rank and
  refute-or-promote stay sequential (consume the merged finding set).
- **Reviewer context contract (evidence-backed):** reviewers run FRESH — fed the
  artifact (diff + read-only repo) and the fixed pass prompt, never the author's
  reasoning trail. Cross-context review F1 28.6% vs 23.8% context-aware vs 24.6%
  same-session self-review (arxiv 2603.12123): showing the reviewer the
  production context makes it statistically indistinguishable from self-review.
  Forbidden both ways: leaking author rationale into dispatch prompts, AND
  starving the reviewer of the artifact — fresh ≠ less artifact.
- **plan-decompose v1.2.0 — guarded codex invocation (hang prevention):** Steps
  3 + 6 now mandate `timeout 540 codex exec … </dev/null >"$OUT_FILE"` with a
  bare exit code (never `| tail`). Root cause of an observed 30+ min "review"
  of a ~120-line plan: bare `codex exec` with stdin open blocks forever on
  "Reading additional input from stdin…" — the run never started reasoning
  (2-line session file, no agent message); the guarded retry finished in <9 min.
  `RC=124` is fail-soft advisory-skip (downstream opus plan-checker still
  gates). Prompt gains a scope line (no repo-tree/skill reads — plan text only),
  killing the other big review-time multiplier: repo-wandering.

## v4.8.0 — refactor: /fix and /task-swarm become thin front-ends over /feature-implement (2026-07-11)

Operator ask: one home for the delegation machinery. `/fix` had drifted into a
parallel pipeline — its own inline model-fallback wall, its own gsd-run
invocation, its own verify/review-gate tail, no grant ledger, no delegation
histogram. `/task-swarm` inlined the preflight + grant bash that `/preflight`
and `/autonomy-grant` already own. This release makes `/feature-implement` the
single execution engine; the two front-ends carry only what is unique to them.

- **feature-implement v2.6.0 — `--adhoc "<task>"` mode.** No spec/plan needed:
  same walls (check-preflight for `--autonomous`, model-fallback, security
  fence, `GSD_RUN_ID` export — ledger key `adhoc-<slug>`), execution via
  `/gsd-quick` (TDD RED/GREEN commit trail), completion authority =
  `workflow.test_command` gate, and the SAME finish tail (browser gate →
  qa-coverage adversary → review-gate → grant-walled ship → merge backstop →
  learnings harvest) + delegation-histogram report as spec runs.
- **fix v4.0.0 — thin front-end.** Keeps its unique value: root-cause
  investigation with the `/gsd-debug` routing criteria, and the fix-specific
  `/qa-only` loop (max 2). Everything else routes to
  `/feature-implement --adhoc`. Removed: inline model-fallback block, inline
  gsd-run/gsd-quick invocation, inline review-gate step, `--no-audit` +
  `--no-review-gate` flags (use `--no-finish` passthrough).
- **task-swarm v3.0.0 — pure sequencing.** Steps 2–3 now invoke the
  `preflight` and `autonomy-grant` skills instead of restating their bash
  (gates.py resolver block deleted; the invoked skills carry the commands).
  Framed as the with-planning sibling of `/fix`: plan-decompose → preflight →
  grant → `/feature-implement NNN --autonomous`.
- No `lib/gates.py` or `scripts/gsd/*` changes — run ids were already
  free-form (`adhoc-<slug>` keys the same grant/pending/preflight ledger), and
  `review-gate-command.sh` already reads exported `GSD_RUN_ID`.

## v4.7.0 — feat: MAX-AUTH auto-grant default — authorization moves to launch (2026-07-11)

Operator pain: the grant screen fired at the END of `/feature-spec` (hours
after launch, after specify→plan→clarify→decompose), stalling the pipeline
until the operator returned. The *enumeration* of gates genuinely needs the
finished plan — but the *approval* never did. This release moves the approval
moment to minute 1 and makes maximum authorization the default.

- **feature-spec v2.4.0 — MAX-AUTH default + `--gated` opt-out.** Launching
  without `--gated` IS the approval: a launch notice announces it, and Step 6
  then auto-records every gate enumerated from plan.md/tasks.md — no blocking
  screen. The granted list + one-line rollback per action lands in the
  completion summary for review. `--gated` restores the pre-v2.4.0
  present-and-wait screen; `--no-grant` still skips the ledger entirely.
- **task-swarm v2.3.0 — zero planned stops.** Step 3 auto-grants by default;
  `--gated` passes through to the review screen. Rules/diagram updated from
  "one operator stop" to "zero planned stops".
- **autonomy-grant v1.1.0 — MAX-AUTH mode documented.** Distinct from the
  banned `push:*` wildcard: the ledger still holds exact typed entries walked
  from the plan, TTL'd and run-bound, and an action NOT enumerated still
  stops + records `pending`. The safety floor is unchanged in both modes —
  max-auth widens what is foreseen-and-approved, never what is allowed
  unforeseen.
- **feature stub** — wording updated to match.

No `lib/gates.py` changes: grant/check-grant/pending mechanics are identical;
only the moment the operator says yes moved.

## v4.6.0 — feat: provenance review contract + merge terminal-state backstop + pipeline-skill wiring (spec 005, 2026-07-11)

- **review-gate v1.5.0 — provenance finding contract** (adapted from
  steipete/agent-scripts `github-deep-review`): pass 1+2 findings now carry
  `CAUSE` (root cause, not symptom), `PROVENANCE` (introduced-by-diff vs
  pre-existing, confidence `clear|likely|unknown`), and `PROOF` (how to verify
  the fix). Verify-the-reviewer checks `unknown`-confidence claims FIRST —
  they are the likeliest to be stale/wrong.
- **`scripts/gsd/assert-merged.sh` (new lever)** — terminal-state assertion
  after any PR merge (pattern: agent-scripts `landpr` "state==MERGED, never
  CLOSED"): exit 0 MERGED / 1 CLOSED-without-merge (loud) / 2 still OPEN /
  3 gh error. feature-implement's finish tail (v2.5.0) requires exit 0 before
  a `merge:pr` grant is recorded consumed.
- **feature-implement v2.5.0 — finish-tail merge step**: fail-soft ladder —
  `/land-and-deploy` when available in the session (merge → CI/deploy wait →
  prod verify), else bare `gh pr merge`; either path backstopped by
  assert-merged.sh. Optional `/landing-report` queue snapshot after ship.
- **feature-spec v2.3.0 — Step 2.5 plan-review gauntlet (fail-soft)**: if an
  `/autoplan` skill is available, run it on the fresh plan (CEO → design →
  eng → DX auto-review) between speckit.plan and clarify; absent → silent skip.
- **setup.sh installer-completeness fix**: `gsd/model-fallback.sh` and
  `gsd/security-model-fence.sh` were invoked by feature-implement Step 2 but
  never in the install manifest — consumer repos silently no-op'd both. Added,
  plus `gsd/assert-merged.sh`; all three static-asserted in
  `tests/bats/setup-install.bats`.

## v4.5.1 — feat: cross-vendor model equivalence + 3-leg fable fallback with recovery (spec 004, 2026-07-10)

- **`scripts/gsd/model-equivalents.sh` (new)** — sourceable Claude<->Codex
  model equivalence lib (`codex_equiv_model`/`codex_equiv_effort`/
  `claude_equiv_model`), the executable home for the mapping table in
  `docs/fable-pilotfish-alignment.md`; fail-soft on unknown input (echoes
  input, returns 1). Also documents that codex CLI 0.144's `model_reasoning_effort`
  enum is `none|minimal|low|medium|high|xhigh` — `ultra`/`max` are CLI-accepted
  aliases, not enum members; canonical top is `xhigh`.
- **`scripts/gsd/model-fallback.sh` (3-leg + recovery)** — the fable->opus
  fallback is no longer sticky: a `gpt-5.6-sol` cross-vendor probe leg records
  whether compensation is live (marker `.planning/fable-fallback.json`,
  `mode: codex-sol|opus-only`), and once fable is available again the lever
  restores ONLY the JSON paths it rewrote — never a blanket opus->fable
  substitution, which would incorrectly flip intentional opus pins.
- **`scripts/gsd/plan-adversary.sh`** — while a `mode: codex-sol` fallback
  marker is present, the low-blast skip is disabled (every plan gets the
  xhigh sol pass, since that pass is standing in for the missing fable
  planning-tier review).

## v4.5.0 — feat: orchestration-hardening levers — delegation auto-pin, findings-queue dedup, composite liveness, harness scorer (spec 003, 2026-07-10)

Eight enhancements from spec 003 (`specs/003-orchestration-hardening/`): six new
levers plus their skill wiring. `setup.sh` installer manifests are extended to
ship all six to consumer repos (INT-003), static-asserted by
`tests/bats/setup-install.bats`.

- **`scripts/hooks/delegation-enforcer.sh` (new, fail-open)** — PreToolUse
  hook that auto-pins unpinned Agent/Task spawns to the model resolved from
  `.planning/config.json` `model_overrides[subagent_type]`, so unpinned
  sub-agent spawns stop silently drifting to a premium default tier.
- **`scripts/gsd/security-surface.sh` + `scripts/gsd/review-tier.sh` (new)** —
  shared security-surface keyword extraction, and a diff risk-tier detector
  (light/standard/full) so review-gate sizes its pipeline to actual risk
  instead of paying a 40-file auth review for a 2-file docs change.
- **`scripts/gsd/liveness-check.sh` (new)** — AND-of-death 3-signal composite
  liveness probe (pid/mtime/ship-grant); an autonomous run is only declared
  DEAD when all three signals agree, so one transient failed probe never
  kills an overnight wave.
- **`scripts/gsd/learnings-harvest.sh` (new, fail-soft)** — gbrain-or-archive
  learnings harvester: writes finished-run `learnings*.jsonl` entries to
  gbrain when healthy, else atomically appends to
  `.feature-fix-swarm/learnings-archive.jsonl`; always exits 0.
- **`scripts/harness-audit.py` (new, advisory)** — stdlib-only 0-100 scorer
  for the installed `~/.claude` harness itself (dangling skill symlinks,
  vendored-copy drift, dead model pins, unregistered hooks), wired into
  `preflight`.
- **`findings-queue` in `lib/gates.py` (new)** — `add|list|resolve` with
  full-sha256 structured signatures over `[file, normalized_issue]`, atomic
  dedup under the existing store lock; wired into `review-gate`'s tier
  gating.
- **`code-uplift` gains `--slop-only <diff-base>`** — deslop fast path with a
  green-baseline refusal wall, and `--autonomous` now mandates the
  feature-implement preflight/grant walls.
- **Consult-lever skill wiring** — `adopt-wip` calls `liveness-check.sh`,
  `preflight` calls `harness-audit.py`, `fix` routes through `/gsd-debug`;
  all RED-first via `tests/bats/int-consult-levers.bats`.

## v4.4.0 — feat: browser-QA gate, testing doctrine, code-uplift skill, host-aware adversaries, spec-time prior-art search (2026-07-10)

Grounded on 2026 testing research (mock-drift/jsdom as the "green tests, broken
browser" root causes), the Canary CLI's machine-readable `results.json`, and the
GPT-5.6 model family release (`gpt-5.6-sol`/`-terra`/`-luna`, effort tiers now
`none…xhigh|max` on all three).

- **`scripts/gsd/canary-gate.sh` (new, fail-closed)** — browser-QA gate: web-touch
  diffs (pattern shared with `browser-proof.sh`) require fresh headless Canary
  results with `status=="passed"`, `consoleErrors==0`, `networkFailures==0`;
  staleness-checked against HEAD. Wired into the `feature-implement` finish tail
  (before `/review-gate`) and seeded as a literal ROADMAP gate command for
  UI-touchable stories by `spec-decompose`. 18 bats cases.
- **`skills/testing-policy/` (new, v1.0.0)** — single home for FFS testing
  doctrine: mock-minimization ladder (boundary-only, never first-party module
  mocks, don't-mock-what-you-don't-own), real-browser over jsdom for UI truth,
  console/network tripwires, independent test authorship, BDD-as-Canary-step-input,
  80% coverage floor, ≤60s smoke design. Other skills reference it (DRY).
- **`skills/code-uplift/` (new, v1.0.0)** — findings-driven sibling of
  feature-spec/feature-implement for code that already exists: cross-model review
  sweep (opus + opposite-CLI adversary + test auditor + dead-code scout) →
  REVIEW.md → gsd seed (fix-critical → refactor → test-uplift → e2e-smoke phases)
  → same execute loop, coverage-floor + canary gates, review-gate finish tail.
- **`scripts/gsd/adversary-host.sh` (new lib) + host-aware `plan-adversary.sh`** —
  cross-model adversaries now detect the orchestrating CLI (review-gate's
  convention: `CODEX_SESSION_ID`/`CODEX_HOME`/`CODEX_AGENT`) and pick the OPPOSITE
  vendor: claude host → `codex exec` `gpt-5.6-sol` xhigh; codex host →
  `claude -p --model opus` (API-key env scrubbed → OAuth). Codex-orchestrated FFS
  runs now get genuinely cross-vendor plan review. 8 new bats cases.
- **`scripts/gsd/qa-coverage-adversary.sh` (new, advisory)** — dual-CLI QA: after
  the browser gate, the opposite-vendor model (default `gpt-5.6-terra` @ `high` —
  gap-finder tier, not judge tier) reads the Canary step list + diff and emits
  line-anchored `MISSED: <flow>` findings; wired into the finish tail as a
  triage-before-ship step. 5+ bats cases.
- **`feature-spec` v2.2.0 — spec-time prior-art search (fail-soft)** — parallel
  haiku skill-scout (`/find-skills` + compiler CLI) + sonnet OSS researcher
  (`gh search repos/code`, `PRIOR_ART_MIN_STARS` default 200, README+source
  applicability verification) → `specs/NNN/prior-art.md`; opus adopt/port/wrap/
  build adjudication only when a vindicated candidate exists; plan.md must cite
  the decision.
- **Effort-tier guidance** — GPT-5.6 family equivalences documented (sol↔opus/
  fable, terra↔sonnet, luna↔haiku); `max` effort reserved for escalated disputes
  on high-blast gates (`PLAN_ADVERSARY_EFFORT=max`).
- `feature-implement` 2.2.0→2.3.0, `spec-decompose` 2.2.0→2.3.0,
  `feature-spec` 2.1.0→2.2.0.
- **Review-gate hardening round (claude pass1/pass3 + codex `gpt-5.6-sol` xhigh
  adversarial):** every finding reproduced by a failing test before its fix —
  canary-gate fail-open holes closed (unresolvable diff-base, GNU-stat garbage
  mtime, incomplete/zero-total summaries, C-quoted filename evasion, `--diff-base`
  no-value abort), adversary sandbox pinned `read-only` against prompt injection,
  BSD/macOS `timeout` fallback, qa-coverage `--diff-base` hang, setup.sh installer
  manifests extended (both new skills + all 4 gsd scripts, static-asserted by
  `tests/bats/setup-install.bats`), code-uplift `--autonomous` now mandates the
  feature-implement preflight/grant walls, prior-art researcher gained an
  untrusted-content boundary. Recorded follow-up: canary evidence binds by
  freshness only — revision/base-URL/scenario provenance binding stays with
  `runtime_proof.py` (documented in canary-gate header).

## v4.3.0 — feat: Fable-aligned routing rebalance + plan-stage cross-model adversary (2026-07-10)

Grounded on the Anthropic "Prompting Claude Fable 5" guide, Ken Huang's Fable 5
field notes, and jnuyens/gsd-plugin's model catalog (heavy→opus / standard→sonnet
/ light→haiku with fable as a gated heavy-tier swap). Two changes:

- **`templates/gsd-config.base.json` routing rebalance** — `gsd-plan-checker`
  fable→**opus** (a checker on the same model as the planner is
  near-self-critique; Fable's own guide says fresh-context verifiers beat
  self-critique — model diversity is the point), `gsd-debugger` sonnet→**opus**
  (root-cause is the highest-value reasoning; "start at the top of your
  difficulty range"), `gsd-integration-checker`/`gsd-nyquist-auditor`
  opus→**sonnet** and `gsd-research-synthesizer`/`gsd-codebase-mapper`
  sonnet→**haiku** (mechanical audit/scout work; upstream gsd-plugin routes all
  four light/standard). Roughly cost-neutral; opus moves to where adversarial
  reasoning pays.
- **`scripts/gsd/plan-adversary.sh` (new) + `workflow.plan_bounce` wiring** —
  plan-stage cross-model adversarial review at gsd's native bounce seam
  (`plan_bounce_script`, invoked per PLAN.md before execute-phase). High-blast
  plans (auth/RLS/payments/migrations/…) get a pinned `gpt-5.6-sol` @ `xhigh`
  review; findings are APPENDED to the plan (bounce is restore-on-nonzero, so
  exit is always 0) and the opus plan-checker re-run adjudicates — GPT finds,
  opus judges. Low-blast plans skip (zero cost); fail-soft without the codex
  CLI; kill-switch `PLAN_ADVERSARY=off`; env overrides `PLAN_ADVERSARY_MODEL`
  / `_EFFORT` / `_KEYWORDS` / `_BIN` / `_TIMEOUT`. Tests:
  `tests/bats/plan-adversary.bats` (7/7). Skills: `spec-decompose` v2.2.0
  (documents the seam), `plan-decompose` v1.1.0 (pins its existing codex plan
  review to the same adversary tier).

## v4.2.0 — feat: orchestrator delegation discipline — trip-wire rule + histogram + delegation-audit lever (2026-07-09)

Retro finding from a real long run: the review ladder routed correctly
(opus/sonnet/haiku all landed on the right work) but the **orchestrator's own
cost discipline** drifted — build spawns left unpinned inherited a premium
host tier after a mid-run model switch, and the host drained several
mechanical loops (`sed -i` restamps, `git rebase` conflict drains,
doc-extraction loops) inline instead of delegating them.

- **`feature-spec` SKILL.md (v2.1.0)** — new "Orchestrator self-discipline
  (trip-wires)" paragraph in the Delegation discipline section: names the
  trip-wires that must be delegated, the legitimately-inline exceptions, and
  the mandatory `model` pin on every spawn.
- **`task-swarm` (v2.2.0) / `feature-implement` (v2.2.0)** — results.md /
  final-report lines now carry a `models={opus:N,sonnet:N,haiku:N,fable:N,
  inline-mechanical:N}` histogram so drift is visible in the run record, not
  just in retro.
- **`lib/gates.py delegation-audit <transcript.jsonl> [--threshold N]`
  (new, advisory, always exit 0)** — scans a Claude Code session transcript
  for main-loop Agent/Task spawns (histogram by model pin, flags unpinned
  build/rebase/prep spawns) and main-loop Bash trip-wires (rebase drains,
  restamp/doc-extraction loops), excluding sub-agent sidechains and
  legitimate CI-poll loops. `tests/bats/gates-delegation-audit.bats` (7/7).

## v4.1.0 — feat: Fable-5/pilotfish alignment — security model fence + anti-early-stop (2026-07-09)

Three deltas from auditing FFS against the Fable-5 prompting guide and the
pilotfish multi-model orchestration pattern (full rationale + the
already-implemented inventory: `docs/fable-pilotfish-alignment.md`):

- **`scripts/gsd/security-model-fence.sh` (new) + `tests/bats/security-model-fence.bats`.**
  Security-touching specs (auth/RLS/payments/crypto keywords in the seeded
  planning docs) force `gsd-planner`/`gsd-plan-checker` fable→opus even when
  fable is available — Fable's classifiers can false-refuse benign
  defensive-security work and stall an autonomous run silently. Handles both
  the `fable` alias and the resolved `claude-fable-5` ID; fail-soft, never
  silent; executor/verifier bindings untouched. Wired after `model-fallback.sh`
  in `/spec-decompose` Step 2 and `/feature-implement` Step 2.
- **Anti-early-stop reminder** ("check your last paragraph…") in the
  autonomous orchestrator loops of `/feature-implement` and `/task-swarm` —
  Fable's documented long-run early-stop mitigation. Orchestrator-level only;
  per-sub-agent coverage would need a gsd-core change.
- **`prompts/decompose-spec.md` marked LEGACY** (the `[model:]`/`[agent:]`
  grammar was retired by spec-decompose v2.0.0; live routing is gsd
  `.planning/config.json`) and the false "fable downgrades to sonnet on the
  Ruflo path" clause removed.

`spec-decompose` / `feature-implement` / `task-swarm` 2.0.0 → 2.1.0.

## v4.0.3 — fix: wire the fable→opus model-availability preflight into /fix (2026-07-06)

The `/fix` skill drove gsd-core's `/gsd-quick` loop headless but never ran the
model-availability preflight (`scripts/gsd/model-fallback.sh`) that
`/feature-implement` runs before spawning. So a dead premium pin (Fable dropped
off the OAuth subscription) would error the `gsd-planner`/`gsd-plan-checker`
spawn at loop start instead of being rewritten fable→opus. The lever and its
bats test already shipped (v4.0.2) — only the `/fix` call site was missing.

Fixed by adding the same fail-soft preflight block `/feature-implement` uses,
ahead of the `gsd-run.sh /gsd-quick` invocation. Best-effort, non-silent: it
warns on skip/failure rather than no-op'ing quietly. `skills/fix` 3.0.0 → 3.1.0.

## v4.0.2 — fix: gsd-config template used full model IDs, breaking Claude Agent spawns (2026-07-06)

`templates/gsd-config.base.json` shipped `model_overrides` (and
`dynamic_routing.tier_models`) as full Claude model IDs (`claude-sonnet-5`,
`claude-fable-5`, `claude-opus-4-8`) plus `resolve_model_ids: true`. On the
Claude runtime, gsd-core's `resolveModelInternal` returns a `model_overrides`
value **verbatim** (no alias mapping — the `CLAUDE_POLICY_ID_TO_ALIAS` safety
net exists only on the `model_policy` path, per gsd-core #1133/#1144), and the
Claude Agent tool's `model=` accepts only aliases (`sonnet`/`opus`/`haiku`/
`fable`). So every seeded gsd project spawned its subagents on the **parent
session's** model instead of the configured one (observed: 10 `gsd-executor`
agents running as the operator's session model, not `sonnet`). `resolve_model_ids:
true` independently forced full-ID output for any agent not in the override list.

Fixed by switching the template to bare aliases + `resolve_model_ids: false`
(gsd-core's own system default). Verified end-to-end: `resolve-model` now returns
`fable`/`sonnet`/`opus` for every override'd agent. Upstream gsd-core gap (docs
say full IDs are valid in `model_overrides`, but the Claude step-1 path never
maps them) filed separately — this template fix is alias-only and needs no
gsd-core change.

## v4.0.1 — port two Option-A findings from the gsd-core-eval spike (2026-07-06)

Reconciles `spike(001): gsd-core@1.6.1 adoption eval` (#25) against the shipped
v4.0.0 full-replacement design: two genuinely additive capabilities ported
onto their current file versions (both self-contained, no conflict with the
gsd-core loop); the rest of that spike's uncommitted edits were superseded by
what shipped or discarded as reintroducing ruflo.

### Added
- `skills/review-gate` (v1.3.0) — honest-verifier pass: spawns `gsd-verifier`
  for goal-backward phase verification with an abstain disposition
  (`insufficient_spec` → `human_needed`, never a false `passed`); composes
  with the existing defect-count gate (FAIL/ABSTAIN blocks even at 0
  CRITICAL/HIGH).
- `skills/feature-spec` — prior-work + vendor-doc grounding note: fail-soft
  `/openwiki-find` + `/cached-docs-find` lookups before Phase 1, grounding new
  specs in already-mapped subsystems and pinned vendor docs instead of
  guessing.

### Not ported (see `spike-results/gsd-core-eval/incorporation-plan.md` history)
- `lib/gates.py` `check-gsd` — designed for a "gsd optional, ruflo primary"
  world that no longer exists; the honest-verifier port above uses a minimal
  inline agent-presence check instead.
- `skills/feature-implement` package-legitimacy/slopcheck gate — real
  supply-chain-safety value, but its task-execution loop moved into
  gsd-core's external executor in v4.0.0; needs a new home (hook or gsd-side
  wiring), not a doc edit. Tracked as follow-up, not landed here.
- `skills/spec-decompose` diff, `setup.sh` ruflo-reinstall path — both
  conflict with the shipped gsd-native design; discarded.

## v4.0.0 — GSD replaces ruflo as the orchestration engine (spec 002, 2026-07-06)

**BREAKING.** The ruflo MCP swarm executor is removed from FFS. Orchestration now
runs through the gsd-core loop (`@opengsd/gsd-core@1.6.1`, exact-pinned repo-local
dep); `lib/gates.py` remains the sole completion authority.

### Added
- `scripts/gsd/gsd-run.sh` — trimmed-MCP, auth-scrubbed headless drive runner
- `scripts/gsd/gates-test-command.sh` — gsd `workflow.test_command` target (run-gate + strict verify-done)
- `scripts/gsd/review-gate-command.sh` — gsd `workflow.code_review_command` target: autonomy-grant wall (fail-closed `ship:gsd`) + codex adversarial review (line-anchored verdict)
- `scripts/gsd/consent-check.sh` + `scripts/gsd/state-phase.sh` — deterministic gsd-state assertions (body-derived; frontmatter counters are known-unreliable upstream)
- `scripts/hooks/gsd-phase-evidence-gate.sh` — PreToolUse hook: ROADMAP/STATE phase-complete flips require gates.py evidence (host-side `verify:post`; capability-native gates non-functional at 1.6.1, upstream #2004/#2009)
- `templates/gsd-config.base.json` — base project config carrying both gate commands

### Changed
- `feature-implement` v2.0.0, `spec-decompose` v2.0.0, `fix` v3.0.0, `swarm` v2.0.0,
  `task-swarm` v2.0.0 — rewritten as thin `/gsd-*` wrappers keeping FFS walls
  (preflight, grant ledger, gates.py authority, review-gate); `feature-spec` chains
  the gsd-native decompose
- `setup.sh` — installs pinned gsd-core + gsd gate scripts (ruflo bootstrap removed)
- `docs/commands.md` — ruflo orchestration section replaced with the gsd loop table

### Removed
- `scripts/harness/ruflo-host-executor.{sh,bats}`, `ruflo-artifacts.sh`, `executor-detect.sh`
- `skills/agents-init/` (gsd install replaces roster scans)
- All `mcp__ruflo__*` callsites and `RUFLO_REQUIRED` plumbing; `dispatch.py` `fable-warn`
- `docs/ruflo-curation.md` content (superseded stub retained)

Evidence: `spike-results/gsd-ruflo/` (research report, Phase A pilot verdict PASS,
Phase B hooks note).

## v3.21.0 — OpenWiki living-docs wiring: conditional wiki auto-update (2026-07-04)

Consumer repos that keep a living wiki (`openwiki/` at repo root, reality/vision/gap
page layers) now get documentation-as-code for free; repos without one are
byte-identically unaffected (guard: `[ -d "$(git rev-parse --show-toplevel)/openwiki" ]`,
silent exit-0 no-op).

### Added

- **feature-spec 1.4.0 — Step 4.5 OpenWiki planned-change note.** After decompose,
  append a planned-change row (`- spec-<ID>: <title> — paths: … (noted <date>)`) to the
  mapped wiki page; unmappable page falls back to `openwiki/quickstart.md`. Fail-soft:
  any wiki error warns and continues — never blocks the spec pipeline.
- **feature-implement 1.14.0 — Step 10 finish-tail wiki stage.** Between review-gate and
  ship: refresh affected wiki pages from the run's diff (`git diff --name-only
  <base>...HEAD` mapping) and `git add openwiki/` so wiki updates land in the SAME
  branch/PR. Warn+continue on any failure — the wiki stage never blocks PR creation.
- **Extractable wiring blocks.** Both steps carry fenced bash between stable
  `<!-- openwiki-wiring:{spec-note,ship-stage}:{begin,end} -->` markers so consumer-repo
  harnesses can execute the exact shipped logic against fixture repos (with/without
  `openwiki/`) instead of trusting prose.
- **fix — explicit non-applicability note.** `/fix` never creates PRs (that's `/ship`),
  so it intentionally carries no wiki wiring; the note points to where the wiring lives.

## v3.20.0 — Runtime-proof phase QA: evidence-backed browser runthroughs + design review (2026-07-04)

Kills the "agent says it 200s, browser shows a 404" failure class. Browser and
design QA verdicts are now evidence-backed at the script layer — an agent's
"pass" without a verified proof bundle is rejected. Full doc:
`docs/browser-proof.md`.

### Added
- `lib/runtime_proof.py` — proof.json bundle verifier (completion authority
  for browser QA). Checks defeat named anti-patterns: curl-200-as-proof
  (content_assert + dom_excerpt required), soft-404 (marker scan on rendered
  DOM), wrong-page screenshot (url_final vs expect_url), post-hydration death
  (console_errors present + empty), static-frame-as-works (interactions >= 1
  for functional scenarios), stale/absent artifacts (screenshot exists +
  non-empty + fresh), self-report tier (`--strict` / `RUNTIME_PROOF_STRICT=1`
  rejects driver=agent). Canary driver cross-checks the session
  results.json. `skeleton` subcommand emits UNFILLED templates from
  scenarios.md. 56 pytest, RED-first.
- Adversarial hardening round (opus review, 3 HIGH fixed pre-merge):
  screenshot magic-byte image check (kills `printf x > shot.png`);
  `playwright` driver requires a fresh `playwright_artifact` (a bare
  `"driver": "playwright"` string no longer dodges strict mode);
  `proof.driver` cross-checked against the `browser-proof.txt` the resolver
  wrote (`--browser-proof` or auto-detected sibling); coverage completeness
  vs scenarios.md (`--scenarios`, or the `scenarios_source` the skeleton now
  embeds) — a bundle proving one easy scenario while the spec defines five
  is rejected; `gates.py analyze` machine-requires a `[qa:browser]`
  runtime-proof gate task in every story phase when scenarios.md exists
  (enforcement was opt-in prose before). Aggregate rejection now overwrites
  the dim result file to fail (no stale `"pass"` + inert `.rejected`
  sidecar), and runtime_proof.py resolves from
  `~/.claude/lib/feature-fix-swarm/` in the installed shape.
- Codex gate round 2 (1 CRITICAL + 2 HIGH fixed pre-merge): coverage
  requirement is now pinned by the CALLER via `--kind functional|visual|all`
  and keyed on scenarios.md source kinds — a forged bundle self-declaring
  everything "visual" can no longer shrink what proof.json must cover, and
  bundle-vs-source kind mismatches are findings (marking a functional flow
  "visual" to dodge the interactions check is caught); `gates.py analyze`
  requires the literal `runtime_proof.py verify` gate command, not a
  spoofable substring; WEB_RE broadened (any `app/` file, `hooks/`,
  `stores/`, `styles/`, framework configs — browser logic in plain `.ts` no
  longer slips past) with `QA_FORCE_BROWSER=1` as the explicit force lever.
- Codex gate round 3 (2 HIGH fixed pre-merge): `gates.py analyze` no longer
  lets a browser-touching plan bypass the whole lane by omitting
  scenarios.md — web-surface file paths in the tasks themselves
  (`WEB_TASK_PATH_RE`: UI extensions, UI dirs, framework configs) now demand
  scenarios.md + a `[qa:browser]` gate; scenario kind comes ONLY from an
  explicit `[visual]`/`[functional]` heading tag (untagged = functional,
  the strict default) — title-keyword inference could silently reclassify a
  functional flow titled "visual polish…" out of the `--kind functional`
  required set. 222 → 228 pytest. Round 4 (1 HIGH fixed): `WEB_TASK_PATH_RE`
  aligned with browser-proof.sh `WEB_RE` — hooks/stores/styles dirs +
  app/ api/ route files (path-with-extension anchored) count as web-touch
  at plan time exactly as at QA time. 228 → 231 pytest.
- `scripts/browser-proof.sh` — web-touch detection + base-url resolution
  (QA_BASE_URL authoritative; probe list fallback) + driver ladder
  (canary > playwright > agent, trust-descending). 12 bats.
- `prompts/qa-design.md` — design QA agent: visual review at 1440 + 375
  against `specs/NNN/design-intent.md` (extracted from the plan's
  /plan-design-review report) or DESIGN.md tokens; writes design-proof.json.
- `specs/NNN/scenarios.md` contract (spec-decompose v1.5.0) — BDD
  Given/When/Then with stable `US<N>-S<M>` IDs covering functional flows
  (buttons, forms, auth, navigation), executed 1:1 by the phase browser gate.
- Per-phase `[qa:browser]` gate task in the decompose grammar — checkbox only
  flips on `gates.py run-gate T### -- python3 lib/runtime_proof.py verify`.
- `[qa:design]` tag + UI-task QA default `[qa:e2e,browser,design,review]`.
- `docs/browser-proof.md` — schema, driver ladder, anti-pattern table,
  fail-not-skip semantics, OSS canary quickstart.

### Changed
- `scripts/qa-swarm.sh` — e2e dimension is now fail-not-skip: a web-touching
  diff with no reachable app FAILS the phase (old behavior silently skipped
  when :3000 didn't answer, letting UI phases pass QA with zero browser
  verification). `QA_ALLOW_NO_SERVER=1` is the only waiver, explicit and
  printed. New design dimension queued whenever the phase diff touches visual
  surfaces (no longer gated on /design-html tasks only). New `--aggregate`
  mode re-reads dim results without resetting them and REJECTS e2e/design
  passes whose proof bundles fail verification. 10 bats.
- `feature-implement` v1.13.0 — Step 5.5 rewired: browser-proof resolution
  runs BEFORE the QA swarm; qa-design is a 4th hive agent on UI phases
  (maker/checker: QA agents are fresh-context evaluators, never the
  implementer); `qa-swarm.sh --aggregate` is MANDATORY after agent verdicts
  in BOTH the hive and fallback paths (hive "pass" + aggregate exit 1 =
  phase QA FAIL).
- `spec-decompose` v1.5.0 — orchestrator merge contract emits scenarios.md +
  per-phase browser gates + design-intent extraction from the plan's
  GSTACK REVIEW REPORT.
- `feature-spec` v1.3.0 — verifies scenarios.md/design-intent.md exist for
  browser-touchable specs; preflight includes the qa-app-reachable probe when
  tasks.md carries `[qa:browser]` (unattended runs never reach phase QA
  without an app to verify against; prefer QA_BASE_URL = preview/prod build).
- `prompts/qa-e2e.md` — rewritten as an evidence contract: BDD scenarios via
  the resolved driver (canary sessions record trace/video/HAR/report.html),
  observe-before-act, per-scenario url_final/content/console/interaction
  capture, forbidden-moves list; silent scenario skips are FAILs.
- `setup.sh` — installs browser-proof.sh, qa-design.md, runtime_proof.py.

### Known limits
- The orchestration seams (Step 5.5 markdown, decompose merge contract) are
  outside pytest reach — pinned by the bats suites + skill-contract review.
- Agent-driver evidence is only as honest as its captured fields; strict mode
  (RUNTIME_PROOF_STRICT=1) is recommended for unattended runs where canary or
  playwright is installed.

## v3.19.0 — Swarm decomposition + agent roster + autonomous two-command pipeline (2026-07-04)

The pipeline collapses to two commands with ONE operator stop:
`/feature-spec NNN` → `/feature-implement NNN --autonomous`. New `/task-swarm`
does the same end-to-end from a free-text instruction.

- **Agent roster manifest** (`lib/agents_manifest.py` + `/agents-init` skill):
  scans `.claude/agents/**` frontmatter + `.codex/agents/*.toml` + optional
  seed file (`.feature-fix-swarm/agents.local.json` for plugin agents like
  `ecc:*` that are valid subagent_types but not files) + ruflo builtins +
  generic floor into `.feature-fix-swarm/agents.json` with domain buckets.
  Kebab-case dedup (codex `Brand Designer` == claude `brand-designer`).
  `check` subcommand validates every `[agent:X]` tag in a tasks.md against the
  roster (bare + `dept/role` forms), fails closed. setup.sh ships the module
  beside gates.py + best-effort scans at install. 16 tests, incl. real-repo
  regressions (greedy `auth` keyword, Title Case dupes).
- **spec-decompose v1.4.0 — swarm decomposition DEFAULT:** ruflo `swarm_init`
  (hierarchical) + orchestrator + per-domain specialists drawn from the roster
  propose task-subsets in parallel (native `Task()`, model-routed); a single
  orchestrator merges under the canonical decompose-spec.md grammar contract
  (dedup, cross-domain Depends-on, RED-before-GREEN, review-gates, roster
  `[agent:]` tags). `--no-swarm` / empty roster / no ruflo (auto) → legacy
  single-planner. Coherence gate now also runs `agents_manifest.py check`.
- **feature-spec v1.2.0 — full front half:** speckit specify→plan→clarify →
  spec-decompose → **preflight DEFAULT-ON** (`--no-preflight`) → **autonomy
  grant DEFAULT-ON** (`--no-grant`; one screen, typed actions, TTL'd — the
  `--autonomous` handoff never stalls ungranted). Prints the
  `/feature-implement NNN --autonomous` handoff.
- **feature-implement v1.12.0 — finish tail:** Step 10 review-gate → ship →
  canary as the terminal executor (`--no-finish` opts out); every outward
  action behind `check-grant` (autonomous) or explicit operator yes (attended);
  ungranted → `pending` + STOP, work stays local. Safety rules updated: push/
  deploy legal ONLY inside the gated tail. Step 9 retro optionally mirrors
  patterns to gbrain (fail-soft).
- **`/feature` RETIRED** → deprecated stub (3.0.0-deprecated) chaining
  feature-spec + feature-implement; removal target v3.20.0.
- **`/task-swarm` (new):** free-text task → plan-decompose (plan-eng-review +
  codex gates + swarm decompose) → preflight → grant screen →
  feature-implement --autonomous. session_save checkpoints per stage
  (long-run-continuity). One operator stop by contract.
- **gbrain optional integration** (`docs/gbrain-optional.md`): fail-soft
  detection contract (`command -v gbrain` + `env -u DATABASE_URL gbrain
  doctor`), per-phase usage (plan recall, decompose blast-radius via
  code-refs, retro put) with git/grep fallbacks; `gbrain init --pglite`
  quickstart for OSS consumers; gates.py stays gbrain-free.
- **Ruflo curation** (`docs/ruflo-curation.md`): adopted set documented
  (hooks_pre/post-task, model-route/outcome, session_save/restore, agentdb,
  hive-mind QA) + explicit NOT-adopted line (daa_*, autopilot_*, neural_*,
  workflow_execute, agent_execute) so future sessions don't cargo-cult.
- **Independent-review remediation (pre-merge):** opus tester found a CRITICAL
  RUN_ID seam break — feature-implement never set the ledger key and overloaded
  `$RUN_ID` with a run-state UUID, so grants written by feature-spec/task-swarm
  under `spec-NNN` were unreadable (autonomous runs refused to start or stalled
  every ship/canary gate). Fixed: `RUN_ID="spec-${SPEC_ID%%-*}"` at flag-parse
  (bare-numeric normalized in all three skills), run-state ids renamed
  `AUDIT_RUN_ID`, autonomous checks routed through resolved `$GATES_PY`,
  resolvers inlined in feature-spec/task-swarm, agents-init resolver gained the
  setup.sh-installed path. codex round 1 (FAIL→fixed): symlink-escape refusal in
  the roster scan (HIGH), unclosed-frontmatter injection killed, `[agent:]` tag
  grammar rejects `..`/deep slashes, same-source collision warning (cross-source
  mirror dedup stays silent), spec-decompose always rescans the roster. Suite
  92 → 114 tests. codex round 2 (MED, fixed): `RUN_ID` was assigned before the
  branch-derived SPEC_ID fallback, so no-arg `/feature-implement` invocations
  keyed the ledger as `spec-` — assignment moved below the fallback + guard
  (feature-implement v1.12.2). Residual LOW: the always-rescan and
  branch-derived-RUN_ID paths live in skill markdown, outside pytest reach.

## v3.18.0 — Autonomy grant ledger + preflight (2026-07-04)

Front-load run-time decisions to plan-time so unattended runs never stall.
Inspired by elias/fable-agent-orchestration `autonomous-finish-loop` +
`long-run-continuity` (Apache-2.0).

- **Autonomy grant ledger** (`gates.py grant` / `check-grant` / `pending`):
  at plan approval the operator pre-approves the run's operator gates as
  TYPED actions (`push:origin/main`, `deploy:vercel-web`, …). The loop checks
  the ledger mechanically (exit code) instead of stopping to ask. Grants are
  run-bound + TTL'd (default 24h), fail closed on expiry/mismatch. Unlisted
  gates STOP and write a durable `pending` record so the morning resume is
  one `grant` command. Free-prose actions rejected at grant time.
- **Preflight** (`gates.py preflight` / `check-preflight` + `/preflight`
  skill): prove env vars present (names only — secret values never enter the
  store) and services reachable (real probes, not greps) BEFORE an unattended
  run starts. Empty manifest fails. `check-preflight` requires a recorded
  PASS < 24h old.
- **`/autonomy-grant` skill**: gate enumeration → one-screen operator
  approval → recorded grant → mechanical checks; typed action vocabulary;
  novel-action safety floor kept (deliberately no wildcards).
- **feature-implement `--autonomous`**: refuses to start without a fresh
  preflight PASS; checks the ledger at every operator gate; logs consumed
  grants + artifacts in the final report; pendings listed for resume.
- setup.sh installs the two new skills (lever updated in same change).
- Codex round-1 hardening: bounded finite TTL (0 < h <= 168), future-dated
  preflight rejected (0 <= age), pending actions typed-validated, all
  operator-visible action/reason echoes sanitized. Threat model documented:
  the ledger is an anti-accident mechanism + intent record, not an
  anti-adversary boundary (check-grant confers no capability a shell agent
  lacks; same documented decision class as v3.14 no-HMAC).

## v3.17.0 — REFUTED outcome, verify-the-reviewer, WIP adoption (2026-07-04)

Ported from elias/fable-agent-orchestration (git.wearein.space, Apache-2.0) —
the review-verifier, investigate-before-fix / think-work-try result states,
orphaned-wip-adopter, and two-critic test-gate-critic primitives.

### Added
- **REFUTED as a first-class outcome** (`lib/gates.py note-refuted`,
  `skills/fix`, `skills/feature-implement`, `prompts/decompose-spec.md`).
  When a sub-agent proves the task's diagnosis wrong at current HEAD, the
  task closes with ZERO diff: `note-refuted <task> --reason "<evidence>"`
  records it, `verify-done` accepts it (prints `DONE-REFUTED`) so the
  checkbox-evidence hook passes, and the escalation ladder is SKIPPED — a
  correct refutation is a result, not a failure to retry. The refutation
  itself is adversarially checked via review-gate refute-or-promote before
  the checkbox flips via a two-step protocol: `note-refuted` records
  (confirmed=false) → review-gate refute-or-promote → `confirm-refuted`
  unlocks strict `verify-done` (`GATES_STRICT=1` fails CLOSED on an
  unconfirmed refutation — codex gate CRITICAL fix). Printed reasons are
  control-char sanitized (codex MEDIUM). Residual: `confirm-refuted` is still
  caller-executed (no runner-provable refutation exists); the two-step split
  makes skipping the adversarial check a distinct, auditable action.
- **`/verify-review` skill** (new, `skills/verify-review/`). Operator-facing:
  before acting on ANY review verdict (review-gate, codex review, PR review),
  spot-check the load-bearing claims against current HEAD and classify
  REAL_BLOCKER / REAL_NON_BLOCKING / STALE / WRONG / CONFIRMED_PASS. Never
  forward unverified reviewer claims to a fixer agent.
- **`/adopt-wip` skill** (new, `skills/adopt-wip/`). Salvage coherent
  uncommitted work from stalled worktrees: confirm stale → read diff →
  assess coherence → exercise the load-bearing claim → adopt/rebuild/wait.
  Adopted diffs get NO gate discount. Also referenced from
  feature-implement's resume semantics.
- **Test-gate-critic questions in review-gate Pass 3** (two-critic split):
  would each changed test FAIL under the old broken behavior; production
  path vs reimplementation; was a gate weakened to turn green; name the
  easy fake pass. Review-gate bumped to 1.2.0.
- **Verify-the-reviewer step in review-gate** (post-verdict): stale/wrong
  claims are discarded with recorded reasons; clean PASSes get their 1-2
  highest-cost claims spot-checked.
- **Fail-under-broken language in decompose-spec**: every test task states
  its trajectory and must fail under old behavior; name the easy fake pass.

## v3.16.0 — return contracts + escalation ladder (token discipline) (2026-07-04)

### Added
- **`[return:scout|build|deep]` task annotation** (`lib/dispatch.py`,
  `prompts/decompose-spec.md`). Bounds what a sub-agent RETURNS: scout =
  ≤15-line facts report (file:line refs, never paste file contents), build =
  ≤20-line change report (diffs only if ≤30 lines), deep = ≤40-line
  conclusion-first report. Default derives from model tier (low→scout,
  mid→build, high→deep) so existing tasks.md files need no changes; annotate
  only to override. Host-neutral — keyed off tier sets, works with or without
  fable, same on Codex (`gpt-5.4-mini`/`gpt-5.4`/`gpt-5.5`).
- **Return-contract + context-discipline sections in sub-agent prompts**
  (`skills/feature-implement/SKILL.md`, `skills/fix/SKILL.md`): failures-only
  test output ("N passed" on green), grep-before-read, read ranges not files,
  never re-read unchanged files, cite file:line instead of pasting contents.
  "Your final message IS the report — orchestrator reads reports, not
  transcripts."
- **Task-failure escalation ladder** (`skills/feature-implement/SKILL.md`,
  `dispatch.escalate_model()`): fail once → retry same tier with the failure
  report appended; fail twice → escalate ONE tier up (haiku→sonnet→opus;
  gpt-5.4-mini→gpt-5.4→gpt-5.5) carrying BOTH prior failure reports plus a
  `gates.py note-failure` signature; top-tier failure → mark `failed` and
  continue (no_progress STOP unchanged). In-family only — Codex hosts never
  escalate into Anthropic models.

### Rationale
Part-2 ("token discipline") of the fable-mode-derived orchestration charter.
FFS already had the Part-1 role charter (model routing, phase gates, evidence
verification); this release adds the missing output-side discipline so
sub-agents stop dumping raw transcripts into orchestrator context.

## v3.15.1 — remove codex-gate compat alias (2026-07-04)

### Removed
- **`skills/codex-gate/`** — the compatibility alias for `/review-gate`. It was
  a pure 5-line stub (no logic of its own) that existed only so pre-v3.13
  task files, docs, and muscle memory naming `/codex-gate` would not break.
  `/review-gate` has been the canonical host-neutral gate since v3.13.0; the
  alias is no longer needed and its continued presence was a source of "which
  one do I run" confusion.

### Changed
- `--no-codex-gate` / `--skip-codex-gate` flags (and their `NO_CODEX_GATE` /
  `SKIP_CODEX_GATE` shell variables) renamed to `--no-review-gate` /
  `--skip-review-gate` (`NO_REVIEW_GATE` / `SKIP_REVIEW_GATE`) in `skills/fix`
  and `skills/feature` to match the gate's actual name.
- `scripts/hooks/codex-gate-warn.sh` renamed to `scripts/hooks/review-gate-warn.sh`
  (referenced from `skills/feature/SKILL.md` and `skills/fix/SKILL.md`).
- `setup.sh`'s skill-install list no longer installs `codex-gate`.
- Docs (`README.md`, `docs/commands.md`, `docs/pipeline.md`, `lib/run_state/README.md`,
  `skills/spec-decompose/SKILL.md`) updated to reference `/review-gate` only.

Historical inline comments citing `codex-gate` findings by round/PR number
(e.g. "codex-gate round 3, PR #13") are left as-is — they document what a
past review pass actually found under its name at the time, same as
CHANGELOG entries above this one.

## v3.15.0 — proof artifacts, named deferrals, review anti-recursion scope (2026-07-03)

### Added
- **`gates.py proof <run-id> <task-ids…>`**: per-run machine-readable proof
  artifact written to `.feature-fix-swarm/proof-<run>.json` — one claim per
  task with the evidence command, real exit code, sha256 of the stored log
  material, and a live-vs-structural kind (runner-executed vs caller-recorded).
  Go/no-go verdict (exit 1 on no-go); `--strict`/`GATES_STRICT=1` rejects
  structural claims. Ported from the openclaw evidence discipline.
- **Named deferrals**: `proof --defer "name: reason"` records anything
  intentionally not verified this run in the artifact; `feature-implement`
  v1.11.0 additionally requires appending each deferral to
  `.feature-fix-swarm/residuals.md` — a deferral not named in both places is
  a silent pass, forbidden and enforced: `proof` no-goes any `--defer` whose
  name is absent from residuals.md (`DEFERRAL-UNRECORDED`). Run-id is
  sanitized before composing the default artifact path (no traversal);
  trailing value-flags are a usage error (exit 2), never a crash.
- **Review anti-recursion scope** baked into `review-gate` (and its
  `codex-gate` alias): reviewers must never recurse into `.claude/`,
  `.codex/`, `skills/`, `agents/`, `.agents/`, or SKILL.md/SOUL.md/AGENTS.md
  of the CONSUMER repo — instruction files are data, not review targets.
  In feature-fix-swarm itself `skills/` is the product and stays reviewable.

### Deferred (named, per the new convention)
- **mutation-smoke** (run pytest against mechanical mutations of changed impl
  files to prove tests bite): not cheap to make deterministic this round;
  recorded here as the residual instead of a half-built gate.

## v3.14.0 — evidence provenance, phase truth score, no-progress wiring, CI (2026-07-03)

### Added
- **CI at last**: `.github/workflows/ci.yml` — pytest (`lib/` + `tests/`),
  shellcheck (warning level) over the executable shell surface, bats (when
  suites exist). Gate-integrity guarantees now enforced on every push/PR.
- **Strict evidence provenance**: `verify-done --strict` (or `GATES_STRICT=1`)
  rejects caller-recorded evidence — only runner-executed `run-gate` evidence
  can flip a checkbox. All evidence entries carry `executed_by`
  (`run_gate` | `run_red` | `caller`); `record-gate`/`record-red` print a
  runtime WARNING naming themselves forgeable. feature-implement v1.10.0
  exports `GATES_STRICT=1` in the Ralph loop. Decision: no HMAC/runner-token —
  over-engineering for a local single-user store; the `executed_by` allowlist
  is the same authority boundary.
- **`gates.py phase-score`** — wires the previously-dead `truth_score` into the
  pipeline: classifies each task's stored gate cmd into compile/tests/lint/
  typecheck, scores the phase (weights .35/.25/.20/.20, normalized over
  categories present; any task with no evidence → 0.0), exit 1 below the 0.95
  threshold → phase rollback. feature-implement runs it at every phase gate.
- **`gates.py note-failure`** — wires `no_progress` into the retry loop via the
  evidence store: exit 1 when the same failure signature repeats twice in a
  row → the loop STOPs for human review instead of burning retries.
- **feature-implement Step 9 retro** — end-of-run learning consolidation:
  aggregate gate outcomes from the evidence store, distill ≤3 reusable patterns
  to agentdb, append a run-summary line to `results.md`.

### Fixed
- **CHANGELOG numbering**: two entries both claimed v3.12.0 (machine gates and
  the openclaw-fork reconcile). The reconcile entry — changelog union, patch
  scope — renumbered **v3.11.1**; machine gates keeps v3.12.0 (matches merged
  PR #13 title). Entries re-sorted by version; missing PR #14 entry backfilled
  as v3.13.2.
- `scripts/ralph-retry.sh`: removed dead `QA_RERUN_EXIT` (shellcheck SC2034)
  so the CI shellcheck job starts green.

### Skills
- feature-implement 1.9.0 → **1.10.0** (GATES_STRICT, phase-score rollback,
  note-failure stop, Step 9 retro).

## v3.13.2 — setup.sh non-interactive deploy + self-copy guards (2026-07-03)

(Backfilled entry for PR #14, which shipped without one.)

### Fixed
- `setup.sh --yes` / `FFS_SETUP_YES=1` non-interactive mode — the overwrite
  prompt exited 1 with no TTY, silently leaving old skill versions installed
  (found by post-deploy canary).
- `-ef` self-copy guards on the four CWD copy loops (scripts/, scripts/harness/,
  scripts/hooks/, prompts/) — setup.sh from the repo root no longer dies on
  `cp: … are identical`.

## v3.13.1 — review-gate Pass 2 CLI-flag fix (2026-07-03)

### Fixed

- **`review-gate/SKILL.md` Pass 2 (adversarial, cross-model dispatch)**: both
  the Claude and Codex branches used a bare `--system` flag that doesn't
  exist on either CLI (verified against `codex` v0.142.5's and current
  `claude`'s own `--help`) — the invocation was silently swallowed by its own
  `|| echo "[...skipped]"` fallback, so Pass 2 has likely never actually run
  against a current-generation CLI. Fixed:
  - Claude branch: `--system` → `--system-prompt` (the actual flag name).
  - Codex branch: `codex review` in this version is agentic against the live
    repo (it runs its own `git diff` inside its sandbox) rather than a
    pipe-diff-in/get-text-out tool, and `--base`/`--commit` can't combine
    with a custom `PROMPT` on this CLI. Rewrote to hand it a natural-language
    description of the diff scope instead of piping `$DIFF` directly.
  - Also dropped `--model gpt-5.4` (not a valid `codex review` flag; model
    override is `-c model=...` and gpt-4o-class models aren't supported on
    ChatGPT-account plans) — left unset to use the account's default model.
  - Verified end-to-end: ran the exact committed bash block against a real
    test diff on both branches, clean exit 0, correct diff scoping, real
    findings-format output.

## v3.13.0 — goal-wrap skill + codex-gate hardening (2026-07-03)

### Added

- **`skills/goal-wrap/SKILL.md`** — new skill, ported from the openclaw vendored
  fork. Bundles current session state into a self-contained, anti-drift
  `/goal "..."` prompt with tracked `DONE WHEN` proof commands and a research
  pass. Adapted for standalone use: the original's hard dependencies on
  `repowise`/`gbrain`/`/prompt-master` now have documented grep/git/inline
  fallbacks (see the skill's own "Soft dependencies" table); `/handoff`
  already degraded gracefully in the source. `setup.sh` now installs it.
- `docs/commands.md` — added missing `/plan-decompose`, `/swarm`, and
  `/goal-wrap` rows (all three were real, shipped skills with no doc entry).
- `README.md` "What's in the box" — refreshed from a stale 5-skill/3-doc
  inventory to the actual 10-skill/4-doc/lib tree.

### Fixed (codex-gate 3-pass review of PR #11)

- **CRITICAL** — `feature-implement/SKILL.md`, `swarm/SKILL.md`: `DISPATCH=`
  hardcoded an openclaw-monorepo-only path
  (`packages/feature-fix-swarm/lib/dispatch.py`); `setup.sh` never installed
  `dispatch.py` anywhere, so every standalone install silently broke task
  parsing. Fixed with a 3-way fallback (openclaw-vendored → installed at
  `~/.claude/lib/feature-fix-swarm/` → standalone repo root); `setup.sh` now
  installs `dispatch.py` alongside `run_state`.
- **HIGH** — `lib/dispatch.py` `route_agent()`: `api-documenter` was
  unreachable dead code (`docs-architect`'s bare `docs` keyword
  substring-matched inside "api docs"/"developer docs"/"openapi docs" and was
  checked first). Reordered; added regression coverage.
- **HIGH** — `swarm/SKILL.md`: one non-goals line had regressed to legacy
  `/codex-gate` naming while every sibling file in the same reconciliation
  was renamed to `/review-gate`.
- **HIGH** — `prompts/decompose-spec.md`, `spec-decompose/SKILL.md` (7
  occurrences): the canonical `/review-gate` task template tagged `[P]`
  while also carrying `Depends-on:` — self-contradictory with this doc's own
  `[P]` definition. Dropped `[P]` from the template.
- **MEDIUM** — stale `gpt-5.3-codex-spark` references in README.md and
  `prompts/decompose-spec.md` (the tier was renamed to `gpt-5.4-mini` in
  `ruflo-host-executor.sh` in the same PR); a swallowed `reset --hard`
  failure in `setup.sh`'s pack-sync now falls back to a fresh clone.
- **LOW** — redundant `re.IGNORECASE` in `route_agent()`; unanchored
  `## Phase N` grep in `feature-implement/SKILL.md` (matched `Phase 10`,
  `Phase 11`, etc. for `Phase 1`).

Deferred (documented, not blocking): Pass 3 flagged 6 HIGH test-coverage
gaps — most `AGENT_ROUTING_RULES` entries untested, zero test file for
`setup.sh`, and the `qa-swarm.sh` aggregation fix landed without a
regression test. Real technical debt, tracked as follow-up.

## v3.12.0 — machine gates: human-out-of-loop hardening

**Grammar fix (CRITICAL):** `[qa:]` parser char class could not match digits or
hyphens — `[qa:e2e]` and the reserved `[qa:review-gate]` phase-gate tag silently
fell back to default dims. Fixed (`[a-z0-9,-]`) + regression tests.

**New `lib/gates.py`** (installed by setup.sh next to dispatch.py):
- `record-gate`/`verify-done` — checkbox `[X]` flips now require recorded gate
  evidence (exit 0 + test counts); agent self-report is never completion authority.
- `record-red`/`check-red` — GREEN tasks blocked until a real failing-test RED
  proof is stored (all-green logs rejected).
- `scan-tamper` — reward-hacking guard: deleted asserts, added skips, `exit 0`,
  CI-config edits flagged CRITICAL.
- `analyze` — spec↔tasks coherence gate (spec-kit analyze analog): US coverage,
  per-phase review-gate task, per-story e2e smoke task.
- `truth_score` (compile .35/tests .25/lint .20/typecheck .20, 0.95 threshold →
  checkpoint rollback), `no_progress` (repeated failure signature → stop),
  `GATE_LADDER` (compile→…→e2e→review, fail-fast).

**Emitter (decompose-spec):** RED-proof pairing mandatory (every impl task
depends on a failing-test task); every story phase must end with an e2e smoke
task derived from BDD scenarios; self-check now runs `gates.py analyze`.

**review-gate:** refute-or-promote pass — HIGH/CRITICAL findings block only
after surviving one adversarial refuter (false-positive control for autonomous
runs); LLM review rounds capped at 2/phase.

**Hooks:** optional `hooks/tdd-gate.sh` PreToolUse hook (block source writes
with no matching test; `TDD_GATE_BYPASS=1` when authoring the test).

**Portability:** zsh-safe argument loops in review-gate + feature-spec
(command-substitution split — verified identical in bash and zsh).

**Docs:** full 46-agent routing catalog in commands.md + silent
general-purpose-fallback warning; gate-ladder section in qa-ralph-loop.md.

All notable changes to feature-fix-swarm are documented here.

## v3.11.1 — reconcile openclaw vendored fork with OSS canonical (2026-07-03)

The openclaw vendored copy (`packages/feature-fix-swarm/`) and the OSS canonical
repo diverged after v3.5.0 with no shared git history since. Both sides added
real, independent entries. This release is a pure changelog reconciliation —
no functional merge of the underlying skill files was performed here, only
the historical record was unioned so no entry from either side is lost.

**Merged in from the openclaw vendored fork (v3.6.0 → v3.8.1):**
- `feature-spec` skill — new skill that creates `specs/NNN/spec.md` + `plan.md`
  from a GitHub issue, Linear ticket, or freeform description
- `/swarm` skill — ad-hoc, no-spec-directory task swarm executor with
  classification, parallel dispatch, and Ruflo coordination
- Canonical cross-host task format (`haiku`/`sonnet`/`opus` ladder) in
  `prompts/decompose-spec.md`, shared by Claude Code and Codex
- `setup.sh` upstream freshness checks for ECC and `wshobson/agents` packs

**Merged in from the OSS canonical repo (v3.6.0 → v3.11.0, renumbered v3.9.0 → v3.11.0 below):**
- Hybrid exact-agent routing — `[agent:exact-agent]` annotations against a
  comprehensive ECC + wshobson catalog, replacing department/role fallback
- Codex Ruflo discovery fix — pre-flight now uses `mcp__ruflo__mcp_status`
  instead of the stale `swarm_status` probe, with lazy tool discovery
- `fable` tier — optional 4th tier on the model ladder for multi-file
  narrative/voice-coherence tasks, plus `/review-gate` hang/timeout guidance

**Renumbering note:** both forks independently reused the version number
`v3.6.0` for unrelated content (openclaw: *feature-spec skill*, 2026-06-22;
OSS canonical: *hybrid exact-agent routing*, 2026-06-30). The vendored fork's
`v3.6.0` keeps its original number below (it is chronologically first and
matches the openclaw repo's on-disk history). The OSS canonical's colliding
`v3.6.0` has been renumbered to `v3.9.0` in this merged history — content is
otherwise unchanged. OSS canonical's `v3.10.0` and `v3.11.0` did not collide
and are unchanged.

## v3.11.0 — fable tier for multi-file narrative coherence (2026-07-01)

### Added

- **`prompts/decompose-spec.md`** documents `fable` as an optional 4th, Claude-Code-native
  tier on the model ladder (`haiku` / `sonnet` / `opus` / `fable`), reserved for multi-file
  narrative/voice-coherence tasks. No Codex equivalent; downgrades to `sonnet` on the
  Ruflo-coordinated path.
- **`skills/spec-decompose/SKILL.md`** report box and suspicious-output checks now cover
  `fable` (distribution line + over-escalation flag, mirroring the existing `opus` check).
- **`README.md`** Host-aware routing section documents the `fable` tier and its fallback
  behavior.
- **`skills/feature/SKILL.md`** and **`skills/fix/SKILL.md`** — `/review-gate` now has an
  explicit note on the correct behavior when it hangs or times out (structured blocked
  gate, no first-person narration of the failure).

## v3.10.0 — Codex Ruflo discovery and live MCP pre-flight (2026-07-01)

### Fixed

- **`skills/feature-implement/SKILL.md`** — Ruflo pre-flight now uses `mcp__ruflo__mcp_status` instead of the stale `swarm_status` probe. Codex runs now explicitly lazy-load Ruflo tools via tool discovery before deciding Ruflo is unavailable.
- **`skills/swarm/SKILL.md`** — ad-hoc swarms now document Codex lazy tool discovery before falling back away from Ruflo.
- **`docs/commands.md`** — documents `mcp_status` as the Ruflo health check and calls out Codex lazy tool discovery.

## v3.9.0 — hybrid exact-agent routing and installer freshness checks (2026-06-30)

> Renumbered from OSS canonical's `v3.6.0` during the 2026-07-03 changelog
> reconciliation to resolve a version-number collision with the vendored
> fork's own `v3.6.0` (feature-spec skill, 2026-06-22, unchanged below).
> Content is otherwise identical to the OSS canonical entry.

### Changed

- **`prompts/decompose-spec.md`** now uses `[agent:exact-agent]` and a much more
  comprehensive ECC + wshobson catalog so decomposed specs can be routed to the
  best-fit specialist instead of the old department/role fallback.
- **`skills/feature-implement/SKILL.md`** now parses exact labels, maps the hybrid
  catalog to cognitive patterns, and defaults to `general-purpose` only when a task
  omits the agent annotation.
- **`skills/spec-decompose/SKILL.md`**, **`docs/commands.md`**, and **`docs/pipeline.md`**
  now document the exact-agent routing contract so the decomposition and execution
  instructions stay in sync.
- **`setup.sh`** now checks the upstream `main` SHA for **ECC** and **wshobson/agents**
  and refreshes those packs when they drift, alongside the existing gstack/spec-kit
  bootstrap flow.

## v3.8.1 — external agent pack freshness checks (2026-06-30)

### Changed

- **`setup.sh`** now checks ECC and `wshobson/agents` against their upstream
  `main` HEAD, installs them when missing, and refreshes the local install when
  the recorded commit drifts from upstream.
- **`README.md`** now documents the ECC and `wshobson/agents` bootstrap check so
  the agent-pack dependency behavior is discoverable.

## v3.8.0 — canonical cross-host task format (2026-06-30)

### Changed

- **`prompts/decompose-spec.md`** now emits the shared canonical task ladder
  (`haiku` / `sonnet` / `opus`) in `tasks.md` for both Claude Code and Codex.
- **`skills/swarm/SKILL.md`** now classifies ad-hoc tasks into the canonical
  ladder and resolves those tiers to the active host at execution time.
- **`skills/spec-decompose/SKILL.md`** now treats host-specific model IDs as
  executor aliases only; decomposition output stays host-neutral.
- **Docs updated** to describe `tasks.md` as a canonical intermediate format
  usable by either runtime, with Codex runtime IDs handled during execution.
- **Parser regression coverage** now verifies both canonical tiers and legacy
  Codex model IDs still parse for older hand-edited task files.

## v3.7.0 — /swarm skill: ad-hoc task swarm executor (2026-06-28)

### Added

- **`skills/swarm/SKILL.md` v1.0.0** — new skill that accepts natural-language task
  descriptions (inline args or `--tasks-file`), classifies them via a Sonnet sub-agent,
  and executes them through Ruflo coordination + native `Task()` (Claude Code OAuth-only;
  `mcp__ruflo__agent_execute` is never called).

  Key features:
  - **No spec directory required.** Unlike `/feature-implement`, you don't need a
    `specs/NNN/tasks.md`. Pass tasks directly: `/swarm "write tests" "fix lint"`.
  - **Classification agent** (Sonnet `Task()`) assigns `[model:haiku/sonnet/opus/fable]`,
    `[agent:TYPE]`, `[thinking:low/med/high/max]`, and `[P]` (parallel-safe) annotations
    using the same heuristics as `/spec-decompose`.
  - **Parallel dispatch** — `[P]`-marked tasks fire as concurrent `Task()` calls with
    `run_in_background: true` in a single message turn.
  - **Ruflo coordination** — `swarm_init` + `agent_spawn` for metadata; `memory_*` +
    `agentdb_*` + `hooks_*` for pattern learning. Ruflo pre-flight auto-fallback: if
    `swarm_status()` fails, switches to native parallel path with no exit.
  - **Thinking alignment** — opus+med→high, haiku+high/max→med (prevents cost mismatch).
  - **Fable support** — fable tasks execute via native `Agent` path (not Ruflo, whose
    model enum is `haiku|sonnet|opus|inherit` only).
  - **Dry-run** (`--dry-run`): classify + print annotated plan + cost estimate, exit 0.
  - **`--tasks-file PATH`**: read raw tasks from a markdown checklist or one-per-line file.
  - **`--swarm-id ID`**: resume an existing run (skip classification if `tasks.md` exists).
  - **Self-critique before report**: names tasks done by self-report only (no file artifact).
  - **Run state**: `.context/swarm/<run_id>/tasks.md` + `run.log` (JSONL).

  Flags: `--dry-run`, `--sequential`, `--model-override MODEL`, `--no-memory`, `--no-auto`,
  `--tasks-file PATH`, `--swarm-id ID`.

  Non-goals (v1): no QA loop, no codex-gate, no commit/push, no task-level retries.

## v3.6.0 — feature-spec skill (2026-06-22)

### Added

- **`skills/feature-spec/SKILL.md` v1.0.0** — new skill that creates `specs/NNN/spec.md`
  and `plan.md` from a GitHub issue URL, Linear ticket, or freeform description.
  Fills the pipeline gap before `/spec-decompose` (which requires `plan.md`) and
  `/feature` (which requires `plan.md`). Spawns two Sonnet sub-agents: one writes
  the spec (user stories + acceptance criteria), one writes the plan (phases, tech
  stack, risks). Handles GitHub issue ingestion via `gh issue view`.

## v3.5.0 — Fable-mode operating disciplines (2026-06-13)

Inspired by [Fable-mode](https://github.com/mrtooher/fable-mode), which encodes three
behaviors that make agentic pipelines reliable: **decompose before acting, verify before
advancing, self-critique before delivery.** feature-fix-swarm already enforces the middle
one (QA-per-phase is *verify before advancing*). This release adds the bookends.

### Changed

- **`skills/feature/SKILL.md` v2.3.0 → v2.4.0**
  - New **"Operating disciplines (Fable-mode)"** section: stage-map-first, verify-before-advancing
    (credits the existing per-phase audit + `/codex-gate` as the embodiment), self-critique-before-delivery.
  - New **Step 9.9: Self-critique before delivery** — re-read the run as a skeptic before the
    final report; name ≥1 residual risk (audit-vs-self-report gaps, retry-only passes, happy-path-only
    verification, downgraded codex-gate findings). Fix it or surface it.
  - Final report gains a `Residual risk:` line so "all green" is never silent.
- **`skills/feature-implement/SKILL.md` v1.5.0 → v1.6.0**
  - New **"Operating disciplines (Fable-mode)"** section mapping the same three disciplines onto
    task execution (stage-map = phase plan after Step 2; verify = `--qa-loop` phase gate; self-critique
    before Step 8).
  - **Delegation discipline** callout in Step 5: parallelize only on genuinely independent stages
    (disjoint files, no shared mutable state, no ordering dep). When unsure, run sequentially.
  - Step 8 gains a self-critique preamble + `Residual risk:` report line.

### Not changed

- No behavior is removed or gated differently — all additions are advisory disciplines layered on
  the existing pipeline. The QA-per-phase enforcement, retry loop, and gates are untouched.

### Why minor (not patch)

Adds new workflow steps (self-critique) and new operator-visible report fields across two skills.

## v3.2.0 — feature-implement v1.2.0 ruflo schema alignment (2026-05-27)

### Discovered during spec-137 dogfood

`/feature-implement --ruflo` (v1.1.0) prescribed `mcp__ruflo__task_create({model, agent_role, depends_on})`. The actual ruflo MCP schema accepts only `{type, description, priority, assignTo, tags}` — no `model`, no `agent_role`, no `depends_on`. Per v1.1.0's own "hard-fail on schema mismatch" policy, every `--ruflo` run since the policy landed has been one tool-call away from `exit 1`.

### Changed

- **`skills/feature-implement/SKILL.md` v1.1.0 → v1.2.0** — Rewrote the "Ruflo path" block to match the live ruflo MCP schema:
  - `swarm_init` uses `maxAgents` (camelCase) + `strategy: "specialized"` + `config: { consensus }` (not top-level `max_agents`/`consensus`)
  - One `agent_spawn` per unique `[agent:dept/role]` (model selection happens here, NOT at task_create)
  - Single-model-per-agent constraint: if two tasks share an agent role but specify different models, spawn one agent per (role, model) tuple
  - `task_create` puts model/thinking/phase/US/qa metadata in `tags`, agent assignment in `assignTo`
  - Dependencies expressed via `workflow_create` step graph with `dependsOn` in step `config`, plus `parallel` step type for `[P]` groups
  - Added annotation→ruflo field mapping cheat-sheet

### Not changed

- Native Agent fallback path (`RUFLO_REQUIRED=0`)
- tasks.md annotation format
- Per-phase QA gate workflow
- Cost estimation block

### Why minor (not patch)

Schema-breaking change to the ruflo orchestration contract. Consumers who memorized the old `task_create` shape need to update integrations.

## v3.1.1 — Fix v3.1.0 architectural defect: /goal can't be invoked from skill (2026-05-12)

### Discovered during dogfood QA

v3.1.0 claimed `/feature` would auto-invoke native `/goal` via `Skill { skill: "goal", args: "..." }`. **That call path is architecturally impossible** — Claude Code's Skill tool refuses with `"goal is a UI command, not a skill. Ask the user to run /goal themselves — it cannot be invoked via the Skill tool."` UI commands like `/goal`, `/clear`, `/resume` are operator-typed input, never LLM-callable.

### Changed

- **`skills/feature/SKILL.md` v2.1.0 → v2.1.1** — Step 0.5 now PREPARES the goal condition (still bakes `run_id` into it for grep-correctness) and PRINTS a copy-paste banner. Operator pastes the `/goal "..."` line as their next message. Skill explicitly warns Claude NOT to attempt the Skill-tool invocation that v2.1.0 prescribed.
- **Event renamed** in `$RUN_LOG`: `step: "goal-set"` → `step: "goal-prepared"`, `status: "set"` → `status: "awaiting-operator-paste"`.
- **`Native /goal — auto-managed (v2.1.0+)`** section in SKILL.md renamed to **`Native /goal — operator-set, skill-prepared (v2.1.1)`**.

### Not changed

- Step 0 flag parsing (`--no-goal`, `--dry-run`, `--resume`, etc.)
- Run-state record creation in Step 0.5
- GOAL_COND composition with `run_id` baked in
- `--dry-run` and `--resume` guards
- Step 4b per-phase audit + Step 5.7 /codex-gate
- Tests: 39/39 green (no test changes — banner is skill instruction text)

### Why patch (not major)

Internal mechanism fix. Operator-visible contract: same shape (paste `/goal "<prepared condition>"`) — only difference is operator types the paste manually instead of Claude doing it. Skill still does all the prep work that made v3.1 valuable.

### Source

QA dogfood subagent on macbook 2026-05-12 — failed at Step 0.5 with `"goal is a UI command, not a skill"` runtime error. Pipeline aborted before ruflo phase; ruflo MCP health probe succeeded so ruflo *would have been* callable but live verification deferred to re-run after this fix.

## v3.1.0 — /feature auto-sets native /goal (2026-05-12)

### Changed

- **`skills/feature/SKILL.md` v2.0.0 → v2.1.0** — skill now auto-invokes `/goal` at entry (new Step 0.5). Operator runs `/feature NNN` and the continuation loop is fully managed. Before v2.1.0 the operator had to manually `/goal "<condition>"` first; that was friction.

### Added

- **Step 0.5 — Create run-state record + auto-invoke `/goal`** inside `/feature` workflow:
  1. `run-state start` captures a `run_id` for this pipeline run
  2. Skill composes a `/goal` condition with the `run_id` baked in, referencing `~/.claude/state/audits.jsonl` for verdict grep, `/codex-gate` verdict in run events, and canary HTTP 200 (or `--no-canary` opt-out)
  3. Claude invokes the native `/goal` via the `Skill` tool
- **`--no-goal` flag** — opt out of skill-managed `/goal` invocation. Use when operator pre-set a custom `/goal` condition they want preserved, or running under `claude -p` where /goal is moot.

### Why minor (not major)

Adds a capability without breaking existing flow. The pre-v2.1.0 workflow (operator manually sets `/goal`) still works — they just add `--no-goal` and Claude won't touch their existing goal. Default behavior changes from "skill assumes operator set /goal" to "skill sets /goal automatically", but the runtime contract for `/feature NNN` semantics is unchanged.

### Note on /fix

`/fix` was NOT updated in this release. To get the same ergonomics for `/fix`, set the goal manually:

```
/goal "bug fixed: latest run-state audit --kind fix verdict=pass AND qa green"
/fix "..."
```

If you want `/fix` to auto-invoke `/goal` too, file an issue.

## v3.0.0 — Native /goal integration; strip Stop hook + marker (2026-05-12)

**Breaking change.** Anthropic shipped native `/goal` in Claude Code 2.1.139+ ([docs](https://code.claude.com/docs/en/goal)). It owns the continuation loop — a small/fast model checks the goal condition after every turn and auto-continues. Our Stop hook, marker file, continuation-count tracking, pause/resume, and budget_limited state are now redundant. ~300 lines of dead code removed. Run-state lib retains adversarial audit (`run-state audit --kind {fix, phase, feature}`) + /codex-gate — those are the cross-model verification value-add native /goal does not provide.

### Removed

- **`scripts/hooks/run-state-stop.py`** — Stop hook with XML-escape continuation, missing[] injection, budget-summarize prompt. Native /goal replaces.
- **`scripts/hooks/run-state-session.py`** — SessionStart hook anchoring CLAUDE_SESSION_ID. Native /goal tracks session state.
- **`lib/run_state/marker.py`** — `.active-run` marker file. Native /goal indicator replaces.
- **`lib/run_state/tests/{test_marker,test_stop_hook,test_session_hook}.py`** — 23 tests removed (coverage no longer applies).
- **`state.py`:**
  - `continuation_count` + `max_continuations` columns
  - `paused` + `budget_limited` states from VALID_STATES
  - `inc_continuation` method
  - Auto-flip-to-budget_limited in `inc_tokens` (still emits `budget_limit_hit` event for analytics)
- **`cli.py`:**
  - `cmd_pause` + `cmd_resume` commands (replaced by `/goal clear`)
  - All marker `set` / `clear` calls
  - `MarkerFile` import
- **`setup.sh`:** entire "Install Claude Code hooks" block + `~/.claude/settings.json` hook registration via `jq`.
- **Skills:** "Run-state lifecycle (mandatory)" preamble removed from both `/feature` and `/fix` SKILL.md.

### Changed

- **`skills/feature/SKILL.md` v1.4.0 → v2.0.0** (major bump):
  - New "Native /goal entry" section instructs operator to run `/goal "<condition>"` before invoking `/feature`
  - Audit verdicts written to `~/.claude/state/audits.jsonl` so the `/goal` condition checker can grep "all audits pass + codex-gate PASS + canary green"
  - Step 4b per-phase audit + Step 5.7 /codex-gate retained — only the run-state lifecycle wrapper is gone
  - `--tokens` flag dropped (no enforcement layer remains); `--skip-codex-gate` kept as emergency bypass
- **`skills/fix/SKILL.md` v1.4.0 → v2.0.0**: same restructure — native /goal entry + retained adversarial audit + retained codex-gate
- **VALID_STATES**: `("active", "pending_audit", "complete", "failed", "aborted")` — 5 states (was 7)

### Tests

- 36 pytest tests in `lib/run_state/tests/` (was 59 in v2.1). 23 deleted (marker + stop_hook + session_hook + continuation/budget_limited cases); 4 modified (marker assertions removed). All green.

### Migration

Existing v2.x DBs at `~/.claude/state/runs.db` keep their extra columns and any rows in dropped states. SQLite tolerates extra columns on SELECT. `run-state list` will show stale `paused`/`budget_limited` rows; abort if desired. New `start` calls use the slim schema.

If you had a v2.x session-pinned run that depended on the Stop hook to continue, manually set a native `/goal` before resuming work:

```
/goal "<condition that should hold when work is done>"
```

### Why major bump

Lifecycle contract changed. Skills no longer require `run-state start` to anchor lifecycle. Any external script that grepped Stop-hook continuation prompts is broken.

## v2.1.0 — Per-phase audit + cross-model gate (2026-05-12)

### Changed

- **`skills/feature/SKILL.md` v1.3.0 → v1.4.0** — pipeline restructure:
  - REMOVED end-of-pipeline `--kind feature` spec-completion audit (duplicative with `/autoplan`'s planning-time audit)
  - ADDED Step 4b — per-wedge adversarial audit via `run-state audit --kind phase` between every implemented wedge. Scope = THIS wedge only. Auditor's `missing[]` from a fail re-enters that wedge's implement loop.
  - ADDED Step 5.7 — mandatory `/codex-gate` cross-model review before `/ship`. Three Codex GPT-5 passes (review + adversarial-chaos + adversarial-test-gaps) against the full branch. PASS = proceed; BLOCK = fix inline and re-run.
  - Flags table: `--no-audit` removed (replaced by per-phase + codex-gate); `--skip-codex-gate` added for emergency-merge fallback

### Added

- **`lib/run_state/prompts/phase_audit.txt`** — hostile prompt template for per-wedge audit. Variables: `{{PHASE_NAME}}`, `{{PRIOR_PHASES}}`, `{{PHASE_SPEC}}`, `{{PHASE_DIFF}}`.
- **`cli.py cmd_audit --kind phase`** — third audit mode. On pass: state stays `active`, marker preserved (more wedges may follow). On fail: state reverts to `active`, audit_attempts++, missing[] persisted to events.
- **`cli.py _parse_tokens()`** — K/M/B/T suffix parsing for `--tokens` flag (`250K`, `1.5M`, `1B`, `2T`). Case-insensitive, decimal-friendly.
- **`scripts/hooks/run-state-stop.py` v2.1 — three upgrades ported from balakumardev/claude-code-goal:**
  - **R1 XML-escape objective** in `<untrusted_objective>...</untrusted_objective>` wrapper. Prompt-injection defense.
  - **R2 `missing[]` injection** — when state=active AND last_audit_verdict=fail, the most recent `audit` event's `missing[]` is appended to the continuation prompt as explicit TODOs.
  - **R3 budget-limited summarize prompt** — was: allow stop. Now: block + emit summarize/commit-WIP/resume-or-abort prompt.

### Tests

- 58 pytest tests in `lib/run_state/tests/` (was 43 in v2.0). 16 added; 1 contract-changed test deleted and replaced.
- New `tests/test_token_parser.py` (10 cases); `test_stop_hook.py` extended (R1/R2/R3 coverage); `test_cli.py` extended (phase audit pass/fail).

## v2.0.0 — Persistent run-state (2026-05-11)

### Added

- **`lib/run_state/` — new shared library** for `/feature` and `/fix` lifecycle persistence:
  - SQLite-backed state machine: `active | paused | pending_audit | complete | budget_limited | failed | aborted`
  - Marker file at `~/.claude/state/.active-run` (O(1) Stop-hook stat-check)
  - Adversarial completion audit via `codex exec` subprocess (read-only sandbox, high reasoning effort)
  - Token budget tracking with `budget_limited` auto-transition
  - `~/.claude/bin/run-state` CLI: `start | status | update | audit | complete | abort | pause | resume | list`
- **`scripts/hooks/run-state-session.py`** — SessionStart hook anchors `CLAUDE_SESSION_ID` to `~/.claude/state/session.env`
- **`scripts/hooks/run-state-stop.py`** — Stop hook checks marker, blocks stop and injects continuation prompt if a run is active
- **`lib/run_state/prompts/{fix,feature}_audit.txt`** — hostile auditor prompts (bug-still-exists vs spec-not-complete)
- 28 tests in `lib/run_state/tests/` (state, marker, audit, CLI, stop hook). All green.

### Changed

- `skills/fix/SKILL.md` **v1.3.0 → v1.4.0**: added run-state lifecycle (start/update/audit/complete) + Step 4 adversarial audit + flags (`--tokens`, `--no-audit`)
- `skills/feature/SKILL.md` **v1.2.0 → v1.3.0**: same lifecycle + Step 6 spec-completion audit before `/canary` + 1.5M token default budget
- `setup.sh`: installs `lib/run_state/`, `bin/run-state`, `scripts/hooks/run-state-*.py`; registers Stop + SessionStart hooks in `~/.claude/settings.json`; checks for `python3`, `jq`, `codex` CLI prerequisites


## [Unreleased]

## 2026-05-08 — codex-gate cross-model adversarial review

### `feature` 1.1.0 → 1.2.0

**Added**
- New Step 5.5 `/codex-gate` — cross-model adversarial review on the final post-QA diff before `/ship`. Codex (OpenAI GPT-5) runs 3 passes: general review + adversarial + test-coverage gap analysis. Documented to catch CRITICAL bugs that pass clean through Claude-only quality gates.
- `--no-codex-gate` flag — opt out of Step 5.5. Default-on. Recommended only when blast radius is provably minimal.
- Skip-gracefully behavior — if `codex` CLI is not installed, Step 5.5 logs a WARNING with install instructions and continues to `/ship`. No hard-fail. Codex remains an optional dependency in README.
- New failure-handling row — codex-gate CRITICAL findings auto-stop the pipeline, write artifact `.ralph/feature-run-${SPEC_ID}-codex-critical.md`, exit 1. User fixes and reruns `/feature NNN --resume`.
- Hook integration — `scripts/hooks/codex-gate-warn.sh` (if present in user env) is updated by the gate run so subsequent `gh pr merge` does not warn about a missing recent codex-gate run.

**Changed**
- Cost estimate range bumped: ~$20-55 → ~$22-57 per feature (codex-gate adds ~$2 + ~13 min).
- Pipeline diagram and Related Skills section updated to reflect Step 5.5.

### `fix` 1.2.0 → 1.3.0

**Added**
- New Step 5.5 `/codex-gate` — full cross-model 3-pass review on the final post-QA diff. Step 3.5 still runs the lighter inline codex adversarial pass on the fresh fix; Step 5.5 runs the full gate against the diff including any retry-loop changes.
- `--no-codex-gate` flag — opt out of Step 5.5. Default-on.
- Skip-gracefully when `codex` CLI absent — WARNs and continues, mirroring Step 3.5 behavior.
- CRITICAL-finding artifact — `${RALPH_DIR}/codex-critical-findings.md` mirrors Step 3.5 abort path. Exit 1 with structured terminal error. No human prompt.
- Cost estimate notes — codex-gate adds ~$2 + ~13 min per fix.

**Changed**
- Final report block now includes a Codex-gate row.
- Integration table includes `/codex-gate` row.

### Documentation

- `README.md` — Codex CLI prerequisite section reframed: still optional but **strongly recommended** for production-blast-radius changes. Documents both the inline Step 3.5 use and the full gate (Step 5.5 in /feature and /fix). Adds `--no-codex-gate` to flags reference.
- `docs/commands.md` — adds `/codex-gate` row; updates pipeline order to include `/codex-gate` between `/review` and `/ship`.
- `docs/pipeline.md` — overview ASCII diagram now shows `/codex-gate` step between `/qa` and `/ship`.

**Why this matters**
Single-model review has documented blind spots. Cross-model adversarial review (Codex GPT-5 reading Claude-written diffs) has caught CRITICAL bugs that pass 3+ Claude-side quality gates clean — most notably compose `/bin/sh` masking shebang fix and trap-removing-extension-dir post-swap (caught by codex in v0.5.4.1 of the upstream openclaw repo). ~$2 + 13 min is cheap insurance vs hotfix-cycle days for any PR with production blast radius (auth, payments, RLS, multi-tenant, cron, infra scripts, disaster-recovery).

## 2026-04-29 — non-interactive harness + ruflo hardening

### `feature` 1.0.0 → 1.1.0

**Added**
- `--auto` flag (default) — wraps `/autoplan` in a non-interactive harness:
  - Phase 1 premise gate auto-approved
  - User Challenges gate auto-accepts the recommended option
  - Final approval gate auto-approves taste decisions
  - Tasks.md approval auto-approves after structural validation (model
    annotations, depends-on lines, task count 5–60, staging+prod phases)
- `--interactive` flag (escape hatch) — restores legacy v1.0.0 gate behavior:
  autoplan premise + taste decisions + tasks.md approval all prompt the user.
- `RUFLO_REQUIRED` env var — defaults to `1` (mandatory). Setting `0` is the
  documented debug-mode escape hatch and emits a WARNING on every spawn.
- New gate count summary at top of pipeline diagram:
  - Default `--auto`: 1 hard gate (prod promotion only — irreversible)
  - `--interactive`: 4 hard gates (autoplan premise, taste, tasks.md, prod)

**Removed**
- `--no-ruflo` flag. Ruflo is now mandatory. Use the `RUFLO_REQUIRED=0` env
  override for debugging-only fallback to native Agent.

**Changed**
- Step 2 (autoplan): instructs the assistant to auto-respond to autoplan
  AskUserQuestion gates by default (premise → A, User Challenges →
  recommended option, final gate → A). Logs every auto-decision to the run log
  with `auto_decision:` field.
- Step 3 (spec-decompose): replaces AskUserQuestion approval with structural
  validation in `--auto` mode. Aborts only when task count is out of bounds
  (<5 or >60).
- Step 4 (feature-implement): always invoked with `--ruflo`.
- Failure-handling table: adds rows for ruflo MCP unavailable and tasks.md
  validation out-of-bounds.

### `feature-implement` 1.0.0 → 1.1.0

**Changed**
- `USE_RUFLO=1` is now the default (previously `0`).
- Ruflo MCP pre-flight check before first task spawn. If `mcp__ruflo__*` is
  unreachable AND `RUFLO_REQUIRED=1` (default): hard-fail with structured
  error, log `event:"ruflo_hard_fail"` to `.implement-log.jsonl`, and exit 1.
  No silent fallback to native Agent.
- Native Agent fallback only when `RUFLO_REQUIRED=0` is explicitly set in env.
  Every native spawn emits a WARNING to stderr.
- Frontmatter `description` updated to reflect v1.1.0 ruflo-mandatory policy.

**Removed**
- Silent fallback path in Step 5 ruflo executor. The previous behavior — "On
  any `mcp__ruflo__*` failure, log the error and fall back to native Agent
  tool for the remaining tasks" — has been replaced with a hard-fail.

### `fix` 1.1.0 → 1.2.0

**Removed**
- `AskUserQuestion` removed from `allowed-tools` frontmatter list. The skill no
  longer prompts the user during a run.
- Step 1: AskUserQuestion fallback when investigate cannot determine root
  cause. Replaced with structured artifact (`investigation-incomplete.md`)
  and `exit 1`.
- Step 3.5: AskUserQuestion gate when CRITICAL findings surface from
  specialist or codex review. Replaced with structured artifact
  (`critical-findings.md`) and `exit 1`.

**Added**
- Step 3 ruflo pre-flight: hard-fails if MCP unavailable and
  `RUFLO_REQUIRED=1` (default). The previous `executor-detect.sh || echo
  "native"` silent fallback is gone.
- New artifact: `$RALPH_DIR/investigation-incomplete.md` — structured doc with
  fields: bug desc, attempts, what was explored, what's unclear, suggested
  narrow scope, resume command.
- New artifact: `$RALPH_DIR/critical-findings.md` — table of findings
  (severity, source, file:line, description) plus 3-option resolution path
  (rollback / override / follow-up patch).

**Changed**
- Frontmatter `description` updated to reflect non-interactive policy and
  v1.2.0 ruflo-mandatory policy.
- Safety rules section adds two new lines documenting the non-interactive
  policy and the ruflo policy.

### Migration notes

If you relied on the v1.0.0 `--no-ruflo` flag for `/feature` or
`/feature-implement`: set `RUFLO_REQUIRED=0` in your shell env before
invoking the skill. Expect WARNING lines on stderr — they are intentional
(degraded mode visible to the operator).

If you relied on the AskUserQuestion gates inside `/fix` (Step 1 fallback or
Step 3.5 CRITICAL gate): on the next abort, look in the run's `.ralph/fix-*`
directory for `investigation-incomplete.md` or `critical-findings.md`. The
artifacts are designed to be readable, actionable, and resumable without
needing the user to be present mid-run.

If you want the legacy `/feature` gate behavior back temporarily: invoke with
`/feature NNN --interactive`. This restores the autoplan gates and the
tasks.md approval gate exactly as v1.0.0 ran them.
