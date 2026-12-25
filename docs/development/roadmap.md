# sadish roadmap

**Where we are:** 0.12.2. 35 RUN suites green, on x86_64 and as aarch64 and AGNOS binaries (under
qemu and mirshi); `fmt`, `lint`, `vet` and `distlib --check` clean; `dist/` in sync and `cyrius.lock`
gated; toolchain pinned to **6.7.24**; the host build diagnostic-free. agnos's
`tests/gpu/refagree.cyr` holds the default fill byte-identical across 200 random paths — green
through every release since 0.6.0, and the standing proof that a change did not move a pixel.

⛔ **THIS FILE IS WHAT IS LEFT, NOT WHAT WAS DONE.** Finished work is deleted from here once
[`../../CHANGELOG.md`](../../CHANGELOG.md) carries its measurements and a source header carries its
contract — keeping both is how a roadmap becomes an archive nobody reads. The one exception is
§"Decisions that still bind": rules a closed item left behind, which a later reader would otherwise
undo in good faith.

Each entry says how its claim was established: **VERIFIED** = read out of the tree while writing
this · **MEASURED** = a figure from the release that shipped it · **UNKNOWN** = cannot be settled
from inside this repo.

## Shipped

The measurements and contracts live in [`../../CHANGELOG.md`](../../CHANGELOG.md); this is the index.

| | |
|---|---|
| v0.2.0 | `SdSurface` + the opaque integer primitives + the present backend |
| v0.3.0 | the rasterizer: flattening, scanline AA coverage, src-over blit, CORDIC rotate |
| v0.4.0 | the full 2D core: skew, gradients, growable paths, stroking, clip stack, analytic-x coverage |
| v0.5.0–0.5.5 | a real alpha channel, `sd_fill_rect_blend`, and the `sd_alloc` seam |
| v0.6.0 | styled strokes (caps/joins/miter), `SdGradient` paint, opt-in `SD_AA_AREA`, stride-correct surfaces |
| v0.7.0 | dashes, focal radial + gradient transforms, premultiplied writers, growable edge storage |
| v0.7.1–0.7.2 | bounded flattening, checked allocations, hook-safe strokes |
| v0.8.0 | exact-size piece paths, a self-describing `SdPolyline`, a testable presenter |
| v0.9.0 | `SdPath` stores its points inline — the ASCII glyph set 78,656 → 58,672 B, 2,783 → 285 allocations |
| v0.9.1 | the 6.6.6 pin; a format gate that actually gates; portable syscall constants + an aarch64/AGNOS cross-build |
| v0.10.0 | `SdPolyline` points inline — a flatten is 5 allocations, not 20,004; `sd_path_transform`; `sd_path_bounds` |
| v0.11.0 | pattern paint + `SD_SPREAD_NONE`; `docs/api.md`; the `/dev/fb0` device line gated |
| v0.11.1 | the audit release — four crashes, a heap overflow, a size-wrap and a non-terminating rotate |
| v0.11.2 | the optimization half — 8.5x a styled stroke, 8.0x a mapped pattern, a quadratic sort made linear |
| v0.11.3 | the 6.6.20 pin — output unchanged across 152 measurements; a 3-leaf compile-verified sidecar; a tracked, gated `cyrius.lock` |
| v0.12.0 | the 6.7.9 pin — onto cyrius's 6.7 language line with no source change; output unchanged; the lock gated by `deps --locked` |
| v0.12.1 | the 6.7.18 pin — output unchanged; execution coverage: 153 of 155 public fns run, and the 2 that don't have no callers |
| v0.12.2 | the 6.7.24 pin — output unchanged; on AGNOS the PPM writer works and the presenter's open fails cleanly; all 35 suites also run as AGNOS and aarch64 binaries |

---

## The road to 1.0

⚠ **1.0 is a promise not to break the ABI**, and this project has broken it twice in four days —
0.9.0 on 2026-09-16, 0.10.0 on 2026-09-20, both inside its first eleven weeks. Both were right to
take, and both were only cheap because no version promised otherwise. Everything under "What 1.0
freezes" should be settled BEFORE the number is cut, because after it they are permanent.

### What 1.0 freezes

