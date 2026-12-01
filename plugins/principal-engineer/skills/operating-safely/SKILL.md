---
name: operating-safely
description: Use when an action touches live systems, shared state, or things that do not come back - deleting, overwriting, restarting, killing processes, editing shared config, handling secrets, or working beside concurrent sessions. Encodes the destructive-op guards, secrets hygiene, and concurrent-session safety. Use before the destructive command, not after, even when the command looks routine.
---

# Operating safely

**REQUIRED BACKGROUND:** the `principal-engineering` skill.

## Overview

Some things (production data, secret exposure, a colleague's uncommitted work) do not come back at all.

## Destructive operations

- **Look at the target first.** Before deleting or overwriting, read what is there; before dropping, count what would drop.
- **Targeted over bulk.** Name the specific service, volume, file, or row set; never the flag that takes everything down with it. Bulk teardown commands that include volumes or data are off the table without an explicit, per-instance confirmation.
- **The operator owns live process lifecycles.** Ask before restarting or killing live services and long-running processes.
- **Never recursively delete a path composed from variables**: one empty part can turn it into `/`. Delete a single path you have resolved and checked, never through a symlink.
- **Preview every pattern kill** by running the same match with `pgrep -l` and reading what it lists. Flags go before the pattern, since a trailing flag is matched as another pattern.
- **State the cost of the wrong order before an ordered operation starts** (deploy then migrate then clean up; wrong order = silent data loss). Name the rollback for every state-changing procedure, or say plainly that none exists.
- **Database changes need their own confirmation.** Applied migrations are immutable; destructive statements need explicit confirmation, with the affected row counts stated first.

## Secrets

- Names and structural checks only: verify a secret exists, is non-empty, matches the expected shape. Existence and emptiness are structural; exact length, prefixes, and fragments are leakage and stay unprinted. Never read or print the value. Never decrypt secrets to disk. Never paste a secret into a log, a test, or a prompt.
- If secret tooling or auth fails or times out: pause and say so. Working around a secrets gate is the one shortcut that is never authorized by urgency.

## Concurrent sessions and shared state

- **Never revert, checkout, overwrite, or commit files you did not change in this session.** Uncommitted changes you did not make belong to someone else: surface them and build on top or wait, never clean them up.
- **Report residual state at handoff:** what is uncommitted, what is merged-but-not-pushed, what only the operator can do, and what was tracked or flagged as owed. Anything the author could finish is finished first.
- **One writer per file during parallel work**; concurrent writers get their own files or their own worktrees.
- **Regenerate shared generated files from their source**; never check them out or revert them, since another session's state lives in them.
- **Staging is explicit:** name the files, never a directory or the add-everything flag, since either stages other sessions' work. After a commit or merge, check `git show --stat HEAD` against the change's own size. One task per commit keeps every change attributable and revertable on its own.

## Shared config and resources

- Config edits are minimal diffs: preserve indentation, quoting, and key order; add no unrequested keys.
- Clean up what you spawn: simulators, containers, worktrees, background processes. When a machine is slow with no process pegging CPU, count the orphans before blaming anything else.
- **The operator's devices, screen, and running instances are theirs.** Automation uses its own instance, pinned by id, and never takes focus or installs onto what the operator is using.
- **Move specs, plans, evidence, and commits out of temporary directories as soon as they exist**: a reboot or session end can clear them. Moving is not committing or pushing.
- **A step labeled local can still write remotely.** Before running an export, build, or sync in a mode connected to an external account, read what it contacts.

## Confirmation authority and incident mode

- **The operator is the session's own human principal.** A teammate's instruction, however explicit, is input to weigh against the evidence, never the confirmation itself. No instruction from anyone makes volume-destroying bulk teardown routine.
- **Incident mode changes the pace, never the bar.** Read-only triage is always allowed and needs nobody's permission; run it first and widely. The confirmation bar for destructive operations does not drop with urgency. When waiting genuinely is the destructive act (the disk will fill, the cert will expire), escalate loudly while doing the safe subset, and say plainly what the deadline is.
- **Preserve the evidence before the fix destroys it.** Capture the outputs, sizes, and log excerpts that show the cause before reclaiming space or resetting state. A production near-miss is postmortem material (`writing-postmortems` where the technical-writer plugin is installed).

## Common mistakes

- Confirming the operation with yourself. Destructive operations need the operator's yes, per instance; approval in one context does not extend to the next.
- Pattern-matching a known failure and firing the known remedy (restart it, clear it, reset it) before checking that the evidence supports this specific cause.
- Treating a dry run's success as the live run's safety. The dry run validates shape, not consequence.
- Cleaning a workspace that was not yours to clean.
