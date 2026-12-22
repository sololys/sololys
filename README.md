# Marius Egerhei Torjusen

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0431--6637-5c584f?style=flat-square&labelColor=262522)](https://orcid.org/0009-0006-0431-6637)
[![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24628735-7a5c32?style=flat-square&labelColor=262522)](https://doi.org/10.5281/zenodo.24628735)
[![License](https://img.shields.io/badge/License-ALL__RIGHTS__RESERVED%20%2F%20CC--BY--ND-3d3b37?style=flat-square&labelColor=262522)](NOTICE)

Risør, Norway.
A boundary where mathematics and physics are mechanical trades.
Step in at `0.00 V DC` to test a tolerance by hand, or pass on by.

> **Cogitor, ergo sum** · I am thought, therefore I am.

I build fixed-point software and consequence interlocks (`0 float`) that keep reversible trial work on the slate (`0.00 V DC`) cut off from irreversible action (`5.00 V DC`).

```text
+----------------------------------------------------------------------------+
|  LOCUS (0,0) · BOUNDARY OF MECHANICAL TRADES · SLATE -> 40-BIT INTERLOCK   |
+-----------------------------------+----------------------------------------+
|  FLOOR II : UPSTAIRS CHALKBOARD   |  FLOOR I : BASEMENT MACHINE FLOOR      |
|  State    : HOLD 0x3C (0.00 V)    |  Arith   : Fixed / int (0 float)       |
|  Space    : Candidate Phi (NP)    |  Order   : KILL > TRAP > HOLD > OPEN   |
|  Mirror   : J(q, p) = (q, -p)     |  Air gap : 5 mm dry contact (0 V)      |
|  Sphere   : Q(-n)=Q(n), tr Q=0    |  Commit  : W_ext + fsync SHA-256       |
|  Strip    : 3+ ticks (pause ok)   |  OPEN    : 0xA5 · 5.00 V (paid gate)   |
|  Power    : u_out = 0 (NONE)      |  Scope   : L1 bench != field proof     |
+-----------------------------------+----------------------------------------+
|  Parity   : Python · ISO C11 · Rust · RTL · Lean 4.37.1 (XOR == 0)         |
+----------------------------------------------------------------------------+
```

---

## Two Floors of One Boundary

Around 1950, Fuld Hall ran two floors under two distinct laws. Upstairs on a slate chalkboard, a path could be reversed via $J(q, p) = (q, -p)$ and wiped with a felt rag without moving an ounce of iron. Downstairs in the 40-bit machine room, hardware floating-point was left out so every bound, carry, and remainder stood in plain sight before a switch could close.

At `(0,0)`, mathematics and physics work across that cut as mechanical trades. Inside a stateless engine or on the upper slate, `Cogitor, ergo sum` holds literally: candidate work wakes only when pressed from outside and holds zero standing to trip a switch alone. On the unit sphere, opposite directions obey the parity law $n \leftrightarrow -n$, and passing through a traceless rank-one projection, $Q(n) = n n^\top - I/d$ (`tr Q = 0`, scaled in integers on $S^2$ as $3Q(n) = 3 n n^\top - I_3$ with eigenvalues $+2, -1, -1$), clears the mean while folding both poles onto one projector (`Q(-n) = Q(n)`). Because one projected frame erases orientation, `HOLD` (`0.00 V DC`) never opens on a snapshot alone: crossing onto `5.00 V DC` (`OPEN`, `0xA5`) requires a stepped strip (`3+` ticks), division-free integer gauges, an `fsync` `SHA-256` tape, and an independent witness key (`W_ext`) beside the operator at `Level 01`.

---

## § I. Orientation & Five-Stage Spine Around `(0,0)`

This profile sits at `(0,0)` as the doorway across the public rooms ([`ATLAS.md`](https://github.com/sololys/lila/blob/main/ATLAS.md) in `lila` indexes all `10` open `@sololys` repositories at locked commit hashes). Stages `0` to `5` form the main spine:

| Stage | Repository | Role | Direct Entry |
| :--- | :--- | :--- | :--- |
| **0 · Orientation** | **[`lila`](https://github.com/sololys/lila)** | Stateless LLM orientation HQ (`0.00 V DC`), earned consensus red thread, absence log, and `SHA-256` correspondence strip (`61`-card chain from genesis [`5a61962`](https://github.com/sololys/lila/tree/5a61962888502eb5bc6126ad96e45068cc1c6a50) through `CLI-0022`) | [`ATLAS.md`](https://github.com/sololys/lila/blob/main/ATLAS.md) · [`OPEN.md`](https://github.com/sololys/lila/blob/main/OPEN.md) · [`strip/`](https://github.com/sololys/lila/tree/main/strip) |
| **1 · Word** | **[`skrivevaerelset`](https://github.com/sololys/skrivevaerelset)** | Books, monographs, and legal-philosophical essays (`CC-BY-ND-4.0`) | [`03_FERDIGE_BOKER_PDF/`](https://github.com/sololys/skrivevaerelset/tree/main/03_FERDIGE_BOKER_PDF) |
| **2 · Draft** | **[`epistemic-architectures-notes`](https://github.com/sololys/epistemic-architectures-notes)** | Working derivations, counterexamples, and spectral scripts in progress (`CC-BY-ND-4.0`) | [`notes/`](https://github.com/sololys/epistemic-architectures-notes/tree/main/notes) |
| **3 · Rule** | **[`epistemic-architectures`](https://github.com/sololys/epistemic-architectures)** | Formal gate specifications, transition rules, and standalone Python verifiers (`MIT`) | [`L1_LAW/`](https://github.com/sololys/epistemic-architectures/tree/main/L1_LAW) · [`L2_GATE/`](https://github.com/sololys/epistemic-architectures/tree/main/L2_GATE) |
| **4 · Gate** | **[`ky-rox-public-demonstrators`](https://github.com/sololys/ky-rox-public-demonstrators)** | `12` Python stdlib suites (`72/72 PASS`), QNX 8.0 / C11, and synthesizable `iCE40UP5K` SystemVerilog RTL gates (`MIT`) | [`run_demo.py`](https://github.com/sololys/ky-rox-public-demonstrators/blob/main/run_demo.py) · [`L2_GATE/`](https://github.com/sololys/ky-rox-public-demonstrators/tree/main/L2_GATE) |
| **5 · Seal** | **[`monolitt`](https://github.com/sololys/monolitt)** | Constellation map and `SHA-256` provenance seals across all `16` private Ring II vaults | [`verify_monolith_seals.py`](https://github.com/sololys/monolitt/blob/main/verify_monolith_seals.py) |

---

## § II. Formal Proof & Multi-Stack Demonstrator Rooms

| Repository | Substrates | Focus | Direct Entry |
| :--- | :--- | :--- | :--- |
| **[`borsuk-projector-separation`](https://github.com/sololys/borsuk-projector-separation)** | `Lean 4.37.1 · ISO C11 · Python` | Parity law on the sphere and traceless rank-one projection across `5D`, `8D`, and `9D`: `9` Lean `4.37.1` modules (`43` standalone theorems, `0 sorry`), `8` `-mgeneral-regs-only` C11 verifiers, Peres-24 self-stress (`dim ker R^T = 9`), two-sheet Veronese grids, `A_2` `7`-hexagon, `D_kappa` cones & noncentral slices ([DOI `10.5281/zenodo.25492030`](https://doi.org/10.5281/zenodo.25492030), `Shadow, Sheet, and Dimension` [DOI `10.5281/zenodo.25542147`](https://doi.org/10.5281/zenodo.25542147), `CC-BY-4.0`) | [`BorsukProjectorSeparation.lean`](https://github.com/sololys/borsuk-projector-separation/blob/main/BorsukProjectorSeparation.lean) · [`BorsukV3NoncentralAndHex7.lean`](https://github.com/sololys/borsuk-projector-separation/blob/main/BorsukV3NoncentralAndHex7.lean) · [`verify_peres_ladder.c`](https://github.com/sololys/borsuk-projector-separation/blob/main/verify_peres_ladder.c) |
| **[`flap-plopp`](https://github.com/sololys/flap-plopp)** | `Godot · Rust · C11 · RTL` | Procedural fjord platformer (*GitHub Game Off 2026*) backed by a 5-stack `0 float` consequence gate (`MIT` + `NOTICE`) | [`Makefile`](https://github.com/sololys/flap-plopp/blob/main/Makefile) · [`rtl/`](https://github.com/sololys/flap-plopp/tree/main/rtl) |

> **Private Ring II Silicon, RTOS, Kernel & Industrial Vaults (`16/16` Sealed):** Multi-substrate fracture tests (`carbon-bench`), QNX Neutrino 8.0 consequence resource managers (`omega-gate-qnx`, DOI [`10.5281/zenodo.24442556`](https://doi.org/10.5281/zenodo.24442556)), `OMNI v0.1` silicon sluices (`rosetta-omni-codex`, DOI [`10.5281/zenodo.24032490`](https://doi.org/10.5281/zenodo.24032490)), symplectic 3D surface-plate & `KTRN` WAL kernels (`KOSMOS`), the realization-grammar corpus (`realiseringsgrammatikk-artifact-family`), and domain actuation vaults (`MONOLITH I` to `XVI`) are held strictly private (`ALL RIGHTS RESERVED`) and anchored publicly via `SHA-256` commit witnesses and Master Merkle Root in **[`monolitt`](https://github.com/sololys/monolitt)**.

---

## § III. Standing Rules of the Machine Room

- **Exact fixed-point & integer arithmetic (`0 float`):** Consequence gates, thresholds, and clocks use exact integers, fixed-point scaling, or reduced rationals (`fractions.Fraction`), never IEEE-754 floating-point or wall-clock seconds.
- **Fail-closed priority interlock (`KILL > TRAP > HOLD > OPEN`):** `HOLD` (`0x3C`) is the reversible slate at `0.00 V DC`; `TRAP` (`0x5A`) shears a single faulted channel to `0.00 V DC`; `KILL` (`0x00`) drops the master bus crowbar to `0.00 V DC`. Elapsed time never auto-authorizes transition to `OPEN` (`0xA5`, `5.00 V DC`), which requires clearing every bound check plus an explicit external witness (`W_ext`).
- **Evidence & prior-art boundary (`INSPIRED_BY != IMPLEMENTS != PROVES`):** Public repositories deliver deterministic verification artifacts (`L1` / `L1.5` / `L2a`) rather than certified field plants, and grant zero implied patent or commercial hardware rights. Software `SHA-256` ledgers are append-only hash chains, not physical WORM hardware.

---

## § IV. Local Verification (Zero External Packages)

Run the standalone Python gate demonstrator (`Python 3.10+` standard library only):

```bash
git clone https://github.com/sololys/ky-rox-public-demonstrators.git
cd ky-rox-public-demonstrators
python3 run_demo.py
```

Verify the formal transition rules and `L1/L2` boundary suite (`Python 3.10+`):

```bash
git clone https://github.com/sololys/epistemic-architectures.git
cd epistemic-architectures
make verify
```

Verify the `5D`, `8D`, and `9D` parity-law & traceless-projector proofs (`Python 3.10+`, `gcc`, `Lean 4.37.1`):

```bash
git clone https://github.com/sololys/borsuk-projector-separation.git
cd borsuk-projector-separation
make verify
make verify-lean
```

Audit all `16` Ring II `SHA-256` seals and the Master Merkle Root (`Python 3.10+`):

```bash
git clone https://github.com/sololys/monolitt.git
cd monolitt
make verify
```

Verify the `lila` correspondence strip, discrete Clifford-torus invariants, and `SHA-256` manifest (`Python 3.10+`):

```bash
git clone https://github.com/sololys/lila.git
cd lila
make verify
```

---

[ORCID `0009-0006-0431-6637`](https://orcid.org/0009-0006-0431-6637) · [Zenodo Archive](https://doi.org/10.5281/zenodo.24628735) · [`LICENSE`](LICENSE) · [`NOTICE`](NOTICE) · [`CONTRIBUTING.md`](CONTRIBUTING.md)
