# Accuracy Notes

loadbearer is a *relative* instrument. Every number it produces is only
as meaningful as the conditions it was measured under, and a comparison
is only valid between runs made the same way. This page is the list of
things that change a result and the things loadbearer deliberately
doesn't try to measure.

## Build flags

The CPU integer and float kernels compile to whatever vector width the
target CPU allows. A default `cargo build --release` targets the
portable **SSE2** baseline (2-wide `f64`) on x86. Building with:

```
RUSTFLAGS="-C target-cpu=native" cargo build --release
```

lets them use AVX2 or AVX-512 where the machine has them, which raises
the CPU numbers — sometimes substantially on the float and hash
subtests. On **Apple Silicon / Arm** a default build already uses NEON
and there is no wider tier, so a plain release build *is* the native
one; `aes_gcm` and `sha256` still read low there because the build
doesn't include the Arm crypto backends.

This is fine as long as **both machines you're comparing use the same
build.** The released binaries are portable builds; if you build native
on one machine, build native on the other too, or compare a released
binary against a released binary. `compare` doesn't check this — but the
result file records `config.build_isa` (`sse2` / `avx2` / `avx512` /
`neon`), so you can, and the "vs typical hardware" block flags an
AVX-or-wider build itself.

### `aes_gcm` also depends on the crypto library version

`build_isa` doesn't capture this one, because it isn't a compile flag:
the RustCrypto backend picks its AES path at *runtime*, and which paths
it knows about depends on the version of the `aes` crate linked in.

Up to `aes` 0.8 the x86 backend used **AES-NI**, one block per
instruction. From `aes` 0.9 it also takes the **VAES** paths, two or
more blocks per instruction, which roughly **doubles** measured
AES-256-GCM throughput on a CPU that has VAES — Intel Ice Lake / AMD
Zen 3 and later. Measured on an i7-1370P (Raptor Lake): 1664 → 3380
MiB/s, +103%, with the rest of the run unchanged.

Two consequences:

- Comparing an `aes_gcm` figure from a build with `aes` 0.8 against one
  from `aes` 0.9 tells you about the libraries, not the machines. Same
  rule as build flags: compare like with like.