**The error model.** VERIFIED: `src/error.cyr` defines `SadishErr` — a 16 B record with a code and a
detail pointer — and **nothing in the library returns one, takes one, or stores one.** Its only
producer is `sadish_err_new`, its only consumers are the two accessors, and the only place producer
meets consumer is `programs/oom_test.cyr` group G, which builds two and discards them. The
`(ptr, err_out)` split `src/error.cyr` names as the record's purpose was never built: **zero**
functions take an `err_out`. Meanwhile EVERY status-returning entry point in the library answers
with a bare `SADISH_*` code, and always has.
⇒ Either the record is the contract or the codes are. Shipping 1.0 with both freezes a half-built
API permanently. ⚠ The cheap, honest answer is to **retire or demote the record** and document the
codes as the contract — but that is a decision, not a default. `docs/api.md` §2.4 currently tells
consumers to write against the codes, which pre-commits nothing.

**The overloaded codes, if the codes win.** VERIFIED, and worth settling in the same breath:
`SADISH_ERR_OOM` also means "a policy cap was hit", "a caller-supplied clip mask was null" and "a
0-area canvas"; a constructor's `0` collapses bad-argument, refused-allocation and — for
`sd_matrix_invert` — **genuinely singular**; `sd_path_flatten`'s `0` is *empty path* or *refused*,
told apart only by a process-wide flag. `SADISH_ERR_UNSUPPORTED` had **zero** return sites until
0.11.0. A caller cannot currently tell several of these apart, and 1.0 makes that permanent.

**`sd_present_blit` answers `SADISH_OK` over a write that failed.** `sd_present_open_fd`'s header says
so and `programs/present_open_test.cyr` group J asserts it: a presenter on a read-only or a closed
descriptor displays nothing and reports success. `sd_surface_write_ppm` did the same until 0.12.2,
against its own header, and now answers `SADISH_ERR_OTHER`. The blit could too, by one comparison.
⇒ That changes a documented answer of a public function, so it belongs with the codes above.

