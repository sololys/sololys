# Marius Egerhei Torjusen

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0431--6637-161b22?style=flat-square&labelColor=0d1117)](https://orcid.org/0009-0006-0431-6637)
[![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24628735-238636?style=flat-square&labelColor=0d1117)](https://doi.org/10.5281/zenodo.24628735)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC--BY--ND--4.0-161b22?style=flat-square&labelColor=0d1117)](NOTICE)

Independent systems builder in Risør, Norway.  
I design deterministic software and hardware gates that keep cheap, reversible computation (`0.00 V DC`) strictly separated from irreversible physical, financial, and legal action (`5.00 V DC`).

![Consequence Gate Pipeline](assets/sololys-gateway.svg)

---

## I. The Five-Stage Spine Around `(0,0)`

This profile sits at `(0,0)` as the index across five separated stages, moving from prose and open derivations down to formal contracts, executable gates, and cryptographic provenance seals:

| Stage | Repository | Role | Direct Entry |
| :--- | :--- | :--- | :--- |
| **1 · Word** | **[`skrivevaerelset`](https://github.com/sololys/skrivevaerelset)** | Books, monographs, and legal-philosophical essays (Norwegian) | [`03_FERDIGE_BOKER_PDF/`](https://github.com/sololys/skrivevaerelset/tree/main/03_FERDIGE_BOKER_PDF) |
| **2 · Draft** | **[`epistemic-architectures-notes`](https://github.com/sololys/epistemic-architectures-notes)** | Working derivations, counterexamples, and test scripts in progress | [`notes/`](https://github.com/sololys/epistemic-architectures-notes/tree/main/notes) |
| **3 · Rule** | **[`epistemic-architectures`](https://github.com/sololys/epistemic-architectures)** | Formal gate specifications, transition rules, and standalone verifiers | [`L1_LAW/`](https://github.com/sololys/epistemic-architectures/tree/main/L1_LAW) · [`L2_GATE/`](https://github.com/sololys/epistemic-architectures/tree/main/L2_GATE) |
| **4 · Gate** | **[`ky-rox-public-demonstrators`](https://github.com/sololys/ky-rox-public-demonstrators)** | Zero-dependency Python (`stdlib`) and synthesizable `205 B` SystemVerilog RTL gates | [`run_demo.py`](https://github.com/sololys/ky-rox-public-demonstrators/blob/main/run_demo.py) · [`L2_GATE/`](https://github.com/sololys/ky-rox-public-demonstrators/tree/main/L2_GATE) |
| **5 · Seal** | **[`monolitt`](https://github.com/sololys/monolitt)** | Constellation map and `SHA-256` provenance seals across public and private chambers | [`verify_monolith_seals.py`](https://github.com/sololys/monolitt/blob/main/verify_monolith_seals.py) |

---

## II. Systems, Silicon & Formal Kernels

Multi-substrate implementations where every consequence path is verified bit-for-bit (`XOR == 0`) without floating-point arithmetic:

| Repository | Substrates | Focus | Direct Entry |
| :--- | :--- | :--- | :--- |
| **[`carbon-bench`](https://github.com/sololys/carbon-bench)** | `C11 · C++17 · Rust · RTL · AVR · Py` | **23 standalone fracture tests:** arithmetic bugs, overflows, and timing traps caught and welded shut (`iCE40UP5K` STA & benchtop HIL) | [`Makefile`](https://github.com/sololys/carbon-bench/blob/main/Makefile) · [`Cell 23 (512B)`](https://github.com/sololys/carbon-bench/tree/main/23_etor_rawpacket_512b_c11_rust_rtl) |
| **[`omega-gate-qnx`](https://github.com/sololys/omega-gate-qnx)** | `C11 · QNX 8.0 · SystemVerilog` | Fixed-priority `/dev/omega_gate` resource manager on **QNX Neutrino 8.0** (`x86_64` & `aarch64le`) with `CLOCK_MONOTONIC` deadlines | [`src/`](https://github.com/sololys/omega-gate-qnx/tree/main/src) · [`rtl/`](https://github.com/sololys/omega-gate-qnx/tree/main/rtl) |
| **[`Brahman.1`](https://github.com/sololys/Brahman.1)** | `C11 · SystemVerilog · Python` | Core realization architecture, $\mathrm{GF}(2^8)$ syndrome checking, canonical schemas, and hardware RTL | [`01_HARDWARE_RTL/`](https://github.com/sololys/Brahman.1/tree/main/01_HARDWARE_RTL) · [`02_ALGEBRA/`](https://github.com/sololys/Brahman.1/tree/main/02_ALGEBRA) |
| **[`rosetta-omni-codex`](https://github.com/sololys/rosetta-omni-codex)** | `C11 · SystemVerilog · Python` | `OMNI v0.1` formal realization grammar, fail-closed typechecker, and cross-domain structural invariants | [`src/`](https://github.com/sololys/rosetta-omni-codex/tree/main/src) · [`rtl/`](https://github.com/sololys/rosetta-omni-codex/tree/main/rtl) |
| **[`KOSMOS`](https://github.com/sololys/KOSMOS)** | `C11 · SystemVerilog · Python` | Symplectic 3D `(q, p)` phase-space geometry, discrete de Rham complexes, and pole-safe curvilinear operators | [`CORE/`](https://github.com/sololys/KOSMOS/tree/main/CORE) · [`RTL/`](https://github.com/sololys/KOSMOS/tree/main/RTL) |
| **[`RTDRA`](https://github.com/sololys/RTDRA)** | `Python · Schemas` | Real-time deterministic routing, exact rational ($\mathbb{Q}$) energy budgets, and `205 B` witness capsules | [`engines/`](https://github.com/sololys/RTDRA/tree/main/engines) · [`tests/`](https://github.com/sololys/RTDRA/tree/main/tests) |

---

## III. Domain Consequence Gates

| Repository | Substrates | Focus | Direct Entry |
| :--- | :--- | :--- | :--- |
| **[`gscx-battery-energy-network`](https://github.com/sololys/gscx-battery-energy-network)** | `C11 · SystemVerilog · Python` | Electrochemical storage, nitrogen buffer balances, and `50 Hz` thermal/frequency interlocks | [`c11/`](https://github.com/sololys/gscx-battery-energy-network/tree/main/c11) · [`rtl/`](https://github.com/sololys/gscx-battery-energy-network/tree/main/rtl) |
| **[`femos-biomimetic-nitrogenase`](https://github.com/sololys/femos-biomimetic-nitrogenase)** | `Python · SystemVerilog` | Biomimetic Fe-Mo-S catalytic stoichiometry, struvite crystallization, and sub-3-bar reactor gates | [`rtl/`](https://github.com/sololys/femos-biomimetic-nitrogenase/tree/main/rtl) · [`PROTOKOLL_FE_MO_S.md`](https://github.com/sololys/femos-biomimetic-nitrogenase/blob/main/PROTOKOLL_FE_MO_S.md) |
| **[`ky-rox-finans-gate`](https://github.com/sololys/ky-rox-finans-gate)** | `Python` | Exact integer-unit settlement (`0 float`), dual-clock `HOLD` timeouts, and `SHA-256` + `Ed25519` receipts | [`gate_core.py`](https://github.com/sololys/ky-rox-finans-gate/blob/main/gate_core.py) · [`CLAIM_BOUNDARY.md`](https://github.com/sololys/ky-rox-finans-gate/blob/main/CLAIM_BOUNDARY.md) |

---

## Engineering Contract

- **Exact arithmetic (`0 float`):** Consequence gates, thresholds, and clocks use exact integers, fixed-point, or reduced rationals (`fractions.Fraction`), never IEEE-754 floating-point or wall-clock seconds.
- **Fail-closed actuation (`KILL > HOLD > OPEN`):** `HOLD` is the resting phase space (`0.00 V DC`); `KILL` severs coupling to the control loop (`0.00 V DC`). Elapsed time never auto-authorizes transition to `OPEN` (`5.00 V DC`), which requires passing every boundary check plus an explicit external witness (`W_ext`).
- **Evidence boundary (`INSPIRED_BY != IMPLEMENTS != PROVES`):** Public repositories deliver deterministic software (`L1`), FPGA synthesis and static timing analysis (`L1.5`), and benchtop hardware-in-the-loop receipts (`L2a`) — not certified field plants. Software `SHA-256` ledgers are append-only hash chains, not physical WORM media.

---

## Verify Locally (Zero External Packages)

Run the standalone Python gate demonstrator (`Python 3.10+` standard library only):

```bash
git clone https://github.com/sololys/ky-rox-public-demonstrators.git
cd ky-rox-public-demonstrators
python3 run_demo.py
```

Or run the full 23-cell multi-substrate fracture suite (`gcc`, `g++`, `rustc`, `iverilog`, `yosys`, `nextpnr-ice40`, `python3`):

```bash
git clone https://github.com/sololys/carbon-bench.git
cd carbon-bench
make verify-all
```

---

[ORCID `0009-0006-0431-6637`](https://orcid.org/0009-0006-0431-6637) · [Zenodo Archive](https://doi.org/10.5281/zenodo.24628735) · [`LICENSE`](LICENSE) · [`NOTICE`](NOTICE) · [`CONTRIBUTING.md`](CONTRIBUTING.md)
