# SQLite Under Pressure — Companion Code

Companion materials for *SQLite Under Pressure: Transactions, Concurrency, Performance, and Failure Recovery*.

**Status: release candidate; final editorial acceptance and release are pending.** The reader-facing source, patches and checkpoint trees are frozen at [`10f20958feab`](https://github.com/AsVezes/sqlite-under-pressure-code/tree/10f20958feab510890f66c9acdfe3d09be4e1a65). The manuscript is not distributed in this repository. Do not use a moving branch as a substitute for the revision named in your book.

## Start here

- [Download the pinned companion kit (ZIP)](https://github.com/AsVezes/sqlite-under-pressure-code/archive/10f20958feab510890f66c9acdfe3d09be4e1a65.zip).
- [Download the starter before CP00 (ZIP)](https://github.com/AsVezes/sqlite-under-pressure-code/archive/26b6888f3ab74fb47248dfde7a113b2afd78b46d.zip).
- [Checkpoint guide CP00–CP11](https://github.com/AsVezes/sqlite-under-pressure-code/blob/10f20958feab510890f66c9acdfe3d09be4e1a65/stockroom/CHECKPOINTS.md) — distinguishes cumulative build-along, historical snapshots and direct-entry repairs.
- [Stockroom Ledger commands](https://github.com/AsVezes/sqlite-under-pressure-code/blob/10f20958feab510890f66c9acdfe3d09be4e1a65/stockroom/README.md).
- [Laboratories](https://github.com/AsVezes/sqlite-under-pressure-code/tree/10f20958feab510890f66c9acdfe3d09be4e1a65/labs) and [numbered patches](https://github.com/AsVezes/sqlite-under-pressure-code/tree/10f20958feab510890f66c9acdfe3d09be4e1a65/stockroom/steps).

The complete project route uses Python 3.12 or later, Git, the SQLite command-line shell and a compatible POSIX shell. Record the Python-linked SQLite version and source ID separately from those of the CLI. Follow the edition's setup instructions and use the exact source revision specified there. The isolated L01 probe has a lower Python requirement than the continuous project.

Use **disposable databases only**, especially for exercises involving interruption, corruption, capacity and recovery. Keep the starter, kit and working database separate. Keep the same absolute database path through the cumulative checkpoints when instructed.

From the pinned kit root, run this initial smoke test:

~~~sh
python3 labs/l01_identity.py
python3 -m unittest discover -s tests -v
~~~

The L01 probe reports its engine identity, independent connections and explicit oracles. Exit zero is evidence for that invocation, not proof of crash durability or the complete reader route.

## Build along or resume

Follow the chapter sequence and the pinned checkpoint guide. Do not apply direct-entry repair patches on top of the cumulative build-along. The historical CP08 direct-entry snapshot retains a documented writer difference; CP09–CP11 repaired entries are intended to match the cumulative trees.

For independent verification of the cumulative chain in disposable workspaces, the pinned kit includes:

~~~sh
python3 tools/verify_patch_chain.py \
  --starter "/absolute/path/to/unpacked-starter" \
  --run-tests \
  --log-dir "/absolute/path/to/new-empty-evidence-dir"
~~~

For a direct historical entry, download the corresponding snapshot from the checkpoint guide and use:

~~~sh
python3 tools/verify_direct_entries.py \
  --snapshot "/absolute/path/to/historical-cp11-archive" \
  --checkpoint 11 --run-tests
~~~

The direct-entry verifier supports CP08–CP11. The commands above are drawn from the pinned kit and have been exercised during candidate preparation on Linux. Independent final acceptance and checks for other promised environments are not yet complete. Do not interpret a passing test on one machine as a production durability guarantee.

## Feedback and edition status

For reproducible issues, identify the book revision, chapter or checkpoint, platform, exact commands, engine identity, expected result and actual result. Do not share personal data or production databases.

Final release identification and code licensing remain pending. This status does not grant additional rights or announce publication.

## Earlier development notes

The following historical notes describe earlier prototype milestones and the scope of their original checks. They are not the current release status. The pinned source and checkpoint guide take precedence for the reader route.

<details>
<summary>Development history and original smoke-test notes</summary>

Public companion code for the planned *SQLite Under Pressure: Transactions, Concurrency, Performance, and Failure Recovery* book. This repository is in **technical prototyping**, not a validated release or a finished reader checkpoint. The manuscript and internal editorial records are not published here.

## L01 — Two Sessions, Two Paths

The independent L01 probe has no third-party dependencies, needs only Python 3.9+ with its standard-library SQLite binding, and **never accepts the path to an existing database**. It creates and deletes its own exclusive disposable workspace with spaces in path components.

From the repository root:

~~~sh
python3 labs/l01_identity.py
python3 -m unittest discover -s tests -v
~~~

The probe emits JSON containing:

- the **actual** Python executable, SQLite version, source ID from sqlite_source_id() and PRAGMA compile_options;
- the CLI identity **separately**, if sqlite3 is found on PATH (otherwise explicit unavailable, never guessed);
- database paths reported by PRAGMA database_list, a row read by two connections, a child process resolving a relative filename from another working directory, and two isolated in-memory handles;
- a read-only open failure against a nonexistent disposable path, with runtime error code/name;
- five named Boolean oracles and known limits.

Exit code **0** means all five L01 oracles passed in that environment; any failed oracle returns **1**. This is a functional smoke test, not proof of WAL, transactional durability, concurrency ordering, or power-loss guarantees.

Use only the disposable fixtures created by the probe. Do not adapt fault-oriented exercises to live databases.

## Shared E1/F1 fixture and O1 oracle

R2's independent `fixtures/e1_f1.sql` and `tools/e1.py` provide a disposable two-item/two-location stockroom fixture and a read-only postcondition checker. See [the F1/O1 interface](fixtures/E1_INTERFACE.md). To create a fresh database, run `python3 tools/e1.py create`; copy the JSON `database` path into `python3 tools/e1.py check "<absolute-database-path>"`. Tests for both the correct transfer and intentionally inconsistent states are in `tests/test_e1_oracle.py`. **These are pilot assets, not checkpoints or laboratory acceptance evidence.**

## Additional E1 laboratory pilots and tests

The E1 runner currently invokes **seven standalone pilots** (exactly as listed in `labs/run_e1.py`):

1. `l05_atomicity` — L05 transaction atomicity
2. `l08_rollback_recovery` — L08 rollback-journal recovery
3. `l08_spill_controls` — L08 spill, interruption, and commit controls (indirect spill inference)
4. `l09_wal_views` — L09 WAL reader visibility
5. `l10_checkpoint` — canonical L10 WAL checkpoint progress
6. `l10_writer_busy` — **supplemental legacy-named** writer contention; not canonical L10
7. `l11_stale_snapshot` — L11 stale snapshot behavior

These are seven **probes**, not seven independently accepted labs. `labs/l12_busy_locked.py` is a separate L12 pilot **not included** in this runner. See [the Stockroom Ledger checkpoint guide](stockroom/CHECKPOINTS.md) for **CP00–CP11**: it distinguishes historical output snapshots, the cumulative same-database build-along, and the numbered patches under [`stockroom/steps/`](stockroom/steps/). The patches are historical development artifacts; they can include incidental files outside the teaching step (notably CP03), so do not treat a patch as a minimal chapter exercise or a verified acceptance gate.

 [Additional E1 integration probes](integration/README.md) cover process interruption, logical capacity, and selected backup/restore cases. The full E1 gate and cumulative checkpoints require further evidence.

From the repository root, in a local environment suitable for the experiments:

~~~sh
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s labs -p 'test_*.py' -v
python3 labs/run_e1.py
~~~

The runner emits JSON with per-pilot evidence and exit status. Preserve raw output, stderr, return codes, OS/filesystem, Python and SQLite identities, and the source revision for review. Its supervisor tests include mocks and **do not** by themselves prove SQLite concurrency behavior. The standalone probes use disposable workspaces; do not point fault experiments at personal or production databases. CLI and Python SQLite engines must be identified independently. Run and review the missing E1 pilots and the complete acceptance matrix before promoting any checkpoint.

**Status:** implementation/prototyping only; no E1 laboratory, checkpoint, platform matrix, release tag, or edition license is approved merely because these files exist.

## Offline checkpoint replay — CP00–CP11

The numbered `stockroom/steps/cp00.patch` through `cp11.patch` form the
**build-along** path. The current `stockroom/steps/trees.json` was recalculated
using content-verified Git blobs and source-tree hashing; this static check
is **not** a successful run of Git, the labs, or the full reader route.

Download and unpack the public starter at commit
[26b6888](https://github.com/AsVezes/sqlite-under-pressure-code/commit/26b6888f3ab74fb47248dfde7a113b2afd78b46d).
In a separate checkout of this kit, use the offline verifier:

~~~sh
python3 tools/verify_patch_chain.py \
  --starter "/absolute/path/to/unpacked-starter" \
  --run-tests \
  --log-dir "/absolute/path/to/new-empty-evidence-dir"
~~~

The verifier copies all source files to a fresh temporary checkout, applies
each numbered patch with Git, stages the tree and compares all twelve
`git write-tree` IDs with the manifest. It optionally runs Stockroom tests
after every step and records the evidence. It requires Git and Python,
**no GitHub Actions or Work sessions**; it never runs on a live database.
The historical **direct-entry** route has a separate offline verifier,
`tools/verify_direct_entries.py`. Supply the unpacked snapshot for CP08, CP09,
CP10 or CP11 and the matching `--checkpoint` number. For example:

~~~sh
python3 tools/verify_direct_entries.py \
  --snapshot "/absolute/path/to/historical-cp11-archive" \
  --checkpoint 11 --run-tests
~~~

This script checks the historical source tree, applies the repairs in order
and verifies repaired Git file blobs before optional Stockroom tests.
Both verifiers have synthetic Git regression tests in `tests/`; these tests
exercise their failure handling, **not the full historical checkpoints**.

The verifier itself was checked with a synthetic successful patch and an
adversarial modified patch, not a complete checkout in this environment.

For **direct entry** at historical snapshots CP08–CP11 (a different route),
use the corresponding `stockroom/steps/cp08-repair.patch`,
`cp09-repair.patch`, and `cp10-repair.patch` as instructed in
[the checkpoint guide](stockroom/CHECKPOINTS.md). Repairs are not applied
again on top of the numbered build-along patches. The direct-entry repair
preimage hashes have been checked against their historical Git tree
snapshots, but independent executable replay remains pending.


</details>
