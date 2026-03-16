# Timing Side-Channel Leakage in Quantum-Control Firmware
### Cross-Framework Analysis: STM32 · Google Cirq · IBM Qiskit · Xanadu PennyLane

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://python.org)
[![Colab](https://img.shields.io/badge/Run%20in-Google%20Colab-orange?logo=googlecolab)](https://colab.research.google.com)
[![Cirq](https://img.shields.io/badge/Google-Cirq%201.6-4285F4?logo=google)](https://quantumai.google/cirq)
[![Qiskit](https://img.shields.io/badge/IBM-Qiskit%202.x-6929C4?logo=ibm)](https://qiskit.org)
[![PennyLane](https://img.shields.io/badge/Xanadu-PennyLane-black)](https://pennylane.ai)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Overview

Quantum computers rely on **classical embedded microcontrollers** — specifically STM32-class processors — to sequence the control pulses that drive qubits. If the timing of that firmware depends on a secret value (such as a measurement outcome), an attacker with a logic analyzer can recover that secret purely from timing observations. This is a **classical side-channel attack on the quantum control plane** — not on the qubit itself.

This repository presents a simulation-based investigation of timing side-channel leakage across four quantum software frameworks:

| # | Framework | Vendor | Scheduling Mechanism |
|---|-----------|--------|----------------------|
| 1 | **STM32 Synthetic** | Baseline | Op-class sequencer (100 MHz clock) |
| 2 | **Google Cirq** | Google Quantum AI | `cirq.Moment`-level scheduling |
| 3 | **IBM Qiskit** | IBM Research | `InstructionDurations` per-gate timing |
| 4 | **Xanadu PennyLane** | Xanadu | `QNode` operation scheduling |

The core finding: **timing side-channel leakage is framework-agnostic**. The same attack succeeds across all four frameworks under identical simulation conditions. Constant-time padding is an effective countermeasure in every case.

---

## Why This Research Matters

### The Threat is Real and Overlooked

The quantum security community has focused almost exclusively on qubit-layer threats — decoherence, gate errors, and quantum error correction. The **classical control plane has been left largely unexamined**. Yet every quantum computer deployed today runs classical firmware to sequence its operations, and that firmware is written by engineers who may not be aware of side-channel attack principles.

### Timing Attacks Are Proven and Practical

Timing side-channel attacks have a long, well-documented history in classical cryptography. The RSA timing attack (Kocher, 1996), cache-timing attacks on AES, and branch-prediction attacks on TLS implementations all share the same root cause: **execution time that depends on a secret value**. Quantum control firmware faces exactly the same vulnerability class.

An attacker requires only:
- Physical or logical access to observe timing signals (a logic analyzer or oscilloscope)
- Knowledge that secret-dependent branching occurs after measurement operations
- A sufficient number of timing traces (this study: N = 1,200)

### The Attack Surface is Wider Than One Vendor

By demonstrating the vulnerability in STM32 synthetic firmware, Google Cirq, IBM Qiskit, and Xanadu PennyLane under identical conditions, this work establishes that the threat is not an artifact of one implementation — it is a **structural property of any quantum control firmware that does not follow constant-time programming practice**. This has implications for every quantum hardware vendor and every developer writing quantum firmware today.

### Constant-Time Padding Works — But Must Be Deliberately Applied

The padded firmware design — which always executes to worst-case time regardless of the secret — reduces Cohen's d from ~14.77 to near zero, drops mutual information by over 97%, and brings classifier accuracy to chance (≈ 0.50) across all four frameworks. This is the same constant-time programming principle used in cryptographic libraries. The lesson: **quantum firmware engineers need to be aware of it and apply it explicitly**.

### A Foundation for Future Hardware Validation

All results in this study are simulation-based with deliberately planted leakage. This is intentional — it establishes a clean, reproducible baseline before hardware noise, crosstalk, and real-world scheduler behavior are introduced. Future work validating these findings on real STM32 hardware and connecting to Qiskit Pulse and QUA will build directly on this foundation.

---

## Repository Structure

```
quantum-firmware-side-channel/
│
├── README.md
│
├── notebooks/
│   ├── cell_1_setup.py               # Install · Drive mount · Shared config & helpers
│   ├── cell_2_stm32_baseline.py      # STM32 synthetic baseline (original work)
│   ├── cell_3_google_cirq.py         # Google Cirq extension
│   ├── cell_4_ibm_qiskit.py          # IBM Qiskit extension
│   ├── cell_5_old_compare.py         # (superseded — see cell_7)
│   ├── cell_6_pennylane.py           # Xanadu PennyLane extension
│   └── cell_7_compare_summary.py     # Cross-framework comparison + summary tables
│
├── figures/                          # Auto-generated by Colab → saved to Google Drive
│   ├── stm32_fig1_leaky_distribution.png
│   ├── stm32_fig2_padded_distribution.png
│   ├── stm32_fig3_metrics_bar.png
│   ├── stm32_combined.png
│   ├── cirq_fig4_leaky_distribution.png
│   ├── cirq_fig5_padded_distribution.png
│   ├── cirq_fig6_metrics_bar.png
│   ├── cirq_combined.png
│   ├── qiskit_fig7_leaky_distribution.png
│   ├── qiskit_fig8_padded_distribution.png
│   ├── qiskit_fig9_metrics_bar.png
│   ├── qiskit_combined.png
│   ├── pennylane_fig11_leaky_distribution.png
│   ├── pennylane_fig12_padded_distribution.png
│   ├── pennylane_fig13_metrics_bar.png
│   ├── pennylane_combined.png
│   ├── fig14_cross_framework_4fw_comparison.png
│   └── fig15_summary_tables.png
│
└── data/                             # Auto-generated CSVs and JSONs
    ├── stm32_traces.csv
    ├── cirq_traces.csv
    ├── qiskit_traces.csv
    ├── pennylane_traces.csv
    ├── cirq_metrics.json
    ├── qiskit_metrics.json
    ├── pennylane_metrics.json
    ├── master_all_frameworks_summary.csv
    └── master_metrics_4fw.json
```

---

## Simulation Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `N_TRACES` | 1,200 | 600 per class (secret = 0 / secret = 1) |
| `CLK_MHZ` | 100 MHz | Clock quantization (10 ns resolution) |
| `JITTER_US` | 0.481 µs | Gaussian scheduler jitter σ — calibrated to baseline |
| `SECRET_DELAY_US` | 7.0 µs | Secret-dependent delay injected after MEAS operations |
| `RNG_SEED` | 42 | Fixed seed for reproducibility |

### Gate Duration Map (shared across all frameworks)

| Gate | Duration | Corresponds To |
|------|----------|----------------|
| X | 20 µs | Pauli-X / bit-flip gate |
| Y | 20 µs | Pauli-Y gate |
| Z | 10 µs | Pauli-Z / phase gate |
| MEAS | 40 µs | Measurement operation |
| WAIT | 10 µs | Timing barrier / identity |

### Canonical 7-Operation Sequence

```
X → Y → MEAS → Z → WAIT → X → MEAS
```

Base execution time: **160 µs** (secret = 0) / **174 µs** (secret = 1, leaky firmware)

---

## Leakage Metrics

Three standard side-channel metrics are computed for each framework and firmware design:

| Metric | Description | Exploitable Threshold |
|--------|-------------|----------------------|
| **Cohen's d** | Distribution separation between secret=0 and secret=1 timing | d > 1.0 (large effect) |
| **Mutual Information (MI)** | Information about the secret contained in timing (bits) | MI > 0 bits |
| **Classifier Accuracy** | Threshold classifier ability to recover secret from one trace | Acc > 0.5 (above chance) |

---

## Key Results

### Leaky Firmware — All Frameworks Fully Exploitable

| Framework | Cohen's d | MI (bits) | Classifier Acc |
|-----------|-----------|-----------|----------------|
| STM32 (Baseline) | ~14.77 | 1.000 | 1.000 |
| Google Cirq | ~14.77 | 1.000 | 1.000 |
| IBM Qiskit | ~14.77 | 1.000 | 1.000 |
| Xanadu PennyLane | ~14.77 | 1.000 | 1.000 |

A classifier achieves **100% secret recovery accuracy** across all four frameworks. The 7 µs secret-dependent delay produces distributions with no overlap under 0.481 µs jitter.

### Padded Firmware — Constant-Time Countermeasure Effective

| Framework | Cohen's d | MI (bits) | Classifier Acc | d Reduction |
|-----------|-----------|-----------|----------------|-------------|
| STM32 (Baseline) | ~0.033 | ~0.021 | ~0.523 | ~99.8% |
| Google Cirq | ~0.021 | ~0.022 | ~0.508 | ~99.9% |
| IBM Qiskit | ~0.086 | ~0.035 | ~0.512 | ~99.4% |
| Xanadu PennyLane | ~0.033 | ~0.021 | ~0.510 | ~99.8% |

Constant-time padding reduces Cohen's d by **≥ 99%** and brings classifier accuracy to near-chance in all cases.

---

## How to Run

### 1. Open in Google Colab

Upload the notebook cells in order into a new Colab notebook, or open directly:

```
File → New Notebook → paste each cell in sequence
```

### 2. Run Cells in Order

```
Cell 1 → Setup (run first every session)
Cell 2 → STM32 Baseline
Cell 3 → Google Cirq
Cell 4 → IBM Qiskit
Cell 6 → Xanadu PennyLane
Cell 7 → Cross-Framework Comparison + Summary Tables
```

> **Note:** Cell 7 requires Cells 1–4 and 6 to have been run in the same session. All variables are shared across cells.

### 3. Outputs

All figures (300 DPI PNG) and data files (CSV, JSON) are automatically saved to:

```
Google Drive → MyDrive/QuantumFirmwareSideChannel/
    figures/    ← 18 publication-ready figures
    data/       ← trace CSVs + metrics JSONs
```

---

## Novelty and Contributions

1. **New threat framing:** Quantum-control firmware as a timing side-channel attack surface. Prior quantum security work focuses on the qubit layer; this work targets the classical control plane.

2. **STM32 as the attack target:** The classical embedded processor — not the qubit — is where the vulnerability lives.

3. **Framework-agnostic demonstration:** The same leakage pattern is reproduced across four independent quantum software frameworks from three major vendors (IBM, Google, Xanadu) under identical simulation conditions.

4. **Standard side-channel metrics applied to quantum firmware:** Cohen's d, mutual information, and threshold classifier accuracy are applied to quantum firmware scheduling — a new combination in this context.

5. **Constant-time countermeasure validated:** Worst-case padding reduces leakage by ≥ 99% across all frameworks.

---

## Limitations

- All results are **simulation-based**. Leakage is planted by construction rather than discovered from real hardware.
- Real STM32 firmware validation is planned as future work.
- Testing against hardware-connected Qiskit Pulse and QUA backends is planned as future work.
- The attack model assumes the attacker can observe timing with sufficient resolution (≤ 0.481 µs). Higher jitter environments would require a larger secret-dependent delay to remain exploitable.

---

## Future Work

- [ ] Validate on real STM32 microcontroller firmware
- [ ] Test against hardware-connected Qiskit Pulse (IBM Quantum cloud)
- [ ] Test against QUA (Quantum Machines)
- [ ] Extend to multi-qubit gate sequences
- [ ] Evaluate noise injection and randomized scheduling as alternative countermeasures
- [ ] Extend secret model beyond binary (single-bit) to multi-bit secrets
- [ ] Analyze countermeasure overhead vs. leakage reduction tradeoff

---

## Related Work

- Kocher, P. (1996). *Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems.* CRYPTO 1996.
- Alexander, T. et al. (2020). *Qiskit Pulse: Programming Quantum Computers Through the Cloud with Pulses.* Quantum Science & Technology.
- Quantum Machines. *QUA — Universal Quantum Instruction Set.*
- Bergholm, V. et al. (2018). *PennyLane: Automatic Differentiation of Hybrid Quantum-Classical Computations.*

---

## License

MIT License — see [LICENSE](LICENSE) for details.
