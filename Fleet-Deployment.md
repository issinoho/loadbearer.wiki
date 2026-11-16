# Fleet Deployment

Running `loadbearer` unattended across a managed estate and collecting
the result files centrally. The worked example is a Windows fleet — PDQ
Deploy / PDQ Inventory, Intune, ConfigMgr, or a GPO startup script — but
the shape is the same everywhere; [Linux estates](#linux-estates) below
covers the packaged route.

`loadbearer` is a good fit for this: one self-contained binary, no
runtime, no registry writes, no persistence, no service, and it never
launches a child process or makes a network call (unless you explicitly
pass `--net-target` or `--upload`).

## The deploy step

Install step → **Run Command**:

```
loadbearer.exe run --no-gpu --plain --duration short ^
  --target-dir "%ProgramData%\loadbearer" ^
  --output "%ProgramData%\loadbearer\%COMPUTERNAME%.json" ^
  --tag site=glasgow --tag ring=pilot
```

Then a **Pull File** step for `%ProgramData%\loadbearer\%COMPUTERNAME%.json`
into a share, and a cleanup step (below). **Put a timestamp in the name of
the copy in the share** — the local name has to stay fixed, the central one
does not, and only one of them can be a history. See
[Keep every run, not just the latest](#keep-every-run-not-just-the-latest).

Set the step **timeout to at least 300 s** — a `short` run is ~40 s of
work, but a slow or busy machine, plus the disk benchmark's scratch-file
fill, can take longer, and a step that times out mid-run leaves a
scratch file behind.

> **`%ProgramData%` is `cmd.exe` syntax.** In a PDQ **Run Command** step
> (which is `cmd`) it expands as written. If you paste the same line into
> **PowerShell** — or a PowerShell-based Intune script — `%ProgramData%`
> is *not* variable syntax there and gets passed through literally, so
> the run fails on a path named `%ProgramData%\loadbearer`. Use
> `$env:ProgramData` and `$env:COMPUTERNAME` in PowerShell.

**Or install it with winget** (untested as a fleet flow). loadbearer is in
the Windows Package Manager as `Issinoho.Loadbearer`, so an estate that
already manages software that way can install and upgrade it like
anything else, and the run step becomes plain `loadbearer run ...`:

```
winget install --id Issinoho.Loadbearer --exact --silent --accept-package-agreements --accept-source-agreements
```

winget carries the **signed** build: each version is submitted after the
Authenticode re-sign, not on the tag, so it skips the briefly-unsigned
window described under
[Signing, SmartScreen and Smart App Control](#signing-smartscreen-and-smart-app-control).
The catch is the deploy context: winget is a per-user App Installer
package and isn't on the `PATH` of a SYSTEM-context step (PDQ, Intune,
a GPO startup script), so copying the binary as above is still the
simpler route there.

### Why each flag

| Flag | Why |
| --- | --- |
| `--no-gpu` | Skips the GPU component **and** the OpenCL probe. Without it, every run (and `loadbearer info`) `dlopen`s `OpenCL.dll` and enumerates devices; a stale ICD loader left behind by an uninstalled GPU driver can stall that. GPU is not in the grade anyway. |
| `--plain` | Forces the plain-text report. It's implied when there's no console (PDQ runs as SYSTEM with redirected output), but pass it so a run through PsExec-with-console doesn't try to open the TUI. Use `--json` instead if you want to parse stdout directly. |
| `--target-dir "%ProgramData%\loadbearer"` | **Always set this.** The default is the working directory, which under PDQ is a temp path you didn't choose — so the 1 GiB disk-benchmark scratch file lands somewhere arbitrary, and it measures *that* volume. Point it at the volume you want the disk numbers for (usually `C:`). Since **1.2.4** the directory is created if it doesn't exist, so a first sweep needs no `mkdir` step; on 1.2.3 and earlier it had to exist already or the run failed with "the system cannot find the path specified". |
| `--duration short` | ~40 s total. `normal` is ~2½ min, `thorough` ~10 min — too long for a fleet sweep. |
| `--output ...\%COMPUTERNAME%.json` | Writes the full versioned result (`loadbearer.result/1`) — machine inventory, every raw metric, the scored grade — for the Pull File step. Distinct filename per host. The parent directory is created if needed, same as `--target-dir`. |
| `--tag k=v` | **1.3.0+**, repeatable. Stamps the result with context loadbearer can't discover for itself — see [Identifying machines](#identifying-machines). |
| `--collect LIST` | **1.9.0+**, optional. Also reads uptime, elevation and security posture (`uptime,elevation,security`), which are off by default because they describe one machine or its user — see [What 1.9.0 adds to a result](#what-190-adds-to-a-result). |

The workload seed is fixed by default, so every machine runs the exact
same benchmark and the results are directly comparable. Don't pass
`--seed` unless you have a reason to.

## Intune, and anything else with no "pull file" step

> **Untested.** The rest of this page describes flows that have been run;
> this section is derived from what `loadbearer` does and doesn't do,
> rather than from a sweep across a real tenant. The constraints are
> solid — they follow from the tool's own behaviour — but the portal
> mechanics around them have not been exercised. Corrections welcome.

**By default `loadbearer` does not deliver its own output.** It spawns no
process and makes no network call unless you pass `--upload` or `--net-target` (see
[What a run touches](#what-a-run-touches)), so it writes a file locally and
stops. Something else always moves that
file to where the analysis reads it.

PDQ has a step for exactly that, which is why the worked example above is
two steps and a share. **Intune has no equivalent**: a platform script or
a Win32 app runs *on the device* and nothing collects a file back from it
afterwards. So under Intune the script has to do the delivery itself —
the run and the copy are one script, not two steps.

```powershell
$dir  = Join-Path $env:ProgramData 'loadbearer'
$out  = Join-Path $dir "$env:COMPUTERNAME.json"
$dest = '\\fileserver\loadbearer'

& "$dir\loadbearer.exe" run --no-gpu --plain --duration short `
  --target-dir $dir --output $out `
  --not-on-battery --if-idle --skip-if-newer-than 7d --jitter 600 `
  --tag site=glasgow --tag ring=pilot
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

# A gate declining to run also exits 0 and writes nothing, so the copy has
# to tolerate the file being absent or missing this sweep looks like a
# failure. See "When not to run".
if (Test-Path $out) {
  $stamp  = Get-Date -Format 'yyyy-MM-ddTHHmmZ'
  $folder = Join-Path $dest $env:COMPUTERNAME
  New-Item -ItemType Directory -Force $folder | Out-Null
  Copy-Item $out (Join-Path $folder "$stamp.json")
}
```

Four things that follow from the tool rather than from Intune:

- **`$env:ProgramData`, not `%ProgramData%`.** The note under
  [Why each flag](#why-each-flag) applies with force here: a
  PowerShell-based script does not expand `cmd.exe` syntax, and you get a
  directory named `%ProgramData%`.
- **`--output` stays a fixed local path, and the timestamp goes on the
  copy.** `--skip-if-newer-than` reads that file's mtime and nothing else,
  so timestamping the local name stops the gate ever firing and
  re-benchmarks the estate every sweep. See
  [Keep every run](#keep-every-run-not-just-the-latest) — the reasoning is
  the same whatever moves the file.
- **A skipped machine writes no file, and still exits 0.** Guard the copy
  on the file existing, or every docked-at-lunchtime laptop reports a
  failed script for doing what it was told.
- **Don't try to return the document as script output.** A result is about
  40 KB; the channel that hands script output back to Intune is far
  smaller than that, and truncated JSON is worse than none.

**The destination is the part to get right, and it depends on the run
context.** A script running as SYSTEM reaches a UNC share as the
**machine account**, not as any user — so the share's permissions have to
grant the devices (a device group, or `Domain Computers`), and a share
ACL that works when you test it interactively will silently fail under
SYSTEM. This is the same trap `loadbearer-fleet` documents for its own
service account, for the same reason.

Two cases where a file server is the wrong answer entirely:

- **Entra-joined devices with no line of sight to a domain file server.**
  There is nothing to write to. Blob storage with a scoped write-only SAS,
  or a SharePoint library, is the shape to reach for — the analysis only
  needs the documents to arrive in one folder it can read, and it
  identifies machines from what is *inside* each file, so the transport is
  yours to choose.
- **Machines that are off-network when they run.** Nothing here queues or
  retries. If the copy fails the run is simply lost until the next sweep,
  which is fine at a monthly cadence and not fine if you were relying on
  one particular sweep.

**Or post it to the dashboard instead of moving a file.** From
loadbearer-fleet **0.6.0**, a result can be sent to `POST /api/upload` with an
*ingest token* — a bearer credential that may write and may not read, so one
sitting in a deployment script cannot be used to enumerate the estate. The
script does the POST where it would otherwise have done the copy, which suits
exactly the two cases above: nothing to write to, and no line of sight to
anything but https. The server writes it into its own collection folder, so
the receiving end is the same as ever.

Since **1.8.0** `loadbearer` can send it itself: `run --upload URL` (or
`[upload] url` in the config file) posts the finished result, with the ingest
token read from `--upload-token-file`, `[upload] token_file` or
`LOADBEARER_UPLOAD_TOKEN`. Without `--upload` it writes a file and stops. See
[Uploading from loadbearer](#uploading-from-loadbearer) below, and
[Submitting a result](https://github.com/issinoho/loadbearer-fleet/wiki/HTTP-API#submitting-a-result).

### Uploading from loadbearer

**1.8.0+.** `run --upload URL` posts the finished result, as the same bytes
`--output` holds, in one HTTPS `POST` to a loadbearer-fleet server's
`/api/upload`:

```
loadbearer.exe run --duration short --plain ^
  --output "%ProgramData%\loadbearer\result.json" ^
  --upload https://fleet.example.com/api/upload ^
  --upload-token-file "%ProgramData%\loadbearer\fleet-token"
```

The same can live in the config file
([Configuration](Configuration#the-file)):

```toml
[upload]
url = "https://fleet.example.com/api/upload"
token_file = "C:/ProgramData/loadbearer/fleet-token"
```

- **Where the token comes from, in order:** `--upload-token-file`,
  `[upload] token_file`, then the `LOADBEARER_UPLOAD_TOKEN` environment
  variable. The first one set is used and the rest are ignored; a token file
  that can't be read is an error, not a fall-through to the variable. The URL
  is `--upload`, else `[upload] url`. The file should hold the token and
  nothing else: surrounding whitespace is trimmed, and an empty file, or one
  with whitespace inside, is refused.
- **Keep the token off the command line and out of the URL,** where process
  listings, deployment step history and logs keep it. Generate one with
  `loadbearer-fleet token new` and make the file readable only by the account
  loadbearer runs as. A URL with a user, password or query string is refused.
- **Checked before the run starts.** A missing token, an unreadable token
  file, a bad URL, or `--upload-token-file` without `--upload` fails in a
  second, not after the benchmarks, even when a gate would have skipped the run.
- **https, except to this machine.** Plain `http://` is accepted only for
  `localhost` and loopback addresses. Certificates are checked against the
  operating system's trust store, so a private CA must be trusted by the OS.
  Behind a proxy, set `HTTPS_PROXY`. The proxy is read from the environment
  only, not from the Windows or desktop proxy settings: `ALL_PROXY` if set,
  else `HTTPS_PROXY`, else `HTTP_PROXY` (lower-case names too), and `NO_PROXY`
  lists hosts to reach directly. It must be an HTTP proxy; SOCKS is not
  supported.
- **Redirects are not followed,** since that would send the token to the new
  address. The error names where the server wanted to go; use that as
  `--upload`.
- **Retries and timeouts.** Each attempt has 30 seconds, connect to last
  byte. There are up to three attempts: an unreachable server or an HTTP 5xx
  is retried after 2 s and then 8 s, and HTTP 429 after its `Retry-After`
  (5 s if it gave none) provided that is no more than two minutes. Anything
  else, such as a refused token (401), a scoped token sent without its tag
  (403), a wrong path (404, 405) or an oversize result (413), fails at once.
- **A failure never loses the result.** The upload happens after `--output`
  is written, so the file is still on disk, and the run exits **`4`**, which
  wins over `3` (see [Exit codes](#exit-codes)). A result that reaches the
  server by both routes is stored once. A run that itself failed exits `1`
  and has nothing to upload.
- **What is said.** On stderr, `uploading result to URL …` and then either
  `result uploaded to URL (added)` (or `already indexed`) or `upload to URL failed: …` with
  the reason. With `--json` only the failure is printed, so
  stdout stays the document. The diagnostic log records the same, plus a
  warning for each retry.

### A skipped run tells the server

**1.9.0+.** A laptop skipped every night for being on battery looks the same
as one whose collector has died: both just go stale. So when
`--not-on-battery` or `--if-idle` stops a run **and `--upload` is configured**,
loadbearer posts a small run status record (`loadbearer.run-status/1`) to the
same URL with the same token:

```json
{
  "schema": "loadbearer.run-status/1",
  "tool_version": "1.9.0",
  "timestamp": "2026-11-13T22:40:12Z",
  "status": "skipped",
  "reason": "on_battery",
  "detail": "on battery power, and --not-on-battery was given (…)",
  "hostname": "lab-pc-014",
  "identity": { "machine_id": "…", "smbios_uuid": "…", "serial": "…" },
  "tags": { "site": "glasgow" }
}
```

`reason` is `on_battery` or `busy`. `hostname`, `identity` and `tags` are what a
result carries for the machine; there is no other inventory and nothing from
`--collect`. Details that matter to a rollout:

- **Only with `--upload`, and never for `--skip-if-newer-than`.** Without an
  upload target a skipped run still reads, writes and sends nothing; a recent
  result already says everything for the recency gate.
- **A skip still exits 0** whatever happens to the report: one attempt, a
  ten-second limit, no retry, and one warning line on stderr and in the log if
  it can't be delivered. Exit `4` keeps meaning only that a completed run's
  result was not delivered.
- **`--no-status`, or `status = false` under `[upload]`,** turns it off. Neither
  can turn it back on. The record is not written to `--output` or stdout.
- **Upgrade the server first.** It needs loadbearer-fleet **0.12.0** or later;
  an older server answers HTTP 400, which costs one warning line per skip and
  nothing else. Upgrade loadbearer itself before pushing a config file that
  sets `[upload] status` or `collect` (see
  [Configuration](Configuration#the-file)).

Whatever moves the file, the receiving end is unchanged:
[loadbearer-fleet](https://github.com/issinoho/loadbearer-fleet) reads a
folder, and filenames carry no meaning to it.

## Identifying machines

**1.3.0+.** A sweep is only useful if you can say which machine each
result came from, and say it again next quarter. Two pieces do that.

**`machine.identity`**, collected automatically, carries four
identifiers because they fail in different ways:

| Field | Source | Survives a reimage? | Caveat |
| --- | --- | --- | --- |
| `smbios_uuid` | SMBIOS type 1 | Yes | Absent on some VMs |
| `serial` | SMBIOS type 1 | Yes | What asset / warranty / lease records key on |
| `asset_tag` | SMBIOS type 3 | Yes | Only if whoever provisioned the machine set one |
| `machine_id` | Windows `MachineGuid` / Linux `/etc/machine-id` | **No** | Always readable; cloned by a careless VM template |

Prefer `serial` or `smbios_uuid` as the primary key and keep
`machine_id` as a fallback. `hostname` is not a key: it's renameable,
occasionally unset, and reissued between machines.

OEM placeholder strings (`To Be Filled By O.E.M.`, `Default string`,
repeated-character filler) are rejected rather than recorded — left in,
every unconfigured machine of a model collapses into one fleet identity.
Fields are absent where firmware doesn't report them, and on Linux the
UUID and serial are root-only, so an unprivileged run gets fewer of
them. On Windows this reads the registry and the SMBIOS table directly:
no WMI, no `wmic` (removed from current Windows), no child process, and
it works in the SYSTEM/Session 0 context a deploy runs in. (The one use of WMI is
BitLocker, only on request and only when elevated; see
[What a run touches](#what-a-run-touches).)

**`--tag k=v`** supplies what the firmware can't: site, department,
deployment ring, cost centre. Your deployment tool already knows all of
it from collection membership or the OU, and a tag carries it into the
result so a collector can group by it later, without loadbearer needing
to query AD or PDQ.

Repeat the flag per label. Keys take letters, digits, `_`, `-` and `.`;
values are free text. Tags are **metadata only** — they never touch a
measurement or a grade — and they survive re-grading with
`loadbearer score`.

For constants across the whole estate, put them in a config file pushed
alongside the binary instead, and keep the command line for what varies:

```toml
# loadbearer.toml
[tags]
site = "glasgow"
ring = "pilot"
```

```
loadbearer.exe run --config "%ProgramData%\loadbearer\loadbearer.toml" ^
  --tag batch=2026-09 ...
```

`--tag` overrides the config **per key** rather than replacing the set,
so the command line can add or amend one label without restating the
rest. A malformed tag is rejected before the benchmark starts, so a
typo costs a step failure rather than 40 s of wasted work.

## How old each machine is

**1.6.0+.** Every result carries `machine.age`: the CPU generation's launch as
a floor on the build date, the firmware date and whether it's probably as
shipped, and the boot drive's power-on hours. Sorting an estate by it is the
replacement list:

```bash
# oldest first: max age in months at the run, then the machine
jq -r 'select(.machine.age.max_age_months)
       | [.machine.age.max_age_months, .machine.identity.serial // .machine.hostname,
          .machine.cpu_model] | @tsv' fleet/*.json | sort -rn
```

Drive hours need root on Linux, so add `sudo` (or run the deployment as root)
if you want them there; on Windows an NVMe drive reads without elevation. See
[Machine age](Benchmark-Methodology#machine-age) for what each field can and
can't tell you — and [loadbearer-fleet](https://github.com/issinoho/loadbearer-fleet),
which turns it into a sortable column.

## Which runs had full power

**1.7.0+.** Every result carries `machine.power`: mains or battery, the plan,
mode or profile in force, and `held_back`, what in them would slow a
benchmark. A run on battery or with anything held back isn't comparable with
the rest, and a machine whose *normal* setting holds it back is a policy
finding in its own right:

```bash
# runs that weren't at full power, and why
jq -r 'select(.machine.power.source == "battery" or (.machine.power.held_back // [] | length > 0))
       | [.machine.identity.serial // .machine.hostname, .machine.power.source,
          (.machine.power.held_back // [] | join(", "))] | @tsv' fleet/*.json
```

`--not-on-battery` keeps battery runs out to begin with; nothing gates on the
other settings, since a machine set to Best power efficiency is usually set
that way every day. See [Power settings](Benchmark-Methodology#power-settings).

## What 1.9.0 adds to a result

**1.9.0+.** Every result gains a `run` block (`id`, `started_at`,
`duration_secs`): a random ID per run, so a collector can name one run without
hashing the document, and how long the benchmarks held the machine. The
`machine` block gains `os_detail` (build, edition, version) and `memory`
(slots, modules, rated and running speeds), as fields to filter on: which
machines are behind on updates, which run memory below its rated speed.

```bash
# memory running below its rated speed
jq -r 'select(any(.machine.memory.modules[]?; (.configured_speed_mts // .speed_mts) < .speed_mts))
       | [.machine.hostname, .machine.os_detail.build] | @tsv' fleet/*.json
```

`--collect uptime,elevation,security` (or `collect = [...]` in the config file)
adds `machine.boot`, `run.elevated` and `machine.security`, read only when
named. **1.10.0+.** `soak` and `info` accept `--collect` and `--config FILE` as
well, taking only `collect` from the file. A missing block means *not asked* if its name isn't in `run.collect`,
and *asked but unreadable* if it is. **1.11.0+.** Disk encryption is read on Windows only on an elevated run (a SYSTEM scheduled task is elevated), through WMI; an unelevated Windows run, or one from before 1.11.0, has no `disk_encryption`. Upgrade loadbearer-fleet to 0.14.0 or later first, so it understands the BitLocker values.
Fields and the privacy reasoning:
[Run block and opt-in categories](Benchmark-Methodology#run-block-and-opt-in-categories).

## When not to run

**1.5.0+.** A graded run pins every core for minutes. On a schedule across
an estate that lands on people mid-meeting, on laptops running off a
half-empty battery where the clocks are capped and the numbers are
worthless, and on machines a deployment tool already measured an hour ago.
Four gates let the package say when *not* to bother:

| Flag | Skips when |
| --- | --- |
| `--not-on-battery` | The machine is discharging. No battery at all (desktop, server, most VMs) counts as mains and runs. |
| `--if-idle` | Global CPU load is at or above 20 %, sampled just before starting. |
| `--skip-if-newer-than AGE` | `--output` already exists and is newer than `AGE` (`30s`, `15m`, `12h`, `7d`). |
| `--jitter SECS` | Never skips — waits a random 0–`SECS` first. |

```
loadbearer.exe run --no-gpu --plain --duration short ^
  --target-dir "%ProgramData%\loadbearer" ^
  --output "%ProgramData%\loadbearer\%COMPUTERNAME%.json" ^
  --not-on-battery --if-idle --skip-if-newer-than 7d --jitter 600
```

**A gate declining to run exits 0.** That is deliberate: deciding not to
benchmark right now is the tool doing exactly as it was told, so the PDQ
step succeeds and the deployment report stays quiet. The alternative —
every docked-at-lunchtime laptop showing as a failed deployment — is how
you end up with someone turning the gates off. The reason goes to stderr
and to the diagnostic log, so it's there when you look.

The trade-off is that a skipped machine writes **no result file**, so it
simply doesn't appear in the corpus that sweep. On a laptop estate expect
partial coverage per sweep and full coverage over a few; if you need to know
*why* a machine is absent, that's what the log line is for. From 1.9.0 the
fleet server can be told too: see
[A skipped run tells the server](#a-skipped-run-tells-the-server).

Three details worth knowing:

- **The checks run in order of cost, before anything is spent.** Recency is
  one `mtime` read, the battery state is already in the inventory path, the
  idle check costs ~200 ms of CPU sampling, and the jitter sleep is last —
  so a machine that's going to skip skips immediately rather than sleeping
  ten minutes first and then deciding. The exception (1.9.0+) is a skip that
  is about to be reported to an `--upload` server: it waits out the jitter
  first, so a fleet skipped at once doesn't report at once.
- **An unreadable signal doesn't block.** If the platform won't say whether
  it's on mains, the run proceeds and prints a note. Skipping an entire
  estate because a power interface returned `unknown` would be worse than
  running.
- **Nothing new is persisted.** `--skip-if-newer-than` reads the mtime of
  the `--output` file the previous run already wrote — there's no state file
  and no registry key, so `loadbearer` still leaves nothing behind
  (`PRIVACY.md`). It is also why `--output` has to keep the same name on
  every run, and therefore why the history is built where the results are
  gathered rather than where they are written: see
  [Keep every run, not just the latest](#keep-every-run-not-just-the-latest).

`--jitter` is seeded per host, so machines pick different delays rather than
all waiting the same amount — worth setting to a few minutes if the whole
estate writes to one share. It is *not* seeded from `--seed`, which is fixed
by design so every machine runs an identical benchmark.

What the gates saw is recorded in the result's `gates` block (`on_ac`,
`cpu_load_pct`, `jitter_secs`), which is worth filtering on centrally: a run
taken on mains on a quiet machine is more comparable than one that wasn't.

```
# only machines measured on mains
jq -r 'select(.gates.on_ac == true)
       | [.machine.identity.serial, .overall.score] | @tsv' fleet/*.json
```

## Linux estates

Everything below this section — exit codes, the scratch file, collecting
the results, what a run touches, what not to put in a package — applies
unchanged, as does
[Identifying machines](#identifying-machines) above, with the one caveat
noted there that the DMI serial and UUID are root-only. Only the
delivery step differs, and on Linux it is a package rather than a copied
binary.

On Ubuntu, add the PPA and install through whatever configuration
management you already run (Ansible, Salt, Puppet, a cloud-init snippet):

```
sudo add-apt-repository -y ppa:issinoho/loadbearer
sudo apt install -y loadbearer
```

Built for 22.04 (jammy), 24.04 (noble) and 26.04 (resolute), on amd64 and
arm64. Upgrades then arrive with the estate's normal patching rather than
needing a fresh deploy — which is the main reason to prefer it over copying
a binary around.

On arm64 the CPU `aes_gcm` and `sha256` subtests read low: the build
doesn't use Arm crypto instructions, and the result file says so. It
matters for a mixed estate — those two subtests won't rank an Arm machine
fairly against an x86 one, though the rest of the run will.

On Debian 13 or later, or a series the PPA doesn't cover, each release
attaches a standalone `loadbearer_<version>-1_amd64.deb`; ship that to the
host and `apt install ./loadbearer_<version>-1_amd64.deb`. It needs glibc
2.39, so `apt` refuses it on Ubuntu 22.04 (use the PPA) and Debian 12 (use
the tarball, which runs on glibc 2.34 and up). Either way the package
depends only on the C runtime, so there is nothing else to pull in, and it
installs the man page and bash/zsh/fish completions alongside
`/usr/bin/loadbearer`.

The run step is the same command with Unix paths:

```
loadbearer run --no-gpu --plain --duration short \
  --target-dir /var/tmp/loadbearer \
  --output "/var/tmp/loadbearer/$(hostname).json" \
  --tag site=glasgow --tag ring=pilot
```

Run it as root if you want the DMI serial and UUID in the result —
unprivileged runs still get `machine_id`, and everything else about the
run is identical.

The signing and reputation section below is Windows-specific and has no
Linux equivalent to worry about; the integrity story on Linux is the
release's build-provenance attestation and `SHA256SUMS`, plus apt's own
signature checking on the PPA.

## Exit codes

`loadbearer` exits **0** on success and **non-zero** on any failure
(unreadable config, unwritable `--output`, a benchmark error). PDQ marks
the step failed on non-zero, so a failed sweep on a subset of machines
is visible without parsing output. A panic (very unlikely in the graded
CPU / memory / disk path) aborts the process — PDQ still sees a failure.

| Code | Means |
| --- | --- |
| `0` | Ran and produced a result (optional extras may have been skipped — check `notes`), **or** a gate declined to run and produced none (even if telling the fleet server about it failed). See [When not to run](#when-not-to-run). |
| `1` | Couldn't produce a result. |
| `2` | Bad command line (clap's usage error — a typo in a flag). |
| `3` | **1.3.0+**, only with `--fail-under`: ran fine, graded below your floor. |
| `4` | **1.8.0+**, only with `--upload`: ran, but the result could not be delivered. It takes precedence over `3`. |

Only the 0-vs-non-zero split is a stability promise; `3` and `4` are the
particular codes that are also covered. See
[Stability](Stability).

### Flagging slow machines without breaking the sweep

`--fail-under GRADE` (1.3.0+) exits `3` when the overall grade lands
below `GRADE`:

```
loadbearer.exe run --no-gpu --plain --duration short ^
  --target-dir "%ProgramData%\loadbearer" ^
  --output "%ProgramData%\loadbearer\%COMPUTERNAME%.json" ^
  --fail-under C
```

PDQ marks that step **failed**, which is the point — the machines
needing attention surface in the deployment report without anyone
parsing JSON, and you can build a collection from them. It stays
distinct from `1`, so "this machine is slow" never looks like "this run
broke".

It's opt-in for that reason. Without it a low grade is still a
successful run and still exits `0`; don't add it to a sweep whose
purpose is data collection, or a third of your estate will show up as
deployment failures.

A run that grades nothing — `--only network`, say, which reports 0/F by
construction — is not judged at all and says so on stderr, rather than
reporting a threshold breach that didn't happen.

### Partial runs

**Changed in 1.3.0.** A failure in a component that doesn't feed the
grade (`network`, `gpu`) or in the `--net-target` link probe no longer
ends the run. It's recorded in the result file's `notes` and skipped.

This matters on a locked-down estate: endpoint protection that refuses
the loopback socket the `network` component needs used to throw away an
otherwise complete CPU, memory and disk assessment. A *graded*
component failing still fails the run, and every component being
skipped is still a failure.

The exit code changed with it — **a run whose `--net-target` probe
failed used to exit `1` and now exits `0`**, because the run itself
succeeded. If you scripted against that, read `notes` instead:

```
jq -r 'select((.notes // []) | length > 0)
       | [.machine.hostname, (.notes | join("; "))] | @tsv' fleet/*.json
```

`select(.notes)` on its own isn't enough: an empty array is truthy in
jq, so it would also match runs that had nothing to report. loadbearer
omits the field rather than writing `[]`, but a file that's been through
other tooling might not.

Treat a result carrying `notes` as complete but *partial* rather than
as clean data — it's still comparable for the components that ran.

## The scratch file

The disk benchmark creates `.loadbearer-scratch.<pid>` in `--target-dir`
(1 GiB at `normal`, ~512 MiB at `short`), reuses it for every disk
subtest, and **deletes it on a normal exit**. A step that is hard-killed
— PDQ timeout, `TerminateProcess`, a reboot — leaves it behind.

The **next** `loadbearer run` against the same directory sweeps it: on
start-up the disk benchmark removes any `.loadbearer-scratch.<pid>` that
belongs to a different PID and hasn't been modified in 20 minutes (so a
concurrent run is never disturbed), and records a note when it does. So
on a recurring schedule the orphan is reclaimed automatically.

If a machine might not run `loadbearer` again for a while, add a cleanup
step to the package to get the space back immediately:

```
del /q "%ProgramData%\loadbearer\.loadbearer-scratch.*" 2>nul
```

## Signing, SmartScreen and Smart App Control

Release `.exe`s are Authenticode-signed with a **Certum Open Source Code
Signing** certificate (cloud-held, via SimplySign) — but by the maintainer,
by hand, shortly after each release publishes, not by CI. Certum's cloud
certificate has no unattended-signing API, so a release can be briefly
unsigned right after it's tagged; check a given download with
`Get-AuthenticodeSignature` rather than assuming either way. See
[CODE_SIGNING_POLICY.md](https://github.com/issinoho/loadbearer/blob/main/CODE_SIGNING_POLICY.md).

| Control | Behaviour |
| --- | --- |
| **SmartScreen** | Unsigned: "Unrecognised app" on the first interactive launch — *More info → Run anyway*, or `Unblock-File`. Signed: still not instant — this is an OV certificate, so the prompt eases as download reputation accrues rather than clearing immediately. Neither blocks a SYSTEM-context deploy. |
| **WDAC / AppLocker** | Honour explicit rules. Once signed, add a **publisher** rule for the Certum certificate; otherwise (or as a fallback) a **file-hash** rule for `loadbearer.exe` — hash from the release's `SHA256SUMS` (it lists the bare `loadbearer.exe` hash, not just the archive) or `Get-FileHash`. Hash rules work on an unsigned binary. |
| **Smart App Control** | Blocks any binary that isn't signed **and** known-good to Microsoft's reputation service — "An Application Control policy has blocked this file". **No allow rule, no hash exception applies to an unsigned build.** SAC is on by default on clean Windows 11 installs. A signed build clears the "signed" half of the check immediately. On a SAC estate ahead of that: deploy from a context SAC doesn't gate, use machines without SAC, or build from source. |

For provenance when vetting a build, verify the release archive with
`gh attestation verify <file> --repo issinoho/loadbearer` (trust root is
GitHub's Sigstore, no certificate needed). This stays valid for the Linux
tarball for the life of the release, but stops matching the Windows `.zip`
once it has been re-signed — signing changes its bytes, so the attestation
CI made for the original unsigned archive no longer applies; the
Authenticode signature is the trust anchor for that file instead.
`SHA256SUMS` also carries a detached GPG signature from a project-dedicated
key (fingerprint and import instructions in
[CODE_SIGNING_POLICY.md](https://github.com/issinoho/loadbearer/blob/main/CODE_SIGNING_POLICY.md)),
present for as long as `SHA256SUMS` matches what CI built — same caveat,
removed rather than left stale once the Windows re-sign regenerates it.
loadbearer
is also listed on
[Tiny Tool Town](https://www.tinytooltown.com/tools/loadbearer) — its
intake checks that the linked repository is real, carries an OSI licence
(MIT here), and has a README. That is a directory listing, not an audit;
the attestation, the checksums, and the rules above are what actually
gate execution.

## Do not put these in a package

| Command | Why not |
| --- | --- |
| `loadbearer net-server` | Binds `0.0.0.0:47913` and **listens forever** — it's the server half of the manual link test, not a fleet task. |
| `loadbearer run --net-target HOST:PORT` | Makes an outbound connection to another host. Fine for a deliberate two-machine link test, wrong for a broadcast deploy — and pointing an estate's worth of machines at one `net-server` measures the contention between them, not any of their links. (From 1.3.0 a probe that can't connect no longer fails the run, so this is a data-quality and traffic argument rather than a reliability one.) |
| `loadbearer soak` / `run --soak` | Pins every core for 60–120 s. Useful on a single laptop you're assessing; a fleet-wide thermal event is not. |

## Collecting the results

Once the `.json` files are in a share, treat them as a corpus.

### Keep every run, not just the latest

**`--output` is a single slot, deliberately.** `--skip-if-newer-than` reads
the mtime of that one file and nothing else — there is no state file and no
registry key, which is what lets `loadbearer` leave nothing behind. So the
local path has to be identical on every run for the gate to work at all.
Timestamp it and the file never pre-exists, the gate never fires, and every
sweep re-benchmarks every machine. Nothing errors; the flag just quietly
stops doing anything.

Which means each machine keeps only its most recent result — and if the copy
in the share is also `PC-01.json`, so does the share. A run then survives
only if something read it before the next sweep replaced it.

So name the **central** copy per run rather than per machine:

```
\\fileserver\loadbearer\PC-01\2026-09-10T1147Z.json
```

In PDQ that's the Pull File destination. Under Intune there is no such
step and the script does the copy itself — see
[Intune, and anything else with no "pull file" step](#intune-and-anything-else-with-no-pull-file-step).
Use a sortable form —
`Get-Date -Format yyyy-MM-ddTHHmmZ` — rather than `%date%`, which is
locale-dependent and on a UK machine contains slashes.

Nothing downstream minds. `loadbearer compare` and `jq` take the paths you
hand them, and
[loadbearer-fleet](https://github.com/issinoho/loadbearer-fleet) identifies
machines from what is *inside* each document and keys every run by its
SHA-256 — so filenames are free, a folder per machine is fine, and the same
run copied twice under two names is still one run rather than two.

What this costs is files. A result is roughly 40 KB, so a thousand machines
reporting weekly is about 52,000 files and 2 GB a year. Two things worth
knowing before that becomes a surprise:

- **A folder per machine** keeps it navigable and avoids one directory with
  tens of thousands of entries in it.
- **`loadbearer-fleet` re-reads and re-hashes every document on every
  scan** — that is what makes indexing idempotent by content — so the
  *total* file count, not the folder layout, sets what a scan costs. Its
  `archive_dir` keeps the same history gzipped at about a fifth of the size,
  and a run it has already indexed stays in the index after the file is
  gone. So a retention policy on the share is safe once it has been read.

> **Wildcards need a shell that expands them.** `loadbearer` takes file
> paths, not patterns, and doesn't expand `*` itself — nor does `jq`. In
> `bash` / WSL / Git Bash the shell does it for you and the commands
> below work as written. In **PowerShell or `cmd` they don't**:
> `loadbearer compare fleet/*.json` fails with "The filename, directory
> name, or volume label syntax is incorrect". In PowerShell, expand the
> list yourself:
>
> ```powershell
> loadbearer compare (Get-ChildItem fleet/*.json | ForEach-Object FullName)
> ```
>
> Fleet-wide analysis is an admin-workstation job rather than a deploy
> step, so pick whichever shell you're comfortable in — just don't hand
> a bare pattern to either tool.

```
# rank a fleet, or diff a refresh candidate against the incumbents
loadbearer compare fleet/*.json

# just the headline per machine
jq -r '[.machine.hostname, .overall.score, .overall.grade] | @tsv' fleet/*.json

# keyed on the serial rather than the hostname, so a renamed or reimaged
# machine still lines up with its own history (1.3.0+)
jq -r '[.machine.identity.serial // .machine.identity.machine_id // .machine.hostname,
        .timestamp, .overall.score, .overall.grade] | @tsv' fleet/*.json

# group by a tag — machine count and mean score per site, department, ring.
# Machines missing the tag group under "(untagged)" rather than a blank key.
jq -s -r 'group_by(.tags.site // "(untagged)")[]
          | [(.[0].tags.site // "(untagged)"), length,
             ([.[].overall.score] | add / length | round)] | @tsv' fleet/*.json

# machines that graded below par, for a refresh conversation
jq -r 'select(.overall.score < 700)
       | [.machine.identity.serial, .machine.cpu_model, .overall.grade] | @tsv' fleet/*.json

# build a house baseline from the machines you consider "par", then
# re-grade everything against it without re-running anything
loadbearer baseline fleet/dell-7420-*.json --name our-standard > our-standard.toml
for f in fleet/*.json; do loadbearer score "$f" --baseline our-standard.toml --json; done
```

`score` preserves `tags`, `notes` and the machine inventory, so a
re-graded corpus keeps everything you group and filter by.

The result files keep the full raw metrics, so they can be re-scored
against a new baseline or curve at any time (see
[The Baseline](The-Baseline#re-scoring-without-re-running)) — you don't
need to redeploy to change how the fleet is graded.

## The diagnostic log

Every run also writes a plain-text diagnostic log
(`%LOCALAPPDATA%\loadbearer\loadbearer.log` by default, or point it
somewhere predictable):

```
loadbearer.exe run --no-gpu --plain --duration short ^
  --target-dir "%ProgramData%\loadbearer" ^
  --output "%ProgramData%\loadbearer\%COMPUTERNAME%.json" ^
  --log-file "%ProgramData%\loadbearer\%COMPUTERNAME%.log"
```

Pull it alongside the `.json` only from the machines that failed the
step or graded oddly — it records the resolved settings, every subtest
result, the GPU / disk / OpenCL fallbacks, and the error, so you can see
*why* one machine differs without reproducing it by hand. Add
`--log-level debug` for per-subtest detail. `--no-log` disables it
entirely if your policy forbids the extra file. See
[Configuration](Configuration#diagnostic-logging).

## What a run touches

- **WMI and COM, one exception (1.11.0+):** loadbearer uses no WMI and no COM, with
  one exception. Only with `--collect security`, only on Windows and only when
  the run is **elevated** (a deploy tool or scheduled task running as SYSTEM is),
  it reads BitLocker's state through WMI: four properties of
  `Win32_EncryptableVolume` (`DriveLetter`, `ConversionStatus`,
  `ProtectionStatus`, `EncryptionMethod`), of the system volume only. No volume
  ID, key protector or recovery information, and no other volume. It runs on a
  thread of its own and gives up after ten seconds; unelevated, or if WMI gives
  no answer, the part is simply absent. Still no child process. See
  [PRIVACY.md](https://github.com/issinoho/loadbearer/blob/main/PRIVACY.md#collected-only-when-asked-for).
- **Writes:** the scratch file and the `--output` file under
  `--target-dir`, plus a diagnostic log (default `%LOCALAPPDATA%`,
  `--log-file` to place it, `--no-log` to suppress it). Nothing else on
  disk, nothing in the registry.
- **Network:** none unless you pass `--net-target` (a link test, to a host you name) or `--upload` (from 1.8.0), which posts the
  result — and, from 1.9.0, a status record when a run is skipped — to the
  server you name. The `network` component is loopback (`127.0.0.1`) only.
- **Privilege:** none required. Runs fine as a standard user or as
  SYSTEM. Only the BitLocker read above needs an elevated run.
- **Processes:** none spawned.
- **Persistence:** none. It runs and exits.
- **Reads:** machine inventory only — CPU, RAM, disks, GPU, and (on a
  laptop) the battery's charge / health / cycle count via the OS power
  interface. From 1.3.0 also the machine's firmware identity: on Windows
  the read-only `MachineGuid` registry value under
  `HKLM\SOFTWARE\Microsoft\Cryptography` and the SMBIOS table via
  `GetSystemFirmwareTable`; on Linux `/etc/machine-id` and
  `/sys/class/dmi/id/`. No WMI for this (the one exception is above), no `wmic`, no child process. All of it
  lands in the `--output` JSON's `machine` block.
  A machine running **on battery** during the sweep is flagged in the
  report — its clocks may be power-capped, so prefer scheduling the run
  when the fleet is docked. From 1.7.0 also the power plan and mode
  (`PowerGetActiveScheme`, `PowerRead*ValueIndex`, and the power-mode
  values under `HKLM\SYSTEM\CurrentControlSet\Control\Power\User\PowerSchemes`)
  or, on Linux, the platform profile and cpufreq settings under `/sys`.
  From 1.9.0 also the OS build and edition (four read-only values under
  `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion`, or `/etc/os-release`)
  and the memory layout (Memory Device entries of the same SMBIOS table; on
  Linux `/sys/firmware/dmi/tables/DMI`, root-only). No module serial number or
  part number. Only with `--collect`: uptime, whether the run is elevated, and
  firmware mode, Secure Boot, TPM and disk encryption: dm-crypt state on Linux by
  ordinary reads, and on Windows, from 1.11.0, BitLocker's state through the WMI
  read above, on an elevated run only. Never otherwise.
- **Identifying data:** the result file therefore contains the machine's
  serial number and firmware UUID. That's the point — it's what makes a
  sweep correlatable — but it also makes the file a machine fingerprint
  tied to a specific physical unit, and through an asset record
  potentially to a person. Handle the share accordingly, and see
  [PRIVACY.md](https://github.com/issinoho/loadbearer/blob/main/PRIVACY.md).
  There's no flag to suppress it selectively; strip `machine.identity`
  if you need a result file without it.
