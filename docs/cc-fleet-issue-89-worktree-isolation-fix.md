# Fix proposal — Worktree isolation leak (`ethanhq/cc-fleet#89`)

> **Status:** solution proposal for review.
> **Targets:** `ethanhq/cc-fleet` issue **#89** (bug, severity: medium), coordinating with the open **PR #94**.
> **Why this lives here:** the fix must land in `ethanhq/cc-fleet`, which is out of scope for the session that produced this document. This file is a reviewable, copy-ready patch plan so a maintainer (or PR #94) can adopt it directly. Code blocks are illustrative sketches keyed to the reported behaviour, not a diff generated against the real tree — adjust identifiers to match the actual source.

## 1. Summary

In `isolation: 'worktree'` mode the engine runs `git worktree add --detach` **against the repository in the user's current working directory**, writing bookkeeping into the user's `.git/worktrees/<uuid>/`. The only teardown is a *deferred cleanup closure*, which:

- **never runs on `SIGKILL`** (a deferred/`process.on('exit')`-style closure cannot execute async work, and a hard kill skips it entirely), and
- **is starved on the normal stop path**, because stop allows only a **200 ms** `SIGTERM → SIGKILL` window while the running `claude` child gets a **5 s** grace. The engine is killed before cleanup even begins.

Net effect: repeated stop/crash cycles accumulate **prunable zombie registrations** in the user's repo (`.git/worktrees/<uuid>/`) and **orphaned directories under `/tmp`**, breaking the isolation guarantee the code comments promise.

This proposal implements the three fixes named in the issue:

1. **Startup reconciliation** — prune the cc-fleet temp worktree prefix on engine start.
2. **Grace-period fix** — give teardown time to run (and make teardown crash-safe), instead of racing a 200 ms kill.
3. **Comment correction** — replace the misleading isolation-guarantee comment with an accurate one.

## 2. Root cause

Three defects compound:

| # | Defect | Consequence |
|---|--------|-------------|
| A | Teardown is a single **deferred closure** on the happy path | `SIGKILL` / crash → no cleanup → leaked registration + `/tmp` dir |
| B | Stop path grace is **200 ms** while the child's grace is **5 s** | Engine dies before async `git worktree remove` finishes |
| C | Comment claims a hard isolation guarantee that the code does not provide | Misleads future maintainers; hides the leak |

Defect A is *why* leaks happen at all; B is *why they happen so often* (every normal stop is a race the cleanup loses); C is *why nobody noticed*.

## 3. Proposed fix

### 3.1 Startup reconciliation — prune the cc-fleet temp prefix

Because past crashes have already leaked entries, and because no teardown is 100% crash-proof, the engine must **self-heal on start**. Two independent leaks to reconcile: git's `.git/worktrees/*` registrations (fixed by `git worktree prune`) and the `/tmp` directories (removed explicitly).

Use a single, stable prefix for every worktree the engine creates (e.g. `cc-fleet-`) so reconciliation can target only *our* leaks and never touch a user's legitimate worktrees.

```ts
// engine startup, after resolving the target repo dir
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';
import { readdir, rm, stat } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

const execFileP = promisify(execFile);
const WORKTREE_PREFIX = 'cc-fleet-'; // shared with the create path — single source of truth

/**
 * Reconcile leaks from previous runs. Safe to call unconditionally on start.
 * - `git worktree prune` drops registrations whose working tree is gone.
 * - We then remove any orphaned /tmp dirs matching our prefix that git no
 *   longer references, so a crash mid-teardown doesn't leave disk garbage.
 */
async function reconcileLeakedWorktrees(repoDir: string): Promise<void> {
  // 1) Prune stale git registrations (`.git/worktrees/<uuid>/`).
  //    `--expire=now` forces immediate pruning rather than honouring
  //    gc.worktreePruneExpire; `--verbose` gives us a log of what we cleaned.
  try {
    const { stdout } = await execFileP(
      'git', ['-C', repoDir, 'worktree', 'prune', '--verbose', '--expire=now'],
    );
    if (stdout.trim()) log.info(`[worktree] pruned stale registrations:\n${stdout.trim()}`);
  } catch (err) {
    // Non-fatal: a prune failure must never block engine startup.
    log.warn(`[worktree] prune failed (continuing): ${(err as Error).message}`);
  }

  // 2) Remove orphaned /tmp directories we created that git no longer tracks.
  let live = new Set<string>();
  try {
    const { stdout } = await execFileP(
      'git', ['-C', repoDir, 'worktree', 'list', '--porcelain'],
    );
    live = new Set(
      stdout.split('\n')
        .filter(l => l.startsWith('worktree '))
        .map(l => l.slice('worktree '.length).trim()),
    );
  } catch { /* if list fails, fall through and only delete clearly-orphaned dirs */ }

  const base = tmpdir();
  let entries: string[] = [];
  try { entries = await readdir(base); } catch { return; }

  for (const name of entries) {
    if (!name.startsWith(WORKTREE_PREFIX)) continue;   // only ever touch our own dirs
    const path = join(base, name);
    if (live.has(path)) continue;                      // still referenced — leave it
    try {
      const s = await stat(path);
      if (s.isDirectory()) {
        await rm(path, { recursive: true, force: true });
        log.info(`[worktree] removed orphaned tmp dir ${path}`);
      }
    } catch { /* best-effort */ }
  }
}
```

> **Prefix invariant:** the create path must name every worktree dir `${WORKTREE_PREFIX}${uuid}` under `os.tmpdir()`. Reconciliation keys off exactly that prefix, so it can never delete a directory the engine didn't create. This is the safety boundary — call it out in review.

### 3.2 Grace-period fix — let teardown run, and make it crash-safe

Two changes:

**(a) Tear down synchronously on the stop path, before the child is force-killed.** Don't rely on a deferred closure for the primary path. Remove the worktree explicitly as part of `stop()`, and only keep a deferred closure as a *last-resort* safety net.

```ts
async function stop(session: Session): Promise<void> {
  // Stop the claude child first (existing behaviour, existing 5s grace).
  await terminateChild(session.child, { graceMs: CHILD_GRACE_MS /* 5000 */ });

  // Then remove the worktree *before* the engine itself can exit.
  await removeWorktree(session).catch(err =>
    log.warn(`[worktree] remove during stop failed: ${err.message}`),
  );
}

async function removeWorktree(session: Session): Promise<void> {
  const { repoDir, worktreePath } = session;
  // `--force` because the tree may hold artifacts; git still updates the
  // registration so no prune is needed on the happy path.
  await execFileP('git', ['-C', repoDir, 'worktree', 'remove', '--force', worktreePath]);
  await rm(worktreePath, { recursive: true, force: true }); // belt-and-suspenders
}
```

**(b) Widen the engine's own shutdown grace so async teardown can finish.** The 200 ms `SIGTERM → SIGKILL` window is the root of the race: it must be **≥ the child grace (5 s)** plus headroom for `git worktree remove`. Make it configurable and default it above the child grace.

```ts
const CHILD_GRACE_MS = 5_000;
// Was 200. Engine shutdown must outlast child shutdown + teardown, or cleanup
// is guaranteed to be killed mid-flight.
const ENGINE_SHUTDOWN_GRACE_MS = Number(process.env.CC_FLEET_SHUTDOWN_GRACE_MS ?? 8_000);

process.on('SIGTERM', () => void gracefulShutdown('SIGTERM'));
process.on('SIGINT',  () => void gracefulShutdown('SIGINT'));

let shuttingDown = false;
async function gracefulShutdown(signal: string): Promise<void> {
  if (shuttingDown) return;
  shuttingDown = true;

  const deadline = setTimeout(() => {
    log.error('[shutdown] grace expired, forcing exit');
    process.exit(1);
  }, ENGINE_SHUTDOWN_GRACE_MS);
  deadline.unref(); // don't keep the loop alive solely for the timer

  try {
    await Promise.allSettled(activeSessions.map(stop)); // stop() removes worktrees
  } finally {
    clearTimeout(deadline);
    process.exit(0);
  }
}
```

> On a true `SIGKILL` nothing can run — that's unavoidable and is exactly why §3.1 exists. These changes make the *normal* stop path (and `SIGTERM`/`SIGINT`/crash-with-catch) deterministically clean, so §3.1 only ever has to mop up genuine `SIGKILL`/power-loss cases instead of every stop.

### 3.3 Comment correction

Replace the guarantee-style comment with one that states the real contract:

```ts
// BEFORE (misleading):
//   // Isolated: worktree teardown is guaranteed on shutdown.

// AFTER (accurate):
//   // Worktree lives in os.tmpdir() under the `cc-fleet-` prefix and is
//   // registered in the *user's* repo at .git/worktrees/<uuid>/.
//   // Teardown is best-effort: removeWorktree() runs on the stop/SIGTERM
//   // path, but a SIGKILL or power loss can still leak a registration + tmp
//   // dir. reconcileLeakedWorktrees() cleans those up on the next start.
```

## 4. Testing / verification

1. **Unit — reconciliation targeting.** Seed `os.tmpdir()` with `cc-fleet-<uuid>` dirs (some referenced by a fake `worktree list`, some not) plus an unrelated `important-dir`. Assert only unreferenced `cc-fleet-` dirs are removed and `important-dir` survives.
2. **Integration — SIGKILL leak then heal.** Start a worktree session in a scratch repo, `kill -9` the engine, assert a prunable entry + `/tmp` dir exist, restart the engine, assert both are gone and `git worktree list` is clean.
3. **Integration — clean stop.** Start a session, `stop()` normally, assert no leftover registration or `/tmp` dir *without* needing a restart (proves §3.2 closed the race).
4. **Grace regression.** Assert `ENGINE_SHUTDOWN_GRACE_MS >= CHILD_GRACE_MS` at load time (guard test), so nobody silently reintroduces the 200 ms window.
5. **Safety.** Assert reconciliation never touches a path outside `os.tmpdir()` and never a dir lacking the `cc-fleet-` prefix.

## 5. Relationship to PR #94

PR #94 is already attached to this issue and likely addresses part of this. Reviewers should reconcile:

- If #94 already adds startup pruning, keep it and fold in §3.1's **`/tmp` orphan sweep** + the **prefix invariant** (git prune alone leaves disk dirs behind).
- If #94 only widens the grace period, add §3.1 (reconciliation) and §3.2(a) (explicit synchronous teardown) so `SIGKILL` cases are still covered.
- Ensure the create path and reconciliation share one `WORKTREE_PREFIX` constant — the most common way this regresses is two places disagreeing on the prefix.

## 6. Risk & rollout

- **Low blast radius:** reconciliation only deletes `os.tmpdir()` dirs under the engine's own prefix; `git worktree prune` only drops already-broken registrations.
- **Backwards compatible:** grace period is env-configurable (`CC_FLEET_SHUTDOWN_GRACE_MS`) with a safe default; no API change.
- **Observability:** every prune/removal is logged, so operators can confirm the leak is draining after deploy.
