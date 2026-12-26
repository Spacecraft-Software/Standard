# §1 — Preamble

The Steelbore Standard defines the engineering principles, compliance
requirements, and design conventions that govern all software produced
under Spacecraft Software. The umbrella encompasses two categories of
work: **Steelbore OS** — the operating system and all OS-specific
artifacts (configurations, themes, OS tooling) — and **independent
Spacecraft Software projects** such as Zamak, Ironway, Ferrocast, and
Caliper, which are designed to work with Steelbore OS but are not
OS-specific and may run on any compliant platform. Both categories are
full citizens of Spacecraft Software and subject to this standard in
full. Where a project-specific specification conflicts with this
standard, the stricter of the two requirements shall prevail.

**Standard name vs. project naming.** "The Steelbore Standard" is the
canonical, stable name of *this standard*. It is independent of the
projects it governs and of the umbrella organization name — the standard
retains this name regardless of any future renames. The v1.7 umbrella
rename (Steelbore → Spacecraft Software) and the v1.8 reinstatement of
this standard’s name are recorded in the changelog. Versioning of
project codenames (see §2) and versioning of the standard are separate
concerns.

## §1.1 — Working Language: American English

**AI and LLM agents MUST use American English in everything they
write**, unless the maintainer explicitly instructs otherwise. This is
the default for every agent, model, and harness, and it needs no
reminder: an agent does not ask which variety to use, and does not
switch because the surrounding text, a source it read, or its own
training leans another way.

It covers everything an agent produces:

- **Communication** — chat replies, questions, progress reports,
  summaries, and messages to people or to other agents.

- **Code** — the identifiers it names, comments, docstrings, log and
  error messages, CLI help, and user-interface text.

- **Written artifacts** — documentation, specifications, changelogs,
  commit messages, pull requests, issues, and reviews.

American English means American spelling, vocabulary, and punctuation:
*color*, *behavior*, *license* (noun and verb), *optimize*, *center*,
*canceled*. Dates, times, and units are not a language choice; they
follow §14.

**Only the maintainer lifts the rule**, by an explicit instruction, and
only for the scope that instruction names. A request for a translation
or for localized text is such an instruction for that text.

**Text the agent does not own is left as it is:** verbatim quotations,
license texts and upstream files (§4.2), proper names, and identifiers
already fixed by an existing API, file format, or protocol. Existing
prose in another variety is corrected when it is next edited; this
section does not require a separate conversion pass. Human contributors
are encouraged, not required, to follow it.

## Changelog

