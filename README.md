# Marius Egerhei Torjusen

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0431--6637-161b22?style=flat-square&labelColor=0d1117)](https://orcid.org/0009-0006-0431-6637)
[![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24628735-238636?style=flat-square&labelColor=0d1117)](https://doi.org/10.5281/zenodo.24628735)
[![License](https://img.shields.io/badge/License-ALL__RIGHTS__RESERVED%20%2F%20CC--BY--ND-161b22?style=flat-square&labelColor=0d1117)](NOTICE)

Independent systems builder in Risør, Norway.  
I design deterministic software and hardware gates that keep cheap, reversible computation (`0.00 V DC`) strictly separated from irreversible physical, financial, and legal action (`5.00 V DC`).

![Consequence Gate Pipeline](assets/sololys-gateway.svg)

---

## I. The Five-Stage Spine Around `(0,0)`

This profile sits at `(0,0)` as the index across five separated public rooms, moving from prose and open derivations down to formal contracts, executable demonstrators, and cryptographic provenance seals:

| Stage | Repository | Role | Direct Entry |
| :--- | :--- | :--- | :--- |
| **1 · Word** | **[`skrivevaerelset`](https://github.com/sololys/skrivevaerelset)** | Books, monographs, and legal-philosophical essays (`CC-BY-ND-4.0`) | [`03_FERDIGE_BOKER_PDF/`](https://github.com/sololys/skrivevaerelset/tree/main/03_FERDIGE_BOKER_PDF) |
| **2 · Draft** | **[`epistemic-architectures-notes`](https://github.com/sololys/epistemic-architectures-notes)** | Working derivations, counterexamples, and test scripts in progress (`CC-BY-ND-4.0`) | [`notes/`](https://github.com/sololys/epistemic-architectures-notes/tree/main/notes) |
| **3 · Rule** | **[`epistemic-architectures`](https://github.com/sololys/epistemic-architectures)** | Formal gate specifications, transition rules, and standalone verifiers | [`L1_LAW/`](https://github.com/sololys/epistemic-architectures/tree/main/L1_LAW) · [`L2_GATE/`](https://github.com/sololys/epistemic-architectures/tree/main/L2_GATE) |
| **4 · Gate** | **[`ky-rox-public-demonstrators`](https://github.com/sololys/ky-rox-public-demonstrators)** | Zero-dependency Python (`stdlib`) and synthesizable `205 B` SystemVerilog RTL gates | [`run_demo.py`](https://github.com/sololys/ky-rox-public-demonstrators/blob/main/run_demo.py) · [`L2_GATE/`](https://github.com/sololys/ky-rox-public-demonstrators/tree/main/L2_GATE) |
| **5 · Seal** | **[`monolitt`](https://github.com/sololys/monolitt)** | Constellation map and `SHA-256` provenance seals across all 11 private Ring II vaults | [`verify_monolith_seals.py`](https://github.com/sololys/monolitt/blob/main/verify_monolith_seals.py) |

---

## II. Public Silicon, RTOS & Formal Kernel Rooms

Published as cryptographically timestamped technical prior art (`ALL RIGHTS RESERVED` — local non-commercial execution of `make verify` permitted; zero commercial/patent grant):

| Repository | Substrates | Focus | Direct Entry |
| :--- | :--- | :--- | :--- |
| **[`carbon-bench`](https://github.com/sololys/carbon-bench)** | `C11 · C++17 · Rust · RTL · AVR · Py` | **31 standalone fracture tests:** overflows, sign inversions, and timing traps caught and welded shut (`iCE40UP5K` STA & benchtop HIL) | [`Makefile`](https://github.com/sololys/carbon-bench/blob/main/Makefile) · [`Cell 31`](https://github.com/sololys/carbon-bench/tree/main/31_sylvester_joseph_hw_gate_c11_rtl) |
| **[`omega-gate-qnx`](https://github.com/sololys/omega-gate-qnx)** | `C11 · QNX 8.0 · SystemVerilog` | Fixed-priority `/dev/omega_gate` resource manager on **QNX Neutrino 8.0** (`x86_64` & `aarch64le`) with `CLOCK_MONOTONIC` deadlines | [`src/`](https://github.com/sololys/omega-gate-qnx/tree/main/src) · [`rtl/`](https://github.com/sololys/omega-gate-qnx/tree/main/rtl) |
| **[`rosetta-omni-codex`](https://github.com/sololys/rosetta-omni-codex)** | `C11 · SystemVerilog · Python` | `OMNI v0.1` formal realization grammar, fail-closed typechecker, and 3-way `XOR == 0` sluices | [`src/`](https://github.com/sololys/rosetta-omni-codex/tree/main/src) · [`rtl/`](https://github.com/sololys/rosetta-omni-codex/tree/main/rtl) |
| **[`KOSMOS`](https://github.com/sololys/KOSMOS)** | `C11 · SystemVerilog · Python` | Symplectic 3D `(q, p)` phase-space geometry, two-stroke witness WAL, and `1,024`-channel `TRAP` bulkheads | [`CORE/`](https://github.com/sololys/KOSMOS/tree/main/CORE) · [`RTL/`](https://github.com/sololys/KOSMOS/tree/main/RTL) |
| **[`flap-plopp`](https://github.com/sololys/flap-plopp)** | `Godot 4.3 · Rust · C11 · RTL` | Procedural fjord platformer (*GitHub Game Off 2026*) backed by a 5-stack `0 float` consequence gate (`MIT` + `NOTICE`) | [`Makefile`](https://github.com/sololys/flap-plopp/blob/main/Makefile) · [`rtl/`](https://github.com/sololys/flap-plopp/tree/main/rtl) |

> **Private Ring II Industrial & Research Vaults:** Domain-specific actuation, catalytic, electrochemical, and routing vaults (`MONOLITH I`–`XI`) are held strictly private (`ALL RIGHTS RESERVED`) and anchored publicly via `SHA-256` commit witnesses and Merkle root in **[`monolitt`](https://github.com/sololys/monolitt)**.

---

## Engineering Contract

- **Exact arithmetic (`0 float`):** Consequence gates, thresholds, and clocks use exact integers, fixed-point, or reduced rationals (`fractions.Fraction`), never IEEE-754 floating-point or wall-clock seconds.
- **Fail-closed actuation (`KILL > TRAP > HOLD > OPEN`):** `HOLD` is the resting phase space (`0.00 V DC`); `TRAP` isolates a faulted channel (`0.00 V DC`); `KILL` severs coupling to the control loop (`0.00 V DC`). Elapsed time never auto-authorizes transition to `OPEN` (`5.00 V DC`), which requires passing every boundary check plus an explicit external witness (`W_ext`).
- **Evidence & IP boundary (`INSPIRED_BY != IMPLEMENTS != PROVES`):** Public repositories deliver deterministic verification artifacts (`L1` / `L1.5` / `L2a`) — not certified field plants, and never grant implied patent or commercial hardware rights. Software `SHA-256` ledgers are append-only hash chains, not physical WORM media.

---

## Verify Locally (Zero External Packages)

Run the standalone Python gate demonstrator (`Python 3.10+` standard library only):

```bash
git clone https://github.com/sololys/ky-rox-public-demonstrators.git
cd ky-rox-public-demonstrators
python3 run_demo.py
```

Or run the 31-cell multi-substrate fracture suite (`gcc`, `g++`, `rustc`, `iverilog`, `yosys`, `nextpnr-ice40`, `python3`):

```bash
git clone https://github.com/sololys/carbon-bench.git
cd carbon-bench
make verify-all
```

---

[ORCID `0009-0006-0431-6637`](https://orcid.org/0009-0006-0431-6637) · [Zenodo Archive](https://doi.org/10.5281/zenodo.24628735) · [`LICENSE`](LICENSE) · [`NOTICE`](NOTICE) · [`CONTRIBUTING.md`](CONTRIBUTING.md)
