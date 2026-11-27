# ctrlissues

for agents with executive dysfunction.

one task cursor and one receipt ledger for codex. local code tracks progress, runs known checks once per input generation, and carries the cursor through native compaction. explicit typed decisions and owned browser sessions handle supported action batches.

```text
CTRLISSUES
──────────────────────────────────────────────────────────────

person + goal  ──►  primary agent  ──►  task cursor
                        │                   │
                        │                   ├──► bounded work
                        │                   └──► check receipts
                        │                           │
                        └◄── observed result ◄───────┘

native context       ──►  compact / resume  ──►  same task
one browser profile  ──►  one ctrlissues action owner
```

## install

the v0.1.2 release installer picks a linux x86_64 musl or macos package and verifies its sha-256 checksum. python 3.11+ is required; rust is needed only when building from source.

```bash
curl -fsSL https://github.com/lmtlssss/CtrlIssues/releases/download/v0.1.2/install.sh | sh
```

inspect first:

```bash
curl -fsSLO https://github.com/lmtlssss/CtrlIssues/releases/download/v0.1.2/install.sh
less install.sh
sh install.sh
```

windows package install (python 3.11+):

```powershell
python scripts/install.py --package ctrlissues-v0.1.2-windows-x86_64.zip
```

from source:

```bash
cargo build --release --locked --manifest-path plugins/ctrlissues/runtime/Cargo.toml
./install.sh --binary plugins/ctrlissues/runtime/target/release/ctrlissues
```

windows source builds use `install.ps1` with the compiled `ctrlissues.exe`. the installer registers the local marketplace, plugin, and hooks in codex; isolated install options live in [docs/install.md](docs/install.md).

## use

start from the person's goal. substantial work gets an ordered plan; the agent finishes the current layer and accepts a result only against a current receipt. short tasks skip the blueprint, and later steers revise the same task while preserving valid completed work. model routing policy lives in [helper-policy.json](plugins/ctrlissues/helper-policy.json); hooks never switch models.

```bash
ctrlissues status --compact
ctrlissues check smoke build -- cargo build --locked --manifest-path plugins/ctrlissues/runtime/Cargo.toml
ctrlissues work --input work.json --report artifacts/private-report.json
ctrlissues browser --input mission.json --report hands/reports/task.json
```

`work` executes a bounded node list and writes its full output to a private report. `browser` runs a bounded mission and verifies the app with fresh typed readback. stdout prints a short status and report path. `decide`, `select`, and `assess` are explicit foreground calls; routine hooks make zero cloud calls.

## controls

```text
command                         purpose
──────────────────────────────────────────────────────────────
status / status --compact       full task state / bounded handoff cursor
plan / revise                   blueprint / guarded change
cursor / mark / advance         next action / completed work / layer gate
check / changed / finish        proof receipt / input change / completion
work                            bounded action graph and compact report
decide / select / assess        typed questions / selection / claim check
browser                         bounded local browser task
doctor                          local store inspection
```

native `SessionStart`, `SubagentStart`, `UserPromptSubmit`, `PreCompact`, `PreToolUse`, and `PostToolUse` hooks tie task state to codex events without changing codex's context or permission rules.

## state

default store: `${CODEX_HOME:-$HOME/.codex}/plugins/data/ctrlissues-ctrlissues/`.

each task carries an explicit session identity even when two tasks share a directory. sqlite owns the task, plan, revision, generation, and receipts. `status --compact` derives a small cursor and plan locator with no raw transcripts or credentials.

a passing check with the same working directory, command, kind, component, and source generation reuses its stored receipt; failures stay failed until an input or dependency changes. an exit code or `DONE` flag never proves application state on its own; read the actual result first.

browser runs keep one owned tab, check target identity before input, and read the application back afterward. browser runtime setup and limits live in [hands.md](plugins/ctrlissues/skills/ctrlissues/references/hands.md).

## recovery / remove

```text
flag            effect
──────────────────────────────────────────────────────────────
--rollback      revert to previous immutable payload; keep task state
--uninstall     unregister marketplace, plugin, and hooks; keep private data
```

## build

```bash
cargo build --locked --manifest-path plugins/ctrlissues/runtime/Cargo.toml
```

[architecture](docs/architecture.md) · [research and limits](docs/research.md) · [license](LICENSE)