**What a hook can refuse — narrowed by 0.10.0.** VERIFIED: a fill, and a styled or dashed stroke, no
longer allocate on the `sd_alloc` seam at all, so a consumer's hook **cannot starve them**. Their
`SADISH_ERR_OOM` returns remain reachable only through the process scratch and the edge list, which
come from the global allocator and were never a hook's to refuse. ⚠ The ROUND stroker is the
exception and still allocates per piece.
⇒ The documented contract ("a refusal is a return code at every public entry point that can reach
one") is still true and now covers far fewer situations. Decide whether that asymmetry is the
shipped contract, or whether the round stroker should be brought in line. `src/alloc.cyr` states it
either way and `programs/stroke_oom_test.cyr` gates both halves.

**Two public fns that nothing runs.** MEASURED (0.12.1, again at 0.12.2, `cyrius coverage`'s
execution mode over the 35 suites): 153 of 155 public fns are entered at least once. The two that
never are, `sd_ray_cross` (`src/raster.cyr`) and `sd_pt_mid` (`src/path.cyr`), have **zero callers**
in `src/` or `programs/`.
`sd_pt_mid`'s header already says so, and why it is kept. `sd_ray_cross`'s does not.
⇒ Each one is either a contract, and gets a suite that runs it, or it leaves the bundle before 1.0
freezes it.

### Capability gaps

**Arcs.** VERIFIED: the verb set is `SD_VERB_MOVETO / LINETO / QUADTO / CUBICTO / CLOSE`. SVG's `A`
and every rounded rectangle are hand-rolled by the caller into cubics today. Blast radius: a verb tag
plus a flattener; the verb/point stream pairing is already per-verb, and a new verb consumes its own
point count. ⚠ The alternative is to declare arcs a CONSUMER concern and document the cubic
approximation as the supported path — cheaper, and defensible for a core this size. **Decide which
before 1.0**, because adding a verb after it is an ABI change.

**Pattern paint's two follow-ons.** 0.11.0 shipped the kind; these were deliberately left.

1. **Bilinear filtering.** `sd_pattern_set_filter` already refuses anything but `SD_FILTER_NEAREST`
   with `SADISH_ERR_UNSUPPORTED`, and the filter is a FIELD — so this lands without an ABI break
   whenever it is wanted. It earns its cost only under a scaling or rotating matrix; at 1:1 nearest
   is exact and smoothing is a defect.
2. **A tile rect.** A pattern takes the WHOLE source surface. A consumer with a glyph atlas or a
   sprite sheet wants one sub-rect, and today must copy that rect into its own surface first.
   ⚠ This one IS ABI-shaped — a field on the paint record, or a second constructor — so it wants
   deciding before 1.0 even if it is not built.

**Blend modes.** VERIFIED: every compositor in the tree is src-over (`src/premul.cyr`,
`src/paint.cyr`, `src/raster.cyr`). No multiply/screen/darken. ⚠ UNKNOWN whether the consumers want
them: a dhancha/crab question, not a sadish one, and the answer decides whether this belongs in 1.0
at all.

### ~~Performance — found by the 0.11.1 audit~~ — CLOSED in 0.11.2

All five landed, each byte-identical against the 340-measurement oracle. The headline: a styled
stroke **8.49x**, a mapped pattern blit **8.04x**, a round stroke **2.82x**, and a reverse-ordered
120-bar fill **7.3x** (138.5 ms → 18.9). Measurements are in
[`../../CHANGELOG.md`](../../CHANGELOG.md).

⚠ **One finding did not survive measurement, and that is worth keeping.** The crossings insertion
sort was the audit's most-converged perf finding, and on ordinary geometry replacing it moved
nothing — crossings usually arrive nearly sorted, where insertion sort is linear. It earns its place
only against an adversarially-ordered path, which is a SECURITY win rather than a throughput one.
⇒ The lesson for the next sweep: a converged finding is a hypothesis, not a measurement.

⚠ **Still open, and now the only unbounded-work item left:** nothing caps how many dashes a pattern
may cut — 0.11.2 bounded the walk by the piece buffer, so the work is finite, but a caller asking
for ten million dashes still gets ten million dashes' worth of work. Decide before 1.0 whether that
is the contract.

### Infrastructure

**CI runs no suite on the AGNOS kernel.** Since 0.12.2 it runs all 35 suites as AGNOS binaries, under
[mirshi](https://github.com/MacCracken/mirshi), which translates AGNOS system calls on the Linux
kernel. That proves sadish's side of each call, and the kernel does not answer every one the same way:
a write from a null buffer is -1 there and 0 under mirshi, even at length 0, and `open` never gives
out descriptor 0. MEASURED by hand at 0.12.2: the 35 suites on AGNOS 1.58.2, booted in QEMU with 2 GB,
without a failure. With 512 MB `flatten_bound_test` runs out of memory (it allocates 319 MB in all).
What is left is to repeat that in CI, which needs a kernel image, a bootloader and OVMF there. No
suite has run on AGNOS on hardware.

**`sd_present_blit` is the last ungated call.** 0.11.0 gated the device line —
`programs/present_geom_test.cyr` opens the real framebuffer and asserts its geometry against an
independent ioctl. What is left is the one call that genuinely writes pixels to a display. ⚠ A gate
would need a display sadish is allowed to scribble on — a virtual framebuffer, or a machine whose
screen nobody minds — which is infrastructure, not a different test.

### The AGNOS present path — and a correction

The `TODO` in `src/raster.cyr` reads *"a whole-canvas fast path routed through the AGNOS blit#39"*,
and the README once carried it as a *"premultiplied `blit#39` fast path"*. ⛔ **That conflates two
different kernel calls.** VERIFIED against `agnos/docs/development/agnos-userland-abi.md`:

- **`blit`#39** — `blit(src, w, h, dstxy)`: *copies* a w×h block of 32bpp pixels to the framebuffer.
  It is a COPY, not a blend. ⚠ `src` must be **packed `w*4` per row**, which sadish surfaces are not
  required to be — `dh_surface_wrap` exists precisely to make wrapped ones, and 0.6.0 made every
  primitive stride-correct. A fast path must therefore either require a packed surface or copy
  through one. The kernel gates `w * scale ≤ 8192`, rejects `scale > 16`, and its `defer` bit
  (a4 bit 40) lets a compositor accumulate windows and flip once with `present`#84.
- **`gpu_shader_op`#92 op 0x01** — premultiplied src-over on the shader cores. THIS is the
  premultiplied blend, and sadish has produced valid input for it since 0.7.0 (`src/premul.cyr`).

VERIFIED: the wrapper already exists in the vendored stdlib — `sys_blit(src, w, h, dstxy)` in
`lib/syscalls_x86_64_agnos.cyr`, `SYS_BLIT = 39`. sadish calls it nowhere.
⚠ The honest framing: this is a **presenter backend** (`src/present.cyr`, beside the Linux
`/dev/fb0` path), not a coverage-blit fast path — the `TODO` sits in `raster.cyr` next to
`sd_canvas_blit_at`, which composites coverage onto a surface and never touches a framebuffer.
⇒ **UNKNOWN:** whether aethersafha wants sadish presenting at all, or only producing premultiplied
surfaces for the compositor to blit. That answer decides whether this is a 1.0 item or not work at
all. Until then `sd_present_open` is 0 on AGNOS, which has no `/dev/fb0`, and a caller falls back to
`sd_surface_write_ppm`, which does write there (0.12.2).

---

## Decisions that still bind

Rules a closed item left behind. Each cost something to learn, and each is the kind a later reader
would undo in good faith.

**Do not re-gate `fmt` on `cyrius fmt --check`.** It accepts a continuation line indented by 4 a
paren level where the formatter writes 2, so it exits 0 on files the formatter would still rewrite.
That is cyrius's design, not a bug waiting for a release. MEASURED at 0.9.1 (cyrius 6.6.6) and again
at 6.7.24, on the `programs/paint_focal_test.cyr` that 0.9.1 re-indented. CI formats in place and
lets `git diff` report.

**Resolve `lib/` with `cyrius deps`, not `cyrius update`.** `deps` vendors the 9 declared stdlib
leaves plus their transitive peers — 27 files at 6.7.24 (25 at 6.6.20 through 6.7.18, 24 at 6.6.6;
`alloc_scope.cyr` and `mmap.cyr` are new), which is what `.gitignore` and CI describe, and
`cyrius.lock` records and CI gates. `update` vendors the whole store snapshot: same versions,
wrong shape.

**`src/` makes no raw `syscall()`; it calls the stdlib's `sys_*` wrappers.** A raw number is another
call on another target, and the compiler warns about only some of them. Through 0.12.1 `open` and
`ioctl` stayed raw, because the constants the others moved to do not exist for them on every target
(aarch64 has no `SYS_OPEN`, AGNOS no `SYS_IOCTL`). On AGNOS their numbers, 2 and 16, are `getpid` and
`kill`, so `sd_surface_write_ppm` wrote its picture to a descriptor numbered like the process and
answered `SADISH_OK`. `sys_open` exists on every target, but takes other arguments on AGNOS, which is
what the two open helpers at the top of `src/present.cyr` are for. CI refuses a raw call in `src/`.
⚠ A wrapper is a floor: the bundle is compiled by its CONSUMER's cyrius, whose stdlib has to have it.
The floor is 6.6.5, for `sys_lseek` on Linux. AGNOS's `sys_ioctl` came with 6.7.9 and only answers
-38, so `_sd_present_probe` leaves its two ioctls out there instead of raising the floor for them.
MEASURED at 0.12.2 with a small presenting consumer on ten pins, 6.6.0 to 6.7.24; CI does not repeat it.
⚠ The stdlib's `file_open` hides that difference as well. sadish does not use it, because it would
add `io` to what every consumer of the bundle has to have in scope.
⚠ `programs/` keeps `syscall(1, …)`: it is `write` on x86_64 Linux and on AGNOS, and the compiler
translates it for aarch64. The rest go through the stdlib there too, since the suites run on all
three, but for `setrlimit` in `present_test`, which has no wrapper and is Linux-only.

**`docs/api.md` is a SECOND copy; the source headers are normative.** Where the two disagree the
header is right and the reference is the bug. ⚠ It stays written by hand. Since cyrius 6.7.21
`cyrius doc` emits each header whole (it was the last line only), and these headers are long on
purpose: its output is them, not a reference.

**`sadish_version()` is derived from `VERSION` by CI.** It returned 900 through 0.9.1 AND 0.10.0 —
across an ABI break — because the gate asserted the same stale literal. Bump both, or CI stops you.

**Every `docs/development/` path must resolve, and must never be elided.** `src/*.cyr` comments are
copied verbatim into `dist/sadish.cyr`, so a stale path ships to every consumer. Cross-repo filings
carry their owning repo (`rekha/…`, `dhancha/…`, `agnos/…`). The sweep is in
[`issues/README.md`](./issues/README.md); it is clean as of 0.11.0.

---

## Not sadish's

Consumer-side work that sadish cannot verify or perform is tracked in the consumer's own repo, not
here.

⭐ **There is no open filing in this repo.** `docs/development/issues/` and `proposals/` are both
fully archived as of 0.11.0 — the last one,
[`proposals/archived/2026-09-15-path-capacity-for-known-size-paths.md`](./proposals/archived/2026-09-15-path-capacity-for-known-size-paths.md),
closed when its remaining item landed in **rekha 0.4.3** (the adoption this repo could not witness:
`rekha_outline_to_sdpath` now opens each glyph at `sd_path_new_cap(v, p)` and `face_test` asserts the
estimate is exact across all 2,620 LiberationSans glyphs). ⚠ Archived is not deleted — a filing is
the record of what was measured, and the measurement outlives the bug. What remains open is in this
file, not in a filing.

