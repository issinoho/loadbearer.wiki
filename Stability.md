# Stability

From **1.0.0**, loadbearer follows [semantic versioning](https://semver.org/)
for the surface below. The canonical version of this is
[`VERSIONING.md`](https://github.com/issinoho/loadbearer/blob/main/VERSIONING.md)
in the repo.

## Covered — a breaking change here is a major release

- **The CLI.** The set of subcommands (`run`, `compare`, `score`, `soak`,
  `info`, `mem`, `list`, `baseline`, `models`, `net-server`) and their flags.
  Removing or renaming a subcommand or a flag, or changing what a flag accepts,
  is breaking. *Adding* a subcommand or an optional flag is not.
- **The `schema`-tagged JSON formats.** Every machine-readable document carries a
  `schema` string:

  | `schema` | produced by |
  | --- | --- |
  | `loadbearer.result/1` | `loadbearer run --output` / `--json` |
  | `loadbearer.soak/1` | `loadbearer soak --output` / `--json` |
  | `loadbearer.compare/1` | `loadbearer compare --json` |
  | `loadbearer.mem/1` | `loadbearer mem --json` |
  | `loadbearer.run-status/1` | the record a skipped `loadbearer run` posts to its `--upload` server (1.9.0+); sent, never written to a file |

  Removing, renaming or retyping a field bumps the number after the slash
  (`/1` → `/2`) and is a major release. **Adding** an optional field does not —
  consumers must ignore unknown fields. `loadbearer info --json` is the
  `machine` block of `loadbearer.result/1`.
- **Exit codes.** `0` on success, non-zero on any failure. *Which* non-zero
  code appears isn't covered, with two exceptions that are: `run --fail-under
  GRADE` exits **`3`** when the machine graded below `GRADE`, keeping "this
  machine is slow" distinct from `1`, "this run broke"; and `run --upload`
  exits **`4`** when the run completed but the result could not be delivered,
  which takes precedence over `3`. `--fail-under` is opt-in — without it a low
  grade is a successful run and exits `0`. `2` is
  clap's usage-error code and isn't used for anything else. A skipped run
  still exits `0` whatever happens to its status record, so `4` means only
  "a run completed but its result could not be delivered".

## Not covered — may change in any release

- **Absolute scores and letter grades** for a given machine. They move whenever
  the [baseline](The-Baseline) is recalibrated or a kernel is refined. Use
  [`compare`](Comparing-Machines) for a baseline-independent answer.
- **The reference baseline.** It is calibration data, not API. Re-anchoring it
  to more or newer hardware is a normal minor/patch change.
- **The [model reference table](Model-Reference)** (`baseline/models/`, embedded)
  and the `model_ref` "vs typical hardware" block it drives. Also calibration
  data: entries and values change as more machines are measured, and the block
  is never folded into a grade.
- **The values in `machine.age`.** The fields are covered by the result schema
  like any other, but what fills them comes from an embedded CPU launch-date
  table that is data: entries are added and corrected in any release, and
  `cpu_family` is descriptive text that may be reworded. Key on `cpu_launched`
  and `max_age_months`, not the wording.
- **The wording in `machine.power.held_back`.** Descriptive text, reworded
  as the rules for what counts as holding a run back are refined. Key on
  whether the list is empty. (`plan` is display text in the OS's language;
  key on `plan_guid`.)
- **Human-readable output** — the `--plain` layout, the TUI, the "why" wording.
- **The [diagnostic log](Configuration#diagnostic-logging)** — location, line
  format, which events are logged.
- **Internal Rust API.** loadbearer is a binary, not a published library crate.

## MSRV

The minimum supported Rust version is the `rust-version` in `Cargo.toml`.
Raising it is a **minor** release, called out in the changelog.

## In short

Scripting against a `schema`-tagged file, an exit code, or a subcommand: only a
major bump can break you. Comparing two machines: use `loadbearer compare` — its
verdict does not depend on the baseline and is stable across versions.