The full version history of this standard lives in `CHANGELOG.md` at the
root of the [Standard
repository](https://github.com/Spacecraft-Software/Standard), newest
entry first. It is kept out of this document so the standard reads as
the rules *in force* rather than the record of how they got there.

This document is **version 2.24**, updated 2026-12-26 (§14: UTC, ISO
8601). The skill encoding of the standard keeps a parallel history in
`spacecraft-steelbore-standard/references/CHANGELOG.md` in the
[Construct
repository](https://github.com/Spacecraft-Software/Construct); both are
synced to the same version and date.

————————————————————————

# §2 — Aerospace, Sci-Fi & AI Naming Convention

All **new** project codenames, module identifiers, and public-facing
component names **must** draw from one of the following domains:

- **Real aerospace and astronomy** — orbital mechanics terms, propulsion
  concepts, named missions/programs, stellar objects and phenomena,
  observatories.

- **Science-fiction franchises with space / AI / cybernetic themes** —
  naming is meant to be enjoyable as well as fitting. The following are
  explicitly endorsed canonical sources:

  - *2001: A Space Odyssey*, *The Matrix*, *Terminator* — the original
    canonical trio

  - *The Hitchhiker’s Guide to the Galaxy* — also a rich vein for
    in-jokes (Vogon, Marvin, 42, Babel fish, Heart of Gold)

  - *Hackers* (1995)

  - Spielberg films (*Close Encounters of the Third Kind*, *E.T. the
    Extra-Terrestrial*, *A.I. Artificial Intelligence*, *Minority
    Report*, *Ready Player One*, etc.)

  - *Ghost in the Shell*

  - *Equilibrium*

  - *Dune*

  - *Æon Flux*

  - *Super 8*

  - *LOST* (TV series)

  - *Cloverfield* films

  - Robot / android names from any sci-fi film or franchise (e.g., HAL,
    Data, Bishop, T-800, GERTY, TARS, Marvin)

  Other franchises (e.g., *Alien*, *Blade Runner*, *Ex Machina*) remain
  acceptable if they fit the space-machine-AI register.

- **Generic sci-fi / AI vocabulary** — hyperspace, neural, cybernetic,
  synthetic, sentinel, oracle, daemon, vector, lattice (the lowercase
  common noun), etc.

| Category | Examples | Domain |
|----|----|----|
| Projects | Apollo, Discovery, Skynet, Trinity | Missions / Ships / AI Machines |
| Modules | Apogee, HAL, Cortex, Sentinel | Subsystems / AI Cores |
| Utilities | Boost, Throttle, Trace, Telemetry | Operational Verbs / Telemetry |
| Releases | Vega, Pulsar, Quasar, Nebula | Stellar Phenomena |

Names must be **fitting for space-related and futuristic AI machines** —
the test is whether the name would feel at home on the hull of a
spacecraft or in the boot banner of an AI machine. Reject proposed names
that don’t pass this test.

## §2.1 — Legacy Metallurgical Registry (pre-v1.2)

Projects named before the v1.2 convention drew from metallurgy,
materials science, and industrial forging. These names are **preserved
as-is** unless explicitly renamed by the maintainer. The v1.2 convention
applies prospectively — no forced back-rename.

| Codename | Status | Description |
|----|----|----|
| `Steelbore` | Renamed to Spacecraft Software (umbrella, v1.7) | Former umbrella organization name. Renamed 2026-05-15 under the v1.7 brand consolidation. The OS line (`Steelbore OS`, `Steelbore OS Bravais`, `Steelbore OS Lattice`) retains the Steelbore name. |
| `Aetheric` | Deprecated | Next-generation extensible text editor (Pulsar + Quasar + Nebula IPC). |
| `Zamak` | Active | Rust bootloader (Limine rewrite) |
| `Bravais` | Completed (renamed) | NixOS flake configuration. Renamed from `Lattice` due to collision with Lattice OS. `Bravais` is still a metallurgical-era name (Bravais lattice) and predates the v1.2 convention. |
| `Ferrocast` | Deprecated | Rust PowerShell rewrite (16-crate workspace) |
| `Craton` | Reserved | Rust universal package manager — codename registered; no work started yet. |
| `Ironway` | Active | Rust OpenTTD rewrite |
| `Caliper` | Active | Rust raster-to-vector tracing engine (CLI+TUI) |
| `Mawaqit` | Planning (**Pending rename**) | Islamic prayer times app (Flutter + Rust CLI + libmawaqit). To be renamed under the v1.2 aerospace/sci-fi/AI convention. |
| `Anvil` | Completed | Rust workspace; benches and CHANGELOG; legacy forging-tool name. |
| `Flux` | Completed | Rust workspace; CHANGELOG and deny.toml; legacy metallurgical-flux name. |
| `Pearlite` | Active | Rust workspace; audit.toml, clippy.toml, CHANGELOG; steel microstructure name. |
| `Ferrite_OS` | Active | Custom OS / DOS-emulation experiments; ferrite (iron-based material) name. |
| `Forge` | Active | Production flavor tooling (forge-cli, forge-build, forge-activate); forging-tool name. |

Existing legacy-named projects MAY be renamed under the v1.2 convention
at the maintainer’s discretion — renames are optional. When a rename
happens, update this table and §15.1’s subdomain table in the same
commit.

## §2.2 — Skill IDs are functional, not codenamed

Skill directory names and `SKILL.md` `name` fields are **functional
identifiers** (e.g., `spacecraft-steelbore-standard`,
`spacecraft-document-format`) and are not subject to the §2 codename
convention. §2 reserves codenames for
projects/modules/utilities/releases, not for skill identifiers.

————————————————————————

# §3 — Priority Hierarchy (Non-Negotiable Order)

A higher-numbered priority **may never compromise** a lower-numbered
one.

## §3.1 — Priority 1: Stability

Software must behave predictably and remain correct under sustained and
adverse conditions. Stability is the foremost priority. **Memory safety
is the single most important contributor to stability and the primary
means of achieving it — but it is not the whole of Priority 1.**

**Memory safety (primary lever):**

- **Preferred language: Rust** — governed by the Spacecraft Software
  Rust Guidelines. Always load the `microsoft-rust-guidelines` skill
  before writing any Rust code.

- When Rust is not viable (Flutter/Dart, Zig, etc.), **mandatory
  mitigations**:

  - **ASLR** (Address Space Layout Randomization) on all compiled
    binaries

  - **CFI** (Control-Flow Integrity) wherever the toolchain supports it

- Memory-Safe Languages (MSLs) are always preferred. If an MSL
  alternative exists, it must be chosen unless a documented technical
  exemption is filed.

**Beyond memory safety, stability also requires:**

- **Robust error handling** — failures must be surfaced and handled,
  never silently swallowed; no panics / `unwrap` / `expect` on untrusted
  or fallible input in production paths.

- **Fault tolerance and graceful degradation** — components must survive
  partial failure, degrade gracefully under load or dependency loss, and
  recover rather than crash.

- **Verified** — stability properties must be backed by evidence under
  §21, at the level §21.2 requires for the project’s assurance category
  (§19), gating CI and traced to the requirement it discharges (§21.3);
  tests (unit, integration, and fuzz/property where applicable) are the
  default method, never the only admissible one, and no property is
  asserted by inspection alone unless inspection is its declared method.

### §3.1.1 — TypeScript over JavaScript

JavaScript is not a preferred language under §3.1: it is dynamically
typed, so whole classes of defect that a compiler would reject survive
into production and surface as run-time failures. The memory-safety
lever does not apply — the runtime is memory-safe either way — so **type
safety is the stability lever available here**, and the standard
requires it be pulled.

Where a memory-safe alternative exists (Rust compiled to WebAssembly,
Rust or Go for a server, Flutter/Dart for an application UI), it must be
chosen per §3.1. **Where the JavaScript runtime is genuinely required**
— a browser page, a Node/Deno/Bun program, an Electron application, an
npm-distributed tool, a VS Code extension — the source language MUST be
**TypeScript**. Plain JavaScript source is a documented exemption, not a
default.

- **Strict mode is mandatory.** `tsconfig.json` sets `"strict": true`,
  and additionally `noUncheckedIndexedAccess`, `noImplicitOverride`, and
  `exactOptionalPropertyTypes`. A configuration that relaxes `strict` is
  a Priority 1 regression.

- **No silent escape hatches.** `any` and non-null assertions (`!`) are
  prohibited in production paths; use `unknown` plus narrowing.
  `@ts-ignore` is prohibited outright — where a suppression is
  unavoidable, use `@ts-expect-error` with a comment naming the reason,
  so the suppression fails the build once it becomes unnecessary.

- **Validate at the boundary.** Data crossing a trust boundary (network
  responses, files, environment, IPC, user input) is `unknown` until
  parsed by a run-time validator. A type annotation is a compile-time
  claim, not a check — asserting a shape that was never verified is
  exactly the silent-failure mode §3.1 forbids.

- **Compiled output is not source.** Emitted `.js` (and its source maps)
  in a build directory is a *derived artifact* and is outside this rule.
  The rule governs what is authored and committed.

- **The build must typecheck.** `tsc --noEmit` (or the equivalent
  project-wide check) gates CI. A project that only transpiles —
  stripping types without checking them, as esbuild, SWC, and Bun do by
  default — has not satisfied this section.

- **Load the guidelines skill** — `spacecraft-typescript-guidelines` —
  before writing or reviewing any TypeScript.

**Exemptions.** Plain JavaScript remains acceptable, without filing,
only where TypeScript cannot express the artifact: a tool’s own
configuration file that must be `.js` (e.g. `eslint.config.js` where no
TypeScript loader is available), a vendored or upstream-derived file
carried under §4.2, and generated output. Anything else — including "it
is only a small script" — requires a documented technical exemption in
the project’s README or architecture notes, in the same manner as the
§3.1 memory-safe-language exemption.

## §3.2 — Priority 2: Performance

Performance is the foremost priority after stability. Modern hardware
universally provides **multi-core, multi-thread** capability; harnessing
that concurrency is the primary means of achieving performance.
Concurrency is not an afterthought — it must be **considered from the
ground up**, throughout architecture design: data ownership, thread
boundaries, synchronization points, and parallelism opportunities must
be identified during design, not discovered during optimization.

Concurrency is adopted where it genuinely advances performance. It is
**abandoned** where it degrades performance (synchronization overhead,
lock contention, or inherently serial / small workloads) or where it
would compromise Priority 1 (Stability). When a serial or simpler
approach outperforms or is safer, it must be chosen and the trade-off
documented.

- Release builds should use CPU-optimized flags — `-march=native`, LTO,
  PGO — **where the toolchain and target support them reliably.**
  **Every applied flag must be explicitly noted** (e.g., a comment in
  the build file or a build-time message); **every disabled flag and the
  reason for disabling must be equally noted.** Visible flag state at
  compile time makes errors traceable to a specific flag. Any flag known
  to break or destabilize a build on a given platform, toolchain, or
  linker configuration (e.g., LTO under certain NixOS,
  cross-compilation, or static-linking setups) MUST be disabled.
  Stability (Priority 1) outranks Performance (Priority 2) — never ship
  a broken build for the sake of a flag.

- Performance figures are measured against declared budgets and margins
  (§22), so that a benchmark answers whether the figure is acceptable
  and not only whether it moved. Benchmarking is **mandatory** before
  and after any optimization work; regressions must be documented and
  justified — and it is the evidence by which the concurrency-vs-serial
  trade-off above is decided.

### §3.2.1 — Platform-Specific Compiler & Linker Flag Caveats

Compiler and linker optimization flags are **not universally portable**
across operating systems and distributions. Just as systemd-specific
settings do not apply to non-systemd distros (e.g., GNU Guix System,
Void Linux, Gentoo with OpenRC), linker and LTO flags must be adapted to
the target platform’s toolchain layout.

**NixOS / Steelbore OS Bravais:** Because NixOS isolates packages in the
`/nix/store`, GCC’s LTO plugin is not on the standard linker search
path. When using `-flto` (Link Time Optimization) on NixOS, you **must**
explicitly point GCC’s linker to the GCC LTO plugin via `-fuse-ld=mold`
(preferred) or `-fuse-ld=bfd` (fallback). Without this, LTO-enabled
builds will fail to link.

> **Rule:** Whenever recommending or applying compiler/linker flags —
> especially `-flto`, `-march=native`, or PGO — verify whether the
> target OS requires supplementary flags or alternative linker
> selection. Document the OS-specific requirements alongside the flags.

### §3.2.2 — Optimization Flags Never Weaken Runtime Checks

A performance flag that switches off a runtime check in a test build
turns Priority 2 against Priority 1: the suite still passes, and passes
*because* the defect it exists to catch is no longer reported. In Rust
the checks at stake are **arithmetic overflow checks** (a value that
exceeds its type panics instead of silently wrapping) and **debug
assertions** (`debug_assert!`). Both are on in a `dev` or `test` build
and off in a `release` build, and both are the cheapest detector there
is for the integer and bounds defects that fuzzing otherwise finds
later.

**The mechanism.** Cargo passes `-C debug-assertions` and
`-C overflow-checks` to `rustc` only when a profile’s value differs from
what `rustc` would choose by itself for that profile’s own `opt-level`.
For `dev` and `test` (`opt-level = 0`, checks on) it therefore passes
neither. `rustc` derives both checks from the optimization level it is
finally given, and `RUSTFLAGS` is appended after Cargo’s own arguments —
so a host-wide `RUSTFLAGS="-C opt-level=3"` silently turns both checks
off in every `cargo test` on that host. Pinning `overflow-checks = true`
in `[profile.test]` does **not** protect against it: the pinned value
equals Cargo’s default, so Cargo still omits the flag. (Verified on
`rustc` 1.97 / Cargo; an optimization level set through a Cargo profile
rather than through `RUSTFLAGS` does not have this effect, because Cargo
then emits the check flags explicitly.)

> **Rule:**
>
> 1.  **Optimization lives in Cargo profiles, never in a host-wide
>     flag.** A `RUSTFLAGS` or `CARGO_ENCODED_RUSTFLAGS` exported by a
>     shell, a session, or an OS module, and `[build] rustflags` in a
>     user-level `~/.cargo/config.toml`, MUST NOT carry `-C opt-level`,
>     `-C debug-assertions=off`, or `-C overflow-checks=off`. Release
>     optimization goes in the project’s `[profile.release]` (§3.2,
>     noted per the flag-notation rule). Host-wide flags that do not
>     touch checks (`-C target-cpu`, a linker selection such as
>     `-C link-arg=-fuse-ld=mold`) remain permitted.
>
> 2.  **Test builds run with both checks on.** A project’s own build
>     files (`Makefile`, `flake.nix`, CI workflow, `.cargo/config.toml`)
>     MUST NOT weaken them for any test, conformance, differential, or
>     fuzz run.
>
> 3.  **Every Rust crate at Category C or above (§19.1) carries a canary
>     test** that fails when the build it runs in has overflow checks
>     off, so a weakened build reports itself instead of passing
>     quietly. `cfg(overflow_checks)` is unstable, so the canary checks
>     behavior:
>
>         #[test]
>         fn overflow_checks_are_on() {
>             let wrapped = std::panic::catch_unwind(|| {
>                 std::hint::black_box(u8::MAX) + std::hint::black_box(1u8)
>             });
>             assert!(
>                 wrapped.is_err(),
>                 "overflow checks are off in this build (Standard §3.2.2)"
>             );
>         }
>
> 4.  **Release-path coverage.** A Category A or B crate, and any crate
>     that parses untrusted input or carries a fuzz target, additionally
>     runs its suite once per CI run in the release profile with
>     overflow checks forced on —
>     `CARGO_PROFILE_RELEASE_OVERFLOW_CHECKS=true cargo test --release`
>     — so code paths that differ under optimization are exercised with
>     the check present. Fuzz targets are built with debug assertions
>     and overflow checks on (`cargo fuzz`’s default unless `-O` is
>     passed; pass `-a` with `-O`).
>
> 5.  **Overflow checks are a test-time detector, not a defense.** They
>     are absent from a default release build, so arithmetic on
>     untrusted input — lengths, offsets, counts, indices, sizes read
>     from a file or the network — MUST use explicit `checked_*`,
>     `saturating_*`, or `wrapping_*` operations (or
>     `std::num::Wrapping`) that state the intended behavior, and MUST
>     surface a checked failure as an error (§3.1), not a panic. A crate
>     that ships with `overflow-checks = true` in `[profile.release]`
>     records that as an applied flag (§3.2) and still follows this
>     item.

Verification of this subsection is by **inspection** of the profiles,
build files, and CI workflow (§21.1), and by **test** through the
canary.

## §3.3 — Priority 3: Security by Design

- Kernel hardening (XanMod, grsecurity profiles) where applicable.

- Sandboxing and privilege separation for all network-facing components.

- **Post-Quantum Cryptography (PQC) readiness:** all crypto subsystems
  must support PQC migration paths. Use hybrid schemes (classical + PQC
  candidate) where library support exists. Adopt NIST-finalized PQC
  standards within one major release cycle.

  - Current targets: **ML-KEM-768**, **ML-DSA-65** (as used in
    Ferrocast)

- Dependency auditing: `cargo-audit` or equivalent before any
  third-party crate inclusion.

**Cardinal Rule:** Any optimization that weakens **stability (including
memory safety)** or security hardening **must be rejected**, no
exceptions.

————————————————————————

# §4 — Licensing & Compliance

## §4.1 — Project License (GPL-3.0-or-later or AGPL-3.0-or-later)

- **License:** strong copyleft — each project chooses
  **`GPL-3.0-or-later`** or **`AGPL-3.0-or-later`**, whichever fits the
  project better:

  - Use **`AGPL-3.0-or-later`** when the software is **network-facing**
    — anything users interact with primarily over a network (servers,
    web services, SaaS, hosted APIs, multiplayer/network daemons). AGPL
    closes the "SaaS loophole" by extending the source-availability
    obligation to users served over a network.

  - Use **`GPL-3.0-or-later`** for everything else (local CLIs,
    libraries, desktop/TUI apps, OS components, bootloaders).

  - GPLv3 and AGPLv3 are mutually compatible by design, so an umbrella
    mixing both is fine.

- No proprietary, closed-source, or permissive-only license for core
  project code.

- **Review & migrate (existing projects).** This dual choice is not
  merely prospective: existing projects are to be **reviewed and
  relicensed** to whichever of `GPL-3.0-or-later` / `AGPL-3.0-or-later`
  best fits them (AGPL for network-facing software). Migration is the
  maintainer’s per-project decision, landed on that project’s own signed
  commit; any project that deliberately retains a non-best-fit license
  must document why.

### §4.1.1 — Artifact license classes

The GPL/AGPL choice above governs **software**. License by artifact
class:

| Artifact class | Default license |
|----|----|
| **Software** — code, manifests, build tooling, and **skills** | `GPL-3.0-or-later` (or `AGPL-3.0-or-later` if network-facing, §4.1) |
| **Documents** — specifications, prose guides, books, and document deliverables produced per the `spacecraft-document-format` skill, including the published Standard | `CC-BY-SA-4.0` by default (`CC-BY-4.0` permitted when a document is intended for maximal reuse) |
| **Third-party-derived artifacts** | Preserve the **upstream** license per §4.2 (e.g., `MIT`, `GFDL-1.3-or-later`) — never relicensed to the project default |

Skills are **software-class** → `GPL-3.0-or-later` (no skill is
network-facing, so AGPL does not apply). Note the deliberate split for
the Standard itself: the **published Standard document** is
`CC-BY-SA-4.0` (it is a document), while its
`spacecraft-steelbore-standard` **skill** encoding is `GPL-3.0-or-later`
(it is a skill).

## §4.2 — Upstream License Compliance (preserve what you build on)

When a project incorporates, adapts, or links third-party code, it MUST
satisfy that upstream’s license in full — independent of the project’s
own GPL/AGPL choice:

- **Preserve verbatim** all upstream copyright notices, license texts,
  `NOTICE`/`AUTHORS` files, and in-file license headers — never strip,
  rewrite, or relicense them.

- **Ship** each distinct upstream license text in the project’s
  `LICENSES/` directory (§4.3).

- **Verify compatibility** of the upstream license with the project’s
  GPL/AGPL license before inclusion.

- This is the legal/mechanical obligation; §15.3’s `CREDITS.md` is the
  human-readable narrative counterpart. When both are triggered, both
  apply.

## §4.3 — SPDX & REUSE Compliance

Spacecraft Software follows the **[REUSE
specification](https://reuse.software)** for unambiguous,
machine-readable license and copyright metadata. Every project MUST be
`reuse lint`-clean.

**Every file carries two SPDX tags** — copyright *and* license:

    // SPDX-FileCopyrightText: 2026 Mohamed Hammad <Mohamed.Hammad@SpacecraftSoftware.org>
    // SPDX-License-Identifier: GPL-3.0-or-later

(Substitute the project’s actual license — `GPL-3.0-or-later` or
`AGPL-3.0-or-later` — and the correct comment syntax for the file type.)

- **Software source files** (`.rs`, `.ts`, `.js`, `.py`, `.sh`, `.ps1`,
  `.go`, etc.) and project manifests (`Cargo.toml`, `package.json`,
  `flake.nix`, etc.) carry both tags as an inline header.

- **Files that cannot carry an inline header** — documents (`.odt`,
  `.ods`, `.odp`, `.docx`, `.xlsx`, `.pptx`, `.pdf`, …), images, binary
  assets, generated files — are covered by a `.license` sidecar file
  **or** an entry in the repo-root `REUSE.toml`. No file is left
  uncovered (this replaces the former blanket "documents are exempt"
  rule).

- **`LICENSES/` directory:** the verbatim text of every license used in
  the repo lives in `LICENSES/<SPDX-id>.txt` (e.g.,
  `LICENSES/GPL-3.0-or-later.txt`, `LICENSES/AGPL-3.0-or-later.txt`,
  plus any upstream licenses per §4.2).

- **Root `LICENSE` holds the text; `LICENSES/` links to it.** GitHub
  reads a repository’s license from a root `LICENSE` file; REUSE
  requires the verbatim texts under `LICENSES/`. Both are satisfied from
  a single source of truth: the root `LICENSE` is a **regular file**
  carrying the verbatim text of the project’s primary license, and
  `LICENSES/<SPDX-id>.txt` for that same license is a **symbolic link**
  to it. Every project MUST ship both.

      cp <canonical license text> LICENSE
      ln -s ../LICENSE LICENSES/GPL-3.0-or-later.txt
      git add LICENSE LICENSES/GPL-3.0-or-later.txt

  The direction matters. `reuse` reads the working tree through the
  filesystem, so it follows the link and lints clean. GitHub’s detector
  reads **git blobs**, and a symlink’s blob is the target *path*, not
  the license text — so a symlinked root `LICENSE` is reported as
  `NOASSERTION` and the project shows no identified license. Any
  secondary license in `LICENSES/` (§4.2 upstream texts, a
  differently-licensed tooling class per §4.1.1) stays a regular file;
  only the primary license is linked.

  The root text MUST be a **canonical, unmodified** copy of the license
  as published (the FSF text for the GPL family, the Creative Commons
  text for CC-BY-SA-4.0, or the corresponding
  [choosealicense.com](https://choosealicense.com) copy). Reflowed,
  Markdown-formatted, or otherwise reformatted license texts defeat
  GitHub’s detection even when the wording is intact.

  Two independently maintained copies of the same license text are
  **non-compliant**: they drift, and a stale root `LICENSE` misreports
  the project’s license to every GitHub visitor.

- **License file naming.** The canonical filename is `LICENSE` — **no
  extension**. `LICENSE.md` and `LICENSE.txt` are non-compliant.
  GitHub’s detector ranks an extensionless `LICENSE` above every
  extended form, and a canonical plain-text copy matches on that
  detector’s exact matcher rather than falling through to a fuzzy one; a
  Markdown-formatted copy is in any case already excluded by the
  verbatimness rule above.

  `COPYING` MAY additionally be provided at the project root, as a
  **symbolic link** to `LICENSE`, by projects that want the GNU
  convention alongside the GitHub-detected name. It MUST NOT be a second
  regular copy of the text. It MUST NOT appear inside a distributable
  sub-unit: archivers dereference symbolic links by default, so a linked
  `COPYING` inside a bundle ships the whole license text a second time.

  **More than one license.** Where an artifact is offered under more
  than one license — a dual-licensed §4.2 upstream import, for example —
  each license text gets its own file, named `LICENSE.<TAG>`
  (`LICENSE.GPL`, `LICENSE.MIT`), after GNU’s `COPYING.LESSER` and
  `COPYING.RUNTIME` convention. License texts are never concatenated
  into one file. The authoritative statement of *which* licenses apply,
  and of their exact versions, remains the SPDX expression in the file
  header or the repo-root `REUSE.toml`; the filename tag is a
  human-facing label, not a version claim.

- **CI gate:** `reuse lint` MUST pass before shipping.

When writing or reviewing any file, confirm REUSE coverage; when
generating a new file, add the two-tag header (or the `.license` sidecar
/ `REUSE.toml` entry for files that can’t carry one).

————————————————————————

# §5 — Project Posture

Spacecraft Software is a personal hobby project. This posture is the
**default** for every project under the umbrella and is non-negotiable.
Individual projects may adopt a more open posture (see §5.3) but never a
more closed one.

§4 defines the formal license; this section defines the **stated
stance** that sits alongside it. License says what the user *may* do;
posture says what they should *expect* from the maintainer.

## §5.1 — Default Posture (Personal / Hobby)

| Aspect | Default |
|----|----|
| Audience | Maintainer’s own use case |
| Pace | Hobby pace; no service-level commitments |
| Warranty | None — provided AS IS |
| Liability | None — see project `NOTICE.md` |
| Contributions | Welcome but not guaranteed to be accepted |
| Forking | Encouraged |
| License | GPL-3.0-or-later or AGPL-3.0-or-later, per §4.1 (formal terms govern in any conflict) |

## §5.2 — Required Posture Files (per project)

Every Spacecraft Software project repository **must** ship the following
files at its root, derived from the canonical Spacecraft Software
templates:

| File | Purpose |
|----|----|
| `README.md` | Includes a "Project Posture" section linking to the two below |
| `NOTICE.md` | Full no-warranty / no-liability statement; defers to the project’s GPL/AGPL license (§4.1) for binding terms |
| `CONTRIBUTING.md` | Contribution scope, PR-acceptance discretion, sign-off, security reporting, license-of-contributions |
| `SECURITY.md` | Private reporting channel, acknowledgment target, supported versions, and coordinated-disclosure terms (§26.1) |
| `LICENSES/` | REUSE license directory (§4.3): verbatim text of every license used (`GPL-3.0-or-later` or `AGPL-3.0-or-later`, plus any upstream licenses per §4.2) |
| `LICENSE` | Verbatim, canonical text of the project’s primary license, as a regular file (§4.3). `LICENSES/<SPDX-id>.txt` for that license is a symbolic link back to it — `ln -s ../LICENSE LICENSES/GPL-3.0-or-later.txt` — so the text exists once. |

Customize only the project name, scope, and any project-specific
carve-outs.

## §5.3 — General-Use Carve-Out

A project may declare itself **intended for general use**. When it does:

- The declaration MUST appear in that project’s `README.md` posture
  section.

- The no-warranty / no-liability stance from §5.1 still applies in full
  — general-use status changes audience and intent, **not** legal terms.

- General-use projects must hold a higher release-quality bar: semantic
  versioning, maintained `CHANGELOG.md`, deprecation policy, and a
  documented support window for the current major version.

**General-use registry** (keep in sync with §15.1 subdomain table):

| Project      | Posture     |
|--------------|-------------|
| Anvil-SSH    | General-use |
| (all others) | Personal    |

## §5.4 — Maintainer Discretion

PR acceptance, feature scope, naming, architecture, and roadmap are at
the maintainer’s sole discretion. This is stated openly so contributors
can calibrate effort accordingly. Rejection reflects fit, not quality.

## §5.5 — Package Distribution Requirements

Every released package **must** ship first-party package definitions for
the following package managers, committed alongside the release:

| File                    | Package manager / format             |
|-------------------------|--------------------------------------|
| `packaging/guix.scm`    | GNU Guix — Scheme package definition |
| `packaging/default.nix` | Nix — Nix flake / derivation         |
| `packaging/PKGBUILD`    | Arch Linux — `makepkg`-compatible    |

**Rules:**

- All three files MUST be present and buildable before a release tag is
  pushed.

- Each file must reference the exact release version and source archive
  SHA-256 checksum so that the package can be built reproducibly from
  the tagged release. Use the format native to each package manager:

  - **Guix (`guix.scm`):** `(sha256 (base32 "<nix-base32-hash>"))`
    inside the `origin` stanza.

  - **Nix (`default.nix`):** `sha256 = "<sri-or-hex-hash>";` inside the
    `fetchurl` or `fetchFromGitHub` call.

  - **Arch (`PKGBUILD`):** `sha256sums=('<hex-hash>')` array variable
    alongside `source=()`.

- The `packaging/` directory is tracked in the project’s version-control
  repository alongside the source code.

- These files are software-class artifacts and inherit the project’s
  GPL/AGPL license (§4.1); each file must carry the standard SPDX
  two-tag header (§4.3).

- If a package manager’s ecosystem imposes a stricter naming scheme or
  directory layout, comply with that scheme while still meeting the
  above requirements.

## §5.6 — Skill Packaging Requirements

Skills are software-class artifacts (§4.1.1) distributed as `SKILL.md`
bundles. The loading agent imposes hard limits that a bundle only
discovers at install time, when the upload is rejected and the packing
work is already done. Those limits are therefore enforced **before
packing**, not after a failure.

**Mandatory rules — violation blocks shipping:**

| Rule | Detail |
|----|----|
| Description cap | A skill’s frontmatter `description` MUST NOT exceed **1000 rendered characters**. The consuming loader’s absolute limit is **1024**; 1000 is the deliberate 24-character margin for encoding and trailing-newline edge cases. |
| Rendered, not raw | "Rendered" means the string the loader sees. A YAML folded scalar (`description: >`) joins its wrapped lines with single spaces and retains a trailing newline, so the raw line lengths are not the measurement. Block (`>` / `|`) and single-line plain or quoted forms alike are measured after folding. |
| Machine-enforced | The cap MUST be checked by an automated gate that runs both in the skill repository’s CI on every pull request and push to the default branch, and in whatever command produces the distributable bundle. A developer-installed git hook is a convenience, never the gate — hooks are opt-in per clone and cannot be relied on. |
| Over-limit skills do not ship | A skill whose description exceeds the cap MUST NOT be packed, committed, or published. Trim the description; do not raise the cap. |

**License carriage.** A bundle is a distribution in its own right.
Consumers install the `.zip` or `.skill` without ever seeing the source
repository, so the repo-root `LICENSE` never reaches them. A copyleft
license obliges the distributor to give every recipient a copy of the
license along with the work; the bundle is where that obligation lands.

| Rule | Detail |
|----|----|
| `LICENSE` in every skill | Each skill directory MUST contain a `LICENSE` file named per §4.3, and every bundle built from that directory MUST include it. A bundle carrying no license text does not satisfy the distribution terms of any copyleft license the skill is under. |
| Byte-identical to the root | Where the skill and the repository name the same license, the skill’s `LICENSE` MUST be byte-identical to the repo-root `LICENSE`, and an automated gate MUST verify it. §4.3 forbids two independently maintained copies of a license text; enforced equality is what keeps these one maintained text rather than two. |
| Regular file, never a link | The skill’s `LICENSE` MUST be a regular file. A parent-relative symbolic link (`../LICENSE`) dangles the moment the directory is packaged on its own — which is precisely what bundling and per-skill Nix packaging do — and a within-directory link is dereferenced by the archiver, duplicating the payload instead of saving it. |
| Multi-licensed skills | A skill offered under more than one license carries one `LICENSE.<TAG>` file per license (§4.3) in place of a single `LICENSE`, and every one of them ships in the bundle. |

## §5.7 — Agent Context Files

Coding agents load a project’s context file into their window at the
start of every session. Harnesses once disagreed about the filename —
`AGENTS.md` is the cross-vendor convention (Codex CLI, Cursor, Aider,
OpenCode, Goose, Gemini CLI), and Claude Code read only `CLAUDE.md`. Any
second file drifts: the two copies are edited in different sessions,
diverge, and the agent that reads the stale one is misinformed. Since
Claude Code 2.1.277 reads `AGENTS.md` whenever no `CLAUDE.md` is
present, a single file now serves every harness, and this section
requires exactly that.

**`AGENTS.md` is the only agent context file.** Every project **must**
ship an `AGENTS.md` at its root, in addition to the §5.2 posture files.
It carries the project’s build, test, and lint commands, architectural
invariants, forbidden patterns, repository layout, and any fact an agent
cannot infer from the code itself. A project **must not** ship a
`CLAUDE.md`, `CLAUDE.local.md`, `.claude/CLAUDE.md`, `AGENT.md`,
`GEMINI.md`, `.cursorrules`, or any other harness-specific context file,
at the root or in any subdirectory. A subdirectory that needs its own
context gets a nested `AGENTS.md`.

**Harness-specific content lives in `AGENTS.md`.** Content that only one
harness can act on — Claude Code Skill-tool invocations, `.claude/`
paths, slash commands, client MCP configuration — goes in `AGENTS.md`
under a heading that names the harness (for example `## Claude Code`).
Other harnesses read past it harmlessly. Such a section **must not**
restate rules stated elsewhere in the file.

**Why a second file is forbidden, not merely discouraged.** Claude Code
falls back to `AGENTS.md` only when there is no `CLAUDE.md` in the
working directory or in any directory above it. A single `CLAUDE.md`
therefore hides every `AGENTS.md` beneath it — a workspace-level
`CLAUDE.md` silences every project nested under it. With no `CLAUDE.md`
present, Claude Code walks up the tree and loads every `AGENTS.md` it
finds, so a nested project receives its ancestors’ context as well as
its own. The user-level `~/.claude/CLAUDE.md` sits outside every
project, does not block the fallback, and is not governed by this
section.

**A harness that cannot read `AGENTS.md`** is pointed at it through the
harness’s own configuration (for example Gemini CLI’s `context.fileName`
setting in a tracked `.gemini/settings.json`), never through a second
context file. Where no such setting exists, that is a case for an
exception, not a reason to add the file.

**Exceptions.** A project may ship a second context file only where the
maintainer has explicitly agreed an exception for that repository. The
exception is recorded in the project’s `AGENTS.md` under
`## Context-file exception`, naming the file, the reason, and the ISO
8601 date it was agreed. The permitted file is then a thin overlay: an
`@AGENTS.md` import (or the harness’s equivalent reference) followed
only by what that harness alone needs, never a restatement. An agent
never creates an exception on its own judgment, and an exception for one
repository never carries to another.

**Mandatory rules:**

| Rule | Detail |
|----|----|
| One file | `AGENTS.md` is the project’s only agent context file. "Update the context file" always means `AGENTS.md`. An agent that finds a `CLAUDE.md` or other harness file in a project without a recorded exception merges anything unique into `AGENTS.md` and removes the file in the same change. |
| No duplication | Instructions of the form "keep these two files in sync" are evidence of a forbidden second file and MUST be removed rather than honored. |
| Tracked | `AGENTS.md` is a version-controlled artifact, not agent-local scratch. A `.gitignore` entry for it hides project knowledge from every contributor who did not author it. |
| No secrets | Because it is tracked and published, the context file is subject to the same hygiene as any other repository file: no credentials, tokens, keys, private hostnames or network topology, or personal filesystem paths. A context file that was previously ignored MUST be reviewed for sensitive content **before** it is un-ignored. |
| Generated blocks | Tooling that renders managed regions into context files (rule synchronizers, task systems) MUST target `AGENTS.md` only. |
| Workspaces too | A directory that holds several projects (an umbrella workspace, a monorepo root) follows the same rule: an `AGENTS.md`, never a `CLAUDE.md`, because a `CLAUDE.md` there would hide every project’s `AGENTS.md` from Claude Code. |

**Migration.** A project still carrying a `CLAUDE.md` from the v2.21
overlay pattern merges any Claude-only content into a harness section of
`AGENTS.md`, drops the `@AGENTS.md` import line and the "record project
knowledge in AGENTS.md" note, and deletes the file. A project that had
only a `CLAUDE.md` renames it to `AGENTS.md`.

————————————————————————

# §6 — Platform & Systems Requirements

## §6.1 — POSIX Compliance

All CLI tools, daemons, and system utilities must be
**POSIX-compliant**. Platform-specific extensions go behind feature
flags and must not be required for core functionality.

## §6.2 — Post-Quantum Cryptography

Crypto subsystems must have migration paths to post-quantum algorithms.
Current implementations should use hybrid schemes where library support
exists.

## §6.3 — Signed & Verified Commits (Non-Negotiable)

Every commit pushed to a Spacecraft Software-controlled Git remote
**must** be cryptographically signed and show "Verified" on the hosting
platform’s commit/PR view (GitHub today; Gitway or any future Spacecraft
Software host inherits the same rule).

**Mandatory rules — violation blocks shipping:**

| Rule | Detail |
|----|----|
| All commits signed | `commit.gpgsign=true` configured globally. SSH signing (`gpg.format=ssh`) is the current default; GPG is acceptable. The signing key MUST be registered as a **Signing** key on the hosting platform — Authentication-only keys do not validate signatures. |
| Authorized signing identity | All commits from v1.12 onwards must be signed with the `Mohamed.Hammad@SpacecraftSoftware.org` key. The committer email and the signing key identity must both resolve to `Mohamed.Hammad@SpacecraftSoftware.org`. Commits predating v1.12 are exempt from this requirement. |
| Hosting-platform "Verified" required | Every commit on a Spacecraft Software remote must show "Verified" on the platform’s commit/PR view. Unsigned or "Unverified" commits MUST be remediated (re-signed via rebase or amend by the original author) before merge to a default branch. |
| Programmatic commits signed too | Bots, CI pipelines, scripted commits, and assistant-driven commits inherit the same rule — no `--no-gpg-sign`, no signing-disabled subshells. The signing pipeline runs unattended, through the signing setup already present where the commit is made (next row). |
| Agents never handle key material | An agent — an AI assistant, a bot, a script, or a CI job — signs only through the signing setup already configured where it runs: git with an SSH agent or a hardware key on a maintainer’s host, or the CI system’s own secret store. It never creates, reads, copies, exports, or asks for a private key, passphrase, password, or access token, and never writes one into a log, a chat, a commit, or a file. When signing is not configured or fails, the agent stops and reports the failure to the maintainer; it does not request a key, switch to another identity, or disable signing to get past it. |
| Rewrites preserve signatures | Rebase, amend, cherry-pick, and squash MUST re-sign each resulting commit. Don’t push history that lost signatures through rewriting. |
| Local verification is best-effort | `git log --show-signature` may report "No signature" on a given host when `~/.ssh/allowed_signers` is not populated — this is a local-verifier gap, not a signing failure. The hosting platform’s "Verified" badge is authoritative. |

**Algorithm note:** Ed25519 SSH signing is the current default. §6.2
calls for PQC readiness across the cryptographic surface; commit-signing
algorithm migration is gated on hosting-platform support for
post-quantum key formats. When GitHub (or Spacecraft Software’s own
Gitway) accepts PQC signing keys, Spacecraft Software commits migrate
accordingly.

## §6.4 — Authorized Contribution Targets (Non-Negotiable)

Spacecraft Software work is published only to namespaces Spacecraft
Software controls. Two are authorized today:
[github.com/Spacecraft-Software](https://github.com/Spacecraft-Software)
(the umbrella organization) and
[github.com/UnbreakableMJ](https://github.com/UnbreakableMJ) (the
maintainer’s personal namespace). A future Spacecraft
Software-controlled host — Gitway, or any successor — inherits the same
standing. Every other destination is **outbound** and gated.

§6.3 says how a commit must be signed on a Spacecraft Software remote;
this section says which remotes those are, how a push reaches them, and
what it takes to send anything anywhere else.

**Mandatory rules — violation blocks shipping:**

| Rule | Detail |
|----|----|
| Default-deny outbound | No `git push`, pull or merge request, patch series, or mailing-list submission to any Git remote outside the authorized namespaces. Silence is a denial, not permission. |
| Automation never initiates | Bots, CI pipelines, scripted workflows, and assistant-driven sessions MUST NEVER open an outbound contribution. Authorization for one contribution does not carry to the next task, session, or repository. |
| Maintainer-only exception | Only Mohamed Hammad, acting explicitly and per contribution, may authorize an outbound submission (§5.4 maintainer discretion). The authorization names the destination and the change; it does not generalize. |
| Registries and trackers included | Publishing to a package registry under a namespace Spacecraft Software does not control (`crates.io`, npm, PyPI, AUR, Nixpkgs, Guix, Flathub, and the like), and filing issues, bug reports, or patches on an external tracker or mailing list, are outbound contributions under this same rule. |
| Forks are inbound-only | A fork under an authorized namespace may be created and pushed to freely — that is our namespace. Turning a fork branch into an upstream pull request is the gated act, not the fork itself. |
| Prefer carrying the patch | When an upstream change is needed, carry the patch in-tree (§4.2 preserves upstream copyright, license texts, and notices) rather than upstreaming it, unless the maintainer authorizes upstreaming. |
| GNU posture does not exempt | An artifact under the free-software/GNU posture (§1) still requires explicit maintainer authorization before anything is sent to GNU, the FSF, or Savannah. That posture yields this standard’s identity clauses (§2, §11–§12, §15); it does not yield this one. |
| HTTPS push transport | Every `git push` to GitHub goes over **HTTPS** (`https://github.com/<owner>/<repo>.git`), never SSH (`git@github.com:<owner>/<repo>.git` or `ssh://git@github.com/<owner>/<repo>.git`). Set the push URL to HTTPS (`git remote set-url --push origin https://github.com/<owner>/<repo>.git`), or rewrite both SSH forms for every repository with `git config --global --add url.https://github.com/.pushInsteadOf git@github.com:` and `git config --global --add url.https://github.com/.pushInsteadOf ssh://git@github.com/`. A remote with an explicit `pushurl` bypasses `pushInsteadOf`, so that `pushurl` is itself set to HTTPS. Tooling that pushes — `construct skill ship`, CI, scripts, assistant-driven sessions — names the HTTPS URL or relies on that rewrite. Authentication goes through the credential helper already configured on the host (for example `gh auth git-credential`); under §6.3 no agent creates, reads, or asks for the token. Transport is independent of signing: commits are still signed under §6.3 and keep “Verified”. Clone and fetch may use either transport. |
| Withdraw mistakes promptly | An outbound submission made without authorization MUST be closed or withdrawn as soon as it is discovered, and the incident recorded. |

## §6.5 — Text File Format (LF, UTF-8, final newline)

Every text file in a Spacecraft Software source tree is a **POSIX text
file**: UTF-8 encoded, LF-terminated, and ending with a newline. §6.1
requires POSIX compliance of the tools; this section requires it of the
files those tools are written in.

**Mandatory rules — violation blocks shipping:**

| Rule | Detail |
|----|----|
| LF line endings | Lines terminate with **LF** (U+000A). CRLF and a lone CR are prohibited — in source, configuration, scripts, documentation, and CI definitions alike. |
| Final newline | Every text file ends with a newline. A file whose last line is unterminated is not a POSIX text file, and it makes every diff that touches the last line carry a spurious `\ No newline at end of file`. |
| UTF-8, no BOM | Text files are encoded UTF-8. A byte-order mark is prohibited: it breaks shebang lines, `#`-comment parsing, and every config reader that expects the first byte of the file to be content. |
| `.gitattributes` required | Every repository MUST ship `.gitattributes` at its root containing `* text=auto eol=lf`. This is the only mechanism that holds regardless of a contributor’s `core.autocrlf` setting — which defaults to `true` on Windows and rewrites the working tree on checkout. Relying on per-clone Git configuration is not compliance. |
| `.editorconfig` required | Every repository MUST ship `.editorconfig` at its root with `root = true` and, under `[*]`, at minimum `charset = utf-8`, `end_of_line = lf`, and `insert_final_newline = true`. It carries the rule to editors that never consult Git. |
| CI gate | CI MUST fail when a tracked text file is **stored** with CRLF. Both config files are advisory to the tools that read them; the gate is what makes the rule binding. The gate reads the index, not the working tree — `git ls-files --eol` reports the stored line ending as `i/lf`, `i/crlf` or `i/mixed`, and any `i/crlf` or `i/mixed` is a violation. A path pinned `-text` is declared binary and is not a text file at all, so it is skipped and its blob keeps whatever bytes it has. Grepping the working tree for a CR byte is **not** a correct implementation: a file pinned `eol=crlf` is stored LF and checked out CRLF by design, so a working-tree grep fails the very exception this section grants. |
| Exceptions | Vendored upstream files keep their upstream line endings (§4.2 — preserve what you build on). Windows-native scripts invoked by `cmd.exe` (`.bat`, `.cmd`) MAY use CRLF where the interpreter requires it. A format whose specification mandates CRLF keeps it. Every such exception is pinned explicitly in `.gitattributes` (`*.bat text eol=crlf`) rather than left to chance. Binary files are unaffected — `text=auto` never touches them. |

**Scope note.** This section governs *files on disk*, not *bytes on a
socket*. The CRLF that HTTP, SMTP, and the other line-oriented wire
protocols require in their framing is unaffected — a protocol
implementation emits what its specification demands.

This is codification of existing practice rather than a new constraint:
`anvil` and `bravais` already carry `* text=auto eol=lf`, and `loran`
and `caliper` already carry the three `.editorconfig` keys. What §6.5
adds is that the convention is now uniform and enforced rather than
rediscovered one repository at a time.

## §6.6 — Local Checks for Private Repositories (Non-Negotiable)

GitHub charges for hosted automation in private repositories. A private
repository therefore runs its checks on machines Spacecraft Software
controls, and never on GitHub-hosted runners.

**Mandatory rules — violation blocks shipping:**

| Rule | Detail |
|----|----|
| No GitHub-hosted runs | A private repository shall not run a GitHub Actions workflow on a GitHub-hosted runner, and shall not use any other billed GitHub service to check, build, or release it. |
| Self-hosted runners | A private repository may run workflows on self-hosted runners that Spacecraft Software controls. Every workflow that can run shall then name only such runners. A repository with no self-hosted runner shall have GitHub Actions turned off in its settings. |
| Documented workflows | A private repository may keep workflow files that are turned off, and document what they would do if the repository became public. |
| One command | The repository shall provide one command that runs every check this Standard requires of it, and its `AGENTS.md` shall name that command. |
| Pass before it ships | The command shall pass on a commit before that commit is merged or released. The pull request records that it passed, and on which commit. A tracked Git hook may call the command, but does not replace the record: hooks are opt-in per clone. |
| Reading “CI” | Wherever this Standard says that CI runs, gates, or fails on something, a private repository meets that requirement with this command. This includes §4.3, §5.6, and §6.5. |

Public repositories are not affected. A repository that becomes private
shall meet this section when it does.

————————————————————————

# §7 — Shell Environment

Spacecraft Software tooling, documentation, and CI pipelines target
**four first-class shell environments**: **Nushell**, **Ion**,
**Brush**, and **Bash**. All four are equally supported; none is
deprecated or downgraded.

## §7.1 — Script Portability Policy

| Rule | Detail |
|----|----|
| Default: POSIX-compatible | Shell scripts in source trees, CI pipelines, `Makefile` targets, and documentation examples **must** be written to the POSIX sh subset unless a shell-native feature is required. POSIX scripts run correctly in Bash and Brush without modification. |
| Nushell / Ion native variants when needed | When a task cannot be expressed cleanly in POSIX sh (structured data pipelines, typed parameters, Nushell modules), provide a Nushell (`.nu`) and/or Ion-native variant alongside the POSIX version. Do not force POSIX-only idioms that degrade the Nushell or Ion experience. |
| No Bashisms in shared scripts | Bash-only extensions (`[[ ]]`, `(( ))`, process substitution `<(...)`, `${var^^}`, indexed arrays) are prohibited in files intended for all four shells. Bash-specific scripts are permitted only when explicitly scoped (e.g., `#!/usr/bin/env bash` shebang, clearly labeled). |
| Graceful shell detection | Tools that need runtime shell detection must inform the user or degrade gracefully rather than silently failing in non-Bash environments. |

## §7.2 — Commands Handed to a User

When an agent, a document, or a tool’s output gives a person **two or
more commands to run in sequence**, it ends the list with **one line
that runs them all**, so the whole sequence is one copy and one paste.
The separate commands stay above it, each readable on its own; the
combined line is the convenience, not a replacement.

The line must **stop at the first command that fails**. A sequence is
handed over because each step depends on the one before it — a `cd` the
next command needs, a build the install consumes, a fetch the log reads
— and a line that carries on past a failure runs the later steps against
a state that does not exist, often with worse results than the failure
itself. A plain `;` gives that guarantee in some shells and not in
others, so the joiner is chosen for the shell that will run the line.

| Rule | Detail |
|----|----|
| When it applies | Two or more commands the reader is meant to run together, one after the other, in one shell. A single command needs no combined line. Commands meant for different hosts, different shells, or different points in a procedure (“run this, then check the output before going on”) are separate hand-offs and are not combined. |
| Placement and content | The combined line comes last, in its own code block. It carries exactly the commands listed above it, in the same order, with nothing added, dropped, or rewritten except what joining them requires. Comments are left out of it. |
| Joiner per shell | Join with the shell’s fail-fast operator, not a plain separator. POSIX sh, Bash, Brush, dash, ash, and zsh use `&&`. Ion, fish 3 or later, and PowerShell 7 or later also use `&&`. **Nushell uses `;`**, because a failed command — an external command exiting non-zero included — raises an error that ends the line, and Nushell does not accept `&&` between commands. Windows PowerShell 5.1, which has no `&&`, uses `cmd1; if ($?) { cmd2 }`. A shell not named here uses its own fail-fast operator; when that is not known, the plain separator is used and the hand-off says, in one line, that it does not stop on failure. |
| Which shell | The combined line is written for the same shell as the commands above it — the login shell of the person who will run it, not the shell the project’s scripts target. A POSIX line handed to a Nushell user is wrong even when each command is in the common subset, because the joiner differs. |
| Commands with their own operators | In a POSIX shell, a listed command that itself contains `||`, `;`, or `&` is wrapped in a brace group, `{ cmd || alt; }`, before it is joined, so the operators bind as the separate command did. A pipeline needs no wrapping; its status is its last command’s. |
| What never goes in | A command that opens an interactive session, runs in the foreground until stopped (a server, a watcher, an editor), or is destructive and meant to be run only after reading the output of the steps before it. A long-running command may end the line if the steps before it only prepare for it; otherwise the line stops short of it and the hand-off says so. |

For example, three commands for a Bash user:

    git fetch origin main
    git switch -c fix-typo origin/main
    make md

end with:

    git fetch origin main && git switch -c fix-typo origin/main && make md

and the same three for a Nushell user end with:

    git fetch origin main ; git switch -c fix-typo origin/main ; make md

————————————————————————

# §8 — Documentation (Texinfo)

Spacecraft Software user-facing projects should ship a **Texinfo
manual** as the canonical technical reference. Texinfo is the preferred
format for reference documentation that accompanies distributed
software, following GNU project conventions.

## §8.1 — When a Texinfo Manual Is Required

| Project type | Requirement |
|----|----|
| CLI / TUI / GUI application with substantive user-facing functionality | **MUST** ship a Texinfo manual covering invocation, options, concepts, and examples |
| Library with a public API | **SHOULD** ship a Texinfo reference manual covering all public interfaces |
| Simple script / internal tooling | **MAY** skip; a well-structured `README.md` suffices |

## §8.2 — Source Format and File Layout

- Source files use the `.texi` extension (Texinfo 7.x+).

- Manuals live at `doc/<project>.texi` in the project root.

- The project’s top-level `Makefile` must expose three targets:
  `make info`, `make html`, `make pdf`.

## §8.3 — Required Structural Elements

Every Texinfo manual must include the following elements:

| Element                      | Purpose                                    |
|------------------------------|--------------------------------------------|
| `@dircategory` / `@direntry` | Registers the manual in the Info directory |
| `@copying` block             | License statement and copyright notice     |
| `@titlepage`                 | Title, version, author, and copyright      |
| `@node Top` + `@top`         | Required top-level node for Info readers   |
| `@menu` per chapter          | Navigation structure                       |

## §8.4 — Output Formats

Build and ship all three output formats:

| Format  | Tool                    | Purpose                                 |
|---------|-------------------------|-----------------------------------------|
| `.info` | `makeinfo` / `texi2any` | Info readers (Emacs, standalone `info`) |
| `.html` | `makeinfo --html`       | Project documentation website           |
| `.pdf`  | `texi2pdf`              | Printable reference                     |

Install `.info` files using `install-info` at package install time so
they appear in the system Info directory.

## §8.5 — Licensing

Texinfo manuals are **document-class** artifacts (§4.1.1) and default to
**CC-BY-SA-4.0**. **GFDL-1.3-or-later** is a permitted alternative when
the manual is distributed alongside GPL-licensed software and
compatibility with GNU documentation collections is desired. Include the
chosen license in `LICENSES/` per §4.3.

## §8.6 — Packaging Integration

Package manifests must install the `.info` file and register it with
`install-info`:

| Package manager | Requirements |
|----|----|
| **Guix** (`packaging/guix.scm`) | Add `texinfo` as a native input; run `install-info` in the install phase |
| **Nix** (`packaging/default.nix`) | Add `texinfo` to `nativeBuildInputs`; standard Autoconf/Make `installPhase` handles `install-info` automatically |
| **PKGBUILD** (`packaging/PKGBUILD`) | Add `texinfo` to `makedepends`; `install -Dm644` for `.info` files; call `install-info` in `post_install` |

————————————————————————

# §9 — Privacy-Friendly Application (PFA) Policy

Every Spacecraft Software application must satisfy **all three** PFA
requirements:

| Requirement | Rule |
|----|----|
| No Tracking/No Ads | Zero advertising, tracking, analytics SDKs, or telemetry beacons |
| Minimal Permissions | Only essential permissions; requested lazily at point of use, never eagerly |
| Local Storage | User data stored locally by default; sync is strictly opt-in, E2E encrypted |

When reviewing or designing any feature that touches data handling,
permissions, or networking, verify all three PFA requirements are met.

## §9.1 — No Third-Party Subresources

The three requirements above are written for an **application**, and
that scoping left a gap wide enough to drive a stylesheet through. A
Spacecraft Software document is not an application, so nothing in §9
reached the HTML this standard itself publishes — which loaded its two
fonts from a third-party CDN, disclosing every reader’s IP address,
User-Agent and Referer to that CDN on every page view, with no notice
and no opt-in. No tracker was involved and no analytics SDK was shipped,
so the letter of the first row was satisfied while its purpose was not.

**The scope is therefore widened, and the rule is stated as an artifact
property rather than an application property.** No Spacecraft Software
artifact — application, library, document, stylesheet, diagram, slide,
or generated page — may fetch a subresource from a host the project does
not control at render time.

- **Fonts are resolved locally or bundled — never fetched.** The
  baseline is an `@font-face` rule whose `src` names `local()` only,
  backed by the generic `monospace` fallback: an installed copy is used,
  and where none exists the artifact degrades to a system font without
  ever opening a connection. An artifact that needs the face to render
  faithfully for every reader **may** additionally ship the font file
  beside itself and list it after the `local()` entry — §12’s license
  whitelist (OFL, Apache-2.0, UFL, CC0) exists precisely so those files
  may be redistributed. Bundling is a fidelity choice; what this section
  forbids is the third-party fetch, which neither form makes. §12 names
  Google Fonts as a place to *verify* a font is freely licensed; it has
  never mandated that as a delivery channel, and an artifact that reads
  it as one has misread it.

- **Scripts, stylesheets, images and media follow the same rule.** A CDN
  reference is a third-party subresource whatever it carries.

- **Degrading is not complying.** A fallback that renders acceptably
  when the fetch fails does not cure the fetch. The request is the
  disclosure.

- **Hyperlinks are unaffected.** A link a reader chooses to follow is
  not a subresource; this section governs what an artifact loads on the
  reader’s behalf, without being asked.

- **The exception is narrow and must be declared.** Where an artifact
  genuinely cannot function without a third-party fetch, the dependency
  is documented in the artifact’s `README.md` in the same manner as a
  §3.1 memory-safe-language exemption, naming the host, the data
  disclosed, and why no bundled alternative exists.

An artifact that is self-contained is also offline-capable,
reproducible, and immune to an upstream host disappearing — so this
section costs little beyond the bytes it bundles.

————————————————————————

# §10 — Key Bindings

All interactive applications must support **both**:

**Scope.** This chapter does **not** apply to projects registered as
**games** under §18.5 — games are exempt from §10 in full, including the
CUA and Vim rows below. Modal editing and text-editor chords are a poor
fit for real-time play; a game’s control scheme is entirely at the
maintainer’s discretion. §18.5 restates the useful parts as
recommendations a game may decline.

| Scheme | Requirement |
|----|----|
| **CUA** | Standard bindings (Ctrl+C/X/V/Z/S) must work in all text input contexts |
| **Vim** | Modal editing layer (Normal / Insert / Visual mode) as opt-in feature. Minimum: hjkl navigation where full Vim layer is impractical |

**Remappability (mandatory).** Every binding must be user-remappable
through the project’s configuration layer — a fixed, non-configurable
keymap is non-compliant. Users of alternative input devices, non-QWERTY
layouts, and assistive technology cannot be assumed to reach any
particular chord.

**Reserved assistive-technology chords.** The following modifiers are
claimed by screen readers and **must not** be captured by a Spacecraft
Software application; capturing them takes keys away from the users who
depend on them most:

| Chord | Claimed by |
|----|----|
| `Insert` / `CapsLock` | NVDA (Windows) — the NVDA modifier key |
| `Insert` / `KP_Insert` | Orca (GNOME/Linux) — the screen reader’s own modifier |
| `Ctrl`+`Option` | VoiceOver (macOS) — the "VO" modifier |

Every action reachable by pointer must also be reachable by keyboard;
focus order must be linear and the focused element must be visibly
indicated. See §18 for the wider accessibility requirements this
supports.

————————————————————————

# §11 — Spacecraft Software Color Palettes (WCAG-Compliant)

Spacecraft Software ships a **palette family**. Every palette in the
family declares exactly one **canvas**, a full set of §11.1 role tokens,
and a verified contrast matrix.

**`Steelbore Modern` is the default and canonical palette.** Every
artifact uses Modern unless its project explicitly declares an alternate
under §11.4. The remainder of §11 defines Modern; §11.2 and §11.3 define
the alternates.

| Theme slug | Palette | Canvas | Polarity | Status |
|----|----|----|----|----|
| `steelbore` | Steelbore Modern | `Void Navy` | Dark | **Default** — all artifacts unless declared |
| `steelbore-classic` | Steelbore Classic | `Void Navy` | Dark | Legacy contract (§11.2) |
| `steelbore-blue` | Steelbore Blue | `Orbit Navy` | Dark | Alternate (§11.3) |
| `steelbore-magnetar` | Steelbore Magnetar | `Core Black` | Dark | Alternate (§11.3) |
| `steelbore-biolume` | Steelbore Biolume | `Circuit Navy` | Dark | Alternate (§11.3) |
| `steelbore-navywhite` | Steelbore NavyWhite | `Pearl Silver` | **Light** | Alternate (§11.3) — the family light default |
| `tokyonight` | Tokyo Night | `Night` | Dark | Alternate (§11.3) |
| `steelbore-hanzosteel` | Steelbore Hanzo Steel | `Sumi Black` | Dark | Alternate (§11.3) |
| `steelbore-blackpinkpanther` | Steelbore BlackPinkPanther | `Runway Black` | Dark | Alternate (§11.3) — slug reused at v2.08 |
| `steelbore-green` | Steelbore Green | `Vampire Black` | Dark | Alternate (§11.3) |
| `steelbore-greenalt` | Steelbore Green Alt | `Vampire Black` | Dark | Alternate (§11.3) |
| `steelbore-umbra-cvd` | Steelbore Umbra | `Umbral Black` | Dark | Alternate (§11.3) — CVD-native (v2.19) |
| `steelbore-dawn` | Steelbore Dawn | `Dawn Haze` | Light | Light palette (§11.3.11, v2.21) |
| `steelbore-blue-light` | Steelbore Blue Light | `Arctic Haze` | Light | Light palette (§11.3.11, v2.21) |
| `steelbore-magnetar-light` | Steelbore Magnetar Light | `Magnetar Haze` | Light | Light palette (§11.3.11, v2.21) |
| `steelbore-biolume-light` | Steelbore Biolume Light | `Biolume Haze` | Light | Light palette (§11.3.11, v2.21) |
| `tokyonight-light` | Tokyo Night Light | `Tokyo Day Haze` | Light | Light palette (§11.3.11, v2.21) |
| `steelbore-blackpinkpanther-light` | BlackPinkPanther Light | `Panther Blush` | Light | Light palette (§11.3.11, v2.21) |
| `steelbore-green-light` | Steelbore Green Light | `Matrix Paper` | Light | Light palette (§11.3.11, v2.21) |
| `steelbore-greenalt-light` | Steelbore Green Alt Light | `Matrix Paper` | Light | Light palette (§11.3.11, v2.21) |
| `steelbore-umbra-cvd-light` | Steelbore Umbra CVD Light | `Umbra Dawn` | Light | Light palette (§11.3.11, v2.21) — CVD-native |
| `steelbore-hanzosteel-light` | Hanzo Steel Light | `Hanzo Yellow` | Light | Light palette (§11.3.11, v2.21) |

**Polarity** is the canvas’s light/dark class, and it is normative
content: §11.6.2 pairs a dark palette with a light one so an application
can follow the platform’s color-scheme preference. Until v2.21 every
conforming member was dark-canvas except `steelbore-navywhite`; v2.21
adds a light palette for each dark one (§11.3.11).

## §11.0 — Steelbore Modern (canonical palette)

The permitted colors for Steelbore Modern (the **Steelbore 2**
generation):

| Token          | Class      | Role                            |
|----------------|------------|---------------------------------|
| Void Navy      | Canvas     | **Background — all surfaces**   |
| Quantum Blue   | Surface    | Elevated panels / cards         |
| Deep Matrix    | Surface    | Code blocks / terminal wells    |
| Platinum Mist  | Foreground | Body text / default readout     |
| Plasma Orange  | Foreground | Primary accent / active readout |
| Pulse Violet   | Foreground | Structure / links / borders     |
| Acid Lime      | Foreground | Success / safe status / focus   |
| Mars Red       | Foreground | Error status                    |
| Plasma Magenta | Foreground | Warning / attention             |

**Void Navy is the mandatory canvas for every surface under Steelbore
Modern**, and Modern is the default palette, so Void Navy is the
background of every Spacecraft Software artifact that has not declared
an alternate under §11.4. Within a palette the canvas is non-negotiable:
surface-class tokens are *fills placed on* the canvas, never
replacements for it. Mixing tokens across palettes is forbidden (§11.4).

## §11.0.1 — The Surface Class

New in Steelbore 2. Surface tokens carry the following hard rules:

- Surface tokens are **never text colors**. Quantum Blue is 1.40:1 and
  Deep Matrix 1.14:1 against Void Navy — both are illegible as
  foregrounds anywhere.

- A surface’s edge against the canvas (1.40:1 / 1.14:1) does not meet
  the 3:1 non-text floor. Where the boundary is meaningful, it **must**
  be drawn — a Pulse Violet border (5.51:1 vs canvas) is the canonical
  edge.

- Surfaces never nest on each other without a measured boundary.

## §11.0.2 — Scope of the Contrast Guarantee

Every foreground token is verified with the WCAG relative-luminance
formula against all three backgrounds it may legally appear on. AA
floors: **4.5:1** normal text (1.4.3); **3:1** large text and non-text
UI (1.4.3, 1.4.11). EN 301 549 V4.1.1 clause 11 (11.1.4.3, 11.1.4.11)
inherits the same criteria for non-web software; the EAA has been
enforceable since 2025-06-28.

| Foreground     | vs Void Navy | vs Quantum Blue | vs Deep Matrix |
|----------------|--------------|-----------------|----------------|
| Platinum Mist  | 15.09:1      | 10.78:1         | 13.27:1        |
| Plasma Orange  | 6.66:1       | 4.76:1          | 5.85:1         |
| Pulse Violet   | 5.51:1       | **3.93:1** †    | 4.84:1         |
| Acid Lime      | 16.75:1      | 11.97:1         | 14.73:1        |
| Mars Red       | 5.77:1       | **4.12:1** †    | 5.07:1         |
| Plasma Magenta | 6.41:1       | 4.58:1          | 5.63:1         |

† **Restricted pairings.** On Quantum Blue, Pulse Violet and Mars Red
fall below 4.5:1 and are limited to **large text (≥18.66 px bold / ≥24
px regular), icons, and non-text UI** (≥3:1). Normal-size error prose on
a surface is set in Platinum Mist carrying the mandatory `[ERROR]` tag
(§18.2), with Mars Red as border or icon accent only.

The guarantee covers the eighteen pairings in the matrix above **only**,
and only for Steelbore Modern. **Every palette in the family carries its
own verified matrix** — §11.2 for Classic, §11.3 for the alternates —
measured the same way against that palette’s own canvas and surfaces;
the complete per-palette matrices ship in the canonical `steelbore.toml`
(§11.4). Foreground tokens paired with *each other* mostly fail the 3:1
floor (Acid Lime on Platinum Mist is 1.11:1; Plasma Orange on Mars Red
is 1.15:1). Therefore:

- Rendering palette-colored **text on a palette-colored fill** (a chip,
  badge, filled button, or selected row) is **forbidden** unless that
  specific pair has been measured at ≥4.5:1 for text, or ≥3:1 for
  non-text boundaries.

- Color may never be the **sole** carrier of meaning — every colored
  status also carries a text tag or symbol (§18.2): `[OK]` `[WARN]`
  `[ERROR]` `[INFO]`.

- The visible **focus indicator** is Acid Lime (16.75:1) — comfortably
  above the 3:1 indicator floor, satisfying WCAG 2.2 §2.4.11 on every
  background.

For document/file generation → load the `spacecraft-document-format`
skill. For IDE/terminal themes → load the `spacecraft-theme-factory`
skill.

## §11.1 — Steelbore Theme (Application Theming Standard)

When building a new Spacecraft Software application (GUI, TUI, or web),
all palette references **must** be accessed through a named theme called
**`Steelbore`** rather than referenced as bare hex literals.

The **eleven role tokens below are the contract for every palette in the
family**: Modern, and each alternate in §11.3, binds this same set to
its own colors, so application logic written against the contract works
unchanged under any of them. (Classic is the one exception — it keeps
its legacy six-role contract, §11.2.) The canonical binding, and the
default, is Steelbore Modern:

| Theme token   | Maps to palette token |
|---------------|-----------------------|
| `background`  | Void Navy             |
| `surface`     | Quantum Blue          |
| `surface-alt` | Deep Matrix           |
| `foreground`  | Platinum Mist         |
| `accent`      | Plasma Orange         |
| `structure`   | Pulse Violet          |
| `success`     | Acid Lime             |
| `error`       | Mars Red              |
| `warning`     | Plasma Magenta        |
| `focus`       | Acid Lime             |
| `border`      | Pulse Violet          |

**Rationale:** isolating palette references behind the `Steelbore` theme
name makes it trivial for end users to substitute a custom theme without
touching application logic — swap the theme, not every hex literal.

- The theme file/module **must** be named `steelbore` (snake_case) in
  the project’s theme registry, configuration layer, or equivalent
  (e.g., `themes/steelbore.json`, `steelbore.toml`, a Rust
  `Theme::Steelbore` variant).

- Hard-coding palette hex values directly in UI logic is **forbidden**
  for new apps. Use theme tokens exclusively.

- Existing apps are encouraged but not required to migrate; new apps are
  required. Apps still shipping the v1.33 six-token palette remain
  compliant until their next minor release, after which the Steelbore 2
  contract applies.

### §11.1.1 — Accessibility Variants (additive siblings)

`steelbore` is and remains the **sole default theme**. The variants
below are **additive siblings** inside the same theme registry, selected
only by explicit user action or by the §18.1 accessible-mode toggle.
They never alter, replace, or take precedence over `steelbore`, and the
§11 canonical palette table above is unchanged by their existence.

The variant *pattern* generalizes to the whole family: a project that
has declared an alternate palette under §11.4 ships
`<palette-slug>-high-contrast` as its accessible-mode target, with that
palette’s lifts as given in §11.2 and §11.3. `steelbore-mono` is
palette-independent and serves every palette. From v2.18 a palette may
also have `<palette-slug>-cvd` and `<palette-slug>-cvd-high-contrast`
siblings for color-vision deficiency (below).

| Variant | Selected by | Behavior |
|----|----|----|
| `steelbore` | **Default** — always, unless overridden | Canonical §11 palette, unchanged |
| `steelbore-high-contrast` | §18.1 accessible mode, or explicit selection | Every foreground role token lifted to ≥7:1 (WCAG AAA) on Void Navy |
| `steelbore-mono` | Explicit selection, or `NO_COLOR` | 4-bit ANSI only — defers entirely to the user’s terminal palette |
| `steelbore-cvd` | `cvd = true` (§11.6.4), or explicit selection | Tokens that collapse under simulated CVD replaced; same canvas (v2.18) |
| `steelbore-cvd-high-contrast` | `cvd = true` plus §18.1 accessible mode or platform high contrast | The CVD sibling with every text role ≥7:1 on Void Navy (v2.18) |

`steelbore-high-contrast` lifts **only the four tokens that need it**;
tokens already at or above 7:1 carry over untouched, keeping the variant
as close to the brand as accessibility permits:

| Theme token  | Base token     | Variant token           | Contrast vs Void Navy |
|--------------|----------------|-------------------------|-----------------------|
| `background` | Void Navy      | (unchanged)             | (canvas)              |
| `foreground` | Platinum Mist  | (unchanged)             | 15.09:1               |
| `accent`     | Plasma Orange  | **Plasma Orange Lift**  | 8.70:1                |
| `structure`  | Pulse Violet   | **Pulse Violet Lift**   | 9.19:1                |
| `success`    | Acid Lime      | (unchanged)             | 16.75:1               |
| `error`      | Mars Red       | **Mars Red Lift**       | 8.08:1                |
| `warning`    | Plasma Magenta | **Plasma Magenta Lift** | 8.66:1                |

Only `accent`, `structure`, `error`, and `warning` shift; the other
tokens are §11 values verbatim, with alias tokens following their bases
(`focus` stays Acid Lime; `border` follows `structure` to Pulse Violet
Lift, keeping every foreground-class role token at or above 7:1). In the
variant, all four lifted tokens also clear 4.5:1 on both surfaces
(weakest pairing: `error` Mars Red Lift on Quantum Blue, 5.77:1), so the
§11.0.2 † restrictions do not apply under high contrast. **Void Navy
remains the background in every variant** — high contrast is achieved by
lifting foregrounds, never by abandoning the canvas. The lifted hexes
are accessibility-derived lifts of existing role tokens, not new brand
colors, and may not be used outside the variant.

**Color-vision-deficiency siblings (v2.18)**

A **color-vision-deficiency (CVD) sibling** is a third kind of additive
sibling, alongside the high-contrast and mono variants. It exists
because the §18.2.1 text tags keep every palette *compliant* for a
color-blind reader, but do not keep its color channel *informative*:
measured under simulation, every palette in the family has at least one
pair of role tokens that a protanope, deuteranope, or tritanope cannot
tell apart, and Modern’s `error` (Mars Red) falls below the 4.5:1 text
floor once a protanope sees it. CVD is a property of the person, not of
the project, so it is a sibling the user selects — never a new default,
never a new brand, and never a palette a project declares under §11.4.

- **Naming.** `<base>-cvd` is the CVD sibling of palette `<base>`;
  `<base>-cvd-high-contrast` is its high-contrast reading, rendered when
  the user has asked for both (§11.6.3, stage 2). A sibling keeps its
  base’s canvas and both surface tokens verbatim and changes only the
  tokens that collapse under simulation.

- **Coverage (v2.18, extended v2.20 and v2.21).** v2.18 gave CVD
  siblings to `steelbore` (Modern) and `steelbore-navywhite`, the
  family’s dark default and light default, so a CVD user keeps the
  property across a §11.6.2 light/dark switch. v2.20 extends them to the
  other eight conforming palettes: `steelbore-blue`,
  `steelbore-magnetar`, `steelbore-biolume`, `tokyonight`,
  `steelbore-hanzosteel`, `steelbore-blackpinkpanther`,
  `steelbore-green`, and `steelbore-greenalt` — twenty sibling themes.
  v2.21 adds siblings for the nine §11.3.11 light palettes that are not
  CVD-native, eighteen more — thirty-eight in all. Four kinds of theme
  have none, each for a stated reason: `steelbore-mono` is achromatic,
  so hue carries nothing a CVD sibling could repair; `steelbore-classic`
  keeps its legacy six-role contract (§11.2) and binds no surface class
  to gate; the §11.5 fidelity palettes are recorded verbatim and are
  never adopted; and a CVD-native palette (below) is its own CVD
  reading. A palette with no CVD sibling is answered by its base theme
  plus the §18.2.1 tags (§11.6.3 falls through).

- **Not a brand color.** Every hex a CVD sibling introduces is
  accessibility-derived, exactly like a high-contrast lift, and may not
  be used outside the sibling. The values live in `steelbore.toml`
  (§11.4) with their contrast tables; the TOML’s `[meta] cvd-set` lists
  the siblings and `[resolution.cvd]` maps each base to its sibling.

- **CVD-native palettes (v2.19).** A palette whose *own* role tokens
  pass the method below needs no sibling. It is listed in the TOML’s
  `[meta] cvd-native` with its `-high-contrast` sibling, gated exactly
  like `cvd-set`, and `[resolution.cvd]` maps it to itself, so a
  `cvd = true` declaration keeps it. It is otherwise an ordinary §11.3
  alternate: a project may declare it under §11.4, and it is registered
  under §11.6.1. Steelbore Umbra (§11.3.10) is the first.

- **Roles beyond the eleven.** A CVD sibling also binds `info`, the diff
  trio (`diff-add`, `diff-remove`, `diff-change`), and the sixteen ANSI
  terminal slots, because those are where color carries meaning in a
  terminal. In a CVD sibling ANSI red, green, and blue alias `error`,
  `success`, and `accent`, so a tool that colors by ANSI slot and a tool
  that colors by role agree.

**Method.** The method is normative; the CI gate in the
`steelbore-color-palette` repository enforces it on every theme in
`cvd-set` and `cvd-native`.

| Concern | Rule |
|----|----|
| **Simulation** | Machado, Oliveira & Fernandes (2009), applied in **linear** sRGB: decode, apply the matrix, clamp, re-encode to eight bits. Protanopia, deuteranopia, and tritanopia at severity 1.0, and protanomaly, deuteranomaly, and tritanomaly at severity 0.6, plus normal vision. Achromatopsia is **reported, never gated**: with no hue at all, only the §18.2.1 tags can carry a four-way status |
| **Separability** | CIEDE2000 (CIE/ISO 11664-6) ≥12 between every gated pair, under normal vision and every gated simulation. The bar of 12 is the **maintainer’s chosen design threshold** for small status marks. It is not a WCAG number: WCAG defines no color-difference criterion, and presenting one as WCAG would misstate the source |
| **Gated pairs** | Every pair of `success`, `warning`, `error`, `info`; `accent` against `error`, `warning`, and `success`; `structure` against `success`, `warning`, and `error`; the three diff pairs; and ANSI slots (1,2), (2,3), (1,3), (1,5), (4,6) and their bright equivalents |
| **Contrast** | WCAG 2.2: every text role ≥4.5:1 on the canvas and both surfaces, and ≥7:1 on the canvas in a `-cvd-high-contrast` sibling or a CVD-native `-high-contrast` sibling; `focus` and `border` ≥3:1 (non-text); ANSI slots 1–15 ≥4.5:1 on the canvas (slot 0 exempt, and on a light canvas the fill slots 7 and 15) |
| **Perceived contrast** | The WCAG ratio re-derived from the *simulated* pair, under every gated simulation: ≥4.5:1 on the canvas, ≥3:1 on both surfaces. A protanope sees the simulated red, not the authored one |

**The v2.18 siblings.** Token names only; the values are in
`steelbore.toml`. Ratios are against each sibling’s canvas (Void Navy,
or Pearl Silver for NavyWhite); every role clears the method above on
all three backgrounds.

| Role | `steelbore-cvd` | `-cvd-high-contrast` | `steelbore-navywhite-cvd` | `-cvd-high-contrast` |
|----|----|----|----|----|
| `foreground` | Platinum Mist 15.09:1 | Platinum Mist 15.09:1 | Lunar Navy 14.09:1 | Lunar Navy 14.09:1 |
| `accent` | **Spectra Sky** 8.56:1 | **Spectra Sky** 8.56:1 | **Lunar Indigo** 10.41:1 | **Lunar Indigo Lift** 7.47:1 |
| `structure` | Pulse Violet Lift 9.19:1 | **Periwinkle Vector** 7.10:1 | Lunar Navy Soft 12.36:1 | **Abyssal Violet** 14.83:1 |
| `success` | **Aurora Teal** 15.46:1 | **Aurora Teal** 15.46:1 | **Lagoon Deep** 5.90:1 | **Lagoon Lift** 10.61:1 |
| `error` | **Signal Coral** 7.73:1 | **Signal Coral Lift** 7.92:1 | **Garnet Deep** 5.42:1 | **Garnet Lift** 7.02:1 |
| `warning` | **Solar Amber** 13.26:1 | **Corona Yellow** 15.93:1 | **Umber Deep** 8.61:1 | **Umber Lift** 8.41:1 |
| `focus` | Acid Lime 16.75:1 | Acid Lime 16.75:1 | Lunar Indigo 10.41:1 | Lunar Indigo Lift 7.47:1 |
| `border`, `info` | follow `structure` | follow `structure` | `border` follows `structure`; `info` follows `accent` | as base |

- **Why the dark accent leaves Plasma Orange.** Plasma Orange drops to
  3.34:1 on Quantum Blue under simulated protanopia, and orange against
  any red `error` stays below the separability bar under deuteranopia
  and tritanopia. `steelbore-cvd` therefore moves `accent` to a sky blue
  (Spectra Sky), the axis red–green deficiency preserves, and moves
  `warning` off Plasma Magenta, which collapses into Pulse Violet under
  protanopia.

- **Why the light accent leaves Cerulean Deep.** On a light canvas every
  AA text token sits at low lightness, so hue carries less of the load.
  Cerulean Deep collides with any CVD-safe `success` under tritanopia;
  `steelbore-navywhite-cvd` uses Lunar Indigo and builds the statuses as
  a lightness ladder.

- **What the siblings do not fix.** Under achromatopsia the worst pairs
  fall to a ΔE00 of about 1. Simulation is a model, not a person: no
  palette is distinguishable for every viewer on every display, which is
  why §18.2.1’s tags remain mandatory in every theme, CVD siblings
  included.

**The v2.20 siblings.** Token names only; the values, and the measured
contrast tables, are in `steelbore.toml`, where every new hex is a named
swatch in its base palette’s table. Each sibling keeps its base’s
canvas, both surfaces, and every role token the method allows; the table
lists only the roles that move, against the base theme. The last column
is the worst gated CIEDE2000 under any simulation, `-cvd` /
`-cvd-high-contrast`.

| Base | `-cvd` changes | `-cvd-high-contrast` changes | Worst ΔE00 |
|----|----|----|----|
| `steelbore-blue` | accent Ion Blue, success Nebula Teal | accent Azure Bright, structure Azure Hue, success Aurora Moss, error Ember Rose, warning Solar Amber Lift | 12.8 / 13.0 |
| `steelbore-magnetar` | success Mint Pulse | accent Magenta Lift, success Mint Pulse Lift, error Ember Glow | 13.1 / 12.4 |
| `steelbore-biolume` | error Ember Coral, warning Solar Sand | success Biolume Teal Lift, error Ember Coral Lift, warning Solar Sand Lift | 12.2 / 13.0 |
| `tokyonight` | success Bamboo Green, error Sakura Rose, warning Lantern Bronze | accent Tokyo Blue Lift, success Bamboo Lift, error Sakura Lift, warning Lantern Bronze Lift | 13.0 / 12.2 |
| `steelbore-hanzosteel` | accent Pale Gold, structure Citron Steel, success Jade Signal, error Crimson Glint, warning Tsuba Bronze | accent Pale Gold Lift, structure Antique Gold, success Jade Edge, error Crimson Glint Lift, warning Forged Gold | 13.0 / 13.0 |
| `steelbore-blackpinkpanther` | accent Spotlight Pink, structure Flamingo Flash, success Mint Glow, error Peach Ember | accent Spotlight Lift, structure Flamingo Flash Lift, error Runway Coral, warning Marquee Amber, focus Hot Pink Lift | 13.1 / 13.0 |
| `steelbore-green` | structure Lucky Jade, success Chartreuse Code, error Signal Rose | structure Lucky Mint, success Cascade Lift, error Signal Mauve, warning Solar Amber Bright | 13.0 / 13.0 |
| `steelbore-greenalt` | accent Erin Prime, structure Moss Code, error Rain Rose, warning Rain Sand | accent Erin Prime Lift, structure Rain Sage, success Cascade Code, error Rain Rose Lift, warning Rain Sand Lift | 13.0 / 13.0 |

- **Why Hanzo Steel’s accent turns pale.** Hanzo Steel’s accent,
  structure, and warning are all golds, and under protanopia and
  deuteranopia golds of similar lightness are one color. The siblings
  separate them by lightness and hue together: the `-cvd` accent lifts
  to Pale Gold, structure moves toward citron, and warning drops to a
  bronze. This is the largest identity change in the set, and it is the
  price of telling those three roles apart.

- **Blue loses its restriction.** Steelbore Blue’s Electric Blue accent
  is restricted to large text and non-text UI (§11.3.1). Its `-cvd`
  accent, Ion Blue, clears 4.5:1 on all three backgrounds, so the
  sibling has no restricted pairing.

- **Green and Green Alt move structure off the green axis.** Their base
  `structure` and `success` are both greens that merge under tritanopia;
  the siblings move one of them away from the axis the other holds.

## §11.2 — Steelbore Classic Color Palette

**Steelbore Classic** is the original six-token palette that served as
the canonical palette through v1.33. It is **preserved as a named member
of the palette family** — not retired — and remains available to any
project that declares it under §11.4. It shares Void Navy with Modern.

| Token          | Role                          | vs Void Navy |
|----------------|-------------------------------|--------------|
| Void Navy      | **Background / canvas**       | (canvas)     |
| Molten Amber   | Primary text / active readout | 7.64:1       |
| Steel Blue     | Primary accent / structural   | 4.77:1       |
| Radium Green   | Success / safe status         | 14.87:1      |
| Red Oxide      | Warning / error status        | 6.74:1       |
| Liquid Coolant | Info / links                  | 14.74:1      |

Classic keeps its **legacy six-role contract** (`background`,
`foreground`, `accent`, `success`, `error`, `info`) rather than the
eleven-token §11.1 contract. It defines **no surface class**, so §11.0.1
does not apply to it and every foreground is measured against Void Navy
alone. Its high-contrast sibling `steelbore-classic-high-contrast` lifts
`accent` to Steel Blue Lift (8.73:1) and `error` to Red Oxide Lift
(8.41:1); the other four tokens are already ≥7:1 and carry over
verbatim.

Because Classic pairs its tokens against a single background, the
token-on-token rule of §11.0.2 applies to it unchanged — Molten Amber on
Red Oxide is 1.13:1 and Radium Green on Liquid Coolant is 1.01:1.

## §11.3 — Alternate Palettes

Ten alternate palettes are registered. Each declares its own canvas, its
own surfaces, and a full set of §11.1 role tokens verified against all
three of its backgrounds. **A project adopts exactly one palette**
(§11.4); tokens are never mixed across palettes.

Ratios below are *vs that palette’s canvas*. The complete
three-background matrices ship in the canonical `steelbore.toml`. Status
hues not drawn from a palette’s source design — Ember Red , Solar Amber,
Mint Signal — are shared `error`/`warning`/`success` tones chosen to
satisfy §11.1 role coverage where the source design defined none. Every
*foreground* token listed clears 4.5:1 on all three of its backgrounds
unless marked †. The three background rows in each table (`background`,
`surface`, `surface-alt`) are fills, not foregrounds — their low ratios
against the canvas are expected, and §11.0.1’s drawn-boundary rule
applies to them instead.

### §11.3.1 — Steelbore Blue

Anchored on **Orbit Navy** and **Electric Blue**.

| Role token    | Token         | vs canvas    |
|---------------|---------------|--------------|
| `background`  | Orbit Navy    | (canvas)     |
| `surface`     | Deep Orbit    | 1.05:1       |
| `surface-alt` | Orbit Divider | 1.22:1       |
| `foreground`  | Ion White     | 16.42:1      |
| `accent`      | Electric Blue | **3.91:1** † |
| `structure`   | Dawn Sky      | 5.91:1       |
| `success`     | Aurora Green  | 8.53:1       |
| `error`       | Ember Red     | 6.80:1       |
| `warning`     | Solar Amber   | 12.27:1      |
| `focus`       | Warm Thruster | 8.08:1       |
| `border`      | Dawn Sky      | 5.91:1       |

† **Electric Blue is an anchor color and is restricted.** At 3.91:1 on
the canvas (3.70:1 on `surface`, 3.21:1 on `surface-alt`) it clears the
3:1 non-text floor but not 4.5:1, so it is limited to **large text
(≥18.66 px bold / ≥24 px regular), icons, and non-text UI** on every
background. Normal-size accent prose is set in Ion White or Dawn Sky,
with Electric Blue as fill, border, or icon accent.

`steelbore-blue-high-contrast` lifts `accent` to Azure Bright (8.80:1),
`structure` and `border` to Azure Hue (7.41:1), and `error` to Ember
Lift (8.61:1). All other tokens carry over verbatim, and the †
restriction does not apply under high contrast.

### §11.3.2 — Steelbore Magnetar

**Renamed from BlackPinkPanther at v2.08.** The palette is anchored on
Plasma Magenta — violet-magenta, not pink — so the old name described
something it is not. `steelbore-blackpinkpanther` now names a different
palette (§11.3.7); a consumer pinned to that slug renders different
colors, and §11.3.7 records the break.

Anchored on **Core Black** and **Plasma Magenta**.

| Role token    | Token          | vs canvas |
|---------------|----------------|-----------|
| `background`  | Core Black     | (canvas)  |
| `surface`     | Panther Slate  | 1.11:1    |
| `surface-alt` | Dark Gray      | 1.25:1    |
| `foreground`  | Panther White  | 18.37:1   |
| `accent`      | Plasma Magenta | 5.77:1    |
| `structure`   | Pink Accent    | 8.94:1    |
| `success`     | Mint Signal    | 11.39:1   |
| `error`       | Ember Red      | 6.62:1    |
| `warning`     | Solar Amber    | 11.94:1   |
| `focus`       | Soft Pink      | 12.01:1   |
| `border`      | Pink Accent    | 8.94:1    |

Every foreground token clears 4.5:1 on all three backgrounds — no
restricted pairings. Plasma Magenta is shared with Steelbore Modern,
where it carries the `warning` role; here it is the `accent`. That is
permitted because roles are palette-scoped, but the two palettes are
never mixed (§11.4).

`steelbore-magnetar-high-contrast` lifts `accent` to Magenta Lift
(7.86:1) and `error` to Ember Lift (8.38:1); all other tokens carry over
verbatim.

### §11.3.3 — Steelbore Biolume

**Renamed from MatrixGreen at v2.08.** Circuit Navy canvas, Solar Lime
accent, Electric Cyan structure: navy and lime, hardly green, and with
no connection to the franchise it named — which §11.3.8 now takes.

Anchored on **Circuit Navy** and **Solar Lime**.

| Role token    | Token          | vs canvas |
|---------------|----------------|-----------|
| `background`  | Circuit Navy   | (canvas)  |
| `surface`     | Slate Charcoal | 1.14:1    |
| `surface-alt` | Ambient Black  | 1.15:1    |
| `foreground`  | Soft Silver    | 11.39:1   |
| `accent`      | Solar Lime     | 14.48:1   |
| `structure`   | Electric Cyan  | 12.44:1   |
| `success`     | Biolume Teal   | 6.61:1    |
| `error`       | Ember Red      | 6.32:1    |
| `warning`     | Solar Amber    | 11.39:1   |
| `focus`       | Solar Lime     | 14.48:1   |
| `border`      | Electric Cyan  | 12.44:1   |

MatrixGreen is the one palette whose `surface-alt` is *darker* than its
canvas. That is permitted — §11.0.1 requires only that surfaces be fills
on the canvas with a measured boundary, not that they be lighter. Lime
Shadow is reserved as the pressed/active state for Solar Lime and is not
a role token. Every foreground token clears 4.5:1 on all three
backgrounds.

`steelbore-biolume-high-contrast` lifts `success` to Teal Lift (9.31:1)
and `error` to Ember Lift (7.99:1); all other tokens are already ≥7:1
and carry over verbatim.

### §11.3.4 — Steelbore NavyWhite

Anchored on **Pearl Silver** and **Lunar Navy**. This is the family’s
only **light-canvas** palette: the canvas is the light tone and the
foreground is the dark one.

| Role token    | Token              | vs canvas |
|---------------|--------------------|-----------|
| `background`  | Pearl Silver       | (canvas)  |
| `surface`     | Pearl Silver Light | 1.14:1    |
| `surface-alt` | Pearl Silver Dark  | 1.20:1    |
| `foreground`  | Lunar Navy         | 14.09:1   |
| `accent`      | Cerulean Deep      | 6.16:1    |
| `structure`   | Lunar Navy Soft    | 12.36:1   |
| `success`     | Verdant Deep       | 5.60:1    |
| `error`       | Crimson Deep       | 6.73:1    |
| `warning`     | Amber Deep         | 6.02:1    |
| `focus`       | Cerulean Deep      | 6.16:1    |
| `border`      | Lunar Navy Soft    | 12.36:1   |

**On a light canvas the accent and status hues must be deepened.** The
lighter source tints — Cerulean Edge (tint) (4.22:1), Success Green
(tint) (3.15:1), Crimson Pulse (tint) (4.03:1), Amber Signal (tint)
(1.79:1) — do not reach 4.5:1 on Pearl Silver and are permitted only as
**non-text fills**, never as text or as a meaningful boundary. Every
foreground role token above clears 4.5:1 on all three backgrounds.

`steelbore-navywhite-high-contrast` *darkens* rather than lightens:
`accent` and `focus` to Cerulean Lift (7.30:1), `success` to Verdant
Lift (8.66:1), `error` to Crimson Lift (8.07:1), and `warning` to Amber
Lift (7.76:1). `foreground` and `structure` are already ≥7:1 and carry
over verbatim.

### §11.3.5 — Tokyo Night

Anchored on **Night** and **Tokyo Blue**, registered verbatim from the
upstream editor theme
([enkia/tokyo-night-vscode-theme](https://github.com/enkia/tokyo-night-vscode-theme)).
`surface` is that project’s documented *Storm* background and
`surface-alt` its *Night* `bg_dark` — like MatrixGreen’s Ambient Black,
the code well sits *darker* than the canvas, which §11.0.1 permits. No
Spacecraft-derived substitutes were needed: every role token clears
4.5:1 on all three backgrounds, so this palette is registered as a
conforming alternate rather than a §11.5 fidelity palette.

| Role token    | Token          | vs canvas |
|---------------|----------------|-----------|
| `background`  | Night          | (canvas)  |
| `surface`     | Storm          | 1.17:1    |
| `surface-alt` | Night Deep     | 1.05:1    |
| `foreground`  | Starlight      | 10.59:1   |
| `accent`      | Tokyo Blue     | 6.79:1    |
| `structure`   | Neon Purple    | 7.39:1    |
| `success`     | Signal Green   | 9.35:1    |
| `error`       | Sakura Red     | 6.46:1    |
| `warning`     | Lantern Yellow | 8.55:1    |
| `focus`       | Ice Cyan       | 9.96:1    |
| `border`      | Neon Purple    | 7.39:1    |

The upstream comment tone **Comment Slate** Comment Slate (upstream)
(2.76:1 on Night) is **not bindable to a role token** — it clears
neither the 4.5:1 text floor nor the 3:1 non-text floor. Boundaries are
drawn in `structure` per §11.0.1.

`tokyonight-high-contrast` lifts the two tokens that sit below 7:1 on
the canvas: `accent` to Tokyo Blue Lift (8.44:1) and `error` to Sakura
Lift (8.22:1). The other six carry over verbatim.

### §11.3.6 — Steelbore Hanzo Steel

Anchored on **Sumi Black** and **Hanzo Gold**. The palette’s colors are
drawn from the poster art for *Kill Bill Vol. 1*; the name is the
standard’s own, so that a published specification does not carry a film
title it has no license to. Sumi Black is the family’s **only pure-black
canvas** — every other member, light or dark, tints its ground.

| Role token    | Token          | vs canvas |
|---------------|----------------|-----------|
| `background`  | Sumi Black     | (canvas)  |
| `surface`     | Scabbard Slate | 1.19:1    |
| `surface-alt` | Ink Well       | 1.06:1    |
| `foreground`  | Bone White     | 18.49:1   |
| `accent`      | Hanzo Gold     | 14.77:1   |
| `structure`   | Tempered Gold  | 11.79:1   |
| `success`     | Mint Signal    | 13.02:1   |
| `error`       | Crimson Edge   | 5.77:1    |
| `warning`     | Gold Leaf      | 14.01:1   |
| `focus`       | Hanzo Gold     | 14.77:1   |
| `border`      | Tempered Gold  | 11.79:1   |

Every foreground token clears 4.5:1 on all three backgrounds — no
restricted pairings. The weakest pairing in the palette is `error` on
`surface` at 4.85:1.

**Crimson Edge is a deepened hue, and the section says so rather than
leaving a reader to wonder why the source red is not the shipped one.**
The poster’s red measures 4.03:1 on Sumi Black and 3.39:1 on Scabbard
Slate — below the 4.5:1 text floor on the canvas, and on the surface
below it by enough that error prose would have been unreadable at normal
size. It is deepened here for the same reason §11.3.4 deepens
NavyWhite’s status hues: this is a conforming alternate, not a §11.5
fidelity palette, so nothing obliges it to reproduce a source value that
does not reach the floor. A palette that shipped the verbatim red would
have bought fidelity to a film poster with a `error` token no
application could set in body text.

Three golds carry three distinct roles — `accent`, `warning`, and
`structure` — and they are separated by luminance rather than by hue.
That is legible, but it is not sufficient on its own: §18.2.1 already
forbids color as the sole carrier of meaning, and a warning
distinguished from an accent only by being one gold rather than another
is exactly the case that rule exists for. Every colored status in this
palette carries its `[WARN]` or `[ERROR]` tag.

`steelbore-hanzosteel-high-contrast` lifts `error` alone, to Ember Lift
(9.58:1); every other token already clears 7:1 on the canvas and carries
over verbatim.

### §11.3.7 — Steelbore BlackPinkPanther

**This slug changed meaning at v2.08, and the change is silent.** Until
v2.07 `steelbore-blackpinkpanther` named the violet palette now called
Steelbore Magnetar (§11.3.2). A project pinned to the slug renders
different colors and gets no error — the worst failure mode a rename
has. It is accepted knowingly rather than hidden: the slug is embedded
across roughly fifteen projects, migrating them is deferred, and this
paragraph exists so no reader meets the change by accident.

Anchored on **Runway Black** and **Hot Pink** — black, white and hot
pink after the Victoria’s Secret main brand, neon and cool rather than
the softer sub-brand pink.

| Role token    | Token           | vs canvas |
|---------------|-----------------|-----------|
| `background`  | Runway Black    | (canvas)  |
| `surface`     | Backlit Rose    | 1.14:1    |
| `surface-alt` | Backstage Black | 1.05:1    |
| `foreground`  | Runway White    | 21.00:1   |
| `accent`      | Hot Pink        | 5.36:1    |
| `structure`   | Flamingo Pink   | 6.71:1    |
| `success`     | Mint Signal     | 13.02:1   |
| `error`       | Ember Red       | 7.57:1    |
| `warning`     | Solar Amber     | 13.65:1   |
| `focus`       | Hot Pink        | 5.36:1    |
| `border`      | Flamingo Pink   | 6.71:1    |

Every foreground token clears 4.5:1 on all three backgrounds — no
restricted pairings. The weakest pairing is `accent` on `surface` at
4.72:1.

**The surfaces are pink-tinted rather than neutral black, and that is
the palette’s whole point.** In the storefronts it is drawn from,
backlit pink is the dominant *field* and glossy black is the frame
around it; a near-black panel inverts the relationship. Backlit Rose is
the boldest surface the contrast floor permits — one step pinker drops
`accent` to 4.47:1 and buys the palette its first restricted pairing.
Glowing Pink is the pressed state and is not bindable to a role token.

`steelbore-blackpinkpanther-high-contrast` lifts `accent` to Hot Pink
Lift (7.65:1) and `structure`/`border` to Flamingo Lift (8.31:1).

### §11.3.8 — Steelbore Green

Anchored on **Vampire Black** and **Erin**. This is the Matrix palette,
and it is the only conforming member whose brand hue is the **body
text**: **Erin carries `foreground`, not `accent`**, because
green-on-black terminal text is the thing being reproduced. Steelbore
Classic set the precedent for a non-neutral foreground with Molten Amber
(§11.2). Rain Head — the bright leading glyph of the digital rain —
carries `accent` and `focus`.

| Role token    | Token         | vs canvas |
|---------------|---------------|-----------|
| `background`  | Vampire Black | (canvas)  |
| `surface`     | Rain Shadow   | 1.11:1    |
| `surface-alt` | Royal Black   | 1.01:1    |
| `foreground`  | Erin          | 14.94:1   |
| `accent`      | Rain Head     | 19.42:1   |
| `structure`   | Lucky Green   | 6.09:1    |
| `success`     | Cascade Green | 6.79:1    |
| `error`       | Ember Red     | 7.35:1    |
| `warning`     | Solar Amber   | 13.26:1   |
| `focus`       | Rain Head     | 19.42:1   |
| `border`      | Lucky Green   | 6.09:1    |

No restricted pairings; the weakest pairing is `structure` on `surface`
at 5.47:1.

**Cascade Green is a deepened hue, and three source greens are not role
tokens at all.** Islam Green measures 4.80:1 on the canvas and 4.31:1 on
the surface — under the floor exactly where status text would sit — so
`success` ships deepened, for the same reason §11.3.4 deepens
NavyWhite’s status hues. Dark Green (Traditional), Australia Green and
Islam Green are carried as **non-role fills**: none reaches the text
floor, and saying so here is cheaper than an implementor discovering it.

**A consequence worth stating:** `foreground`, `structure` and `success`
are all greens, so they are separated by luminance rather than hue.
§18.2.1 already forbids color as the sole carrier of meaning, and this
palette is the clearest case for it — every colored status here carries
its `[OK]`, `[WARN]` or `[ERROR]` tag.

`steelbore-green-high-contrast` lifts `structure`/`border` to Lucky Lift
(7.87:1) and `success` to Cascade Lift (7.65:1).

### §11.3.9 — Steelbore Green Alt

The same colors as §11.3.8 with the two brightest roles exchanged:
`foreground` is **Rain Wash**, a near-white with a green cast, and
**Erin** becomes `accent` and `focus`. Long prose then reads in a
neutral rather than in saturated green, and the Matrix green draws the
eye instead of carrying every paragraph.

| Role token    | Token         | vs canvas |
|---------------|---------------|-----------|
| `background`  | Vampire Black | (canvas)  |
| `surface`     | Rain Shadow   | 1.11:1    |
| `surface-alt` | Royal Black   | 1.01:1    |
| `foreground`  | Rain Wash     | 17.51:1   |
| `accent`      | Erin          | 14.94:1   |
| `structure`   | Lucky Green   | 6.09:1    |
| `success`     | Cascade Green | 6.79:1    |
| `error`       | Ember Red     | 7.35:1    |
| `warning`     | Solar Amber   | 13.26:1   |
| `focus`       | Erin          | 14.94:1   |
| `border`      | Lucky Green   | 6.09:1    |

Canvas, surfaces, status tones, non-role fills and both high-contrast
lifts are identical to §11.3.8. A project declares one or the other,
never both (§11.4) — they are two readings of one set, not a pair.

### §11.3.10 — Steelbore Umbra

**Added at v2.19 as the family’s first CVD-native palette.** Its own
role tokens pass the §11.1.1 color-vision-deficiency method, so it has
no `-cvd` sibling: a `cvd = true` declaration resolves to Umbra itself
(§11.6.3, stage 2). **Its slugs carry the `-cvd` marker from v2.20:**
`steelbore-umbra-cvd` and `steelbore-umbra-cvd-high-contrast`, renamed
from v2.19’s `steelbore-umbra` and `steelbore-umbra-high-contrast`, so
the name says what the palette is. The rename is a breaking slug change:
a pin to the old slug no longer resolves. Retuned from the GLM Umbra
proposal, which fell short of the separability bar twice — `success`
against `error` at ΔE00 10.5 under protanopia, and `success` against
`accent` at 10.8 under tritanopia. The retune keeps its eclipse-dark
canvas, pale corona accent, and `structure`, and moves the two statuses
apart in lightness as well as hue.

Anchored on **Umbral Black** and **Corona Sky**.

| Role token    | Token          | vs canvas |
|---------------|----------------|-----------|
| `background`  | Umbral Black   | (canvas)  |
| `surface`     | Penumbra Slate | 1.17:1    |
| `surface-alt` | Eclipse Black  | 1.02:1    |
| `foreground`  | Coronal White  | 18.39:1   |
| `accent`      | Corona Sky     | 14.09:1   |
| `structure`   | Penumbra Blue  | 6.23:1    |
| `success`     | Aurora Jade    | 8.52:1    |
| `error`       | Sunspot Red    | 6.84:1    |
| `warning`     | Solar Amber    | 13.08:1   |
| `focus`       | Aurora Jade    | 8.52:1    |
| `border`      | Penumbra Blue  | 6.23:1    |

Every foreground token clears 4.5:1 on all three backgrounds — no
restricted pairings — and every gated pair clears CIEDE2000 12 under
normal vision and every gated simulation (worst case 13.8, `success`
against `info` under tritanopia). Like a CVD sibling, Umbra also binds
`info` (following `structure`), the diff trio (following `success`,
`error`, `warning`) and the sixteen ANSI slots, in which red, green,
yellow, and blue alias `error`, `success`, `warning`, and `accent`.
Solar Amber is the family-shared `warning` tone.

`steelbore-umbra-cvd-high-contrast` lifts `structure` and `border` to
Penumbra Blue Lift (7.13:1) and `error` to Sunspot Red Lift (7.26:1);
all other tokens carry over verbatim. The sibling is itself CVD-native
and gated by the same method (worst case 13.0).

### §11.3.11 — Light palettes

**Added at v2.21: a light counterpart for every dark §11.1 palette.**
Before v2.21 NavyWhite (§11.3.4) was the family’s only light canvas, so
a platform light preference always rendered a different palette from the
one a project declared. Each dark palette now has its own light palette
— `steelbore-dawn` for Modern, `<palette>-light` for the others — which
keeps the dark palette’s hues, deepened to read on a light canvas, with
its own `-high-contrast` reading (variants darken, as on NavyWhite).

| Slug | Canvas | Foreground (vs canvas) | Accent (vs canvas) |
|----|----|----|----|
| `steelbore-dawn` | Dawn Haze | Dawn Ink (14.44:1) | Dawn Plasma (3.48:1) † |
| `steelbore-blue-light` | Arctic Haze | Arctic Ink (14.53:1) | Electric Blue Deep (5.27:1) |
| `steelbore-magnetar-light` | Magnetar Haze | Magnetar Ink (14.48:1) | Magnetar Flare (5.31:1) |
| `steelbore-biolume-light` | Biolume Haze | Biolume Ink (14.47:1) | Biolume Lime Deep (3.55:1) † |
| `tokyonight-light` | Tokyo Day Haze | Tokyo Day Ink (14.48:1) | Tokyo Day Blue (5.26:1) |
| `steelbore-blackpinkpanther-light` | Panther Blush | Panther Ink (14.58:1) | Panther Pink Deep (5.29:1) |
| `steelbore-green-light` | Matrix Paper | Erin Ink (12.05:1) | Erin Deep (4.55:1) † |
| `steelbore-greenalt-light` | Matrix Paper | Rain Ink (14.25:1) | Rain Jade (5.37:1) |
| `steelbore-umbra-cvd-light` | Umbra Dawn | Umbra Ink (14.44:1) | Umbra Slate (6.39:1) |
| `steelbore-hanzosteel-light` | Hanzo Yellow | Hanzo Ink (16.20:1) | Hanzo Crimson (8.56:1) |

- **Status: RECOMMENDED.** The twenty light themes are listed in
  `[meta] light-set` and SHOULD be registered (§11.6.1). They are not in
  the must-register set, and a project still adopts exactly one palette
  under §11.4.

- **Pairing.** `[resolution.pair]` maps each dark palette to its own
  light palette and back (§11.6.2). Classic has no light palette and
  pairs to NavyWhite; NavyWhite pairs to Modern.

- **Restricted accents (†).** Three accents keep their hue at 3:1 or
  more but not 4.5:1, so they are for large text, icons and non-text UI
  only, under the same `accent-restriction` rule as Steelbore Blue’s
  Electric Blue: Dawn Plasma (Dawn) and Biolume Lime Deep (Biolume
  Light) on every background, and Erin Deep (Green Light) on
  `surface-alt` only — it is AA on the canvas and `surface`. Every other
  role clears 4.5:1 on all three backgrounds, and the `-high-contrast`
  readings reach 7:1 on the canvas with AA accents.

- **Hanzo Steel Light is not a deepened copy.** It is deliberately a
  yellow canvas — Hanzo Ink on Hanzo Yellow, with Hanzo Paper as
  `surface` and Hanzo Gold Leaf as `surface-alt` — and a crimson accent,
  Hanzo Crimson.

- **ANSI.** Every light theme binds `info` (following `structure`), the
  diff trio and the sixteen ANSI slots. Slots 1, 2 and 3 alias `error`,
  `success` and `warning`; slot 4 is the accent when the accent is blue,
  otherwise `structure` or a blue of its own; slot 7 is `surface-alt`
  and slot 15 `surface`, the light fills, which are exempt from the
  4.5:1 slot floor. Every other slot from 1 to 14 clears 4.5:1 on the
  canvas.

- **CVD.** The nine light palettes that are not CVD-native have `-cvd`
  and `-cvd-high-contrast` siblings (§11.1.1); they use AA accents and
  keep slot 4 on the accent, as the dark siblings do.
  `steelbore-umbra-cvd-light` is CVD-native like Umbra (§11.3.10): its
  own tokens pass the gate (worst gated pair about ΔE00 12.5), so it has
  no sibling and maps to itself under `cvd = true`.

## §11.4 — Palette Selection

- **Modern is the default.** An artifact that declares nothing uses
  `steelbore`. No declaration is required to be compliant.

- **One palette per project.** A project **authors** against exactly one
  palette, declares it in its `README.md` beside the §5.2 posture
  section, and registers the theme under that slug. That palette is the
  project’s **default** (§11.6.3), not the only theme it may render:
  §11.6.1 requires a project to register the family so a system or user
  declaration can be answered. Tokens from two palettes are never
  **combined in one interface** — the contrast guarantees are computed
  per-palette and do not survive mixing. Replacing one palette’s tokens
  with another’s, whole-surface and at once, is not combining; §11.6.2
  governs it.

- **Every palette ships its high-contrast sibling.** The §18.1
  accessible-mode toggle selects `<palette-slug>-high-contrast`;
  `steelbore-mono` is palette-independent and serves them all.

- **A project may declare a light/dark pair.** `steelbore` is the
  family’s dark default and `steelbore-navywhite` its light one; since
  v2.21 each dark palette also pairs to its own light palette
  (§11.3.11). A project may name its own pair in `README.md`, or declare
  `light = none` with a stated reason to ship dark-only. §11.6.2 defines
  how the pair is used.

- **The canvas is mandatory within its palette.** Substituting a
  different background for a declared palette is non-compliant. The rule
  binds whichever palette is *in force*: when §11.6.2 switches palettes,
  the new palette’s canvas comes with it, unaltered.

- **Values are read, never retyped.** The canonical source for every
  palette, variant, and contrast matrix is `steelbore.toml`, shipped by
  the `steelbore-color-palette` skill.

  **That file governs every value; this section governs the contract
  around it.** §11 names the palettes, fixes the role each token plays,
  and says which palette a project may adopt — it no longer restates the
  values themselves. Before v2.03 it carried them in full and declared
  itself authoritative where the two disagreed; that clause existed
  because there were two copies of every color and something had to
  break the tie. There is now one copy, so there is no tie to break: a
  value has exactly one definition, and changing a color is a single
  edit rather than an edit plus a search for every place the old value
  was restated.

  The consequence is deliberate and worth stating plainly: §11 can no
  longer be implemented from this document alone. A reader needs
  `steelbore.toml` to obtain any color. What this document still
  supplies, and what an implementor cannot get from the file by itself,
  is which roles exist, which are mandatory, what the contrast guarantee
  covers, and which palettes are adoptable.

  A theme registry supplied by the operating system (§11.6.4) is
  advisory and never authoritative; the application’s own copy governs.

- Documents, editor themes, and terminal themes follow the project’s
  declared palette. Where no project context exists (a standalone
  document, a one-off diagram), use Modern.

- **Fidelity palettes are not adoptable.** The §11.5 palettes are
  registered for interoperability and are excluded from this section — a
  project may not declare one as its palette. They also ship no
  high-contrast sibling, so the bullet above does not apply to them.

- **Palettes have reference names.** Every palette carries a reference
  name (§11.4.1) alongside its slug. The slug stays the machine
  identifier; the reference name is for prose and conversation.

- **The registered set is not the declared palette.** What a project
  ships in its theme registry, and how a running application chooses
  among those themes, are §11.6.

### §11.4.1 — Reference Names

Each palette carries a **reference name** for prose, conversation, and
documentation. Reference names are *additive*: the slug remains the
machine identifier that themes, `steelbore.toml` keys, and application
theme lookups use, and it is unchanged by this section. Both forms
appear in the canonical file, the reference name as the `reference` key
of each `[palettes.<slug>]` table.

| Slug (machine identifier)          | Reference name                        |
|------------------------------------|---------------------------------------|
| `steelbore`                        | `steelbore-color-palette`             |
| `steelbore-classic`                | `steelboreclassic-color-palette`      |
| `steelbore-blue`                   | `blue-color-palette`                  |
| `steelbore-magnetar`               | `magnetar-color-palette`              |
| `steelbore-biolume`                | `biolume-color-palette`               |
| `steelbore-navywhite`              | `navywhite-color-palette`             |
| `tokyonight`                       | `tokyonight-color-palette`            |
| `steelbore-hanzosteel`             | `hanzosteel-color-palette`            |
| `steelbore-blackpinkpanther`       | `blackpinkpanther-color-palette`      |
| `steelbore-green`                  | `green-color-palette`                 |
| `steelbore-greenalt`               | `greenalt-color-palette`              |
| `steelbore-umbra-cvd`              | `umbra-color-palette`                 |
| `steelbore-dawn`                   | `dawn-color-palette`                  |
| `steelbore-blue-light`             | `bluelight-color-palette`             |
| `steelbore-magnetar-light`         | `magnetarlight-color-palette`         |
| `steelbore-biolume-light`          | `biolumelight-color-palette`          |
| `tokyonight-light`                 | `tokyonightlight-color-palette`       |
| `steelbore-blackpinkpanther-light` | `blackpinkpantherlight-color-palette` |
| `steelbore-green-light`            | `greenlight-color-palette`            |
| `steelbore-greenalt-light`         | `greenaltlight-color-palette`         |
| `steelbore-umbra-cvd-light`        | `umbralight-color-palette`            |
| `steelbore-hanzosteel-light`       | `hanzosteellight-color-palette`       |
| `solarized-dark`                   | `solarizeddark-color-palette`         |
| `solarized-light`                  | `solarizedlight-color-palette`        |

————————————————————————

## §11.5 — Fidelity Palettes (registered, non-conforming)

A **fidelity palette** reproduces a widely used external theme
**exactly**, so Spacecraft Software tooling can meet a user who already
works in it — an editor, a terminal, a diff viewer. Its values are
copied verbatim from upstream; no token is substituted, deepened, or
lifted to make a number pass.

The consequence is stated plainly: **a fidelity palette is not required
to satisfy §11’s contrast guarantee, and the two registered here do
not.** The ratios printed below are **the measurement, not a target**.
They are recorded so the gap is visible rather than discovered later.

**Rules for fidelity palettes.**

- A project **MUST NOT** adopt a fidelity palette as its declared §11.4
  palette. §13’s WCAG 2.2 Level AA obligation and §18’s accessible-mode
  requirements are unaffected by this section.

- Where an application offers one as a *user-selectable* theme, a
  conforming palette remains the default, and `steelbore-mono` (§11.1.1,
  palette-independent) remains the accessible-mode path.

- A fidelity palette ships **no** `-high-contrast` sibling. Lifting its
  tokens to 7:1 would change the very values it exists to reproduce.

- Fidelity palettes are recorded in `steelbore.toml` under
  `meta.fidelity-palettes`, and each theme carries
  `conformance = "non-conforming"` in its `rules` table.

† marks a token whose worst pairing falls between 3:1 and 4.5:1 — large
text, icons, and non-text UI only. ‡ marks one below 3:1, which carries
no legible use at any size.

### §11.5.1 — Solarized Dark

Ethan Schoonover’s Solarized
([ethanschoonover.com/solarized](https://ethanschoonover.com/solarized/)),
dark mode: canvas `base03`, elevated tone `base02`, body text `base0`.
Solarized defines a single elevated tone per mode, so `surface-alt`
shares `surface`.

| Role token    | Token  | vs canvas    |
|---------------|--------|--------------|
| `background`  | base03 | (canvas)     |
| `surface`     | base02 | 1.15:1       |
| `surface-alt` | base02 | 1.15:1       |
| `foreground`  | base0  | **4.75:1** † |
| `accent`      | blue   | **4.08:1** † |
| `structure`   | violet | **3.43:1** ‡ |
| `success`     | green  | **4.69:1** † |
| `error`       | red    | **3.25:1** ‡ |
| `warning`     | yellow | **4.68:1** † |
| `focus`       | cyan   | **4.75:1** † |
| `border`      | violet | **3.43:1** ‡ |

Body text clears AA on the canvas (4.75:1) and falls to 4.11:1 on
`base02`. Restricted to large text, icons, and non-text UI: `foreground`
(4.11:1), `accent` (3.53:1), `success` (4.06:1), `warning` (4.05:1),
`focus` (4.12:1). Below 3:1 on `base02`: `structure` (2.97:1), `error`
(2.81:1), `border` (2.97:1).

### §11.5.2 — Solarized Light

The same accent set on Solarized’s light bases: canvas `base3`, elevated
tone `base2`, body text `base00`.

| Role token    | Token  | vs canvas    |
|---------------|--------|--------------|
| `background`  | base3  | (canvas)     |
| `surface`     | base2  | 1.14:1       |
| `surface-alt` | base2  | 1.14:1       |
| `foreground`  | base00 | **4.13:1** † |
| `accent`      | blue   | **3.41:1** † |
| `structure`   | violet | **4.06:1** † |
| `success`     | green  | **2.97:1** ‡ |
| `error`       | red    | **4.29:1** † |
| `warning`     | yellow | **2.98:1** ‡ |
| `focus`       | cyan   | **2.93:1** ‡ |
| `border`      | violet | **4.06:1** † |

**Solarized Light does not clear the AA floor for body text.** `base00`
on `base3` measures 4.13:1, below 4.5:1 — Solarized’s own emphasized
tone `base01` (4.99:1) would, but substituting it would no longer be
Solarized. Restricted (3:1–4.5:1): `foreground` (3.64:1), `accent`
(3.00:1), `structure` (3.57:1), `error` (3.77:1), `border` (3.57:1).
Below 3:1, and so carrying no legible use at any size: `success`
(2.62:1), `warning` (2.62:1), `focus` (2.58:1) — an interface built on
these values cannot signal success, warning, or focus by color at all.

————————————————————————

## §11.6 — System Theme Declaration & Resolution

§11.1 says palette references go through a named theme. §11.4 says a
project declares one palette. Neither says what happens when the
*machine* has an opinion — and Steelbore OS does. This section closes
that gap from both sides: what an application ships and how it decides
which theme to render, and how an operating system declares the theme it
wants applications to follow.

**Scope.** This section binds every application published under the two
namespaces §6.4 authorizes — `github.com/Spacecraft-Software` and
`github.com/UnbreakableMJ` — in every class that draws a user interface:
**GUI, TUI, and CLI alike**. A CLI is not exempt. It already honors
`NO_COLOR` (§18.2.1) and already emits ANSI color, so it already has a
theme whether or not it names one. A library, a build plugin, or any
artifact with no user-facing output has no theme to resolve and records
§11.6 as N/A. **Projects registered as games are not exempt** — §18.5
carves out §18 and §10, not §11 — but a game satisfies this section in
its **menus, HUD, and settings chrome**; the simulated world it renders
is not an interface surface under §11.

### §11.6.1 — Shipping the family

A project **authors** against one palette and **registers** several.
These are different obligations, and §11.4’s one-palette rule governs
only the first.

The **registered set** is the twenty-three themes that bind the §11.1
eleven-role contract:

| Obligation | Themes | Why |
|----|----|----|
| **MUST register** | The eleven conforming palettes — `steelbore`, `steelbore-blue`, `steelbore-magnetar`, `steelbore-biolume`, `steelbore-navywhite`, `tokyonight`, `steelbore-hanzosteel`, `steelbore-blackpinkpanther`, `steelbore-green`, `steelbore-greenalt`, `steelbore-umbra-cvd` — each with its `-high-contrast` sibling, plus `steelbore-mono`. Twenty-three themes | Every one binds the same eleven role tokens, so a theme layer that reads `steelbore.toml` registers them in a loop. A declaration can then always be answered |
| **SHOULD register** | The color-vision-deficiency siblings listed in `[meta] cvd-set` (§11.1.1) — thirty-eight themes since v2.21: a `<base>-cvd` and a `<base>-cvd-high-contrast` for each of `steelbore`, `steelbore-navywhite` (v2.18), `steelbore-blue`, `steelbore-magnetar`, `steelbore-biolume`, `tokyonight`, `steelbore-hanzosteel`, `steelbore-blackpinkpanther`, `steelbore-green`, and `steelbore-greenalt` (v2.20), and for the nine §11.3.11 light palettes that are not CVD-native (v2.21) | They make a `cvd = true` declaration answerable. An application that registers none still resolves: the CVD signal falls through (§11.6.3, stage 2) and the §18.2.1 tags carry status |
| **SHOULD register** | The light palettes listed in `[meta] light-set` (§11.3.11, v2.21) — ten palettes, each with its `-high-contrast` reading: twenty themes. The CVD siblings of the nine that are not CVD-native are in `[meta] cvd-set`, above | They let a light preference stay inside the declared palette (§11.6.2). An application that registers none still resolves: an unregistered counterpart falls through (§11.6.3) |
| **MAY register** | `steelbore-classic` and `steelbore-classic-high-contrast` | Classic keeps the legacy six-role contract (§11.2) and defines no surface class, so it is registrable only by an application that implements that contract as well |
| **MUST NOT register** | A §11.5 fidelity palette, other than as an explicitly user-selectable extra | §11.5 bars adoption, and this section is not a route around it |

Three of the twenty-three were already required — the project’s own
palette by §11.4, its `-high-contrast` sibling by §11.1.1, and
`steelbore-mono` by §11.1.1 — so this section adds twenty themes, all of
them already written out in `steelbore.toml`.

**Registering is not defaulting.** The default remains the project’s
§11.4 palette (§11.6.3, source 6). Registering the family makes a
declaration *answerable*; it does not change what renders when nothing
is declared.

### §11.6.2 — Light and dark

Since v2.21 every dark palette has its own light palette (§11.3.11), and
`steelbore-navywhite` (§11.3.4) stays the family light default. Either
way a platform light preference cannot be answered by lifting a token —
it can only be answered by rendering a different palette, and §11.4 has
to be read precisely for that to be legal.

**Switching is not mixing.** §11.4 forbids *combining* tokens from two
palettes in one interface, because the contrast guarantees are computed
per-palette and do not survive mixing. A color-scheme switch combines
nothing: the whole token set is replaced at once, the new palette’s
canvas comes with it unaltered, and no frame ever carries a token from
two palettes. Switching is accordingly compliant, and mixing remains
forbidden. Two rules follow, and they are hard:

- **The switch is atomic and whole-surface.** A partially re-themed
  interface — one panel light and another dark, or a canvas cached from
  the previous palette — is non-compliant. An application that cannot
  re-theme atomically MUST resolve once at startup and hold until it is
  restarted, rather than switch a surface at a time.

- **The canvas travels with the palette.** §11.4’s mandatory-canvas rule
  binds whichever palette is in force. Substituting a light background
  under a dark palette is the non-compliance §11.4 already names; it is
  not a light mode.

A project MAY declare a **light/dark pair** in its `README.md` beside
its §11.4 palette declaration. Where it declares none, the family
defaults apply:

| Platform preference | Family default | With a declared pair |
|----|----|----|
| Prefer dark | `steelbore` | The project’s declared dark member |
| Prefer light | The palette’s own light palette from `[resolution.pair]` (`steelbore-dawn` for Modern, v2.21) | The project’s declared light counterpart |
| No preference | Source 5 does not fire — resolution falls through | Source 5 does not fire — resolution falls through |

- **A dark-only project declares it.** A project whose identity does not
  survive a light canvas MAY declare `light = none` and state the reason
  in `README.md` — a documented exception, not a free choice, on the
  same footing as §14.2.1. It then ignores a platform light preference
  and reports that under `--verbose`. It does *not* get to ignore §18:
  high contrast and `steelbore-mono` still apply.

- **Solarized is not the pair it looks like.** Solarized Dark and
  Solarized Light (§11.5) are a natural pair upstream, and §11.5 bars
  both from adoption — so neither may ever be the target of source 5.
  Where a user has selected one at source 1 in an application that
  offers it, that selection stands; it is a user preference, not
  conformance.

- Each palette’s canvas polarity and its counterpart are recorded in
  `steelbore.toml`. They are read, never retyped (§11.4).

### §11.6.3 — Resolution order

The theme resolves at startup in two stages: a **base palette**, then a
**variant overlay**. Keeping them separate is what makes this section
composable — §18.1 and `NO_COLOR` choose a sibling, never a palette, so
an accessibility signal can never silently change the brand.

**Stage 1 — the base palette.** Precedence, highest first:

| Source | Form |
|----|----|
| **1. In-app selection** | `--theme=<slug>`, or `[theme] name = "<slug>"` in the project’s config file |
| **2. Per-user declaration** | The `active` key of `$XDG_CONFIG_HOME/steelbore/theme.toml` (§11.6.4) |
| **3. Environment** | `SPACECRAFT_THEME=<slug>` — the umbrella-wide environment variable, carrying a slug |
| **4. System declaration** | The `active` key of `/etc/steelbore/theme.toml` (§11.6.4) |
| **5. Platform color scheme** | The platform’s light/dark preference, mapped through §11.6.2 |
| **6. Project default** | The project’s declared §11.4 palette — `steelbore` where it declares none |

- **The per-user file outranks the variable.** The per-user declaration
  is a choice the user made and wrote down; the variable is usually
  exported by the operating system from its own selection (§11.6.5), so
  it mostly repeats what the system declaration already says. Placing
  the variable above the per-user file would let a system-wide default
  override the user’s own choice — and would undo a theme-switching
  command that writes the per-user file (§11.6.5) in every session whose
  environment was exported before the switch. A one-off override belongs
  at source 1 (`--theme=<slug>`).

- **An unusable slug is skipped, never fatal.** A slug that is not a
  conforming member of the family, or that the application has not
  registered (§11.6.1), is discarded and resolution continues at the
  next lower source. A theme is never rendered partially, and a typo in
  `/etc` never leaves a machine without a working interface (§3.1 —
  graceful degradation).

- **Fidelity slugs resolve only at source 1.** A §11.5 slug is honored
  where a user selects it inside an application that offers it, and is
  ignored at sources 2 through 5 — §11.5 bars adoption, and a
  declaration is adoption.

- **Source 5 is graphical only.** A terminal exposes no portable
  color-scheme query, and probing for one is neither required nor relied
  upon. For CLI and TUI applications source 5 is simply absent — which
  is precisely why sources 2 and 4 exist.

- The resolved theme, the deciding stage-1 source, and the stage-2
  overlay MUST be reported under `--verbose`, in the same spirit as
  §18.1: a user can always tell why the interface looks the way it does.

**Stage 2 — the variant overlay.** The overlay chooses which sibling of
the stage-1 palette renders. It never changes the palette. Two axes feed
it: **color vision** (the CVD declaration, §11.1.1) and **contrast**
(accessible mode or platform high contrast). They are independent and
are never merged into one switch.

| Signal | Renders | Note |
|----|----|----|
| **1. Pinned variant** | As named | The stage-1 source that decided — 1, 2, or 3 — named a `-high-contrast`, `-cvd`, `-cvd-high-contrast`, or `-mono` slug. A source that lost stage 1 supplies no pin. An explicit pin outranks every inferred signal |
| **2. `NO_COLOR`** | `steelbore-mono` | Mono is the only variant that surrenders color outright, so it outranks high contrast: a user who asked for no color may not be handed a colored sheet |
| **3. CVD declared** | `<base>-cvd`, or `<base>-cvd-high-contrast` when signal 4 or 5 is also present | `cvd = true` in the §11.6.4 declaration (v2.18). CVD wins for color: a user who declared it is never handed the non-CVD high-contrast sheet. A CVD-native `<base>` (v2.19) is its own CVD reading: it resolves to `<base>`, or `<base>-high-contrast` when signal 4 or 5 is also present. Where `<base>` has no registered CVD sibling and is not CVD-native the signal falls through and signals 4 to 6 decide |
| **4. §18.1 accessible mode** | `<base>-high-contrast` | Resolved by §18.1, whose four-source precedence this section neither restates nor modifies |
| **5. Platform high contrast** | `<base>-high-contrast` | The user has already expressed the preference system-wide, so it is read from the platform independently of the §18.1 toggle (§18.3) |
| **6. None of the above** | The stage-1 palette itself | The §11.1.1 default, unchanged |

- `NO_COLOR` is **a color instruction, not an accessibility
  instruction**. It selects `steelbore-mono` whether or not it also
  enabled accessible mode as a §18.1 source-4 hint, and
  `SPACECRAFT_A11Y=0` does not undo it — turning accessible mode off
  says nothing about wanting color back.

- `steelbore-mono` is palette-independent (§11.1.1), so under it the
  stage-1 palette does not render. It is still resolved, and still
  reported under `--verbose`.

- `NO_COLOR` outranks CVD for the same reason it outranks high contrast:
  it surrenders color outright, and a CVD sibling is still color.

- CVD selects color only. Accessible mode’s behavioral half — linear
  output, announcements, motion suppression (§18.2, §18.3) — still
  follows §18.1 whether or not CVD is declared, and declaring CVD never
  enables accessible mode.

- A CVD request that fell through, and the reason (no sibling, or not
  registered), is reported under `--verbose` with the rest of the
  overlay.

- A declaration file’s `high-contrast` key enters at signal 5. It
  selects a **theme sibling only** and MUST NOT be read as enabling
  accessible mode: §18.1 is the only switch for that, and §18’s
  behavioral requirements are not a color setting.

### §11.6.4 — The system declaration

Steelbore OS MUST provide a way to declare the active theme that a
**running** application can read. The mechanism is a plain file, and
that is deliberate: it has to work for a CLI in a text console — no
session bus, no desktop portal, no daemon, no D-Bus name to acquire.

**Search path**, highest precedence first:

| Path | Role |
|----|----|
| `$XDG_CONFIG_HOME/steelbore/theme.toml` | Per-user declaration. `$XDG_CONFIG_HOME` defaults to `~/.config` when unset |
| `/etc/steelbore/theme.toml` | System declaration, written by the OS configuration |

The two files enter stage 1 at different sources: the per-user file’s
`active` key at source 2, the system file’s at source 4, with
`SPACECRAFT_THEME` between them. Every other key is read from the
highest-precedence file that supplies it: a per-user file setting only
`active` does not erase the system file’s `light` and `dark`. **The
absence of a file is no declaration** at that file’s source, and
resolution moves to the next one. A file present with
`active = "steelbore"` *is* a declaration — of Modern, explicitly — and
the distinction matters, because a system may need to pin Modern rather
than inherit whatever the default later becomes.

**Schema.** TOML, because `steelbore.toml` already is TOML and no
consumer should need a second parser:

    # /etc/steelbore/theme.toml -- The Steelbore Standard, section 11.6
    [theme]
    active              = "steelbore"            # required: a conforming slug
    dark                = "steelbore"            # optional: the dark member
    light               = "steelbore-navywhite"  # optional: the light member
    follow-color-scheme = true                   # optional, default true
    high-contrast       = false                  # optional, default false
    cvd                 = false                  # optional, default false (v2.18)

    [meta]
    standard = "11.6"                            # the clause this file targets
    source   = "bravais"                         # optional: what wrote it

- **The declaration carries slugs, never colors.** An operating system
  declares *which* theme; it never supplies the hex values. Values come
  from `steelbore.toml` by way of the application’s own copy (§11.4).
  This is the same division §13 draws for component systems: the
  platform chooses the vocabulary, it never chooses the colors.

- An OS MAY additionally install a resolved registry at
  `/etc/steelbore/themes.json` for tooling. It is **advisory**: an
  application MUST NOT require it, and where it disagrees with the
  application’s own `steelbore.toml`, the application’s copy governs.

- `follow-color-scheme = false` disables source 5 for that scope, so a
  declared theme survives whatever the desktop’s appearance setting
  says.

- `cvd = true` enters stage 2 at signal 3 (§11.6.3). It is a property of
  the person, so it normally lives in the per-user file; like every key
  but `active`, it is read from the highest-precedence file that
  supplies it. It is never inferred — not from an operating-system color
  filter, and not from accessible mode (§18.6).

- An unparseable file, or one carrying keys a reader does not know, is
  **ignored with a warning** and the next source decides. Never fatal.
  `[meta] standard` lets a reader recognize a file written against a
  later revision and fall back conservatively rather than guess.

- The environment variable is `SPACECRAFT_THEME`, in the same
  umbrella-wide `SPACECRAFT_` namespace as §18.1’s `SPACECRAFT_A11Y`,
  and it carries a **slug**. `STEELBORE_THEME` is **not** a Standard
  interface and MUST NOT be given slug semantics: it is already in use
  as a boolean shell flag, and overloading it would make
  `STEELBORE_THEME=true` resolve to a theme that does not exist and fall
  through silently.

- Per-role color environment variables (`SPACECRAFT_BACKGROUND` and the
  like) are **not** a Standard interface. A conforming application reads
  role values from `steelbore.toml`, not from the environment. An OS may
  export them for shell scripts and non-conforming third-party programs;
  nothing in §11 depends on them.

### §11.6.5 — Obligations on the declaring side

The requirement is symmetrical: an operating system that ships §11
themes ships the declaration too. Steelbore OS — in every flavor, NixOS
(Bravais), GNU Guix System (Ginx), or any successor — MUST:

- Render §11.6.4’s system declaration from its own theme selection, so
  the one word that themes the machine is also the word applications
  read. The declaration is generated, never hand-maintained alongside
  the selection.

- Export `SPACECRAFT_THEME` into the session environment, so a process
  that never reads a file still resolves correctly at source 3. The
  export must reach graphical sessions and system services, not login
  shells alone.

- Keep the platform’s color-scheme preference **in agreement** with the
  declared palette’s polarity. A system declaring a light-canvas palette
  while telling toolkits to prefer dark is internally inconsistent, and
  third-party applications — which read only the platform preference —
  will get it wrong.

- Validate the slug at configuration-evaluation time, so an unknown
  theme fails the build rather than the boot.

An OS that also offers a theme-switching command SHOULD write the
per-user declaration (`$XDG_CONFIG_HOME/steelbore/theme.toml`) as well
as its own build-time selection, so a switch takes effect for conforming
applications without a rebuild. Because the per-user file is source 2
and the exported variable source 3, the switch also wins in sessions
whose environment predates it.

————————————————————————

# §12 — Typography (FOSS-Licensed Fonts Only)

Acceptable font licenses: **OFL, Apache 2.0, Ubuntu Font License,
CC0-1.0**

| Context     | Font               | License |
|-------------|--------------------|---------|
| Headings    | Share Tech Mono    | OFL     |
| Body / Code | Inconsolata        | OFL     |
| Fallback    | monospace (system) | N/A     |

Never use proprietary fonts. When suggesting or using fonts in any
Spacecraft Software artifact, verify they are available on Google Fonts
or another FOSS-licensed repository.

————————————————————————

# §13 — UI/UX Design System

- **Every graphical application declares exactly one component system**,
  named in its `README.md` beside the §5.2 posture section, and themes
  it with the §11 palette. Which system is determined by the platform,
  not by preference:

  | Application class | Required component system |
  |----|----|
  | **Flutter, web, mobile, and cross-platform GUI** | **Material Design** |
  | **GTK 4 desktop** | **GNOME HIG** via libadwaita — `spacecraft-gtk-guidelines` |
  | **Qt 6 desktop** | **KDE HIG** via Qt Quick Controls / Fusion — `spacecraft-qt-guidelines` |
  | **Custom-drawn or immediate-mode UI** | Material Design, unless a platform HIG is declared |

  **Rationale.** Material Design is a coherent, accessible system and
  remains the default wherever the platform does not supply one. A
  native desktop toolkit does supply one: GTK ships Adwaita and the
  GNOME HIG, Qt ships Fusion and the KDE HIG, and both are wired into
  the platform’s window management, settings, and accessibility stack.
  Imposing Material on top of either produces an application that
  matches neither its own toolkit nor Material, and that fights the very
  platform integration §18 depends on. The mandate is therefore that a
  system is **declared and followed consistently** — not that one
  particular system is used everywhere.

- **§11 binding is unconditional.** Whichever system is declared, all
  palette references go through the named `steelbore` theme (§11.1). A
  component system chooses the widget vocabulary; it never supplies the
  colors.

- **WCAG 2.2 Level AA** contrast is the minimum for all color pairings.
  Any new color additions must be WCAG-verified before adoption, and the
  verification must state *which pairing* was measured (§11).

- **Accessibility** is governed by **§18**, which applies to CLI, TUI,
  and GUI alike. §13 is the graphical design system; §18 is the
  accessibility contract. Where the two overlap, §18 governs.

————————————————————————

# §14 — Date, Time & Units

## §14.1 — Date & Time Format Rules

| Concern | Rule | Example |
|----|----|----|
| Date format | ISO 8601 only: `YYYY-MM-DD` | `2026-03-08` |
| Time format | 24-hour only: `HH:MM:SS` — AM/PM is **never** permitted | `14:30:00` |
| Timestamp | Combined ISO 8601 UTC: `YYYY-MM-DDTHH:MM:SSZ` | `2026-03-08T14:30:00Z` |
| Timezone | **UTC Z is the default and preferred primary** for general-purpose, cross-system, and machine-readable timestamps. A project whose core domain is inherently local-time-bound (e.g., solar/prayer-time calculations) may declare local time as its primary record instead — a documented exception, not a free choice. See §14.2 and §14.2.1 | `Z` not `+00:00` |
| Duration | ISO 8601 duration format only | `PT1H30M` not "1h 30m" |
| Units | Metric (SI) primary; imperial in parentheses only if locale requires | `100 km (62 mi)` |

Apply these conventions to all generated code, documentation, comments,
and any user-facing strings. Never output AM/PM time, non-ISO dates, or
imperial-primary units.

## §14.2 — UTC Z Timezone Policy

**UTC Z is the default and preferred timezone for stored, transmitted,
logged, and committed timestamps across Spacecraft Software projects.**
It is the convention every project should reach for first — it keeps
cross-project tooling, sorting, and interchange simple and unambiguous.
Under this default, the `Z` suffix is required on primary timestamps,
and local time expressed as a UTC offset (e.g.,
`2026-05-24T13:34:55+03:00`) may optionally accompany a UTC Z value as a
secondary, human-convenience field — but UTC Z remains the authoritative
record.

This is a strong default, not a universal mandate forced onto every
domain regardless of fit — §14.2.1 documents the exception that lets a
project whose domain is genuinely local-time-bound use local time as its
primary record instead.

**Rules for projects under the UTC Z default — apply unless a project
has filed the §14.2.1 exception:**

| Rule | Detail |
|----|----|
| `Z` suffix required | Every **primary** stored/transmitted timestamp MUST end with `Z`. `2026-03-08T14:30:00Z` ✓. A companion local-time field with UTC offset is permitted alongside it. |
| No offset notation as replacement | Offset notation (`+03:00`, `-05:00`, etc.) is **forbidden as a replacement** for UTC Z. It is permitted only as an optional companion field alongside a `Z`-suffixed primary. |
| No bare local time in data | Local-time timestamps **without** timezone info are **forbidden** in files, databases, logs, API responses, and commits. |
| Log entries use UTC + `Z` | Every log line timestamp must be `YYYY-MM-DDTHH:MM:SS.sssZ` (millisecond precision encouraged). |
| Commit timestamps use UTC | `GIT_COMMITTER_DATE` and `GIT_AUTHOR_DATE` must be UTC when set programmatically. |
| File metadata written by Spacecraft Software tools | mtime/ctime written by Spacecraft Software tools must be UTC-sourced. |

### §14.2.1 — Domain Exception: Inherently Local-Time-Bound Projects

A project whose core domain is fundamentally defined by **local civil or
solar time** — not by a moment in absolute (UTC) time — may declare
local time as the **primary** representation for that domain’s data.
Examples: prayer-time calculations (`Mawaqit`), sunrise/sunset tables,
local event or business-hours scheduling. For data like this, the
meaningful value *is* "06:14 local, at this place" — collapsing it to a
UTC instant first and treating that as authoritative would misrepresent
what the data actually is.

**Conditions for the exception:**

1.  **Document it.** The project’s README or spec must state explicitly
    which data uses local time as primary, and the *domain* reason why —
    not developer or user convenience.

2.  **Keep the default everywhere else.** General-purpose machinery
    within the same project — logs, commit timestamps, internal
    cross-system APIs, telemetry — still follows the §14.2 UTC Z
    default. The exception covers the domain data itself, not the whole
    project.

3.  **Preserve UTC derivability.** Store or compute the IANA timezone
    (e.g., `Africa/Cairo`) alongside the local value, so a UTC instant
    remains derivable for interchange, comparison, and storage
    portability.

4.  **This is an exception, not an escape hatch.** "Local time is more
    convenient" or "our users are mostly in one timezone" do not qualify
    — the domain itself must be inherently local-time-bound.

## §14.3 — Local Time as Optional Companion

**For projects under the UTC Z default** (§14.2), local time expressed
as a UTC offset is permitted as an **optional companion** to the UTC Z
primary value — in human-facing display, in API responses (as an
additional field, never replacing the UTC Z field), and in stored
records where timezone context aids human readers. The UTC Z value is
always present and always authoritative; the local-time companion is
supplemental only. (A project operating under the §14.2.1 domain
exception inverts these roles for its domain data — local time is
primary there, with UTC kept derivable rather than displayed as
authoritative.)

- The `--absolute-time` flag (defined in `spacecraft-cli-standard` §3)
  disables relative-time rendering but always renders as UTC, not local
  time.

- If a future CLI wants to show local time in human mode, it MUST:

  1.  Accept a `--tz <IANA-zone>` flag (e.g., `--tz Africa/Cairo`).

  2.  Render local time only to stdout in human mode — never in `--json`
      output.

  3.  Always include the UTC value alongside the local rendering.

  4.  Never persist or transmit the local-time rendering.

- JSON/machine output (`--format json/jsonl/yaml/csv`) MUST always use
  UTC + `Z`.

## §14.4 — Duration Format

Durations follow ISO 8601 duration notation:

| Format     | Example   | Meaning           |
|------------|-----------|-------------------|
| `PTnHnMnS` | `PT1H30M` | 1 hour 30 minutes |
| `PnD`      | `P7D`     | 7 days            |
| `PnYnM`    | `P1Y6M`   | 1 year 6 months   |

Prose forms like "1h 30m", "90 minutes", "1.5 hours" are **forbidden**
in machine-readable output. They are acceptable in `--help` text only.

## §14.5 — Rust Implementation Guidance

When writing Rust code that handles time:

| Concern | Rule |
|----|----|
| Crate choice | Use `jiff` (preferred) or `chrono` — never `time` 0.1.x |
| UTC type | `jiff::Timestamp` or `chrono::DateTime<chrono::Utc>` for all stored values |
| Local type | `chrono::Local` and `jiff::Zoned` (with non-UTC zone) are **forbidden** in serialized output |
| Serialization | Always serialize as `"2026-03-08T14:30:00Z"` (string, ISO 8601, `Z` suffix) |
| `serde` | Use `#[serde(with = "...")]` or a newtype that enforces UTC on deserialization |
| `SystemTime` | Acceptable for internal durations; convert to UTC ISO 8601 string before any output |
| No `NaiveDateTime` in output | `chrono::NaiveDateTime` has no timezone — forbidden in any serialized or logged value |

————————————————————————

# §15 — Attribution, Maintainer & Contact

**Maintainer:** Mohamed Hammad **Contact:**
<Mohamed.Hammad@SpacecraftSoftware.org> **Copyright:** Copyright (C)
2026 Mohamed Hammad & Spacecraft Software \| **License:** CC-BY-SA-4.0
**Website:** <https://SpacecraftSoftware.org/>

## §15.1 — Project Pages

Each **published** Spacecraft Software project has a dedicated subdomain
following the pattern `https://<ProjectName>.SpacecraftSoftware.org/`.
Use the project-specific URL in all project-level outputs; use
`https://SpacecraftSoftware.org/` only for umbrella references.

**Published** means the project has a repository under a namespace
Spacecraft Software controls (§6.4). That qualifier is doing real work:
a working directory is not a project. Vendored upstream forks carried
under §4.2, scratch and experiment directories, symbolic links into
other trees, and reference copies all appear in `PROJECTS.md` — which
tracks what is *on disk* — and none of them is published by us or has
anything to serve at a subdomain. Read without the qualifier this
section obliged sixty-seven entries, most of them for directories nobody
could visit, which is how the table came to be measured as sixty-seven
rows behind rather than as describing a different set.

| Project | URL |
|----|----|
| Spacecraft Software (main) | <https://SpacecraftSoftware.org/> |
| The Steelbore Standard | <https://Standard.SpacecraftSoftware.org/> |
| Aetheric | <https://Aetheric.SpacecraftSoftware.org/> |
| Gitway | <https://Gitway.SpacecraftSoftware.org/> |
| Ferrocast | <https://Ferrocast.SpacecraftSoftware.org/> |
| Caliper | <https://Caliper.SpacecraftSoftware.org/> |
| Craton | <https://Craton.SpacecraftSoftware.org/> |
| Ironway | <https://Ironway.SpacecraftSoftware.org/> |
| Zamak | <https://Zamak.SpacecraftSoftware.org/> |
| Bravais | <https://Bravais.SpacecraftSoftware.org/> |
| Mawaqit | <https://Mawaqit.SpacecraftSoftware.org/> |
| Flux | <https://Flux.SpacecraftSoftware.org/> |
| Anvil | <https://Anvil.SpacecraftSoftware.org/> |
| Construct | <https://Construct.SpacecraftSoftware.org/> |
| Ferrite_OS | <https://Ferrite.SpacecraftSoftware.org/> |
| Forge | <https://Forge.SpacecraftSoftware.org/> |
| Ginx | <https://Ginx.SpacecraftSoftware.org/> |
| Loran | <https://Loran.SpacecraftSoftware.org/> |
| Pearlite | <https://Pearlite.SpacecraftSoftware.org/> |
| MCP Servers | <https://MCP-Servers.SpacecraftSoftware.org/> |
| Lode | <https://Lode.SpacecraftSoftware.org/> |
| Scrubber | <https://Scrubber.SpacecraftSoftware.org/> |
| Sonde | <https://Sonde.SpacecraftSoftware.org/> |
| Vacuum | <https://Vacuum.SpacecraftSoftware.org/> |
| Vault | <https://Vault.SpacecraftSoftware.org/> |
| Docs | <https://Docs.SpacecraftSoftware.org/> |
| Loran Pages | <https://Loran-Pages.SpacecraftSoftware.org/> |
| Nebuchadnezzar | <https://Nebuchadnezzar.SpacecraftSoftware.org/> |
| Pathfinder | <https://Pathfinder.SpacecraftSoftware.org/> |
| Achernar | <https://Achernar.SpacecraftSoftware.org/> |
| Adit | <https://Adit.SpacecraftSoftware.org/> |
| Antigravity 2 | <https://Antigravity2.SpacecraftSoftware.org/> |
| Babel | <https://Babel.SpacecraftSoftware.org/> |
| Conduit | <https://Conduit.SpacecraftSoftware.org/> |
| Majestic | <https://Majestic-PRD.SpacecraftSoftware.org/> |
| Majestic (Fable/Rust Fable) | <https://Majestic.SpacecraftSoftware.org/> |
| Majestic (Guile Fable) | <https://Majestic-Guile.SpacecraftSoftware.org/> |
| Majestic (Rust Kimi) | <https://Majestic-Rust-Kimi.SpacecraftSoftware.org/> |
| Majestic (Rust Opus) | <https://Majestic-Rust-Steel.SpacecraftSoftware.org/> |
| Majestic 4 | <https://Majestic4.SpacecraftSoftware.org/> |
| MajesticOS | <https://MajesticOS.SpacecraftSoftware.org/> |
| Packages | <https://Packages.SpacecraftSoftware.org/> |
| Projects | <https://Projects.SpacecraftSoftware.org/> |
| Reel | <https://Reel.SpacecraftSoftware.org/> |
| Rendezvous | <https://Rendezvous.SpacecraftSoftware.org/> |
| Specs | <https://Specs.SpacecraftSoftware.org/> |
| Theme | <https://Theme.SpacecraftSoftware.org/> |

When a new project is created, add its subdomain to this table
immediately.

## §15.2 — Mandatory Attribution in Project Outputs

Every Spacecraft Software product **must** surface the following
attribution in at least one of: `--help` output, `--version` output,
README, or About/Info screen.

**Required attribution block:**

    Maintained by Mohamed Hammad <Mohamed.Hammad@SpacecraftSoftware.org>
    Copyright (C) 2026 Mohamed Hammad & Spacecraft Software  |  License: GPL-3.0-or-later
    https://<ProjectName>.SpacecraftSoftware.org/

    (The License line shows the project's own license — GPL-3.0-or-later or AGPL-3.0-or-later per §4.1.)

**Per-surface rules:**

| Surface | Required content |
|----|----|
| `--version` | Maintainer name, project URL, copyright year |
| `--help` | Project URL and maintainer name (at footer) |
| README | "Maintainer" section: name, `Mohamed.Hammad@SpacecraftSoftware.org`, project URL |
| About / Info (GUI/TUI) | Maintainer name, project URL, copyright year |
| SPDX header | REUSE two-tag header (§4.3): `SPDX-FileCopyrightText` + `SPDX-License-Identifier` (`GPL-3.0-or-later` or `AGPL-3.0-or-later`) |

**Specific rules:**

- The contact email is always `Mohamed.Hammad@SpacecraftSoftware.org` —
  never a personal domain, GitHub handle, or other address.

- The copyright year reflects the year of first release or current year,
  or a range (e.g., `2025-2026`) when a project spans multiple years.

- Link text for project pages must use the full URL as the display text
  or a clear label (e.g.,
  `[Gitway](https://Gitway.SpacecraftSoftware.org/)`), never an opaque
  label.

- For CLI `--version` output in human mode, the footer line format is:

      Maintained by Mohamed Hammad <Mohamed.Hammad@SpacecraftSoftware.org>
      https://<ProjectName>.SpacecraftSoftware.org/

- For CLI `--version` output in JSON/machine mode, include in
  `metadata`:

      "maintainer": "Mohamed Hammad <Mohamed.Hammad@SpacecraftSoftware.org>",
      "website": "https://<ProjectName>.SpacecraftSoftware.org/"

- **Email obfuscation in plain-text prose.** In plain-text prose
  contexts (README body, CONTRIBUTING.md, human-readable documentation)
  where the address is not a clickable link,
  `Mohamed.Hammad [at] SpacecraftSoftware.org` is permitted as a
  scraper-resistant form. `# Maintainer:` lines in PKGBUILDs and
  `SPDX-FileCopyrightText` headers **must** always use the full address
  — those formats are parsed by `makepkg`/`pkgcheck` and `reuse lint`
  respectively, and obfuscation breaks them.

## §15.3 — Third-Party Attribution

Spacecraft Software artifacts must give credit where credit is due. When
a project or skill **substantially builds on third-party work**, that
credit appears in a `CREDITS.md` at the artifact’s root —
`<project-root>/CREDITS.md` for projects, `<skill-name>/CREDITS.md` for
skills.

`CREDITS.md` is the inbound counterpart to §15.2’s outbound attribution:
§15.2 tells consumers who maintains Spacecraft Software; §15.3 tells
consumers whose work Spacecraft Software stands on.

**Triggers** (any one obligates a `CREDITS.md`):

- Content adapted, derived, or copied verbatim from an external source
  under any license (permissive or copyleft).

- A library, framework, or specification whose ideas or implementation
  form a substantial conceptual basis for the artifact, beyond routine
  dependency use.

- Named prior art, research, or design work whose insights were
  borrowed.

**Not triggered by** (license metadata alone suffices):

- Routine package-manager dependencies whose `LICENSE` files are
  surfaced mechanically via Cargo, npm, pip, Nix, etc.

- Well-known standards and specifications (POSIX, RFC, ISO, GFM, ODF,
  OOXML) that the artifact conforms to but does not redistribute.

- Public-domain conventions and common idioms.

**Required content per credited work:**

| Field      | Required | Example                                        |
|------------|----------|------------------------------------------------|
| Name       | Yes      | `Microsoft Pragmatic Rust Guidelines`          |
| Author(s)  | Yes      | `Microsoft Corporation`                        |
| License    | Yes      | `MIT License`                                  |
| Source URL | Yes      | `https://github.com/microsoft/rust-guidelines` |
| Scope      | Yes      | One-line description of what was adapted/used  |

A skill MAY keep a deeper, scope-limited attribution file inside its
`references/` directory (typically `references/ATTRIBUTION.md`) when the
credit applies specifically to adapted reference content. The root
`CREDITS.md` remains canonical and should link down to any such deeper
file.

SPDX headers (§4) cover license compliance mechanically; `CREDITS.md` is
the human-readable narrative — who, what, and how the upstream work
shaped the Spacecraft Software artifact.

## §15.4 — Authoring Model Attribution

§15.2 records who maintains a Spacecraft Software artifact and §15.3
records whose work it stands on. Neither records *what produced it*.
When a language model drafts a requirements document, an implementation
plan, or a task list — or codes a project outright — that fact stays
legible for about as long as the session lasts. Which model, at what
reasoning effort, served by which provider, driven by which harness: the
answer lives in the maintainer’s memory of the session and decays
quickly.

This section obligates a record. §15.5 specifies its form — an
append-only log, `.agent-log.jsonl`, written by the harness.

**The record is local, and deliberately so.** §15.5 requires the log to
be git-ignored, so it never reaches a clone and makes no published claim
about the artifact. It serves the working copy that produced the work:
what the maintainer can ask, months later, about which model and
configuration did what, how often tests passed on the first attempt, and
what the work cost. An artifact that must tell *consumers* who stands
behind it uses §15.2, which is unchanged.

Commit trailers do not serve this purpose. A `Co-Authored-By` line is
unstructured, is lost to squash-merges and to the history rewrites §6.3
permits, and names a product without the reasoning effort, the inference
provider, the harness, or any measurement of the work. The §15.5 log is
machine-readable and carries all of them. The two are independent, both
MAY be used, and §15.4 does not displace the trailer convention.

**Triggers** (any one obligates a record):

- A Product Requirements Document (PRD).

- An implementation plan.

- A TODO or task list that drives implementation.

- A project whose initial implementation was substantially produced by a
  model.

**Not triggered by:**

- Chat answers, scratch output, and anything that is not committed.

- A model that only reviewed, critiqued, or reformatted an artifact it
  did not author.

**Provider and harness are independent, and both are recorded.** The
**provider** is the service that served the inference — `Anthropic`,
`zAI`, `Ollama Cloud`, `OpenRouter`, `OpenCode Zen`, or a local
`Ollama`. The **harness** is the agent client that drove it —
`Claude Code`, `OpenCode`, `Codex`, `Orca`, `OpenClaude`, `ZCode`,
`Antigravity IDE`, `Antigravity CLI`. The same model reaches a
repository through many combinations of the two, and it is the
combination, not the model alone, that makes a result reproducible.

**Reasoning effort is recorded separately** in the `reasoning_effort`
field, not folded into the model identifier. Where a model exposes a
thinking or effort setting, the bare identifier is incomplete — the same
weights at a different level produce materially different work. Where a
model exposes no such setting, the field is omitted.

**A record is not an authorship claim.** The copyright holder and
maintainer remain as §15.2 states, and the artifact’s license is
unchanged. §15.4 records a production fact, not legal authorship: it
MUST NOT appear in an `SPDX-FileCopyrightText` tag, in a `# Maintainer:`
line, or in `--version` output, and it never displaces the §15.2
attribution block.

## §15.5 — Agent Work Log (`.agent-log.jsonl`)

The record §15.4 obligates is an append-only JSON Lines log at the
repository root, named `.agent-log.jsonl`. One line is appended per
completed task. The file is created on first append; its absence is not
an error, and a repository to which no trigger has applied carries none.

**Append-only.** Each line is one complete JSON object, written once and
never rewritten, reordered, or deleted. The file is not a JSON array:
there is no enclosing bracket and no separating comma, so an append is a
single write that cannot corrupt what precedes it. A process that
rewrites earlier lines has destroyed the only property the format
provides.

**Git-ignored, and excluded from agent context.** A `.gitignore` entry
for `.agent-log.jsonl` is REQUIRED. The log is working-copy state, not a
published artifact, and committing it makes every branch that runs an
agent session conflict on the same file. It SHOULD also be excluded from
the file context agents are given (`.cursorignore` and the equivalent
for other harnesses): it grows without bound, and an agent that reads
its own log wastes context on data it cannot act upon.

This does not conflict with §5.7, which requires `AGENTS.md` to be
tracked. That is the context file that carries project knowledge a fresh
clone needs; the log is a local measurement record that a fresh clone
has no use for.

**The harness writes it, not the model.** Token counts are not
observable by a model during its own session, and a model instructed to
report them will supply plausible invented numbers. The log is therefore
generated by the harness — a hook, wrapper, or client feature with
access to the real session record. **A field the harness cannot
determine is omitted, never estimated.** An absent field is a truthful
statement that the value is unknown; a guessed one silently corrupts
every later query.

**Timestamps** are RFC 3339 UTC with a `Z` suffix, per §14.3, which
already requires UTC + `Z` for all `jsonl` machine output.

**Schema.** Unknown fields are permitted — a harness MAY record more
than this table names — but the required fields MUST be present on every
line.

| Field                 | Type       | Required | Example                  |
|-----------------------|------------|----------|--------------------------|
| `task_id`             | `string`   | Yes      | `"T-102"`                |
| `timestamp`           | `string`   | Yes      | `"2026-09-14T20:25:00Z"` |
| `model`               | `string`   | Yes      | `"claude-opus-5"`        |
| `provider`            | `string`   | Yes      | `"Anthropic"`            |
| `harness`             | `string`   | Yes      | `"Claude Code"`          |
| `files_touched`       | `string[]` | Yes      | `["src/adapters/db.rs"]` |
| `reasoning_effort`    | `string`   | No       | `"high"`                 |
| `subagent_role`       | `string`   | No       | `"implementer"`          |
| `test_pass_first_try` | `boolean`  | No       | `true`                   |
| `iterations`          | `integer`  | No       | `2`                      |
| `tokens_in`           | `integer`  | No       | `12450`                  |
| `tokens_out`          | `integer`  | No       | `890`                    |

`files_touched` holds repository-relative paths, so a log stays
meaningful when the working copy moves. A file edited outside the
repository root is recorded by absolute path instead: a relative path
that escapes the root resolves nowhere once the working copy has moved,
which is the failure the relative form exists to avoid. `task_id` is
whatever identifier the surrounding process uses — an issue key, a plan
milestone, or the harness session id where nothing better exists.

**Example.** Two tasks, the second by a different model under a
different harness:

    {"task_id":"T-102","timestamp":"2026-09-14T20:25:00Z","model":"claude-opus-5","provider":"Anthropic","harness":"Claude Code","reasoning_effort":"high","subagent_role":"implementer","files_touched":["src/adapters/db.rs"],"test_pass_first_try":true,"tokens_in":12450,"tokens_out":890}
    {"task_id":"T-103","timestamp":"2026-09-14T21:10:00Z","model":"o3-mini","provider":"OpenAI","harness":"Codex","subagent_role":"auditor","files_touched":["tests/db_test.rs"],"test_pass_first_try":false,"iterations":2,"tokens_in":18200,"tokens_out":1450}

**Reference implementation.** A Claude Code `SessionEnd` hook, treating
one session as one task. It reads the real transcript rather than asking
the model anything, and omits `model` if the transcript never names one:

    #!/usr/bin/env python3
    """SessionEnd hook: append one .agent-log.jsonl line per session."""
    import datetime, json, os, sys

    ev = json.load(sys.stdin)          # session_id, transcript_path, cwd
    tin = tout = 0
    model = None
    files = set()

    with open(ev["transcript_path"], encoding="utf-8") as fh:
        for line in fh:
            try:
                rec = json.loads(line)
            except ValueError:
                continue               # tolerate a torn final line
            msg = rec.get("message") or {}
            usage = msg.get("usage") or {}
            tin += usage.get("input_tokens", 0)
            tout += usage.get("output_tokens", 0)
            model = msg.get("model") or model
            for block in msg.get("content") or []:
                if isinstance(block, dict) and block.get("type") == "tool_use":
                    path = (block.get("input") or {}).get("file_path")
                    if path:
                        rel = os.path.relpath(path, ev["cwd"])
                        # A file outside the repository has no meaningful
                        # relative path; record it absolute rather than as
                        # a ../../.. chain that resolves nowhere.
                        files.add(path if rel.startswith("..") else rel)

    entry = {
        "task_id": os.environ.get("AGENT_TASK_ID", ev["session_id"]),
        "timestamp": datetime.datetime.now(datetime.timezone.utc)
                             .strftime("%Y-%m-%dT%H:%M:%SZ"),
        "model": model,
        "provider": "Anthropic",
        "harness": "Claude Code",
        "files_touched": sorted(files),
        "tokens_in": tin,
        "tokens_out": tout,
    }

    with open(os.path.join(ev["cwd"], ".agent-log.jsonl"), "a",
              encoding="utf-8") as fh:
        fh.write(json.dumps({k: v for k, v in entry.items()
                             if v is not None}) + "\n")

————————————————————————

# §17 — Development Progress Tracking & Reporting

When implementing features or writing code based on a Product
Requirements Document (PRD) or project plan, coding assistants and
developers must continuously track and report progress. This reporting
ensures transparency, early detection of drift, and alignment on the
implementation status of key milestones.

## §17.1 — Progress Reporting Format

A progress report is a title line followed by a block of labeled rows,
one row per tracked track. Every row carries its own 20-cell bar, its
own percentage, and a short description of what the track is, so each
figure is legible on its own line rather than compressed into a shared
summary line, and a reader who does not know the plan can still tell
what each bar measures.

**Format template:**

    Project: Operator

    M0:   [████████████████████] 100%   Foundation: not needed
    M1:   [████████████████░░░░]  80%   Daily-driver shell
    M2:   [████░░░░░░░░░░░░░░░░]  20%   Plugin system
    MVP:  [██████████████░░░░░░]  70%   Operator v0.1
    TODO: [██████████████░░░░░░]  68%   34/50 tasks
    PLAN: [████████████░░░░░░░░]  60%   PLAN.md, phases 1–3
    PRD:  [██████████░░░░░░░░░░]  50%   PRD.md, M0–M2

**The title line names the project.** The block opens with `Project:`,
one space, and the project’s registered name (§2.1) — the name a reader
would look up in `PROJECTS.md`, not a repository path or an internal
nickname. Where the plan covers only part of a project, the scope
follows the name after an em dash:
`Project: Construct — gemini build target`. One blank line separates the
title from the rows. A turn that reports on more than one project emits
one titled block per project, never one block mixing their rows.

**Every row carries a description.** After the percentage, each row
names its track in a few words: one line, at most 40 characters,
sentence case, no trailing full stop. It says what the track *is*, not
how it is going — the bar and the percentage already say that. What the
description holds depends on the row:

- **Milestone rows** (`M0`…`Mn`) carry the milestone’s name or goal as
  the plan states it: `Daily-driver shell`, `Plugin system`.

- **`MVP`** carries the deliverable the minimum viable product is: the
  release or artifact a user would receive, such as `Operator v0.1`.

- **`TODO`** carries its count as `<done>/<total> tasks`, which is the
  denominator its percentage is a fraction of, stated rather than
  implied.

- **`PLAN` and `PRD`** name the artifact and the part of it the figure
  covers: `PRD.md, M0–M2`.

**A milestone the work no longer needs reports 100%.** The block exists
so a reader can see at a glance how much is done and how much remains,
and nothing remains of a milestone nobody has to build — shown at 0%, it
would read as the largest piece of outstanding work in the block, which
is the opposite of the truth. Its description says why it is complete —
`Foundation: not needed`, `Sync: dropped` — and that description is what
keeps the 100% honest: without it the row would claim the milestone was
built. The row stays in the block rather than being removed, so the
milestone numbering the plan defines is still visible. A description
never stands in for a missing row or justifies a fabricated one: the
rule below on applicable rows is unchanged.

**Row order** is fixed: milestone rows `M0`…`Mn` in ascending order,
then `MVP`, then `TODO`, then `PLAN`, then `PRD`.

**Percentages have a denominator.** Where the project maintains a
requirement set (§20), each figure is the fraction of that milestone’s
baselined `mandatory` and `expected` requirements whose status is
`verified` (§20.3), read from the traceability matrix (§21.3) rather
than estimated. Where no requirement set exists — Category D work, or a
project below the §19.3 threshold — the figure is the maintainer’s
estimate and is understood as one. Withdrawn requirements leave the
denominator, so a milestone whose requirements have all been withdrawn
has nothing left open and reports 100%, as above. A percentage that
cannot name what it is a fraction of is an impression, and impressions
are what §17 exists to replace.

**100% means everything required is done — and only that.** A figure
counts required work alone: requirements whose priority is `mandatory`
or `expected` (§20.3), and tracking-document items not marked optional
(§17.5). Optional work never enters the denominator, so finishing it
cannot raise a bar and leaving it undone cannot hold one below 100%. A
milestone whose required work is done reports 100% with optional items
still open; its description MAY note them
(`Plugin system, +2 optional`).

**Only applicable rows are emitted.** The milestone rows match the
milestones the plan actually defines — there is no fixed count, and
`M0`–`M2` in the template above is an illustration, not a required set.
`TODO`, `PLAN`, and `PRD` each appear only when the task is driven by
such an artifact. `MVP` is always present. A row is never padded in at
0% to fill out the block: a fabricated track reports progress against
nothing and misrepresents the work.

## §17.2 — Progress Bar Style

Every bar is a static, 20-cell, high-visibility Unicode bar. Legacy
ASCII characters — `#`, `-`, `=` — are forbidden in any bar.

A single cell style applies to every row — milestones, `MVP`, `TODO`,
`PLAN`, and `PRD` alike: filled cells are `█` (U+2588), empty cells are
`░` (U+2591), and the brackets are tight, with no space inside either
bracket.

**Column alignment is normative.** With one style shared by every row,
alignment follows from four rules:

- On every row, the label and its colon are left-aligned in a
  six-character field, followed immediately by `[`.

- That places the first bar cell in column 8, so every bar occupies
  columns 8 through 27 and the closing bracket lands in column 28.

- The percentage is right-aligned in a five-character field immediately
  after the closing bracket, so its `%` sign lands in column 33 whether
  the value is one, two, or three digits. The separator never drops
  below one space — at exactly 100% the number consumes one of the two
  separator spaces — and the block stays aligned at every value.

- Three spaces follow the `%` sign, so every description begins in
  column 37 and the descriptions form their own aligned column. A
  description never wraps; one that does not fit in 40 characters is
  shortened, not continued on a second line.

The title line and the blank line after it sit outside this geometry;
the rows below them start in column 1, unindented.

**Cell count.** The number of filled cells is the percentage scaled to
twenty cells and rounded to the nearest cell. Two saturation rules
override the rounding: a bar shows twenty filled cells **only** at
exactly 100%, and zero filled cells **only** at exactly 0%. Rounding 99%
up to a visually complete bar reports work as finished that is not,
which is the drift this chapter exists to catch.

## §17.3 — Reporting Cadence

Progress must be reported:

- At the start of a coding task (initial estimate/baseline)

- At the completion of each logical component or milestone task

- When summarizing the work done at the end of a turn/message

## §17.4 — Closing TL;DR

§17.1 through §17.3 govern the report a reader consults when they want
the numbers. This section governs the two lines a reader gets when they
want nothing else.

**Every turn that hands control back to the user ends with a TL;DR
block** — work finished, work stopped part-way, or a question that
blocks further progress. The block is the last thing in the turn, after
the prose and after any §17.1 progress block, and it is **exactly two
lines** opening with the marker `TL;DR:`.

**Two closing shapes, and the distinction is normative:**

| Outcome | Closing line |
|----|----|
| Work complete | The second line ends with a plain statement that the work is finished — `Job is done.` or an equivalent in the same register. No question mark, because nothing is being asked. |
| Input required | The second line ends with a **question mark**, and the question is the actual decision the user has to make — named, answerable, and specific enough to answer in one word or one sentence. "Let me know how you want to proceed?" names nothing and does not satisfy this. A turn that stops without a question mark is asserting that nothing is blocked on the user, so a turn that needs an answer and ends in a period will simply not get one. |

**Simplified English is a requirement, not a preference.** The two lines
use short, common words and short sentences. Project jargon, unexplained
abbreviations, section numbers, identifiers, and file paths stay in the
prose above; a reader who skipped the entire turn must still understand
what happened from the TL;DR alone. It is a summary for a person who is
not reading closely, which is the condition under which most end-of-turn
text is actually read.

**`Job is done` is a claim about the work, not a closing pleasantry.**
It is written only when the work is genuinely finished and verified —
the same honesty rule §17.2 applies to a saturated bar, which shows
twenty filled cells only at exactly 100%. Work that is partly done says
so and says what remains. A TL;DR that reports completion the prose
above it does not support is worse than no TL;DR at all, because it is
the part the reader trusts.

**Format template:**

    TL;DR: The build is fixed and all tests pass.
    Job is done.

    TL;DR: I can rename the module, but two projects still import the old name.
    Should I update those imports too?

**The TL;DR never replaces what it summarizes.** It is added to the
turn, never substituted for the detail, the file list, the caveats, or
the §17.1 progress block. Two lines cannot carry a hand-off, and a turn
that answers with a TL;DR alone has reported nothing.

## §17.5 — Tracking Documents (PRD, PLAN, TODO)

§17.1 asks every figure to name its denominator. This section fixes the
shape of the documents that supply it, so a §17.1 block can be read
straight off them — by a person counting ticks or by a script — rather
than reconstructed from memory. It governs `PRD.md`, `PLAN.md`, and
`TODO.md` wherever a project keeps them. Where a §20 requirement set
exists it remains the obligation; these documents sequence the work
against it (§20.1) and never restate it.

**Title.** The file opens with a level-1 heading naming the project and
the document: `# Operator — Plan`. It supplies the §17.1 title line.

**MVP scope.** A `PLAN.md` or `PRD.md` that defines milestones states
once, directly under the title, which milestones make up the MVP and
what it delivers: `MVP: M0–M2 — Operator v0.1`. The §17.1 `MVP` row
counts the required items in those milestones, and its description is
the text after the dash.

**Milestones.** Each milestone is a level-2 heading,
`## M1 — Daily-driver shell`, numbered as the plan defines it. The text
after the em dash is that milestone’s §17.1 description, verbatim, so it
obeys the same 40-character limit. A `TODO.md` with no milestones is a
flat list and feeds only the `TODO` row.

**Items.** Every item is a GitHub task-list item carrying a permanent
identifier, unique within the file and never reused — `R-` in a PRD (or
the §20.3 identifier where a requirement set exists), `P-` in a plan,
`T-` in a TODO:

| Item | Meaning | Counted |
|----|----|----|
| `- [ ] P-003 History search` | Required, not done | In the total |
| `- [x] P-001 Prompt renders` | Required, done | In the total and in the done count |
| `- [ ] P-004 Themes (optional)` | Optional | Never |
| `- [ ] ~~P-005 Mouse support~~ (dropped)` | Removed from scope; keeps its identifier | Never |

An item is **required** unless it ends in `(optional)`. Required means
`mandatory` or `expected` in the §20.3 sense; `optional` is the only
priority left out. An item is ticked when the work is complete and
checked — for a requirement-backed item, when its status is `verified` —
never when it is merely started.

**Counting.** A milestone’s figure is its ticked required items over its
required items, rounded per §17.2. `PLAN` and `PRD` count every required
item in their file, and `TODO` does the same, its description reading
`<done>/<total> tasks`. Optional and dropped items never enter a count:
finishing them cannot raise a bar, and leaving them undone cannot hold
one below 100%. A description MAY note them — `34/50 tasks, +3 optional`
— within its 40 characters.

**A milestone with nothing required reports 100%** (§17.1) only when its
heading says why: `## M0 — Foundation: not needed`. A milestone with no
items whose heading does not say so is an unwritten part of the plan,
not a finished one, and is reported as an error rather than as 100%.

**Worked example:**

    # Operator — Plan

    MVP: M0–M2 — Operator v0.1

    ## M0 — Foundation: not needed

    ## M1 — Daily-driver shell

    - [x] P-001 Prompt renders
    - [x] P-002 Line editing
    - [ ] P-003 History search
    - [ ] P-004 Themes (optional)
    - [ ] ~~P-005 Mouse support~~ (dropped)

    ## M2 — Plugin system

    - [ ] P-006 Plugin loader

reads off as:

    Project: Operator

    M0:   [████████████████████] 100%   Foundation: not needed
    M1:   [█████████████░░░░░░░]  67%   Daily-driver shell
    M2:   [░░░░░░░░░░░░░░░░░░░░]   0%   Plugin system
    MVP:  [██████████░░░░░░░░░░]  50%   Operator v0.1
    PLAN: [██████████░░░░░░░░░░]  50%   PLAN.md, M0–M2

`M1` is two of three required items: `P-004` is optional and `P-005` was
dropped, so neither counts. `MVP` and `PLAN` are two of four required
items across `M0`–`M2`.

————————————————————————

# §18 — Accessibility (Opt-In Mode Layer)

Spacecraft Software applications must be usable by people who navigate
by screen reader, by keyboard alone, or with low vision. This chapter is
the accessibility contract for **all** application classes — CLI, TUI,
and GUI — and supersedes §13’s design-system framing wherever the two
overlap.

**Two-sided rule.** Accessibility support is **mandatory for the
developer to implement** and **optional for the user to activate**:

- **Every** Spacecraft Software application **other than a project
  registered as a game (§18.5)** MUST ship a working accessible mode.
  This applies to new and existing projects alike — there is no
  new-projects-only phase-in.

- Accessible mode is **off by default**. The default experience is the
  `Steelbore` theme and standard rendering, entirely unchanged. Enabling
  accessibility never becomes a precondition for using the software
  normally, and shipping it never degrades the default presentation.

**Normative targets.** **WCAG 2.2 Level AA** where the success criteria
apply, and **EN 301 549 clause 11 (non-web software)** as the anchor for
CLI and TUI applications, which WCAG addresses only indirectly. Clause
11 is cited because it is the only normative text that speaks to
terminal software; the European Accessibility Act has been enforceable
since 2025-06-28.

## §18.1 — Activation

Accessible mode resolves once at startup from four sources. Precedence,
highest first:

| Source | Form |
|----|----|
| **1. Command-line flag** | `--accessible` / `--no-accessible` |
| **2. Environment** | `SPACECRAFT_A11Y=1` / `SPACECRAFT_A11Y=0` — the umbrella-wide environment variable |
| **3. Configuration** | `[accessibility] enabled = true` in the project’s config file |
| **4. Auto-detect hints** | `TERM=dumb`, `NO_COLOR`, or `GTK_MODULES` containing `gail:atk` |

- A hint (source 4) **may** enable accessible mode, but must never be
  inferred from an ambiguous signal. An explicit `--no-accessible` or
  `SPACECRAFT_A11Y=0` always wins, at every level.

- Unset at every source ⇒ **standard `Steelbore` rendering, unchanged**.
  Silence is never read as consent to change the default presentation.

- The resolved state and the source that decided it must be reported
  under `--verbose`, so a user can tell why the mode is on or off.

- The toggle is a **single switch** governing every behavior in §18.2
  and §18.3 together. Per-feature accessibility flags fragment the
  contract and are not a substitute.

## §18.2 — CLI & TUI Requirements

**The constraint that shapes everything here:** a terminal has no
accessibility tree. There is no ARIA, there are no roles, and there are
no live regions. A screen reader reads the emulator’s character grid, so
a redraw-based interface produces re-reads and speech loops rather than
useful speech. Accessibility cannot be delegated to the TUI framework —
no terminal UI library provides it — so the application must supply a
linear fallback itself.

### §18.2.1 — Rules that apply in every mode

These are not gated behind the toggle. They are correctness requirements
for all output, always:

- **Color is never the sole carrier of meaning.** Every colored status
  carries a text tag: `[OK]`, `[ERROR]`, `[WARN]`, `[INFO]`. A red line
  that says only "failed to connect" is non-compliant;
  `[ERROR] failed to connect` is compliant.

- **No text on colored fills** unless that specific pair is verified per
  §11 — foreground tokens are verified against the declared palette’s
  three backgrounds (its canvas and its two surface tokens; §11.0.2 for
  Modern), not against each other, and surface tokens are never text
  colors (§11.0.1).

- **Diagnostics go to `stderr`**, results to `stdout`, and the two are
  never interleaved into one visual block.

- **`NO_COLOR`, `FORCE_COLOR`, `CLICOLOR`, and `TERM=dumb`** are honored
  with the precedence already defined by the `spacecraft-cli-standard`
  skill.

### §18.2.2 — Rules that apply in accessible mode

| Requirement | Rule |
|----|----|
| **No animation** | Spinners, marquees, blinking text, and progress animations are replaced by a single static line carrying monotonic progress (`Working… 40%`), rewritten at most once per second |
| **No decorative art** | ASCII art, banners, box-drawing decoration, and figlet headers are suppressed. Where the art is *informational* (a diagram, a chart), emit an equivalent text description instead — do not simply drop it |
| **Linear output** | Output is append-only and reads correctly top-to-bottom. Blank lines separate logical sections so a screen reader can navigate by paragraph |
| **Tabular fallback** | Any table offers a non-columnar rendering — one `field: value` pair per line — since column alignment conveys nothing through speech |
| **Prompt legibility** | Interactive prompts state the question, the available choices, and the default in plain text before awaiting input. Prompts that rely on cursor positioning or redraw to convey state are non-compliant |

### §18.2.3 — TUI linear mode

Any full-screen TUI MUST additionally provide a **non-redraw,
append-only stream mode**, reachable through the same §18.1 toggle. In
linear mode the application writes new state as new lines rather than
repainting regions, and does not take over the alternate screen buffer.

Where a TUI would otherwise be the only way to perform an operation, an
equivalent **non-interactive CLI path** must exist — flags plus `--json`
output — so the operation remains scriptable and reachable without
navigating a visual grid. Per §8, this path must be documented in the
project’s Texinfo manual alongside the interactive one.

## §18.3 — GUI Requirements

Graphical applications expose an accessibility tree to the platform’s
assistive-technology API. Which bridge to use depends on how the UI is
drawn:

| UI stack | Required bridge |
|----|----|
| **Rust, custom-drawn UI** | **AccessKit** (Apache-2.0) — one API over UI Automation (Windows), NSAccessibility (macOS), and AT-SPI (Linux). Already integrated in egui, Slint, Bevy, Freya, Xilem, and winit |
| **GTK 4** | `GtkAccessible` — WAI-ARIA roles and states surfaced over AT-SPI |
| **Flutter** | `Semantics` widgets and `SemanticsRole` |
| **Qt** | `QAccessible` |

Custom-drawn widgets are the failure case to watch: a canvas-rendered
control is invisible to assistive technology unless the application
publishes its role and state explicitly. This is precisely the gap
AccessKit exists to close, which is why it is required rather than
merely suggested for Rust GUI work (§3.1 already makes Rust the
preferred language).

**Requirements:**

- Every interactive element carries an explicit accessible **name** and
  **role**. Purely decorative elements are explicitly marked decorative
  so they are skipped rather than read as noise.

- State changes that matter to the user are **announced**, not merely
  repainted.

- System preferences for **reduced motion** and **high contrast** are
  honored — these are read from the platform, independently of the §18.1
  toggle, because the user has already expressed the preference
  system-wide.

- Keyboard reachability and focus visibility follow §10.

## §18.4 — Verification & Remediation

**Verification.** An accessibility claim is not satisfied by inspection.
Before a release:

- **CLI/TUI:** pipe the accessible-mode output through a speech
  synthesizer (e.g. `espeak-ng`) and confirm it is comprehensible when
  heard rather than seen. Confirm the non-interactive path completes the
  same operations as the interactive one.

- **GUI:** exercise the application with a real screen reader — Orca on
  Linux, NVDA on Windows, VoiceOver on macOS — and confirm every
  interactive element announces a name and a role.

- **Contrast:** measure the actual pairings used, not just
  foreground-on-background, and record the ratios (§11).

- **Color-vision deficiency:** confirm every state survives a grayscale
  rendering (no unlabeled state disappears when hue is stripped), and
  that any CVD sibling the application ships passes the §11.1.1 method
  (§18.6).

- **Keyboard:** complete every primary task without a pointing device.

**Remediation for existing projects.** §18 applies to every project, and
a project that does not yet conform is not thereby excused. What changed
at v2.07 is *when* the paper trail falls due.

A project MUST carry a **dated remediation entry** in `PROJECTS.md` —
recording its current accessibility state and the intended remediation —
from the moment it **cuts a release tag or declares itself usable by
anyone other than the maintainer**, and until it conforms. An absent
entry at that point is a compliance failure in its own right: a shipped
project may be unfinished, but it may not be silently unfinished.

**Before that point the entry is optional**, and the change is a
correction rather than a relaxation. From v1.33 the obligation attached
on adoption, so every pre-release experiment owed a dated assessment for
existing at all. The predictable result was that the entries were not
written: at v2.06 exactly one project carried one while roughly fourteen
owed one, which is not a standard being enforced but a clause being
ignored. A rule that is universally breached reports nothing about the
projects that breach it, and it buries the one project that did the
work. The obligation now attaches where a reader can actually be harmed
— when something is released for them to use — and at that point it is
strict.

**Projects registered as games (§18.5) are excluded** — they owe no
remediation entry, because they owe no conformance.

## §18.5 — Games Carve-Out

**Projects registered as games are exempt from §18 in full and from §10
in full.** Accessibility features in a game are **optional**: none is
required, nothing is enforced, and their absence is never a compliance
failure. A game may ship an elaborate accessibility suite, a single
option, or nothing at all — entirely at the maintainer’s discretion
(§5.4).

**Rationale:** §18 is built on CLI, TUI, and GUI assumptions — a
character grid, or a widget tree with roles and names. Games satisfy
neither. They are real-time simulations rendering custom, non-widget
interfaces where play itself is the purpose, and the accessibility
techniques that suit them (remappable controls, colorblind-safe
signaling, subtitles, difficulty options) are a different discipline
from the one §18 codifies. Mandating §18 on a game would enforce the
wrong requirements at disproportionate cost.

This is the **only** carve-out in §18, and it is narrow: it applies to
projects registered below, not to any project that merely has a playful
or game-like interface.

### §18.5.1 — Declaration & Registry

A project is a game for the purposes of this Standard when **both** hold
— the same declaration-plus-registry pattern as the §5.3 general-use
carve-out:

- The declaration appears in the project’s `README.md`, alongside the
  §5.2 posture section.

- The project is listed in the registry below.

**Games registry** (keep in sync with `PROJECTS.md` and the §2.1
registry):

| Project              | Class                                |
|----------------------|--------------------------------------|
| Ironway              | **Game** — exempt from §18 and §10   |
| (all other projects) | Standard — §18 and §10 apply in full |

### §18.5.2 — Recommended for Games (never required)

The following are **suggestions**, offered because they are low-cost and
widely expected in games. A game may adopt any, all, or none of them;
declining is not a compliance failure and needs no justification:

- **Remappable controls** — already standard practice in games,
  independent of accessibility.

- **Leave screen-reader chords alone** — `Insert`, `CapsLock`,
  `KP_Insert`, and `Ctrl`+`Option` are claimed by NVDA, Orca, and
  VoiceOver. Capturing them collides with a screen reader the player may
  be running.

- **Colorblind-safe signaling** — pair hue with shape, icon, or text so
  status does not rest on color alone.

- **Subtitles and captions** for spoken or plot-critical audio.

- **Honor the system reduced-motion preference** where the engine
  exposes it.

### §18.5.3 — Shared Vocabulary

If a game *chooses* to ship an accessibility toggle, it should use the
§18.1 names (`--accessible`, `SPACECRAFT_A11Y`) and the §11.1.1
theme-variant names rather than inventing its own. This constrains only
the *naming* of features the game already decided to build — it requires
no feature to exist, and adds nothing to the exemption above.

## §18.6 — Color-Vision Deficiency

Color-vision deficiency (CVD) is common: roughly one man in twelve of
European ancestry has an inherited red–green deficiency, most of them
anomalous trichromats rather than dichromats; tritan defects are rare
congenitally but increase with age and some eye disease; complete
achromatopsia is very rare. It is a **color** axis, separate from the
low-vision axis §18.1 serves, and the two compose rather than merge.

- **The tags stay.** §18.2.1 is unchanged: no theme, CVD siblings
  included, may signal status by color alone. A CVD sibling makes color
  *also* work; it does not license color-only signaling.

- **Non-color cues beyond status tags.** Diffs keep their leading `+` /
  `-` sigils and never rely on line fills alone; chart and sparkline
  series carry distinct markers, line styles, or direct labels; inline
  links carry an underline or sigil rather than relying on the
  `structure` hue alone.

- **Activation.** A user selects the §11.1.1 CVD sibling with
  `cvd = true` in the per-user theme declaration (§11.6.4) or by pinning
  a `-cvd` slug, or by adopting a CVD-native palette (§11.3.10)
  outright. There is no new environment variable and no per-role
  variable. Declaring CVD never enables accessible mode, and
  `--accessible` / `SPACECRAFT_A11Y` never select a CVD sibling.

- **Composition.** With CVD declared and accessible mode on, the
  application renders `<base>-cvd-high-contrast` for color and applies
  every §18.2 and §18.3 behavior; CVD wins for color, accessible mode
  still drives behavior. `NO_COLOR` outranks both (§11.6.3).

- **Never stack on an operating-system color filter.** Platform color
  filters (for example the Windows color filters, or a compositor’s
  colorblind correction) already transform the whole framebuffer. A CVD
  sibling rendered under one is corrected twice. An application MUST NOT
  infer `cvd = true` from such a filter, and its documentation SHOULD
  tell users to choose one mechanism or the other.

- **Achromatopsia** is not served by any hue. Its path is the §18.2.1
  tags and `steelbore-mono`; the CVD siblings report it but are not
  gated on it.

- **Verification.** The CVD siblings are measured by the §11.1.1 method
  and gated in CI. That is evidence, not proof: simulation models a
  typical dichromat, not a person. Before relying on a sibling for a new
  surface (charts, maps, dense status views), test with people who have
  CVD where possible, and cross-check tritan results with a second model
  — Brettel, Viénot & Mollon (1997) — because the Machado tritan
  approximation is the weakest of the three.

- **Games** (§18.5) owe none of this. A game that chooses to offer a
  colorblind mode uses the `-cvd` sibling names (§18.5.3) rather than
  inventing private ones.

————————————————————————

# §19 — Assurance Categories, Tailoring & Conformance

§3 fixes the priority order for every artifact; it does not say how much
*evidence* a given artifact owes. A bootloader that leaves a machine
unbootable and a color-palette skill that renders a swatch wrong are
both governed by this standard, and until now both were governed
identically. Uniform obligation on unequal consequence produces one of
two failures: the small artifact carries ceremony it does not need, or
the critical one carries no more assurance than the small one. This
chapter grades the obligation.

**Provenance.** This chapter and §20 through §26 are informed by
ISO/IEC/IEEE 29148:2018 (requirements engineering) and ECSS-E-ST-40C
(ESA/ECSS space software engineering), credited per §15.3. No text from
either document is reproduced here; the categories, thresholds, gate
structure, and wording are Spacecraft Software’s own, and where the two
sources assume a customer/supplier contract with a review board, this
standard substitutes what a single maintainer can actually execute.

## §19.1 — The Four Assurance Categories

Category is assigned by **consequence of failure**, never by effort,
line count, or how interesting the project is.

| Category | Failure consequence and typical projects |
|----|----|
| **A — Critical** | Failure destroys or corrupts data irrecoverably, prevents a machine from booting, or breaches a security or privacy boundary. Bootloaders, declarative system managers, credential stores, SSH and cryptographic transports, package installation paths. |
| **B — Significant** | Failure loses unsaved work, corrupts a user artifact recoverably, or silently produces a wrong answer the user relies on. Editors, package managers, conversion and tracing engines, and any tool whose output is consumed without inspection. |
| **C — Standard** | Failure is visible, contained, and recoverable by re-running the tool. Most CLIs, inspectors, and reporters. |
| **D — Incidental** | Failure has no consequence beyond the session. Skills, themes, documentation tooling, scratch utilities, and projects registered as games (§18.5). |

**Silent wrongness raises the category.** A tool whose wrong answer
looks exactly like a right answer is Category B at minimum, whatever its
size. A prayer-time calculator, a checksum reporter, and a specification
extractor all qualify: nothing downstream can detect the error.

**One category per project, raised per subsystem.** A project declares
one category. An individual subsystem MAY be raised above it — a
Category C application that ships a credential-handling module treats
that module as Category A — and MUST NOT be lowered below it. The raise
is recorded with the declaration.

## §19.2 — Declaring and Changing a Category

| Rule | Detail |
|----|----|
| Where declared | The `README.md` posture section (§5.2), `AGENTS.md` (§5.7), and the project registry in `PROJECTS.md`. All three carry the same value; the registry is authoritative in a conflict. |
| Declared before code | The category is declared at project creation, before the first gate (§19.4). An undeclared project is treated as Category C for audit purposes, and the missing declaration is itself a finding. |
| Raising is free | A category MAY be raised at any time by the maintainer, effective immediately. |
| Lowering is gated | A category MAY be lowered only with a dated justification in the tailoring register (§19.5) naming what changed about the consequence of failure. Shipping pressure is not such a change. |
| Scope changes force review | Adding a network listener, a credential path, a privileged operation, or a destructive default to a project requires the category to be re-evaluated in the same change. |

## §19.3 — What Each Category Owes

The chapters that follow are written once and applied by category. This
table is the index; each chapter restates its own row normatively.

| Obligation | A | B | C | D |
|----|----|----|----|----|
| §20 Requirements specification | Texinfo SRS | Texinfo SRS | List in `AGENTS.md` | None |
| §21 Traceability matrix in CI | Required | Required | Recommended | None |
| §21 Verification evidence | Test + analysis + formal or exhaustive fuzzing | Test + analysis | Test | Smoke test |
| §22 Budgets & margins | Required | Required | Recommended | None |
| §23 Interface control document | Required | Required for public interfaces | Recommended | None |
| §24 Dependency qualification | Every direct dependency | Trust-path dependencies | Audit tooling only | Audit tooling only |
| §24 SBOM per release | Required | Required | Required | Recommended |
| §25 Baselines & anomalies | Full | Full | Release baseline only | None |
| §26 `SECURITY.md` & support window | Required | Required | Required | Required |

Every obligation marked *Recommended* that is not implemented is
recorded in the tailoring register (§19.5). *None* needs no record.

## §19.4 — The Three Gates

ECSS separates a project into staged reviews with defined entry
evidence. That structure is sound and the staffing behind it is not
available here, so this standard compresses it to three gates, each of
which is a **checklist a maintainer runs alone**, not a meeting.

| Gate | Evidence required to pass |
|----|----|
| **G1 — Requirements gate** | The requirement set passes the §20.4 characteristics gate; every requirement carries an ID, a rationale, and a declared verification method (§21.1); the assurance category is declared (§19.2). Exit: the requirement set is baselined (§25.1). |
| **G2 — Design gate** | Architecture recorded; concurrency decisions and their trade-offs documented (§3.2); resource budgets declared with initial margins (§22); interfaces identified and their ICD drafted (§23); dependencies qualified (§24). Exit: the design and budget baseline. |
| **G3 — Release gate** | Traceability matrix complete with no orphans (§21.3); budget margins measured and within threshold (§22.3); no open anomaly above the category’s blocking severity (§25.2); release manifest assembled (§25.3); §16 checklist run. Exit: the release baseline and a signed tag (§6.3). |

Gates are per release, not per project lifetime: a project that ships
quarterly passes G1–G3 quarterly, and a change that adds no requirements
re-enters at G2.

## §19.5 — Recorded Tailoring

§16 currently permits marking a check *N/A* in the moment of the audit,
which leaves no record and cannot be reviewed later. Tailoring is
instead **written down once and read every time**.

| Rule | Detail |
|----|----|
| Where it lives | Category A and B projects ship `COMPLIANCE.md` at the repository root. Category C and D projects MAY instead carry the register as a “Compliance” section of `README.md`. |
| What it records | One row per tailored clause: the clause, the status (`applied` / `tailored` / `not-applicable`), a one-line justification, and an ISO 8601 date (§14). |
| Silence means applied | A clause absent from the register is applied in full. The register never lists what is merely being followed. |
| Not a waiver mechanism | Tailoring adjusts *how* a clause is satisfied or records that its subject does not exist in this project. It never sets aside §3’s priority order, §4 licensing, §6.3 signing, or §6.4 contribution targets. |
| Reviewed at G3 | Every register entry is re-read at the release gate. An entry whose justification has expired is removed and the clause applied. |

## §19.6 — Claiming Conformance

A project claims conformance in `README.md`, in one line, naming the
standard version, the category, and whether the claim is full or
tailored:

    Conforms to The Steelbore Standard v2.24 --- Category B, tailored
    (§22, §23; see COMPLIANCE.md).

**Full conformance** means every applicable clause is applied and the
register is empty. **Tailored conformance** means the register is
non-empty and current. A claim naming a standard version older than the
one in force is honest and permitted; an absent claim is not a
conformance failure, but an inaccurate one is.

————————————————————————

# §20 — Requirements Engineering

Code cannot be verified against an intention that was never written
down. §17 already assumes a PRD or plan exists and tracks progress
against it, but this standard has never said what such a document
contains, how a requirement is worded, or how one is identified. This
chapter supplies that, scaled by assurance category (§19.3) so that a
Category D skill owes nothing and a Category A bootloader owes a
specification.

## §20.1 — What Is Written, and Where

Two documents, distinguished by whose question they answer. Keeping them
apart is what makes validation (§21.5) possible: needs are what the
software is *for*, requirements are what it *does*.

| Item | Content and location |
|----|----|
| **Needs** | Why the software exists, who uses it, the operating environment, and the constraints the maintainer is unwilling to trade away. Written by the maintainer as user. Two paragraphs is a legitimate length. Lives in `doc/<project>.texi` under a `Needs` node, or in `README.md` for Category C. |
| **Requirements (SRS)** | What the software shall do, in individually verifiable statements, each traceable to a need. Written by the maintainer as implementer. Lives in `doc/<project>.texi` under a `Requirements` node. |

Requirements are authored in Texinfo (§8), not in a parallel Markdown or
office file: they then build to `.info`, `.html`, and `.pdf` with the
rest of the manual, ship in the packages (§8.6), and cannot drift from
the documentation the user reads. Category C projects MAY keep the
requirement list in `AGENTS.md` instead, where the agent that implements
against it will actually load it.

**Requirements are not the plan.** `TODO`, `PLAN`, and the milestone
rows of §17 sequence the work; the requirement set states the
obligation. A requirement is not deleted because it slipped a milestone.

## §20.2 — Verbal Forms

Normative weight is carried by the verb, and one verb has exactly one
meaning throughout this standard, every project specification, and every
requirement:

| Form | Meaning |
|----|----|
| `shall` | A binding requirement. Verifiable, and its violation is a defect. |
| `shall not` | A binding prohibition. |
| `should` | A recommendation. Departure is permitted and is recorded in the tailoring register (§19.5). |
| `may` | Permission. Neither obligation nor recommendation. |
| `will` | A statement of fact or of intent about something outside the specification’s control (the platform, the toolchain, a future release). Never a requirement. |

**`must` is retired from normative text.** It reads as obligation but
carries no agreed weight, and this standard has used `must`, `MUST`, and
`shall` interchangeably. New and revised normative text uses the forms
above. Existing occurrences are migrated as their sections are next
revised; until then `must` and `MUST` in this standard are read as
`shall`. Capitalization is not significant: `shall` and `SHALL` are the
same obligation, and emphasis is carried by `@strong{}` where needed.

## §20.3 — Identifiers and Attributes

**Identifier.** `<PREFIX>-<TYPE>-<NNN>`, where `<PREFIX>` is the
project’s short code as registered in `PROJECTS.md`, `<TYPE>` is `NEED`
or `SRS`, and `<NNN>` is a zero-padded serial: `ZMK-SRS-014`.
Identifiers are **permanent and never reused**. A withdrawn requirement
keeps its identifier and is marked withdrawn; reissuing `ZMK-SRS-014`
for a different obligation silently invalidates every trace, commit
message, and test that cited it.

**Attributes.** Every requirement carries these, and a requirement
missing any of them does not pass G1:

| Attribute | Content |
|----|----|
| Rationale | Why this is required. One sentence. A requirement whose rationale cannot be written is a design decision in disguise and belongs in the design record. |
| Source | The need it satisfies, an upstream standard, a platform constraint, or a clause of this standard. |
| Priority | `mandatory` / `expected` / `optional`. Drives what MVP means in §17. Only `mandatory` and `expected` count toward the §17 figures; `optional` never does. |
| Verification method | One of the four methods in §21.1, chosen when the requirement is written, not after the code exists and the cheapest evidence is obvious. |
| Status | `draft` / `baselined` / `implemented` / `verified` / `withdrawn`. The denominator of the §17 progress figures. |

## §20.4 — The Characteristics Gate

Run at G1, against each requirement and then against the set. The nine
individual and five set characteristics are those of ISO/IEC/IEEE
29148:2018; the definitions below are this standard’s own wording.

| Each requirement is | Meaning |
|----|----|
| **Necessary** | Removing it leaves a real gap. If nothing breaks when it is deleted, it was documentation of an implementation choice. |
| **Appropriate** | Pitched at this project’s level — it constrains what the software does, not how a function is written. |
| **Unambiguous** | Admits one reading. If two readings survive, two people implement two things. |
| **Complete** | Stands alone, without a to-be-decided, a trailing `etc.`, or an appeal to context that lives only in the maintainer’s head. |
| **Singular** | States one obligation. Two obligations joined by `and` are two requirements: they can be separately met and separately failed. |
| **Feasible** | Achievable within the known constraints — platform, toolchain, budgets (§22), and the maintainer’s actual time. |
| **Verifiable** | A declared method (§21.1) can produce a pass or a fail. If no method can, the requirement is unmeasurable prose. |
| **Correct** | An accurate statement of the need it traces to. |
| **Conforming** | Uses the §20.2 verbal forms and the §20.6 pattern. |

| The set is | Meaning |
|----|----|
| **Complete** | Covers every stated need, including error, degraded, and shutdown behavior, which is where hobby specifications habitually stop. |
| **Consistent** | No requirement contradicts another, and one term means one thing throughout. |
| **Feasible** | Satisfiable together, not merely one at a time — the §3 priority order is the tie-break when two requirements pull apart. |
| **Comprehensible** | Readable in order by someone who was not in the room, which for this organization means the maintainer in a year and every coding agent that loads it. |
| **Able to be validated** | Every need has at least one requirement tracing to it, so the set can be shown to serve its purpose. |

## §20.5 — Wording Rules

- **No unmeasurable adjectives.** `fast`, `robust`, `efficient`,
  `user-friendly`, `secure`, `modern`, `seamless`. Replace each with a
  figure and a method: not “startup shall be fast” but “cold start shall
  complete within 50 ms on the reference machine, measured per §22.4”.

- **No open-ended clauses.** `etc.`, `and so on`, `as appropriate`,
  `including but not limited to`. Each hides an unbounded obligation
  nobody can verify.

- **No escape hatches.** `where possible`, `if practical`,
  `as far as reasonable`. Either the obligation binds — use `shall` — or
  it is a recommendation — use `should`.

- **No comparatives without a baseline.** `faster`, `smaller`, `better`
  require a named reference point and a measurement.

- **No implementation in a requirement.** Name the observable behavior,
  not the crate, the data structure, or the algorithm. Those belong to
  the design record and change without the obligation changing.

- **Active voice, named subject.** “The system shall reject” — not “the
  input shall be rejected”, which leaves nobody responsible.

- **Positive statement where possible.** A prohibition is verifiable
  only if the prohibited condition is observable; prefer stating the
  required behavior.

- **No rationale inside the requirement.** The rationale is an attribute
  (§20.3). Prose reasoning inside a requirement sentence becomes
  accidentally binding.

## §20.6 — The House Sentence Pattern

One pattern, so that requirements can be read and diffed quickly:

    [<condition>,] the <subject> shall <action> <object> [<constraint>].

| Shape | Example |
|----|----|
| **Plain** | `The resolver shall report the resolved theme and the deciding source under --verbose.` |
| **Conditional** | `When NO_COLOR is set in the environment, the resolver shall select the steelbore-mono variant.` |
| **Constrained** | `The tracer shall convert a 4000 x 4000 pixel raster within 2 s on the reference machine.` |
| **Prohibition** | `The application shall not write to a path outside the directories named in §9.` |

————————————————————————

# §21 — Verification, Validation & Traceability

§3.1 requires stability to be “verified by testing”. That is one method
of four, and it says nothing about what evidence is enough, or about the
link between a requirement and the test that discharges it. This chapter
separates verification (was it built right) from validation (was the
right thing built), names the admissible methods, and makes the link
between requirement and evidence machine-checkable.

## §21.1 — The Four Admissible Methods

Every requirement declares exactly one primary method at G1 (§20.3).
Naming the method up front prevents the familiar retrofit in which
whatever evidence happened to be cheap is declared sufficient.

| Method | What it is, and when it is the right choice |
|----|----|
| **Test** | Executing the software against defined inputs and comparing to expected results. The default for behavioral requirements. |
| **Analysis** | Reasoning over the artifact rather than running it: static analysis, model checking, proof, worst-case bounds, exhaustive enumeration of a small state space. The right method for concurrency invariants and resource bounds, which tests sample but do not establish. |
| **Inspection** | Direct examination of the artifact for a property visible without execution: an SPDX header (§4.3), a compiler flag (§3.2.1), a file’s line endings (§6.5), the presence of a required file. |
| **Review of design** | Structured reading of the design against the requirement, for properties that exist only at design level — privilege separation, failure containment, the absence of a global lock on a hot path. |

A requirement may cite a secondary method as supporting evidence. It may
not cite “manual check” as a method: manual checking is inspection, and
it is recorded as such, with what was inspected and when.

## §21.2 — Evidence by Category

Coverage figures are a floor for the paths that matter, not a target to
farm. Percentages are line coverage of the crate’s own code, excluding
generated and vendored sources.

| Category | Minimum evidence at G3 |
|----|----|
| **A — Critical** | Everything required of B, plus formal verification (Kani, Creusot, or SPARK for an Ada component) or exhaustive fuzzing of every parser and trust boundary; property-based tests over stated invariants; a documented worst-case bound for every unbounded loop and every allocation on a critical path; zero `unsafe` without a written safety argument at each site. |
| **B — Significant** | Unit and integration tests with at least 80% line coverage; fuzzing of every input parser; a mutation-testing run (`cargo-mutants`) whose surviving mutants are triaged and either killed or justified; every anomaly closed by a regression test (§25.2). |
| **C — Standard** | Unit tests over the public surface, integration coverage of the primary CLI paths, and a CI run that gates merge. |
| **D — Incidental** | A smoke test proving the artifact loads, parses, or renders. |

**Evidence is only as strong as the build that produced it.** A test or
fuzz run counts toward this table only if it ran with the runtime checks
§3.2.2 requires; a suite that passes in a build with overflow checks off
has not tested the arithmetic it covers.

**Coverage is not evidence of verification.** It shows which lines ran,
not which requirements were discharged; the traceability matrix is what
shows that. Mutation score is the honest companion figure for Category A
and B, since it measures whether the tests would notice a defect at all.

## §21.3 — Traceability

Traceability shall be **bidirectional** and **mechanically generated**:
forward from each requirement to the design element, the code, and the
evidence that discharges it; backward from each test to the requirement
it exists for. A matrix maintained by hand is a matrix that is accurate
on the day it is written.

**Markers.** Requirements are cited in source by identifier, in a form
the language’s own tooling preserves:

    /// Resolve the active theme from the §11.6 precedence chain.
    ///
    /// Verifies: SBT-SRS-031, SBT-SRS-032
    pub fn resolve_theme(env: &Env) -> Theme { /* ... */ }

    #[test]
    fn mono_variant_wins_when_no_color_set() {
        // Verifies: SBT-SRS-032
    }

**Generation and gate.** A project script — Nushell is the house shell
(§7) and its structured output suits this directly — collects the
markers, joins them against the requirement set, and emits the matrix as
a build artifact:

    # tools/trace.nu — emit the traceability matrix, fail on orphans
    def main [] {
      let reqs = (open doc/requirements.toml | get requirement)
      let marks = (
        rg --json '(?:Verifies|Implements): ([A-Z]+-SRS-[0-9]+)' src tests
        | lines | each { |l| $l | from json } | where type == "match"
      )
      let covered = ($marks | get data.submatches.0.match.text | uniq)
      let orphan_reqs = ($reqs | where id not-in $covered | get id)
      let unknown_ids = ($covered | where $it not-in ($reqs | get id))

      if ($orphan_reqs | is-not-empty) or ($unknown_ids | is-not-empty) {
        print $"unverified: ($orphan_reqs)  unknown: ($unknown_ids)"
        exit 1
      }
    }

| Rule | Detail |
|----|----|
| Generated, never hand-maintained | The matrix is produced by tooling from the source and the requirement set, on every CI run. |
| Orphans block release | A baselined requirement with no evidence marker, or a marker citing an identifier absent from the requirement set, fails CI. These are the two failure modes traceability exists to catch: work that was specified and never done, and evidence citing a requirement that was withdrawn or mistyped. |
| Shipped as an artifact | The matrix accompanies the release (§25.3), so the state of verification at that version is recoverable later without rebuilding. |
| Feeds §17 | The verified fraction of the baselined requirement set is the denominator-backed figure behind the §17.1 progress bars. |

## §21.4 — Independence Without a Second Engineer

Space software practice requires verification to be performed
independently of the people who wrote the code, in proportion to
criticality. A single maintainer cannot staff that, and pretending
otherwise would make the clause decorative. Independence is therefore
obtained from a **different mechanism**, not a different person, for
Category A and B:

- **A different tool decides.** Formal verification, a model checker, or
  a sanitizer run reaches its verdict without sharing the author’s
  assumptions.

- **A different implementation decides.** Differential testing against a
  reference implementation, an oracle, or the tool being replaced —
  particularly available to Ironway, Caliper, and any rewrite, where the
  original is the oracle.

- **Generated inputs decide.** Property-based tests and fuzzing explore
  the input space the author did not think of, which is the specific
  failure independent review is meant to catch.

- **A different reader decides.** A review pass by a coding agent that
  has not seen the implementation session, prompted from the requirement
  text alone, is a legitimate inspection — recorded, like any
  inspection, with what was reviewed and when.

Mutation testing is the meta-check on all of the above: it measures
whether the verification would have noticed.

## §21.5 — Validation Against Needs

Verification asks whether the software meets its requirements.
Validation asks whether the requirements were the right ones, and is
answered against the needs (§20.1), by using the software as the user
for whom it was written — which, under §5.1, is usually the maintainer.

| Rule | Detail |
|----|----|
| Against needs, not requirements | Each stated need is exercised end to end. A need with no requirement tracing to it is a §20.4 set-completeness failure found late. |
| In the real environment | Performed at G3 against the release candidate on the target platform, installed from the packaging of §5.5 — not from the development tree with the developer’s configuration. |
| Recorded | A short validation note in the release manifest (§25.3): what was exercised, on what, and what was found. |
| Failure is a requirements defect | Software that passes verification and fails validation has correct code and wrong requirements. The fix begins in the requirement set, not the source. |

————————————————————————

# §22 — Resource Budgets & Margins

§3.2 requires benchmarking before and after optimization work. A
before/after delta detects a regression against the previous build; it
cannot detect a build that has been slowly getting worse for a year, and
it never answers whether the current figure is acceptable. A budget
supplies the absolute line, and a margin says how much room is left
before it is crossed.

## §22.1 — What Is Budgeted

At G2, a Category A or B project declares a ceiling for each resource
that applies to it. Category C should declare at least the first two.

| Resource | Definition |
|----|----|
| Binary size | Size of the stripped release artifact as shipped by §5.5 packaging. |
| Cold-start latency | Time from process start to first useful output or interactive prompt, measured on a warm page cache. |
| Peak resident memory | Maximum RSS over the declared reference workload. |
| Throughput or frame time | The project’s primary work rate: pixels per second, packets per second, frames per second, requests per second. |
| Startup allocations | Allocation count before first output, for Category A — an allocation on a path that must not fail is a failure mode. |
| Hard platform limits | Where the target imposes one — a boot sector, a flash partition, a stack size — the limit is the ceiling and is not negotiable. Zamak is the standing example. |

## §22.2 — Declaration and Re-Baselining

- Budgets are declared in the requirement set (§20.1) as ordinary
  requirements with figures, so they are verified and traced like any
  other.

- A budget is declared **before** the code that consumes it, at G2. A
  ceiling set after measurement is a description, not a budget.

- A ceiling MAY be re-baselined. Re-baselining requires a dated entry
  recording the old ceiling, the new one, and what changed to justify it
  — a new feature, a platform change, a deliberate trade. Re-baselining
  to accommodate an unexplained regression is prohibited: find the
  regression first.

- Every budget names the reference machine and the reference workload
  (§22.4). A figure without both is not reproducible and cannot be
  compared across releases.

## §22.3 — Margin Thresholds

Margin is the headroom remaining: `(ceiling - measured) / ceiling`.

| Band | Consequence |
|----|----|
| **Green — above 25%** | Normal. Reported, no action. |
| **Amber — 10% to 25%** | Recorded in the release manifest with a one-line note: the next feature will cross the ceiling, and that is now visible rather than discovered at the crossing. |
| **Red — below 10%** | Blocks the release gate for Category A and B. Clear it by reducing consumption or by re-baselining the ceiling under §22.2, never by suppressing the measurement. |
| **Exceeded — negative** | A defect, filed as an anomaly (§25.2) at the severity the resource warrants. For a hard platform limit it is always S1. |

**Margins are reported, not just measured.** Where a project reports
progress under §17, the margin band accompanies it, so that erosion is
visible in the same block as completion:

    BUDGET: binary 3.4 MiB / 4.0 MiB (15% margin, amber)

## §22.4 — The Reference Machine and Workload

| Element | Requirement |
|----|----|
| Reference machine | Named in the requirement set: CPU model, core count, memory, storage class, and OS. Where CI is the reference, the runner class is named and pinned. |
| Reference workload | A fixed, committed input — a specific raster for Caliper, a specific save for Ironway, a specific configuration for Pearlite — versioned with the project so a figure from one release is comparable with the next. |
| Automated | Measurement runs in CI on every release build. A budget checked by hand is a budget checked once. |
| Tools | `criterion` for throughput, `hyperfine` for wall-clock start, `cargo bloat` and the stripped artifact size for binary budgets, `/usr/bin/time -v` or an in-process allocator hook for peak RSS. |
| Noise discipline | Report the median and the spread, not a single run, and treat a change inside the spread as no change. |

————————————————————————

# §23 — Interface Control

Everything this standard says about compatibility today is implicit:
§5.3 asks general-use projects for semantic versioning, and semantic
versioning is a promise about an interface nobody has written down. An
interface that was never enumerated cannot be versioned, deprecated, or
kept — it is discovered by the consumer at the moment it breaks. This
chapter enumerates it.

## §23.1 — The Interface Inventory

Every project maintains an inventory of the interfaces it exposes. The
inventory is short and it is exhaustive; an interface omitted from it is
an interface that will be broken by accident.

| Interface class | What is controlled |
|----|----|
| Library API | Public items of a crate or shared library: types, functions, traits, public fields, and the error types they return. |
| Command-line surface | Subcommand and option names, argument order, exit codes, and the shape of `--json` or `--format` output. Governed in detail by the Dual-Mode Self-Documenting CLI Standard; enumerated here because it is an interface. |
| Machine-readable output | Any output another program parses. It carries a schema and a schema version, and the schema is committed. |
| On-disk and configuration formats | File formats the project reads or writes, including `/etc/steelbore/theme.toml` (§11.6.4), state files, caches with a stable location, and save formats. |
| Wire and IPC protocols | Sockets, pipes, message formats, and their framing. |
| Environment variables | Names the project reads or sets — `SPACECRAFT_THEME`, `NO_COLOR`, `SPACECRAFT_A11Y`. Reading a variable is a contract with whoever sets it. |
| Filesystem layout | Paths the project creates, requires, or documents, and the XDG bases it resolves them against (§9). |

## §23.2 — The Interface Control Document

Category A and B projects ship an ICD; Category C should. It lives as a
`@node Interfaces` chapter of `doc/<project>.texi` (§8) rather than as a
separate file, so it builds and ships with the manual.

| The ICD records | Detail |
|----|----|
| Identity and version | Each interface has a name and its own version, which need not track the project version. An interface version changes only when the interface does. |
| Contract | Names, types, ranges, units (§14 metric), encodings (§6.5 UTF-8), and required ordering. |
| Error behavior | What the interface does with invalid input, and what the consumer may rely on: exit codes, error types, partial-write guarantees. |
| Stability class | `stable` / `unstable` / `internal`. Unstable and internal interfaces are documented as such at the point of use; an interface with no declared class is stable by default, which is the safe assumption for the consumer and the expensive one for the maintainer. |
| Machine-readable schema | Where the interface is data — JSON output, a TOML configuration, a wire message — a schema is committed alongside the prose and is what the tests validate against. |
| Consumers | Known first-party consumers, so the blast radius of a change is visible before the change. |

## §23.3 — Changing an Interface

| Rule | Detail |
|----|----|
| Additive changes are minor | A new subcommand, a new optional field, a new variant behind an exhaustive-match guard. |
| Breaking changes are major | Removing or renaming an element, tightening accepted input, changing a default, changing an exit code, or changing the meaning of an existing field. Changing a default is the one most often mistaken for a minor change. |
| Deprecate before removing | A stable element is marked deprecated for at least one minor release before removal, warns once per invocation at run time, and names its replacement (§26.3). |
| Frozen at G3 | The ICD is baselined at the release gate (§25.1). An interface change after the freeze re-enters at G2. |
| Recorded in `CHANGELOG.md` | Every interface change appears in the changelog under the version that made it, in the consumer’s terms rather than the implementation’s. |

————————————————————————

# §24 — Reuse & Third-Party Qualification

§4.2 and §4.3 settle the *legal* question about code this organization
did not write: preserve the notices, ship the license, tag the file.
They say nothing about the *engineering* question, which is whether the
dependency is fit to be trusted with the stability, performance, and
security priorities of §3. A crate that is perfectly licensed and
unmaintained is compliant today and a Priority 1 defect next year.

## §24.1 — The Qualification Record

Recorded in `DEPENDENCIES.md` at the repository root, or as a
`@node Dependencies` chapter of the manual. Category A records every
direct dependency; Category B records those in the trust path — anything
parsing untrusted input, handling credentials, touching the filesystem
with privilege, or on a critical path; Category C and D rely on the
tooling of §24.2 alone.

| Field | Content |
|----|----|
| Purpose | What it does for this project, in one line, and what would have to be written by hand without it. |
| Provenance | Upstream repository, maintainer or organization, and the license as recorded under §4.2. |
| Maintenance | Last release date, release cadence, open-issue posture, and whether the project is archived or has a stated successor. |
| Security history | Past advisories (RUSTSEC or equivalent), and how upstream handled them. |
| Unsafe posture | Volume and location of `unsafe` (`cargo geiger`), and whether the dependency’s soundness is load-bearing for ours. |
| Transitive weight | Count of transitive dependencies pulled in, and any duplicate versions introduced (`cargo tree --duplicates`). |
| Alternatives considered | What else was available, and why this one. |
| Exit plan | What happens if it is abandoned: vendor it under §4.2, replace it, or absorb the functionality. Written before adoption, when the answer is cheap. |

## §24.2 — Adopting a Dependency

| Rule | Detail |
|----|----|
| Audit before adoption | `cargo audit` and `cargo deny` (license, advisory, source, and duplicate policy) run before the dependency enters the lockfile, and in CI thereafter — extending the §3.3 rule from a one-time check to a standing gate. |
| Pinned and locked | The lockfile is committed, and the toolchain is pinned (`rust-toolchain.toml`, `flake.lock`) so that a build is reproducible from the baseline (§25.1). |
| Vendoring is a first-class option | Where upstream is unmaintained or the patch is small, carrying it in-tree under §4.2 is preferred to depending on a repository nobody is watching, and to the §6.4 outbound submission that upstreaming would require. |
| Unqualified software in Category A | Software that cannot be qualified — unavailable source, no license, unauditable, or unbuildable from source — shall not appear in a Category A path, and shall not enter a Category B path without a tailoring-register entry (§19.5). |
| Re-qualified at G3 | The record is re-read at each release gate. A dependency that has gone quiet since the last release is a finding, not a footnote. |

## §24.3 — Software Bill of Materials

Every release of a Category A, B, or C project ships an SBOM.

- Format: CycloneDX or SPDX, generated by tooling (`cargo cyclonedx`,
  `cargo sbom`) — never assembled by hand.

- Generated from the same locked inputs as the release artifacts, in the
  same CI run, so the two cannot disagree.

- Shipped as a release asset with a SHA-256 checksum, listed in the
  release manifest (§25.3), and covered by the §5.5 packaging where the
  format permits.

- An advisory published under §26.2 cites the affected releases by SBOM,
  so consumers can answer whether they are affected without reading a
  diff.

————————————————————————

# §25 — Baselines, Anomalies & Release Acceptance

A release is currently defined in this standard by what accompanies it —
three package definitions (§5.5), signed commits (§6.3), a manual (§8).
This chapter defines what a release *is*: a frozen configuration, a
known defect state, and an assembled manifest that a future maintainer
can reconstruct.

## §25.1 — Baselines

A baseline is a named, frozen set of artifacts taken at a gate (§19.4).
It is what “the same build” means six months later.

| A baseline freezes | Detail |
|----|----|
| Source | The commit identifier, signed per §6.3 and tagged at the release baseline. |
| Dependencies | The committed lockfile and the SBOM generated from it (§24.3). |
| Toolchain and environment | Toolchain pins (`rust-toolchain.toml`), the flake or channel revision (`flake.lock`), and the build flags applied and disabled per §3.2.1. |
| Requirements | The requirement set at its baselined status (§20.3), and the traceability matrix generated against it (§21.3). |
| Budgets | Declared ceilings and measured margins (§22). |
| Interfaces | The ICD and its committed schemas (§23.2). |

Three baselines exist per release, one per gate: requirements (G1),
design and budgets (G2), release (G3). Nothing is re-cut silently:
changing a baselined artifact means re-entering at that gate.

## §25.2 — Anomalies

An anomaly is any observed departure from a requirement, a budget, an
interface contract, or documented behavior — including one found by the
maintainer before anyone else sees it. Anomalies are recorded in the
project’s issue tracker under the authorized namespaces of §6.4, never
in a private note.

| Severity | Definition and release consequence |
|----|----|
| **S1 — Critical** | Data loss or corruption, a security or privacy breach, an unbootable or unusable system, or a wrong answer that cannot be detected downstream. **Blocks release in every category.** |
| **S2 — Major** | A requirement is not met, an interface contract is violated, or a budget ceiling is exceeded, with a workaround available. Blocks release for Category A and B unless carried with a dated justification in the manifest. |
| **S3 — Minor** | Incorrect behavior with a straightforward workaround, or a cosmetic defect in a documented surface. Carried in known issues. |
| **S4 — Cosmetic** | No functional effect. Carried indefinitely without ceremony. |

| Rule | Detail |
|----|----|
| Severity is assigned by consequence | Not by how hard the fix is, and not by how embarrassing the defect is. |
| Closed by a regression test | An S1 or S2 is closed only when a test that fails on the defective build and passes on the fix is committed, citing the anomaly identifier. Closing by inspection permits the same defect to return unnoticed. |
| Traced to a requirement | Where an anomaly reveals that no requirement covered the behavior, the requirement set is amended (§20) — the anomaly found a specification gap, not only a bug. |
| Known issues ship | Open S2–S4 anomalies are listed in the release manifest and in the release notes. A defect the maintainer knows about and the user discovers is a trust failure, not a support event. |

## §25.3 — Release Acceptance and the Manifest

A release is accepted when the G3 evidence exists and the manifest is
assembled. The manifest is committed at the release tag and published
with the release.

| Manifest section | Contents |
|----|----|
| Identity | Project, version, ISO 8601 UTC release timestamp (§14), signed tag and commit (§6.3), and the assurance category (§19.2). |
| Artifacts | Every shipped file with its SHA-256, matching the checksums carried in the three package definitions (§5.5). |
| Provenance | The SBOM (§24.3), toolchain pins, and a reproducibility statement: how to rebuild, and whether the build is bit-reproducible. |
| Verification summary | Requirements baselined, verified, and withdrawn; the traceability matrix (§21.3); coverage and, for Category A and B, mutation score. |
| Validation note | What was exercised at G3, on what platform, and what was found (§21.5). |
| Budgets | Each ceiling, its measured value, and its margin band (§22.3). |
| Known issues | Open anomalies by severity, with identifiers (§25.2). |
| Conformance | The §19.6 claim and the tailoring register state at release. |

**Installation is verified, not assumed.** Before the tag is pushed, the
release is installed from each of the three package definitions of §5.5
into a clean environment, run once, and uninstalled. A package that
builds is not a package that installs.

————————————————————————

# §26 — Operations, Maintenance & Support

This standard governs software up to the moment it ships and then stops.
Every project it governs, however, has a life after the tag:
vulnerabilities are reported, interfaces are retired, and projects end.
§5.1 is honest that the posture is hobby pace with no service-level
commitment, and that honesty is precisely why the terms have to be
written down — a user cannot calibrate against an unstated expectation.

## §26.1 — `SECURITY.md`

§3.3 requires security by design and §5.2 lists the files every project
ships, but no file tells a finder how to report what they found. Every
project ships `SECURITY.md` at its root, added to the §5.2 required set.

| `SECURITY.md` states | Detail |
|----|----|
| Reporting channel | The private channel: the platform’s private vulnerability reporting where available, otherwise `Mohamed.Hammad@SpacecraftSoftware.org` (§15), with a public key where one is offered. Never a public issue tracker. |
| Acknowledgment target | An honest figure, stated in days and consistent with hobby pace (§5.1). A modest target that is met beats an ambitious one that is not. |
| Scope | Which projects and which versions are in scope, and what is out of scope. |
| Supported versions | Which versions receive fixes (§26.4), so a reporter knows whether their version is covered before they invest the effort. |
| Coordinated disclosure | The embargo the maintainer will honor, and the point at which the finding is published regardless of fix status. |
| Credit | Whether the reporter is credited, and where (§15.3). |

Security anomalies are S1 by default under §25.2, and their severity is
lowered only with a written argument.

## §26.2 — Advisories

- A fixed vulnerability is published as an advisory on the hosting
  platform and, for a published crate, to the ecosystem’s advisory
  database.

- The advisory names affected versions, the fixed version, the impact,
  and the workaround — and cites the SBOM (§24.3) so consumers can
  determine exposure without reading the diff.

- The fix ships as a release under §25.3 like any other, with the
  anomaly closed by a regression test (§25.2).

- Where the vulnerability came from a dependency, the qualification
  record (§24.1) is updated with the incident and upstream’s handling of
  it. That record is what informs the next adoption decision.

## §26.3 — Deprecation

§5.3 requires general-use projects to have a deprecation policy without
saying what one contains. This is that policy, and it applies to every
project that declares a stable interface (§23.2), general-use or not.

| Rule | Detail |
|----|----|
| Announced in three places | `CHANGELOG.md`, the ICD entry’s stability class, and a run-time warning at the point of use — once per invocation, on stderr, never suppressing the operation. |
| Minimum notice period | One minor release for Category C and D; two minor releases or six months, whichever is longer, for Category A and B, whose consumers may be pinned. |
| Replacement named | A deprecation notice that does not say what to use instead is an abandonment notice. |
| Removal is major | Removal lands in a major version (§23.3) and is listed in the release notes under a breaking-changes heading. |
| Security exception | A deprecation forced by a vulnerability may skip the notice period. The release notes state that it did, and why. |

## §26.4 — Support Windows and End of Life

| Posture | Support commitment |
|----|----|
| Personal (§5.1 default) | Best effort on the latest release only. Stated plainly in `README.md`: no window, no backports, forking encouraged. |
| General-use (§5.3) | The current major version receives security fixes for a stated window — twelve months from the release of its successor is the default — stated in both `README.md` and `SECURITY.md`. |

**End of life is an event with a procedure**, not a repository that
stops receiving commits:

1.  A final release is cut under §25.3, even if it contains no changes,
    so the last state is baselined and reproducible.

2.  An EOL notice goes at the top of `README.md` with the ISO 8601 date
    (§14), the reason, the last supported version, and a successor or
    fork recommendation where one exists.

3.  `SECURITY.md` is updated to state that no further fixes will be
    issued.

4.  The §5.5 packaging definitions and the manual stay in the
    repository: a downstream packager rebuilding an archived release
    needs them more than a live project does.

5.  `PROJECTS.md` and the §15.1 subdomain table are updated in the same
    change, and the repository is archived on the hosting platform.

6.  Where the project held a reserved codename (§2.1), the registry
    entry records the retirement. Codenames are not recycled.

————————————————————————

# §16 — Compliance Checklist (Audit Gate)

Before finalizing **any** Spacecraft Software artifact, mentally verify:

- [ ] **§1.1** Everything an AI or LLM agent wrote — replies, code,
  comments, documentation, commit messages — is in American English,
  unless the maintainer explicitly instructed otherwise

- [ ] **§2** Aerospace/Sci-Fi/AI naming convention applied to all
  **new** identifiers; legacy (pre-v1.2) names preserved unless
  explicitly renamed

- [ ] **§3.1** Stability: memory safety (Rust, or ASLR+CFI documented);
  robust error handling, fault tolerance, and test-verified

- [ ] **§3.1.1** Where the JavaScript runtime is required, source is
  **TypeScript** under `"strict": true` (plus
  `noUncheckedIndexedAccess`, `noImplicitOverride`,
  `exactOptionalPropertyTypes`); no `any` / `!` / `@ts-ignore` in
  production paths; boundary data validated at run time; `tsc --noEmit`
  gates CI; any plain-JavaScript source outside the listed exemptions is
  documented — N/A for projects with no JavaScript runtime

- [ ] **§3.2** Performance: concurrency considered throughout
  architecture design; adopted where it advances performance, abandoned
  where it degrades performance or compromises Stability; serial
  trade-off documented; compiler optimization flags applied/disabled
  with explicit notation; benchmarking before/after

- [ ] **§3.2.2** No host-wide `RUSTFLAGS` / user `~/.cargo/config.toml`
  carries `-C opt-level` or turns off debug assertions or overflow
  checks; test, fuzz, and conformance builds keep both checks on;
  overflow-check canary test present (Category C and above);
  release-profile test run with
  `CARGO_PROFILE_RELEASE_OVERFLOW_CHECKS=true` in CI for Category A/B
  and untrusted-input crates; untrusted arithmetic uses `checked_*` /
  `saturating_*` / `wrapping_*` — N/A for projects with no Rust

- [ ] **§3.3** Hardened security; PQC readiness addressed

- [ ] **§4.1** License is `GPL-3.0-or-later` or `AGPL-3.0-or-later`
  (AGPL for network-facing; per §4.1)

- [ ] **§4.2** Upstream copyright notices, license texts, and
  `NOTICE`/`AUTHORS` preserved verbatim; upstream licenses shipped in
  `LICENSES/`

- [ ] **§4.3** REUSE-compliant: two-tag SPDX header
  (`SPDX-FileCopyrightText` + `SPDX-License-Identifier`) on every file
  (or `.license` sidecar / `REUSE.toml` entry); `LICENSES/` directory
  present; root `LICENSE` carries the canonical license text and
  `LICENSES/<SPDX-id>.txt` symlinks to it (never two independent
  copies); license files named per §4.3 (`LICENSE` with no extension,
  `LICENSE.<TAG>` per license when more than one applies, `COPYING` only
  ever a symlink); `reuse lint` passes

- [ ] **§5** Project Posture: README/NOTICE/CONTRIBUTING present;
  default personal-hobby stance applied; general-use carve-outs declared
  in project README

- [ ] **§5.5** Package distribution: `packaging/guix.scm`,
  `packaging/default.nix`, and `packaging/PKGBUILD` present, buildable,
  and carrying correct version + SHA-256 checksum (in each package
  manager’s native format) before any release tag is pushed

- [ ] **§5.6** Skill packaging: every `SKILL.md` `description` measures
  ≤ 1000 rendered characters (folded scalars counted as the loader sees
  them, not as raw lines); the cap is enforced by CI *and* by the
  command that produces the bundle, not only by a local git hook; every
  skill directory carries a `LICENSE` (§4.3 naming, byte-identical to
  the repo root, a regular file) and every bundle ships it — N/A for
  projects that ship no skills

- [ ] **§5.7** Agent context files: `AGENTS.md` present at the
  repository root, version-controlled and not gitignored; no
  `CLAUDE.md`, `AGENT.md`, `GEMINI.md`, `.cursorrules` or other
  harness-specific context file anywhere in the tree unless an exception
  is recorded under `## Context-file exception`; harness-only content
  sits in a named harness section of `AGENTS.md`; no credentials,
  private hostnames, or personal filesystem paths; managed blocks
  rendered into `AGENTS.md` only

- [ ] **§6.1** POSIX-compliant CLI/system tools

- [ ] **§6.5** Text files are LF-terminated, UTF-8 without BOM, and end
  with a newline; `.gitattributes` (`* text=auto eol=lf`) and
  `.editorconfig` (`charset`, `end_of_line`, `insert_final_newline`)
  present at the repository root; CI fails on a CR byte in a tracked
  text file; CRLF exceptions (vendored upstream, `cmd.exe` scripts)
  pinned explicitly in `.gitattributes`

- [ ] **§6.6** A private repository runs nothing on GitHub-hosted
  runners; one command, named in `AGENTS.md`, runs every check locally,
  and the pull request records that it passed

- [ ] **§7** Shell scripts are POSIX-compatible; Nushell/Ion native
  variants provided where shell-native idioms are required; no Bashisms
  in shared scripts; two or more commands handed to a user end with one
  combined line that stops at the first failure (`&&` in POSIX shells,
  `;` in Nushell) (§7.2)

- [ ] **§8** Texinfo manual present for user-facing programs
  (`doc/<project>.texi`); builds to `.info`, `.html`, and `.pdf`;
  `install-info` hook present in all three package manifests (§5.5) —
  N/A for scripts and internal tooling

- [ ] **§9** PFA: no tracking, minimal permissions, local storage; §9.1
  no third-party subresources — fonts declared `local()`-first and
  bundled only if fidelity requires it, other assets shipped beside the
  artifact, nothing fetched from a host the project does not control,
  with any unavoidable exception declared in `README.md` default

- [ ] **§10** CUA + Vim-like key bindings planned/implemented; bindings
  user-remappable; assistive-technology modifier chords
  (NVDA/Orca/VoiceOver) not captured — N/A for projects registered as
  games (§18.5)

- [ ] **§11** A registered palette is used — Steelbore Modern by
  default, or exactly one declared alternate (§11.4), never a mix; that
  palette’s canvas is used unaltered; surface tokens are fills only,
  never text (§11.0.1); token-on-token pairings outside the palette’s
  verified matrix measured before use; new apps expose colors via a
  named `Steelbore` theme binding the §11.1 role tokens — no bare hex
  literals in UI logic — and ship the palette’s `-high-contrast` sibling

- [ ] **§11.6** Theme resolution implemented in two stages — base
  palette (in-app selection, then the §11.6.4 per-user declaration, then
  `SPACECRAFT_THEME`, then the §11.6.4 system declaration, then the
  platform color scheme, then the project’s §11.4 default), then variant
  overlay (a pinned variant, then `NO_COLOR` ⇒ `steelbore-mono`, then
  §18.1 accessible mode, then platform high contrast); the registered
  set covers §11.6.1’s twenty-three eleven-role themes; an unknown or
  unregistered slug falls through rather than failing; palette switches
  are atomic and whole-surface and carry the new canvas; resolved theme
  and deciding source reported under `--verbose`; no dependence on
  per-role environment variables — Steelbore OS additionally renders
  `/etc/steelbore/theme.toml`, exports `SPACECRAFT_THEME`, and keeps the
  platform color-scheme preference in agreement with the declared
  polarity (§11.6.5) — N/A for artifacts with no user-facing output

- [ ] **§12** FOSS-licensed fonts only (Share Tech Mono / Inconsolata)

- [ ] **§13** Exactly one component system declared in `README.md` and
  followed — Material Design for Flutter/web/mobile/cross-platform,
  GNOME HIG for GTK 4, KDE HIG for Qt 6; themed through the `steelbore`
  theme (§11.1); WCAG 2.2 AA verified, stating which pairing was
  measured

- [ ] **§14** ISO 8601 dates; 24h time; UTC Z is the default primary
  timestamp (companion local time with UTC offset permitted, never a
  replacement) — unless the project filed the §14.2.1 domain exception
  for inherently local-time-bound data; ISO 8601 durations; metric units

- [ ] **§15** Attribution present: maintainer name (`Mohamed Hammad`),
  contact (`Mohamed.Hammad@SpacecraftSoftware.org`), and project URL in
  `--version` / README / About

- [ ] **§15.3** Third-party work credited in `CREDITS.md` at
  project/skill root when triggers apply; deeper
  `references/ATTRIBUTION.md` present where reference content is adapted
  from external sources

- [ ] **§15.4/§15.5** Where a model produced a PRD, plan, task list, or
  the initial implementation: an append-only `.agent-log.jsonl` at the
  repository root, harness-written, with `.gitignore` covering it. *N/A*
  for a hand-written artifact

- [ ] **§17** Development progress tracked and reported continuously as
  the §17.1 labeled-row block — opened by a `Project:` title line naming
  the registered project, one 20-cell bar per track, milestone rows then
  MVP then TODO/PLAN/PRD, only the rows that apply, each row ending in a
  short description of its track (TODO as a done/total count); figures
  count required work only, never optional; every row set in `█`/`░`
  with tight brackets, columns aligned, no ASCII bars

- [ ] **§17.5** `PRD.md`, `PLAN.md`, and `TODO.md`, where kept, open
  with a project title, state the MVP scope, use one level-2 heading per
  milestone, and list items as task-list entries with permanent
  identifiers, marking `(optional)` and `(dropped)` items; a milestone
  with no required items says why in its heading

- [ ] **§17.4** Every turn that hands control back to the user ends with
  a two-line `TL;DR:` block in simplified English, placed last: a plain
  statement of completion when the work is finished and verified, or a
  question mark naming the actual decision when the user’s input is
  required; never substituted for the detail or the §17.1 block

- [ ] **§18** Accessible mode implemented and off by default; §18.1
  toggle honored with correct precedence; status never color-only; no
  animation or decorative art in accessible mode; TUI ships a linear
  mode and a non-interactive CLI path; GUI publishes accessible names
  and roles (AccessKit for Rust); verified with a real screen reader; a
  project that has cut a release or declared itself usable carries a
  dated remediation entry in `PROJECTS.md` until it conforms, and a
  pre-release project owes none (§18.4) — N/A for projects registered as
  games (§18.5), which are exempt in full

- [ ] **§6.3** All commits to Spacecraft Software Git remotes
  cryptographically signed with the
  `Mohamed.Hammad@SpacecraftSoftware.org` key and showing "Verified" on
  the hosting platform; rewrites preserve signatures; programmatic and
  assistant-driven commits signed too, only through the signing setup
  already configured on the host — no agent creates, reads, requests, or
  exposes a private key, passphrase, password, or token, and a signing
  failure is reported, never worked around

- [ ] **§6.4** No commit, pull request, patch, issue, or package
  publication sent to a namespace outside `Spacecraft-Software` /
  `UnbreakableMJ` without explicit per-contribution maintainer
  authorization; automation, CI, and assistant-driven work never
  initiate an outbound contribution; every push to GitHub goes over
  HTTPS, never SSH

- [ ] **§19** Assurance category (A/B/C/D) declared in `README.md`,
  `AGENTS.md`, and `PROJECTS.md`, with any raised subsystem named; every
  *Recommended* obligation of §19.3 that is not implemented carries a
  dated tailoring-register entry (§19.5) in `COMPLIANCE.md` for Category
  A and B, or in `README.md` for C and D; the three gates of §19.4
  passed with their evidence; the §19.6 conformance claim in `README.md`
  names the standard version, the category, and whether the claim is
  full or tailored

- [ ] **§20** Requirements written at the level §19.3 requires (Texinfo
  `Requirements` node for A and B, `AGENTS.md` list for C); each carries
  a permanent identifier, rationale, source, priority, verification
  method, and status; §20.2 verbal forms used, with `shall` carrying
  obligation; the §20.4 characteristics gate run over each requirement
  and over the set; no unmeasurable adjective, open-ended clause, or
  escape hatch in requirement text (§20.5) — N/A for Category D

- [ ] **§21** Every requirement declares one of the four §21.1 methods;
  verification evidence meets the §21.2 floor for the category; the
  traceability matrix is generated by tooling on every CI run, fails on
  an unverified requirement or an unknown identifier, and ships with the
  release; independence obtained from a §21.4 mechanism for Category A
  and B; validation performed at G3 against the needs, on the target
  platform, from installed packaging, and recorded (§21.5)

- [ ] **§22** Budget ceilings declared at G2 for every applicable
  resource, each naming its reference machine and workload; measurement
  automated in CI; margins reported with their band; no red band at the
  release gate for Category A or B, and no ceiling re-baselined without
  a dated justification — N/A for Category D

- [ ] **§23** Interface inventory complete across all seven classes; ICD
  present as an `Interfaces` node with identity, version, contract,
  error behavior, stability class, committed schema, and known
  consumers; breaking changes carried in a major version after a
  deprecation period (§26.3); the ICD baselined at G3 — N/A for a
  project exposing no interface

- [ ] **§24** Dependencies qualified at the depth §19.3 requires, with
  purpose, provenance, maintenance, security history, unsafe posture,
  transitive weight, alternatives, and exit plan recorded; `cargo audit`
  and `cargo deny` gate CI, not just adoption; lockfile and toolchain
  pinned; no unqualified software on a Category A path; an SBOM
  generated from the locked inputs in the release CI run and shipped
  with a checksum

- [ ] **§25** Baselines cut at all three gates covering source,
  dependencies, toolchain, requirements, budgets, and interfaces;
  anomalies classified S1–S4 by consequence, S1 and S2 closed only by a
  committed regression test citing the anomaly, and open anomalies
  listed in the release notes; release manifest assembled with identity,
  artifacts and checksums, provenance, verification and validation
  summaries, budgets, known issues, and the conformance claim;
  installation verified from each of the three §5.5 package definitions
  in a clean environment before the tag is pushed

- [ ] **§26** `SECURITY.md` present with reporting channel,
  acknowledgment target, scope, supported versions, disclosure terms,
  and credit policy; advisories published for fixed vulnerabilities and
  citing the SBOM; deprecations announced in `CHANGELOG.md`, the ICD,
  and at run time, with the notice period the category requires and a
  named replacement; support window stated for the project’s posture; an
  ended project taken through the §26.4 EOL procedure rather than left
  silent

If any item is not applicable to the current artifact type (e.g., color
palette for a pure Rust library), note it as N/A rather than silently
skipping it.

————————————————————————

# Skill Cross-References

| Task | Load this skill |
|----|----|
| Writing any Rust code | `microsoft-rust-guidelines` |
| Writing any TypeScript (§3.1.1) | `spacecraft-typescript-guidelines` |
| Writing or reviewing shell scripts | `spacecraft-cli-shell` + `spacecraft-cli-preference` |
| Generating DOCX / ODT / PDF on demand | `spacecraft-document-format` |
| Authoring or building a Texinfo manual | `spacecraft-texinfo-document` |
| Writing GTK 4 / GNOME desktop code (§13) | `spacecraft-gtk-guidelines` |
| Writing Qt 6 / KDE desktop code (§13) | `spacecraft-qt-guidelines` |
| Creating IDE / terminal themes | `spacecraft-theme-factory` |
| Resolving or declaring the system theme (§11.6) | `steelbore-color-palette` |
| Implementing or auditing accessibility (§18) | `spacecraft-accessibility-support` |
| Authoring `AGENTS.md` (§5.7) | `spacecraft-agentic-cli` |
| All other Spacecraft Software work | `spacecraft-steelbore-standard` |

# Concept Index
