# Benchmark Methodology

Every subtest follows the same shape: run a workload for a fixed
wall-clock **budget**, count how much work it completed, and report a
rate. This "fixed time, measure throughput" approach keeps a subtest
well-scaled whether the machine is a netbook or a workstation — nothing
has to be pre-sized to the hardware, and a slow machine doesn't sit
there for minutes on a fixed amount of work.

Each subtest is run a number of **timed iterations** (plus one or two
discarded warmup iterations). The **median** iteration is the value that
gets scored; the coefficient of variation across iterations becomes the
`high` / `medium` / `low` confidence flag (see
[Scoring & Grades](Scoring-and-Grades#confidence)).

Single-threaded subtests (all of memory; CPU single-core, hash,
compress) run each iteration on a throwaway thread **pinned to one
core**, so a hybrid CPU's scheduler can't move the measurement between a
performance and an efficiency core mid-run — see
[Accuracy Notes](Accuracy-Notes#hybrid-cpus-pe-cores-biglittle).

## Duration presets

`--duration` picks the budget, the iteration count, and a workload-size
multiplier:

| Preset | Budget / iteration | Warmup + timed | Working-set scale | Rough wall-clock |
| --- | --- | --- | --- | --- |
| `short` | 350 ms | 1 + 3 | 0.5× | ~10 s per benchmark |
| `normal` (default) | 800 ms | 1 + 5 | 1.0× | ~30 s per benchmark |
| `thorough` | 1500 ms | 2 + 9 | 2.0× | ~2 min per benchmark |

`--runs N` overrides just the timed-iteration count. A noisy result
(low confidence) is almost always fixed by moving up a preset.

## CPU

Eight subtests. All rates are relative measures — the absolute op-counts
below are labels, and since the baseline is captured with the same
kernels, the ratio is what matters.

| Subtest | Unit | What it does |
| --- | --- | --- |
| Integer, single-core | Mops/s | Eight independent LCG/xorshift accumulator lanes (multiply, add, shift-xor, multiply, rotate, xor). Eight lanes so the measurement reflects pipeline **throughput**, not the latency of one dependency chain. |
| Integer, all cores | Mops/s | The same kernel on every logical CPU at once, rates summed. |
| Float, single-core | MFLOP/s | Eight lanes of `x * c1 + c2` — a plain multiply and add, **no FMA**, so it measures the portable SSE2 path unless you build with `target-cpu=native`. |
| Float, all cores | MFLOP/s | The float kernel on every logical CPU, summed. |
| BLAKE3 hash | MiB/s | `blake3::hash` over a fixed 1 MiB buffer, repeatedly. Exercises the SIMD hash path. |
| DEFLATE compress | MiB/s | zlib/DEFLATE level 6 over a 256 KiB buffer that is roughly half repeated words (compressible) and half random. Input bytes consumed per second. |
| AES-256-GCM encrypt | MiB/s | AES-256-GCM over a 256 KiB buffer, encrypted in place. RustCrypto's `aes-gcm` uses AES-NI + CLMUL at runtime where the CPU has them, so a chip missing that hardware — and one with the wider VAES of newer parts — both show up. |
| SHA-256 hash | MiB/s | SHA-256 over a 256 KiB buffer. Uses the SHA instruction-set extension where present (Intel from Ice Lake / Goldmont, AMD from Zen); a chip without it falls back to software and scores a fraction of the baseline. |

**All-core subtests** spawn one OS thread per logical CPU
(`std::thread::available_parallelism()`), run the single-core kernel on
each for the budget, and sum the per-thread rates. On an 8-thread
machine you'd expect the multi figure to land somewhere between 4× and
8× the single figure depending on how many physical cores there are and
how hyperthreading and turbo behave under all-core load — that spread
is a real property of the chip.

**Build flags matter here.** The integer and float kernels compile to
whatever vector width the target allows. A default x86 build is SSE2
(2-wide f64); `RUSTFLAGS="-C target-cpu=native"` lets them use AVX2 or
AVX-512 where present, which raises the absolute numbers. On Apple
Silicon / Arm a default build already uses NEON and there is no wider
tier, so a plain release build is the native one. Only compare builds
made the same way — see [Accuracy Notes](Accuracy-Notes#build-flags).
The `aes_gcm` and `sha256` subtests use the CPU's AES / SHA instructions
on x86 but **not** on Arm (the build doesn't pull in the Arm crypto
backends), so on Apple Silicon those two read low — a property of
loadbearer, not the chip.

**Thread-scaling curve (informational, 1.2.0).** For each power-of-two
thread count strictly between 1 and the logical CPU count —
`int_scale_2`, `int_scale_4`, `int_scale_8`, … — loadbearer also runs
the integer kernel at that many threads and reports the aggregate
Mops/s. With `int_single` (1) and `int_multi` (all) these are the
endpoints and midpoints of a scaling curve: you can see where
throughput stops climbing (SMT siblings adding little, an efficiency-core
tier, or a turbo/thermal wall). Shown as "informational (not graded)",
`"scored": false` in the JSON — there is no baseline anchor for them.

## Memory

Five subtests; single-threaded except the all-core read.

| Subtest | Unit | What it does |
| --- | --- | --- |
| Sequential read | GiB/s | Sums a large buffer with eight independent accumulators, letting the compiler vectorise. |
| Sequential write | GiB/s | Fills the buffer with a loop-varying value. |
| Copy (memcpy) | GiB/s | `copy_from_slice` from one buffer to another, reported as payload bytes moved (the memcpy convention — not counting the read and write halves separately, as the STREAM triad does). |
| Sequential read, all cores | GiB/s | The read kernel on every logical CPU, each on its own buffer (the single-thread size split across the threads, at least 32 MiB each so it clears any per-core slice of a shared L3), rates summed. The threads fill their buffers and then start the timed read together at a barrier, so a thread that finished filling early can't measure part of its window against a not-yet-loaded machine. Captures whether the memory subsystem scales past one or two cores — many dual-channel laptops top out almost immediately, so this figure is barely above the single-thread one; a machine with more channels or a stronger controller pulls well ahead. |
| Random access latency | ns | A pointer chase around a single random cycle. |

**Working-set size.** The bandwidth buffers are 256 MiB at `normal`
(scaled by the preset multiplier), which is far past any consumer
last-level cache, so the numbers reflect DRAM rather than cache. On a
machine with little RAM the buffer is capped at RAM/8 (floor 16 MiB)
and a note is recorded, since a capped buffer may partly fit in cache.

**Latency** builds a random permutation of the buffer that forms a
single cycle covering every slot (Sattolo's algorithm), then walks it:
`p = cycle[p]`, repeated. Each step depends on the previous one, so the
CPU can't pipeline them and can't prefetch — you get true load-to-use
latency, including a TLB miss on most steps because the working set far
exceeds TLB coverage. The walk cursor persists across timed batches so
it keeps moving through the whole array instead of re-treading a
cache-resident prefix. A typical DDR4 laptop lands around 90–130 ns; an
LPDDR5 / desktop machine lower.

The single-thread bandwidth subtests measure one core against DRAM; the
all-core read measures aggregate bandwidth. A machine can be strong on
one and weak on the other, which is why both are reported.

**Cache-latency ladder (informational, 1.2.0).** `lat_l1`, `lat_l2`,
`lat_l3` run the same Sattolo pointer chase over **fixed** working sets
— 16 KiB, 256 KiB, 6 MiB — that most often land in L1, L2 and L3
respectively (real cache sizes vary, hence the `~` in the labels and the
informational status). `lat_loaded` runs the DRAM-sized chase while the
other cores stream reads over their own out-of-cache buffers, i.e.
latency under memory-controller contention, which tracks real-world feel
better than the idle number. All four are `"scored": false`.

## Disk

The four **scored** subtests all run at **queue depth 1** (one
outstanding I/O at a time), single-threaded.

| Subtest | Unit | What it does |
| --- | --- | --- |
| Sequential write | MiB/s | Writes the whole scratch file in 1 MiB chunks, then `fsync`. The fsync is included, so this is *durable-write* throughput. |
| Sequential read | MiB/s | Reads the whole scratch file back in 1 MiB chunks. |
| Random 4K read | IOPS | 4 KiB reads at uniformly random 4 KiB-aligned offsets. |
| Random 4K write | IOPS | 4 KiB writes at random offsets, with an `fsync` every 64 writes. |

**Cache bypass.** Reads and random I/O use unbuffered I/O — `O_DIRECT`
on Linux, `FILE_FLAG_NO_BUFFERING` (plus `FILE_FLAG_WRITE_THROUGH` for
writes) on Windows — through 4096-byte-aligned buffers, so the numbers
reflect the device and not the OS page cache. A one-block probe read
confirms the filesystem actually honours it; if it doesn't (some
network and overlay filesystems reject `O_DIRECT`), loadbearer falls
back to buffered I/O, calls `posix_fadvise(DONTNEED)` where it can, and
records a note that the read figures may be cache-influenced. macOS has
no unbuffered path wired up at all, so a run there always takes that
buffered fallback — its disk-read figures are page-cache-influenced, and
the note says so.

**The scratch file** (`.loadbearer-scratch.<pid>` in `--target-dir`,
1 GiB at `normal`) is created once, filled with pseudo-random bytes so
filesystem-level transparent compression can't shortcut it, reused by
every subtest, and deleted when the run finishes. A run hard-killed
(`SIGKILL`, `TerminateProcess`, a reboot) can leave one behind; a normal
`q`-cancel does not. The next run against the same directory sweeps any
`.loadbearer-scratch.*` that isn't this run's and hasn't been modified
in 20 minutes (so a concurrent run is never touched), and notes that it
did.

**Queue depth 1** means these are latency-bound numbers, not the
peak-throughput figures a QD32 tool like `fio` or CrystalDiskMark
reports. QD1 random 4K is still very discriminating between storage
classes — an NVMe SSD does roughly 10–20k IOPS QD1, a SATA SSD
7–10k, a spinning disk 100–200 — it just isn't the big number on the
box. See [Accuracy Notes](Accuracy-Notes#queue-depth).

**Don't point `--target-dir` at a RAM disk.** On Linux, `tmpfs` accepts
`O_DIRECT` as a no-op, so a scratch file there measures memory
bandwidth and reports it as disk. loadbearer detects a `tmpfs`/`ramfs`
target on Linux and records a note; on other platforms it can't, so
that one's on you.

**Deep-queue random I/O (informational, 1.2.0).** `rand_read_qd` and
`rand_write_qd` run `min(32, 4 × threads)` worker threads, each doing
its own QD1 random 4 KiB stream against the shared scratch handle
(positional `pread`/`pwrite`, no shared cursor), and sum the IOPS. It's
a thread-pool approximation of a deep queue, not true async QD32 — but
it's enough to tell an NVMe drive that scales with outstanding I/O from
one that doesn't. `"scored": false`; a note records the worker count.

## Network

Four subtests, **loopback only** — every connection is to `127.0.0.1`,
so nothing leaves the machine. This measures the network *stack*:
syscall overhead, the kernel's TCP/UDP processing, memory copies, and
how quickly the scheduler wakes the other end. It is **not** a
measurement of any NIC, cable, or wifi link.

**Network is scored and shown, but not folded into the overall grade**
(see [Scoring & Grades](Scoring-and-Grades#4-overall-score)). Loopback
performance depends heavily on the OS — Windows has no in-kernel
loopback fast path, so its numbers are several times lower than Linux on
the same silicon — and on any security tooling: an EDR that inspects
loopback packets (measured on a CrowdStrike-managed machine) adds tens
of microseconds per `send`/`recv`, dropping UDP packet-rate ~15× and
adding erratic run-to-run variance. None of that is the hardware, so it
doesn't belong in a hardware grade.

| Subtest | Unit | What it does |
| --- | --- | --- |
| TCP throughput, single stream | GiB/s | One connection; the client blasts 256 KiB writes while a reader thread drains the socket. Because a full socket buffer blocks the writer, the rate is real end-to-end loopback throughput, not just how fast `write` returns. |
| TCP throughput, all streams | GiB/s | One connection per logical CPU, each on its own client and drain thread, rates summed. On a machine with few physical cores this doesn't climb much above the single-stream figure — both ends of every connection need CPU, and that contention is the point. |
| TCP round-trip latency | µs | 64-byte request/response ping-pong with `TCP_NODELAY`; exactly one message in flight, so it captures the full `write` → loopback → scheduler wakeup → `read` → reply round trip. |
| UDP send rate | Kpps | Blast 64-byte datagrams at a draining server and count the **successful** `send` syscalls per second — per-packet overhead. Failed sends (buffer pressure) are not counted. |

Each subtest spins up its server on a background thread bound to an
ephemeral port, runs for the subtest's time budget, then tears the
server down (connection close, or a stop flag for the connectionless
UDP case) before returning.

Loopback network is noisier than the other components — the server and
client threads compete for the same cores, and any background load
shows up immediately. Expect `medium` / `low` confidence on `short`
runs; `--duration thorough` settles it.

### The link test

`loadbearer run --net-target HOST:PORT` adds an **ungraded** measurement
of the real path to another machine. Run `loadbearer net-server` there
first (it listens on `0.0.0.0:47913` by default, TCP + UDP), then:

```
# on the target machine
loadbearer net-server

# on the machine under test
loadbearer run --net-target 192.0.2.10:47913
```

The client connects and measures three things over ~1 s each — TCP
upload throughput, TCP round-trip latency, UDP send rate — and reports
them in their own block and in the result JSON's `link` field. This is
a property of the network between the two hosts, not of either one, so
it is deliberately excluded from scoring, from the `raw`/`components`
sections, and from `loadbearer compare`.

## GPU

Two subtests, via **OpenCL**:

| Subtest | Unit | What it does |
| --- | --- | --- |
| FP32 compute (FMA) | GFLOP/s | Each work-item runs a long chain of `fma` on four independent `float4` accumulators (enough instruction-level parallelism to saturate the FP units without depending on latency). The iteration count is calibrated on the fly so a launch runs ~8 ms; launches are counted against the time budget. |
| VRAM read bandwidth | GiB/s | A grid-stride kernel sums a large `float4` buffer (256 MiB at `normal`, capped at VRAM/4 and the device's max allocation). One launch = one full pass over the buffer. |

**The strongest GPU is chosen automatically**: a discrete device (one
that doesn't report `CL_DEVICE_HOST_UNIFIED_MEMORY`) beats an integrated
one, then it's compute-units × clock. `loadbearer info` shows which
device was picked.

**Runtime-loaded, never linked.** The OpenCL ICD loader (`OpenCL.dll` /
`libOpenCL.so.1`) is `dlopen`ed. A machine with no OpenCL runtime, or no
GPU device, has no `gpu` component and the binary is otherwise
unaffected — there is nothing to install. `loadbearer run --only gpu` on
such a machine is a clear error, not a silent no-op. On Windows the
loader is taken **only from `System32`** (`LOAD_LIBRARY_SEARCH_SYSTEM32`)
— never the executable's directory, the working directory, or `%PATH%` —
so an `OpenCL.dll` planted next to the binary can't be loaded.

**`--no-gpu`** turns the whole thing off for the process, including the
probe that `loadbearer info` runs, so OpenCL is never touched at all.
For a fleet rollout where a stale ICD loader (left behind by an
uninstalled driver) might stall device enumeration, deploy with
`--no-gpu` or `--only cpu,memory,disk`.

**Not in the overall grade** (see [Scoring & Grades](Scoring-and-Grades#4-overall-score)).
GPU is optional hardware; folding a discrete card against an integrated
one into the grade would drown out the CPU / memory / disk answer that
most comparisons are after. It is scored, shown, stored in the result
JSON, and used by `compare` — but it never moves the letter.

These are relative microbenchmarks: a fused-multiply-add loop and a
streaming read, not a shader workload, an ML kernel, or a game. They
rank GPUs; they don't predict frame times.

## Clock & power telemetry

New in **1.2.0**. For the length of the benchmark pass a background
thread samples, every 250 ms:

- **CPU clock** — the mean reported frequency across logical CPUs, via
  `sysinfo` (all platforms).
- **Package power** — Intel RAPL (`/sys/class/powercap/intel-rapl:0`)
  energy deltas, Linux only, where the counter is readable.

The result file gains an optional `telemetry` block: start / end / min /
max / mean MHz, mean package watts where available, sample count, and a
`thermal_limited` flag — set when the mean of the last quarter of the
clock samples is 92% or less of the mean of the first quarter, with at
least 8 samples. A plain / TUI run prints a one-line
`Clocks 3.8→3.4 GHz (min 3.3) · steady` (or `· thermally limited`)
summary; a thermally limited run also annotates the "vs typical
hardware" block.

It's **metadata, never a grade input** — it only tells you whether to
trust the burst numbers. `--no-telemetry` disables the sampling
entirely. macOS exposes neither clock nor power without elevated
privileges, so there `telemetry.source` is `"unavailable"` and the
fields are zeroed.

## Battery

Not a benchmark — an inventory read. On a machine with a battery,
`loadbearer` reads the OS power-supply interface (sysfs on Linux, the
battery IOCTL on Windows) once, at inventory time, and records:

| Field | Meaning |
| --- | --- |
| **Charge** | State of charge, 0–100 %, and whether the pack is charging / discharging / full. |
| **Health** | Present full-charge capacity as a fraction of the pack's **design** capacity — `energy_full / energy_full_design`. New pack ≈ 100 %; a worn one is lower. `unavailable` when the platform exposes no design capacity to divide by. |
| **Cycles** | Charge/discharge cycle count, where the controller reports it. |
| **Voltage / Temperature / Technology / Vendor / Model** | As reported; any the platform omits are left out. |

`loadbearer info` prints the full set. A `run` prints a `BATTERY` block
with a one-line wear verdict (`as-new` / `healthy` / `worn` / `degraded`
/ `failing`, banded on the health percentage). Whether the run was **on
battery power** is the [`POWER` block](#power-settings)'s business from
1.7.0; before that the `BATTERY` block carried the note.

**Not in any grade.** Battery wear is a property of a consumable part,
not of the silicon under test — like `network` and `gpu`, it is measured,
shown, and stored in the result JSON's `machine.battery`, but it never
moves a letter. A machine with **no battery** (desktop, server, most VMs)
shows none of the above; nothing is skipped or errored, the section is
simply absent.

## Drive health

**1.6.0+.** Also an inventory read, not a benchmark: the counters each drive
keeps about itself, in the result JSON's `machine.drives` and the **Drive
health** section of `loadbearer info`.

| Source | What it reads | Fields |
| --- | --- | --- |
| **NVMe** | The SMART / Health Information log page (02h) | Power-on hours, power cycles, unsafe shutdowns, percentage of rated endurance used, available spare, data written, media errors, critical-warning flags |
| **SATA** | The ATA **Device Statistics** log (04h): General Statistics and Solid State Statistics | Power-on hours, power cycles, data written, percentage of rated endurance used (SSDs) |

SATA deliberately doesn't use SMART attribute 9, the usual source of
"power-on hours": its unit is whatever the vendor chose — hours, minutes,
half-minutes. The statistics log is defined in hours. A drive that predates the
log (ACS-2, around 2011) reports nothing rather than a guess.

**Privileges.** On Windows the query is made with the drive opened for no
access, and an NVMe drive answers an ordinary user (SATA is untried there). On Linux `/dev/nvmeN` and `/dev/sdX` are
root-only by default, so an unprivileged run leaves `machine.drives` out;
removable devices are skipped. Checked against `nvme smart-log` and
`smartctl -l devstat` on Windows NVMe, Linux NVMe and Linux SATA; Windows SATA
has not yet been tried on hardware.

**Hours that measure working time.** Some SATA SSDs stop counting in their
low-power idle states, so their hours record time spent working rather than
time powered — one laptop's SanDisk reported 175 hours over 4,314 power cycles
and 17 TB written. A drive averaging under fifteen minutes per power cycle is
marked *likely undercounted*.

Not graded, for the same reason battery health isn't: it describes a part, not
the silicon under test.

## Machine age

**1.6.0+.** Nothing on a PC records when it was built, so `loadbearer` reasons
from what does carry a date or a count, and the `AGE` block (an **Age**
section in `info`) says how far each piece goes:

- **The CPU's launch** — a floor. Every CPU generation has a launch date and a
  machine can't predate its CPU, so *built Jan 2023 or later, at most 3.8 years
  old*. Resolved to the generation from the model number, taking the earliest
  launch in it (desktop or mobile), so the floor stays true at the cost of a
  few months' precision. A CPU the table doesn't know — a Xeon, a Core 2 — gets
  no estimate rather than a guess.
- **The firmware date** — not a bound either way, since an update moves it
  forward. Within a year of the CPU's launch it is probably what the machine
  shipped with, and the block says the machine likely dates from about then;
  further out, it says the date doesn't narrow anything.
- **Use** — the first drive's power-on hours (see [Drive health](#drive-health))
  and the battery's cycle count. These measure how hard the machine has been
  used, not when it was made, and either part may have been replaced. Drive
  hours longer than the CPU has existed are called out: the drive came from an
  older machine, or its counter isn't reliable.

The result JSON carries it as `machine.age`, machine-readable for a fleet
collector: `cpu_launched` and `firmware_dated` as `YYYY-MM`, `max_age_months`,
`firmware_after_launch_months`, `firmware_likely_original`,
`drive_power_on_hours`, `drive_hours_undercounted` and `battery_cycles`, all as
of `as_of` (the run's month). A result file from before 1.6.0 has it derived
from its timestamp when shown. The launch table is data, not API — see
[Stability](Stability#not-covered--may-change-in-any-release).

## Power settings

**1.7.0+.** An inventory read, not a benchmark: what the run was allowed to
do. A laptop on battery or in a power-saving mode comes in slow for reasons
that have nothing to do with its hardware, so a run records the settings in
force — the `POWER` block, a **Power** section in `info`, and
`machine.power` in the result JSON.

| Platform | What it reads |
| --- | --- |
| **Windows** | Mains or battery and energy saver (`GetSystemPowerStatus`); the active power plan, by name and GUID; and for **plugged in** and **on battery** each, the Windows 11 power mode (Best power efficiency / Balanced / Best performance) beside the plan's minimum and maximum processor state and boost mode |
| **Linux** | Mains or battery (`/sys/class/power_supply`); the ACPI platform profile, which power-profiles-daemon and tuned-ppd set; the first CPU's cpufreq governor and energy-performance preference; whether turbo is on |

Windows keeps a separate value of every power setting for plugged in and on
battery, so both columns are shown whichever the machine was on. Linux has
no such split, so what's shown is the state in force now. The power mode
exists only under the Balanced plan, and is applied on top of the plan
without changing its figures — so a plan's "boost aggressive" can sit beside
Best power efficiency, which reins it in, and the processor and boost figures
are labelled as the plan's. No elevation needed on either.

**Held back.** The block's note names anything in force that would slow a
benchmark: battery power, energy saver, Best power efficiency, a maximum
processor state below 100%, boost or turbo off, a low-power platform
profile, or an energy preference of `power`. A `powersave` governor alongside
a preference is the normal intel_pstate / amd-pstate setup — the preference
does the work — so it only counts on a driver that has no preference.

**What it can't see.** Vendor tools that apply their own limits — Dell
Optimizer's thermal modes, Lenovo's Intelligent Cooling — don't appear in
either OS's settings, so a machine can be held back without the block saying
so. A low score with nothing held back is still worth a look at those.

In the result JSON: `source` (`mains` / `battery`), `energy_saver`, `plan`
(display text, in the OS's language), `plan_guid`, `plugged_in` /
`on_battery` (each `power_mode`, `min_processor_pct`, `max_processor_pct`,
`boost`), `platform_profile`, `governor`, `energy_preference`, `turbo`, and
`held_back` — the settings that would hold a benchmark back, battery power
aside, so a collector needn't repeat the rules. Its wording is descriptive;
see [Stability](Stability#not-covered--may-change-in-any-release).

## Run block and opt-in categories

**1.9.0+.** Inventory reads, not benchmarks, and none touches a measurement
or a grade; every field is optional, so the schema stays `loadbearer.result/1`.

**`run`.** A block on every result: `id`, a random ID generated fresh for each
run and derived from nothing (not the machine, the time or the results, so it
names one run and never the machine); `started_at`, when the benchmarks began;
and `duration_secs`. The clock starts after the unattended-run gates, so a
`--jitter` wait is not in it. The results summary ends with "took 7m 52s".

**`machine.os_detail`.** The OS release in pieces a collector can filter on:
`build` (Windows build with its update revision, e.g. `26100.2314`), `version`
(Windows display version such as `24H2`, or the os-release `VERSION_ID`),
`edition` (Windows edition such as `Enterprise`, or os-release `VARIANT_ID`)
and `distro` (os-release `ID`, Linux). `machine.os` and `machine.kernel` are
unchanged. `info` shows it on a **Release** row.

**`machine.memory`.** `slots`, `populated` and one entry per populated slot in
`modules`: `size_bytes`, `type` (`DDR5`, `LPDDR5`...), `form_factor`,
`speed_mts` (rated) and `configured_speed_mts` (what it is running at, below
the rated speed when the platform holds it back). `info` shows it on a
**Modules** row. Read from the SMBIOS table: on Windows with no elevation, on
Linux only as root (otherwise the block is absent). No module serial number,
asset tag, manufacturer or part number is read.

**`--collect` (opt-in).** Three things that describe one machine or its user,
so they are read only when named: `run --collect uptime,elevation,security`
(comma-separated or repeated), also accepted by `info` and, from **1.10.0**,
`soak`, or `collect = [...]` in the config file. The command line adds to the
file's list. **1.10.0+.** `soak` and `info` take `--config FILE` too, and read
only `collect` from it.

| Category | Adds | Contents |
| --- | --- | --- |
| `uptime` | `machine.boot` | `booted_at` (RFC 3339, UTC), `uptime_secs` |
| `elevation` | `run.elevated` | whether the run had administrator / root rights |
| `security` | `machine.security` | `firmware_mode` (`uefi` / `bios`), `secure_boot`, `tpm` (`present`, `version`), `disk_encryption` (`system_volume`, `method`; **1.11.0+** also `cipher`, `protection`) |

`run.collect` records what was asked for, which gives three states: **not
asked** (the name is not in `run.collect` and the block is missing), **asked
but unreadable** (the name is there and the block or field is missing; nothing
is guessed) and **read**. Nothing in a category is read, attempted or logged
unless it is named.

**1.11.0+. One exception to "no WMI, no COM".** loadbearer uses neither anywhere
else, and never starts a child process. But every documented way to read
BitLocker's state needs administrator rights, WMI or a child process, so on an
**elevated Windows run** made with `--collect security` it asks WMI's
`Win32_EncryptableVolume` for four properties (`DriveLetter`, `ConversionStatus`,
`ProtectionStatus`, `EncryptionMethod`) of the system volume only: no volume ID,
key protector or recovery information, and no other volume. It runs on a thread
of its own and gives up after ten seconds. Unelevated, or if WMI gives no
answer, there is no `disk_encryption` on Windows, as before, and nothing is
guessed. On Windows `system_volume` is `encrypted` (method `bitlocker`),
`not_encrypted` (BitLocker can say so outright) or `partly_encrypted` (encryption
or decryption in progress or paused), with an optional `cipher` (`xts-aes-128`,
`xts-aes-256`, `aes-128`, `aes-256`, the two `-diffuser` forms, or `hardware`) and
`protection` (`on` or `off`; off on an encrypted volume means BitLocker is
suspended). `info`, the results summary and the soak report show it as, for example, `encrypted (BitLocker, XTS-AES 256, protection on)`. Before 1.11.0 nothing was read on Windows. On Linux
only the root filesystem is looked at, and only for dm-crypt:
`system_volume` is `encrypted` (with `method`, e.g. `luks2`) or
`none_detected`, which means exactly "no dm-crypt under `/`". ZFS native
encryption, fscrypt, eCryptfs and self-encrypting drives are not looked for.
`info --json` prints the `machine` block, which has no place for `elevated`, so
with `--json` that one is not read.

**1.10.0+. In a soak document.** `soak --collect` puts `machine.boot` and
`machine.security` in the soak document's `machine` block, and adds an optional
`run` block holding only `collect` and `elevated` — a soak has no run ID or
timing. With nothing asked there is no `run` block and the document is as it
was; the schema stays `loadbearer.soak/1`.

## Soak (sustained load)

Every graded subtest is a burst — a few hundred milliseconds of timed
work. That measures a machine at or near its boost clocks. It says
nothing about what happens once the heatsink saturates and the CPU
package hits its sustained power limit (PL1), which on a thin-and-light
is typically 20–60 s into a real workload. Two laptops can post
identical burst numbers and then diverge by 30–40 % under a load that
lasts a minute.

`loadbearer soak` (standalone) and `loadbearer run --soak` (appended to
a full assessment) hold **every logical CPU** under a blended
integer + floating-point kernel for a fixed stretch — 90 s by default,
`--duration` / `--soak-duration` to change it (15–1800 s). The kernel
stays entirely in registers (no memory traffic): each lane threads an
LCG/xorshift integer chain and feeds part of its state into a
multiply-add FP chain, so neither half can be optimised away and the
execution units and the clock — i.e. the power draw — are what's under
test. A build with `-C target-cpu=native` uses wider vectors and pushes
the package harder still.

Once a second, loadbearer reads the summed work counter across all
threads (→ aggregate throughput for that interval) and the mean CPU
frequency (via `sysinfo`). From the series it derives:

| Figure | Meaning |
| --- | --- |
| **Peak** | The best rolling 3-sample throughput — an unthrottled few seconds, usually near the start. |
| **Steady** | The mean of the final quarter of the run. |
| **Retained** | `steady / peak`, as a percentage. **The number to compare.** |
| **Throttle onset** | The first time throughput drops below 95 % of peak *and stays there* for the rest of the run. `none` if it never does. |
| **Stability** | Coefficient of variation of the steady window. A high value means the machine is hunting around its power limit rather than holding a flat clock. |
| **Clock** | Peak vs steady mean frequency, as a corroborating signal. |

In an interactive `loadbearer run --soak` the phase has its own live
screen — a progress gauge, current throughput and clock, retained-so-far,
and a sparkline that grows a mark per sample. `q` skips the rest of the
soak and keeps the completed grade.

The result is **not scored** — retention is a real property but not a
speed, and not on the grade scale. It is shown in its own block, stored
in the result JSON's `soak` field (every per-second sample, plus the
derived figures), and `loadbearer compare` shows a `SUSTAINED LOAD`
block — absolute steady throughput and each machine's retained-vs-own-
peak — whenever every result file carries soak data. A machine that
holds 90 % of its peak for 90 s will out-work one that holds 65 %, even
if the second has the higher burst; that is exactly the distinction the
graded benchmarks can't see.

**Reading it.** A desktop or a well-cooled workstation should retain
95 %+ with no clear onset. A 15–28 W ultrabook commonly retains
70–85 % and shows an onset in the 15–40 s range. Below ~60 %, or a
steady-window CV above a few percent, points to an aggressive PL1 or a
cooling solution that's marginal for an all-core load. Run it on mains
power, not battery, and don't compare a soak taken with the vents
blocked to one taken on a stand.

**1.10.0+.** `loadbearer soak` also takes `--collect uptime,elevation,security`
and `--config FILE`, as `run` does; see
[Run block and opt-in categories](#run-block-and-opt-in-categories). **1.11.0+.**
With `--collect`, the soak's text report also has a `Collected on request
(--collect)` section under the machine line, with the same rows and wording as
`info`; anything asked for and not readable shows as `unknown`. Without it the
report is unchanged, and the JSON document is unchanged either way. `soak` uses
only the file's `collect` list, and `run --soak` is unchanged: it has the
run's own `run` block.
