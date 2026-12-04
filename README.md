# Marius Egerhei Torjusen

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0431--6637-5c584f?style=flat-square&labelColor=262522)](https://orcid.org/0009-0006-0431-6637)
[![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24628735-7a5c32?style=flat-square&labelColor=262522)](https://doi.org/10.5281/zenodo.24628735)
[![License](https://img.shields.io/badge/License-ALL__RIGHTS__RESERVED%20%2F%20CC--BY--ND-3d3b37?style=flat-square&labelColor=262522)](NOTICE)

Independent systems builder in Risør, Norway.  
I build fixed-point software and hardware interlocks (`0 float`) that keep reversible trial work on the chalkboard (`0.00 V DC`) strictly separated from irreversible physical, financial, and legal action (`5.00 V DC`).

![The Two-Floor Consequence Architecture](assets/fuld-hall-ias-gateway.jpg)

---

## Two Floors of One Building

Around 1950, two floors of the same brick building operated under two distinct rules. Upstairs on a slate chalkboard, a line can be drawn, tested for equilibrium, reversed via $J(q, p) = (q, -p)$, and wiped clean with a felt rag without moving a gram of iron outside the room. Downstairs in the 40-bit machine room, hardware floating-point was deliberately left out: automatic exponent shifting hides rounding drift and scale errors, whereas fixed-point integer registers force every bound, carry bit, and remainder into plain sight before a switch can close.

My work at `(0,0)` follows that same two-floor cut. Candidate search stays upstairs in `HOLD` (`0.00 V DC`), where wild proposals cost only compute cycles and carry zero actuator authority. Crossing onto a live `5.00 V DC` bus (`OPEN`) requires clearing division-free integer calipers (`0 float`), stamping an `fsync` write-ahead witness tape (`SHA-256`), and closing an explicit external witness key (`W_ext`) at `Level 01`.

```text
+------------------------------------------------------------------------+
|  LOCUS (0,0) : TWO-FLOOR FIXED-POINT ARCHITECTURE  (0.00 V -> 5.00 V)  |
+------------------------------------------------------------------------+
|  FLOOR II : UPSTAIRS SLATE CHALKBOARD  (HOLD 0x3C - 0.00 V DC)         |
|  Reversible candidate space Phi (NP) | J(q, p) = (q, -p) | u_out = 0   |
+-----------------------------------+------------------------------------+
                                    |
                         [ Pi_K : INTEGER CALIPER ]
                      Division-free fixed-point bounds
                                    |
+-----------------------------------+------------------------------------+
|  FLOOR I  : BASEMENT MACHINE ROOM  (0 FLOAT - KNIFE-SWITCH & TAPE)     |
|                                                                        |
|  Priority : KILL (0x00) > TRAP (0x5A) > HOLD (0x3C) > OPEN (0xA5)      |
|  Air Gap  : 5.0 mm open contact until W_ext + fsync SHA-256 receipt    |
|  Substrates: ISO C11 == #![no_std] Rust == IEEE 1800-2012 RTL (XOR==0) |
+------------------------------------------------------------------------+
```

---

## § I. The Five-Stage Spine Around `(0,0)`

This profile sits at `(0,0)` as the index across five separated public rooms, moving from open prose and working derivations down to formal transition rules, runnable gate demonstrators, and cryptographic provenance seals:

| Stage | Repository | Role | Direct Entry |
| :--- | :--- | :--- | :--- |
| **1 · Word** | **[`skrivevaerelset`](https://github.com/sololys/skrivevaerelset)** | Books, monographs, and legal-philosophical essays (`CC-BY-ND-4.0`) | [`03_FERDIGE_BOKER_PDF/`](https://github.com/sololys/skrivevaerelset/tree/main/03_FERDIGE_BOKER_PDF) |
| **2 · Draft** | **[`epistemic-architectures-notes`](https://github.com/sololys/epistemic-architectures-notes)** | Working derivations, counterexamples, and test scripts in progress (`CC-BY-ND-4.0`) | [`notes/`](https://github.com/sololys/epistemic-architectures-notes/tree/main/notes) |
| **3 · Rule** | **[`epistemic-architectures`](https://github.com/sololys/epistemic-architectures)** | Formal gate specifications, transition rules, and standalone verifiers | [`L1_LAW/`](https://github.com/sololys/epistemic-architectures/tree/main/L1_LAW) · [`L2_GATE/`](https://github.com/sololys/epistemic-architectures/tree/main/L2_GATE) |
| **4 · Gate** | **[`ky-rox-public-demonstrators`](https://github.com/sololys/ky-rox-public-demonstrators)** | Zero-dependency Python (`stdlib`) and synthesizable `205 B` SystemVerilog RTL gates | [`run_demo.py`](https://github.com/sololys/ky-rox-public-demonstrators/blob/main/run_demo.py) · [`L2_GATE/`](https://github.com/sololys/ky-rox-public-demonstrators/tree/main/L2_GATE) |
| **5 · Seal** | **[`monolitt`](https://github.com/sololys/monolitt)** | Constellation map and `SHA-256` provenance seals across all 11 private Ring II vaults | [`verify_monolith_seals.py`](https://github.com/sololys/monolitt/blob/main/verify_monolith_seals.py) |

---

## § II. Public Fixed-Point Silicon, RTOS & Kernel Rooms

Published as cryptographically timestamped technical prior art (`ALL RIGHTS RESERVED` - local non-commercial execution of `make verify` permitted; zero commercial or patent grant):

| Repository | Substrates | Focus | Direct Entry |
| :--- | :--- | :--- | :--- |
| **[`carbon-bench`](https://github.com/sololys/carbon-bench)** | `C11 · C++17 · Rust · RTL · AVR · Py` | **46 standalone fracture tests:** integer overflows, sign flips, and timing traps caught and welded shut (`iCE40UP5K` STA & benchtop HIL) | [`Makefile`](https://github.com/sololys/carbon-bench/blob/main/Makefile) · [`Cell 46`](https://github.com/sololys/carbon-bench/tree/main/46_si2019_josephson_squid_meissner_c11_rust_rtl) |
| **[`omega-gate-qnx`](https://github.com/sololys/omega-gate-qnx)** | `C11 · QNX 8.0 · SystemVerilog` | Fixed-priority `/dev/omega_gate` resource manager on **QNX Neutrino 8.0** (`x86_64` & `aarch64le`) with `CLOCK_MONOTONIC` deadlines | [`src/`](https://github.com/sololys/omega-gate-qnx/tree/main/src) · [`rtl/`](https://github.com/sololys/omega-gate-qnx/tree/main/rtl) |
| **[`rosetta-omni-codex`](https://github.com/sololys/rosetta-omni-codex)** | `C11 · SystemVerilog · Python` | `OMNI v0.1` formal realization grammar, fail-closed typechecker, and 3-way `XOR == 0` sluices | [`src/`](https://github.com/sololys/rosetta-omni-codex/tree/main/src) · [`rtl/`](https://github.com/sololys/rosetta-omni-codex/tree/main/rtl) |
| **[`KOSMOS`](https://github.com/sololys/KOSMOS)** | `C11 · SystemVerilog · Python` | 1950s mechanical-physics interlock kernel, symplectic 3D `(q, p)` surface-plate geometry, `fsync` `KTRN` WAL, `1,024`-channel `TRAP` shear-pins, and `384/384 XOR == 0` parity | [`CORE/`](https://github.com/sololys/KOSMOS/tree/main/CORE) · [`RTL/`](https://github.com/sololys/KOSMOS/tree/main/RTL) |
| **[`flap-plopp`](https://github.com/sololys/flap-plopp)** | `Godot 4.3 · Rust · C11 · RTL` | Procedural fjord platformer (*GitHub Game Off 2026*) backed by a 5-stack `0 float` consequence gate (`MIT` + `NOTICE`) | [`Makefile`](https://github.com/sololys/flap-plopp/blob/main/Makefile) · [`rtl/`](https://github.com/sololys/flap-plopp/tree/main/rtl) |

> **Private Ring II Industrial & Research Vaults:** Domain-specific actuation, catalytic, electrochemical, and routing vaults (`MONOLITH I` to `XI`) are held strictly private (`ALL RIGHTS RESERVED`) and anchored publicly via `SHA-256` commit witnesses and Merkle root in **[`monolitt`](https://github.com/sololys/monolitt)**.

---

## § III. Standing Rules of the Machine Room

- **Exact fixed-point & integer arithmetic (`0 float`):** Consequence gates, thresholds, and clocks use exact integers, fixed-point scaling, or reduced rationals (`fractions.Fraction`), never IEEE-754 floating-point or wall-clock seconds.
- **Fail-closed priority interlock (`KILL > TRAP > HOLD > OPEN`):** `HOLD` (`0x3C`) is the reversible chalkboard at `0.00 V DC`; `TRAP` (`0x5A`) shears a single faulted channel to `0.00 V DC`; `KILL` (`0x00`) drops the master bus crowbar to `0.00 V DC`. Elapsed time never auto-authorizes transition to `OPEN` (`0xA5`, `5.00 V DC`), which requires clearing every bound check plus an explicit external witness (`W_ext`).
- **Evidence & prior-art boundary (`INSPIRED_BY != IMPLEMENTS != PROVES`):** Public repositories deliver deterministic verification artifacts (`L1` / `L1.5` / `L2a`) rather than certified field plants, and grant zero implied patent or commercial hardware rights. Software `SHA-256` ledgers are append-only hash chains, not physical WORM hardware.

---

## § IV. Local Verification (Zero External Packages)

Run the standalone Python gate demonstrator (`Python 3.10+` standard library only):

```bash
git clone https://github.com/sololys/ky-rox-public-demonstrators.git
cd ky-rox-public-demonstrators
python3 run_demo.py
```

Run the 46-cell multi-substrate fracture suite (`gcc`, `g++`, `rustc`, `iverilog`, `yosys`, `nextpnr-ice40`, `python3`):

```bash
git clone https://github.com/sololys/carbon-bench.git
cd carbon-bench
make verify-all
```

Or run the 1950s mechanical-physics & 384-vector silicon-parity suite (`gcc`, `iverilog`, `yosys`, `python3`):

```bash
git clone https://github.com/sololys/KOSMOS.git
cd KOSMOS
make verify
```

---

[ORCID `0009-0006-0431-6637`](https://orcid.org/0009-0006-0431-6637) · [Zenodo Archive](https://doi.org/10.5281/zenodo.24628735) · [`LICENSE`](LICENSE) · [`NOTICE`](NOTICE) · [`CONTRIBUTING.md`](CONTRIBUTING.md)