- The embedded `reference-v1` anchor for `aes_gcm` was calibrated
  pre-VAES, so a VAES-capable machine scores high on that subtest
  against a stale reference. Only two of the seven baseline machines
  have VAES, so correcting it means re-running all seven rather than
  scaling the number — see [The Baseline](The-Baseline#it-is-a-small-sample).

Older CPUs are unaffected: with no VAES the backend falls back to
AES-NI and the figure is unchanged.

## Filesystem choice for the disk benchmark

- **Point `--target-dir` at the actual disk you care about.** The
  scratch file goes there.
- **Not a RAM disk.** On Linux, `tmpfs` accepts `O_DIRECT` as a no-op,
  so a scratch file on `/tmp` (if `/tmp` is `tmpfs`, which is common)
  measures memory bandwidth and labels it "disk". loadbearer detects a
  `tmpfs`/`ramfs` target on Linux and adds a note; on macOS/Windows it
  can't.
- **Unbuffered I/O support.** NTFS, ReFS, ext4, xfs and btrfs all
  honour `O_DIRECT` / `FILE_FLAG_NO_BUFFERING`. Some network,
  overlay, and encrypted filesystems reject it; loadbearer falls back
  to buffered I/O and records a note that the read figures may be
  cache-influenced. A buffered result is still useful for
  same-filesystem comparisons.
- **Free space.** A `normal` run needs ~1 GiB free in `--target-dir`
  (2 GiB at `thorough`); the run fails cleanly if there isn't enough.

## Thermals and background load

A thin laptop that throttles under sustained all-core load *is slower*
under sustained all-core load — that's a real property worth measuring,
and [`loadbearer soak`](Benchmark-Methodology#soak-sustained-load) is the
dedicated test for it (throughput retained vs the unthrottled peak). The
graded burst benchmarks, by contrast, want a clean, repeatable number
rather than a whatever-state-it-was-in one:

- Run on mains power, not battery (power profiles cap clocks).
- Let the machine cool between runs.
- Close other work — a browser doing background tabs will show up as
  variance.
- Use `--duration thorough`; the longer budget and larger iteration
  count average over short spikes.

The `low` / `medium` confidence flags exist precisely to tell you when
a result was jittery. A `low`-confidence component in the "Why" line
means "don't lean on this number" — re-run under better conditions.

Since **1.2.0** every run also samples CPU clock (and, on Linux, Intel
RAPL package power) on a background thread and prints a one-line
`Clocks 3.8→3.4 GHz (min 3.3) · steady` summary. If the late-run clock
mean falls to 92% or less of the early-run mean the run is marked
**thermally limited**, and the ["vs typical
hardware"](Model-Reference) block then adds a note that a low delta may
be the cooling, not the chip. This is a signal, not a grade input — the
`telemetry` block in the JSON carries the raw figures. `--no-telemetry`
turns the sampling off; macOS has no unprivileged clock/power source and
reports `source: "unavailable"`.

If a run was on battery, or had a power-saving setting in force — energy
saver, Best power efficiency, a capped processor state, a low-power
profile — the `POWER` block names it ("held back by …", **1.7.0+**; before
that, an "on battery power" note in the `BATTERY` block). Take that as a
prompt to plug in or change the setting and re-run before trusting the
grade. See [Benchmark Methodology](Benchmark-Methodology#power-settings).

## Queue depth

The **scored** disk random-I/O subtests run at **queue depth 1** — one
I/O outstanding at a time. This is a latency-bound measurement and
produces smaller numbers than a QD32 tool (`fio`, CrystalDiskMark, ATTO),
which measure how much parallel I/O the drive and its controller can
absorb.

QD1 was chosen for the grade because it's simple, single-threaded,
portable, and still cleanly separates storage classes (NVMe ≫ SATA SSD ≫
HDD for random 4K).

Since **1.2.0** there are also two *informational* rows — `rand_read_qd`
and `rand_write_qd` — that approximate a deep queue with several
concurrent QD1 workers (`min(32, 4 × threads)`) hitting one shared file
handle, and sum their IOPS. They are shown under the Disk component as
"informational (not graded)", carried in the result JSON with
`"scored": false`, and usable by `compare`, but they never touch a
score: the baseline has no anchor for them, and a thread-pool
approximation isn't a true async QD32. Use them to tell "this NVMe drive
scales with queue depth" from "this one doesn't"; for a real
high-queue-depth number for a database or busy server, benchmark that
workload directly.

## Hybrid CPUs (P/E cores, big.LITTLE)

On a CPU with two kinds of core — Intel 12th-gen and later, many ARM
SoCs — a performance core and an efficiency core can differ by 2× on
the same workload. If the OS scheduler moved a single-threaded
measurement from one to the other between timed iterations, the median
would be unstable and the confidence flag would read `low`. Measured on
a 13th-gen Intel laptop under Windows, that pushed single-threaded
memory-bandwidth CV to `±40–60%`.

loadbearer avoids this: every **single-threaded subtest** (all of
memory; CPU integer/float single-core, BLAKE3, DEFLATE) runs each
iteration on a throwaway thread pinned to one core — the fastest core by
rated frequency on Linux, the first reported core elsewhere. Every
iteration of a subtest therefore runs on the *same* core. All-core
subtests are left alone; they're meant to spread across everything.

One consequence: the single-core numbers reflect that one pinned core,
which on a hybrid chip is a performance core — the machine's best, which
is what you want for a "how fast is a core" figure.

The informational `int_scale_2` … `int_scale_N` rows (**1.2.0**, the
integer kernel run at each power-of-two thread count between the
single- and all-core endpoints) make the P/E split visible from a normal
run: aggregate throughput climbs steeply while the scheduler is filling
performance cores, then flattens as it spills onto efficiency cores or
SMT siblings.

## Security tooling (EDR)

An endpoint-detection agent — CrowdStrike, SentinelOne, Defender for
Endpoint, Carbon Black — hooks the kernel and inspects process, file
and network activity. Measured on a CrowdStrike-managed Windows 11
laptop:

- **Network.** Every loopback `send`/`recv` goes through the agent's
  Windows Filtering Platform driver. UDP packet-rate dropped ~15× versus
  Linux, TCP round-trip sat at a ~55 µs floor, and within-run variance
  was huge and erratic (the agent cutting in on some iterations). This
  is the main reason the **network component is not in the overall
  grade**.
- **Everything else.** A benchmark that pegs every core, does direct
  unbuffered disk I/O and opens raw sockets draws behavioural scrutiny,
  so CPU and memory subtests show somewhat elevated variance too. (The
  really large single-threaded swings first seen on that machine were
  core-migration on its hybrid CPU, not the agent — see above; those are
  now pinned out.)
- **Disk was fine.** The unbuffered-I/O path punched straight through to
  real device speed — the agent doesn't sit in that path the way it sits
  in the network path.

On a managed machine, prefer `--duration thorough`, run it a few times,
and read the confidence flags — they will be `medium`/`low` and that's
correct.

## Reproducibility

- `--seed N` fixes the pseudo-random data the workloads use (buffer
  contents, random offsets). Two runs with the same seed, machine and
  build differ only by measurement noise.
- Seeding does **not** freeze timings. Wall-clock rates always vary run
  to run with thermal and scheduling state; that's what the repeated
  iterations, the median, and the confidence flag handle.
- The default seed is fixed, so runs are already seed-stable unless you
  change it.

## What loadbearer does not measure

- **GPU graphics / video / ML.** The
  [GPU component](Benchmark-Methodology#gpu) covers FP32 compute and VRAM
  bandwidth via OpenCL — nothing about rasterisation, ray tracing,
  video decode, or tensor throughput. It needs an OpenCL runtime
  (shipped with every desktop GPU driver); no runtime or no GPU means no
  `gpu` component, and it never counts toward the overall grade.
- **The physical network link.** The `network` component is loopback
  only — the machine's network stack, not a NIC, cable or wifi radio.
  loadbearer makes no network calls unless you ask it to. The opt-in
  `loadbearer run --net-target` measures a real link between two
  machines, reported separately
  (see [Benchmark Methodology](Benchmark-Methodology#the-link-test)).
- **Anything in the overall grade about network.** Even the loopback
  `network` score is kept out of the overall — it's dominated by the OS
  and any EDR, not the hardware (see below).
- **Package temperature and fan behaviour.** The opt-in
  [soak test](Benchmark-Methodology#soak-sustained-load) infers
  throttling from a falling throughput and clock over a sustained
  all-core load; it reads no thermal sensor, and it runs for a minute or
  two by default rather than "30 minutes flat out" (raise `--duration`
  if you need longer). It is not folded into the grade.
- **Real-world application performance.** The kernels are
  representative microbenchmarks, not a compile, an encode, or a game.
  They rank hardware; they don't predict how long your specific
  workload takes.

## When two runs disagree

If the same machine grades differently on two runs:

1. Check the confidence flags on both — a `low` component explains most
   of it.
2. Check they used the same `--duration` and the same build.
3. Check nothing else was running, and it wasn't on battery / warm from
   the last run.
4. If it still moves more than a few percent at `thorough` under good
   conditions, that spread is itself a finding about the machine.
