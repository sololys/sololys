# Marius Egerhei Torjusen

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0431--6637-5c584f?style=flat-square&labelColor=262522)](https://orcid.org/0009-0006-0431-6637)
[![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24628735-7a5c32?style=flat-square&labelColor=262522)](https://doi.org/10.5281/zenodo.24628735)
[![License](https://img.shields.io/badge/License-ALL__RIGHTS__RESERVED%20%2F%20CC--BY--ND-3d3b37?style=flat-square&labelColor=262522)](NOTICE)

Risør, Norway.
A geometric boundary where mathematics and physics work as mechanical trades.
Step onto the slate at `0.00 V DC` to measure an invariant by hand, or pass on by.

> **Cogitor, ergo sum** · I am thought, therefore I am.

I build zero-float integer proofs and consequence interlocks (`0 float`, `0 div`) that separate reversible exploration on an unpowered plane (`0.00 V DC`) from witnessed, irreversible commitment across a hard boundary (`5.00 V DC`).

```text
+----------------------------------------------------------------------------+
|   LOCUS ZERO (0,0)  ·  ORTHOGONAL GEOMETRY OF THE CONSEQUENCE BOUNDARY     |
|                                                                            |
|                              +Y  EVIDENCE (L0 / L1 / Silicon)              |
|                               |  OPEN 0xA5 (5.00 V) : W_ext + fsync WAL    |
|                               |  Pi_K^2 = Pi_K      : idempotent cut       |
|                               |  3+ tick strip      : backward causal      |
|                               |                                            |
|   -X  SOURCE / SEAL  ---------+---------  +X  CANDIDATE SLATE (HOLD 0x3C)  |
|   SHA-256 & Merkle            | (0,0)     0.00 V DC  ·  u_out = 0          |
|   Frozen Zenodo DOIs          |           Q(-n) = Q(n)  (1-bit sign loss)  |
|   d_H >= 4 gate words         |           L_2 : { d^2 + z^2 = 1 }^2        |
|                               |           d(m) = m(m+1)/2 - 1 : 2,5,9,14   |
|                               |                                            |
|                              -Y  OPEN EXPLORATION / HARD AIR GAP           |
|                                  TRAP 0x5A (channel) · KILL 0x00 (crowbar) |
+----------------------------------------------------------------------------+
|  PRIORITY : KILL (0x00) > TRAP (0x5A) > HOLD (0x3C) > OPEN (0xA5)          |
|  PARITY   : Lean 4.37.1 · ISO C11 · Rust · SV-2012 RTL · iCE40 (XOR == 0)  |
+----------------------------------------------------------------------------+
```

---

## § I. Why Geometry Sets the Switch

Every repository here grows from one geometric fracture. On the unit sphere $S^{m-1}$, opposite directions obey the antipodal flip $n \leftrightarrow -n$. Lifting rays into traceless rank-one projectors $Q(n) = n n^\top - I_m / m$ ($\operatorname{tr} Q = 0$, rendered without division on $\mathbb{Z}^m$ as $\widehat{Q}(u) = m u u^\top - \lVert u \rVert^2 I_m$) maps $\mathbb{R}^m$ along the quadratic ladder $d(m) = \frac{m(m+1)}{2} - 1 \in \{2, 5, 9, 14\}$ while collapsing antipodes two-to-one ($Q(-n) = Q(n)$).

Because a single projected frame erases orientation and collapses history (`63:1` on a six-tick return), `HOLD` (`0.00 V DC`) never opens on a snapshot or elapsed clock alone. Inside the horizontal candidate slate, trials remain reversible ($J(q, p) = (q, -p)$, $\det = +1$) and carry zero authority to close a relay. Crossing the vertical boundary $\partial M$ to `OPEN` (`0xA5`, `5.00 V DC`) requires a backward-causal stepped strip (`3+` monotonic ticks), division-free integer bounds in $\mathbb{Z}^n$, an `fsync` `SHA-256` hash chain, and an independent witness key ($W_{\text{ext}}$) beside the human operator at `Level 01`.

---

## § II. Six-Ring Geometric Atlas of `@sololys`

The open constellation is ordered from the softest topological shell (**Ring 1**) down to exact integer registers and lookup tables on silicon (**Ring 6**), with no axiom leakage between layers. Full commit anchors across all open rooms are indexed in [`ATLAS.md`](https://github.com/sololys/lila/blob/main/ATLAS.md).

| Ring | Geometric Axiom | Repository | Role & Verified Public Anchors | Direct Entry |
| :--- | :--- | :--- | :--- | :--- |
| **1 · Topology** | Open sets, boundary $\partial M$, discrete oval $L_2$, fold | **[`lila`](https://github.com/sololys/lila)** | Stateless LLM orientation HQ at `(0,0)` (`0.00 V DC`), discrete oval $L_2 = \{d^2 + z^2 = 1\}^2$, absence log, and `74`-card `SHA-256` strip (`0001_LILAH-0001` through `0074_CLI-0035`, [DOI `10.5281/zenodo.25421194`](https://doi.org/10.5281/zenodo.25421194)) | [`ATLAS.md`](https://github.com/sololys/lila/blob/main/ATLAS.md) · [`OPEN.md`](https://github.com/sololys/lila/blob/main/OPEN.md) · [`strip/`](https://github.com/sololys/lila/tree/main/strip) |
| **1 · Boundary** | Catastrophe fold ($A_5$), legal-epistemic cut | **[`skrivevaerelset`](https://github.com/sololys/skrivevaerelset)** | Books, monographs, and legal-philosophical essays on the cut between possibility and accountable action ([DOI `10.5281/zenodo.24032522`](https://doi.org/10.5281/zenodo.24032522), `CC-BY-ND-4.0`) | [`03_FERDIGE_BOKER_PDF/`](https://github.com/sololys/skrivevaerelset/tree/main/03_FERDIGE_BOKER_PDF) |
| **2 · Metric** | Distance $d(x, y)$, Hamming gap $d_H \ge 4$, hash witnesses | **[`monolitt`](https://github.com/sololys/monolitt)** | Cryptographic provenance index, `SHA-256` descriptor seals, and Master Merkle Root across all `16/16` private Ring II vaults ([DOI `10.5281/zenodo.24032518`](https://doi.org/10.5281/zenodo.24032518)) | [`verify_monolith_seals.py`](https://github.com/sololys/monolitt/blob/main/verify_monolith_seals.py) |
| **3–5 · Projectors** | Parity $Q(-n)=Q(n)$, quadrics, inner-product barriers ($G_9$) | **[`borsuk-projector-separation`](https://github.com/sololys/borsuk-projector-separation)** | `116` standalone `Lean 4.37.1` theorems (`0 Mathlib`, `0 sorryAx`, `0 ofReduceBool`), `17`-theorem `PublicApi` lock, `5D`/`8D`/`9D` projector ladder, Peres-24 (`H_2`, `R_45`, half-twist `I_2 (+) H_2`), `6` quadrics, torus $\det = -4R^4$, and `5`-way `XOR == 0` parity to Yosys `iCE40UP5K` ([v3.0 DOI `10.5281/zenodo.25592427`](https://doi.org/10.5281/zenodo.25592427), [Concept DOI `10.5281/zenodo.25427606`](https://doi.org/10.5281/zenodo.25427606), [Shadow DOI `10.5281/zenodo.25542147`](https://doi.org/10.5281/zenodo.25542147), `CC-BY-4.0`) | [`BorsukProjectorSeparation.lean`](https://github.com/sololys/borsuk-projector-separation/blob/main/BorsukProjectorSeparation.lean) · [`PublicApi.lean`](https://github.com/sololys/borsuk-projector-separation/blob/main/addenda/2026-12-24_PUBLIC_API/PublicApi.lean) · [`QUADRICS_5WAY`](https://github.com/sololys/borsuk-projector-separation/tree/main/addenda/2026-12-24_QUADRICS_5WAY_PARITY) |
| **3–5 · Spectral** | Toeplitz orthogonality $\cos 45^\circ = 1/\sqrt{2}$, Fine–Wilf periods | **[`epistemic-architectures-notes`](https://github.com/sololys/epistemic-architectures-notes)** | Working derivations, counterexamples, KMS Toeplitz phase orthogonality, and staggered-PRF spectral scripts ([DOI `10.5281/zenodo.24032512`](https://doi.org/10.5281/zenodo.24032512), `CC-BY-ND-4.0`) | [`notes/`](https://github.com/sololys/epistemic-architectures-notes/tree/main/notes) |
| **6 · Free $\mathbb{Z}^n$** | Division-free rules, integer transition invariants | **[`epistemic-architectures`](https://github.com/sololys/epistemic-architectures)** | Formal realization grammar, transition rules, independent gate verification ($\Omega_{\text{ind}}$), and standalone `0 float` Python suites ([DOI `10.5281/zenodo.24032510`](https://doi.org/10.5281/zenodo.24032510), `MIT`) | [`L1_LAW/`](https://github.com/sololys/epistemic-architectures/tree/main/L1_LAW) · [`L2_GATE/`](https://github.com/sololys/epistemic-architectures/tree/main/L2_GATE) |
| **6 · Silicon & RTOS** | Fixed-width `C11`, `QNX 8.0`, `iCE40UP5K` LUTs (`0 float`) | **[`ky-rox-public-demonstrators`](https://github.com/sololys/ky-rox-public-demonstrators)** | `12` stdlib Python gate suites (`72/72 PASS`), QNX 8.0 / ISO C11, and synthesizable `iCE40UP5K` SystemVerilog RTL interlocks ([DOI `10.5281/zenodo.24032490`](https://doi.org/10.5281/zenodo.24032490), `MIT`) | [`run_demo.py`](https://github.com/sololys/ky-rox-public-demonstrators/blob/main/run_demo.py) · [`L2_GATE/`](https://github.com/sololys/ky-rox-public-demonstrators/tree/main/L2_GATE) |
| **6 · Interactive** | `5`-stack `0 float` boundary (`Godot` · `Rust` · `C11` · `RTL`) | **[`flap-plopp`](https://github.com/sololys/flap-plopp)** | Procedural fjord platformer (*GitHub Game Off 2026*) backed by a multi-stack zero-float consequence gate (`MIT` + `NOTICE`) | [`Makefile`](https://github.com/sololys/flap-plopp/blob/main/Makefile) · [`rtl/`](https://github.com/sololys/flap-plopp/tree/main/rtl) |

---

## § III. The Projector Ladder & Five-Way Silicon Parity

```text
+----------------------------------------------------------------------------+
|  TRACELESS PROJECTOR LADDER  d(m) = m(m+1)/2 - 1  (0 FLOAT · 0 DIV)        |
+-------+------------+-------+-------+-------+-------------------------------+
| Space | Embedding  |  Gap  |Clique |Borsuk | Verified Exact Invariant      |
+-------+------------+-------+-------+-------+-------------------------------+
|  R^2  |  S^1 -> 2D |   1   |   2   |   3   |  Q(-u)=Q(u), 180 deg -> 0     |
|  R^3  |  S^2 -> 5D |   3   |   3   |   6   |  Z[phi] 6-cover: 72 < 80 < 90 |
|  R^4  |  S^3 -> 9D |   6   |   4   |  10   |  Peres-24: 108 edges, 24 K_4  |
|  8D   |  Y_{H,c}   |   -   |   -   |   9   |  d_8^2(Q_24)=1/12, chi_8D = 4 |
|  R^5  |  S^4 ->14D |  10   |   5   |  15   |  BORSUK_8D stays OPEN         |
+-------+------------+-------+-------+-------+-------------------------------+
|  5-WAY PARITY SEAL (Quadrics H_2, R_45, I_2 (+) H_2 under G_9):            |
|  Lean 4.37.1 · ISO C11 · #![no_std] Rust · SV-2012 RTL · Yosys iCE40UP5K   |
|  1708 + 1911 SB_LUT4 · 0 DSP · PARITY_DIGEST = 0x60300a8e0dbdfee5 (XOR=0)  |
+----------------------------------------------------------------------------+
```

---

## § IV. Private Ring II Vaults & Standing Mechanical Rules

> **Private Ring II Silicon, RTOS, Kernel & Industrial Vaults (`16/16` Sealed):** Multi-substrate fracture tests (`carbon-bench`), QNX Neutrino 8.0 consequence resource managers (`omega-gate-qnx`, DOI [`10.5281/zenodo.24442556`](https://doi.org/10.5281/zenodo.24442556)), `OMNI v0.1` silicon sluices (`rosetta-omni-codex`, DOI [`10.5281/zenodo.24032490`](https://doi.org/10.5281/zenodo.24032490)), symplectic 3D surface-plate & `KTRN` WAL kernels (`KOSMOS`), the realization-grammar corpus (`realiseringsgrammatikk-artifact-family`), and domain actuation vaults (`MONOLITH I` to `XVI`) remain strictly private (`ALL RIGHTS RESERVED`) and are anchored publicly via `SHA-256` commit witnesses and Master Merkle Root in **[`monolitt`](https://github.com/sololys/monolitt)**.

- **Exact integer arithmetic (`0 float`, `0 div`):** Consequence gates, thresholds, and monotonic clocks operate on fixed-width integers or exact reduced rationals, never IEEE-754 floating-point or wall-clock seconds.
- **Fail-closed priority lattice (`KILL > TRAP > HOLD > OPEN`):** Pairwise Hamming distance $d_H \ge 4$ separates `KILL` (`0x00`), `TRAP` (`0x5A`), `HOLD` (`0x3C`), and `OPEN` (`0xA5`). Time alone never authorizes actuation; `HOLD` (`0.00 V DC`) holds until every bound check, `fsync` log write, and external witness ($W_{\text{ext}}$) pass together.
- **Evidence & non-borrowing boundary (`INSPIRED_BY != IMPLEMENTS != PROVES`):** Public repositories deliver deterministic local verification artifacts (`L0` / `L1` / `L1.5` / `L2a`), not certified field plants or physical proof, and grant zero implied patent or commercial hardware rights. Software `SHA-256` ledgers are append-only hash chains, not physical WORM fuses.

---

## § V. Local Verification (Zero External Packages)

Verify the `5D`, `8D`, and `9D` parity-law proofs, `Lean 4.37.1` kernel theorems, and `5`-way `XOR == 0` parity (`Python 3.10+`, `gcc`, `Lean 4.37.1`):

```bash
git clone https://github.com/sololys/borsuk-projector-separation.git
cd borsuk-projector-separation
make verify
make verify-lean
```

Run the standalone Python, C11, and RTL gate demonstrators (`Python 3.10+` standard library only):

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

Audit all `16` Ring II `SHA-256` seals and the Master Merkle Root (`Python 3.10+`):

```bash
git clone https://github.com/sololys/monolitt.git
cd monolitt
make verify
```

Verify the `lila` `74`-card correspondence strip, discrete oval invariants, and `SHA-256` manifest (`Python 3.10+`):

```bash
git clone https://github.com/sololys/lila.git
cd lila
make verify
```

---

[ORCID `0009-0006-0431-6637`](https://orcid.org/0009-0006-0431-6637) · [Zenodo Archive](https://doi.org/10.5281/zenodo.24628735) · [`LICENSE`](LICENSE) · [`NOTICE`](NOTICE) · [`CONTRIBUTING.md`](CONTRIBUTING.md)
