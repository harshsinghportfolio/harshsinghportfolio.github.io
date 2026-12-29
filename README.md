# Harsh Singh — DFT & VLSI Engineering Portfolio

Personal engineering portfolio focused on Design for Testability (DFT), semiconductor test engineering, digital logic and verification.

Portfolio: https://harshsinghportfolio.github.io/

## DFT projects

| Project | Technical focus | Project page | Source repository |
|---|---|---|---|
| Scan Chain, Fault & Vector Collapsing | 4-bit scan chain, stuck-at fault equivalence, vector collapsing, ATPG | [Project details](https://harshsinghportfolio.github.io/scan-chain-fault-collapsing.html) | [GitHub](https://github.com/harshsinghportfolio/dft-scan-chain-fault-vector-collapsing) |
| Scan Sequence Compaction & ATPG | 6-bit scan chain, scan-sequence optimization, ATPG and sequential fault simulation | [Project details](https://harshsinghportfolio.github.io/scan-sequence-atpg.html) | [GitHub](https://github.com/harshsinghportfolio/dft-scan-sequence-atpg-compaction) |

Tools: Verilog, Python, Linux/Ubuntu and Cadence Genus/Modus workflow (licensed run pending). Both Icarus Verilog RTL simulations are verified on Ubuntu GitHub Actions. Reference fault-model scores are separate from fault-free RTL sequence pass rates.

## Verified simulation evidence

| DFT project | RTL clocks passed | State / scan-out mismatches | Python modeled fault coverage | Waveform and score |
|---|---:|---:|---:|---|
| 4-bit Fault & Vector Collapsing | 24/24 (100%) | 0 | 34/36 (94.44%) | [Waveform](fault-collapsing-waveform.svg) · [Score report](https://github.com/harshsinghportfolio/dft-scan-chain-fault-vector-collapsing/blob/main/waveform_report.json) |
| 6-bit Scan Sequence & ATPG | 31/31 (100%) | 0 | 48/48 (100%) | [Waveform](sequence-atpg-waveform.svg) · [Score report](https://github.com/harshsinghportfolio/dft-scan-sequence-atpg-compaction/blob/main/waveform_report.json) |

Actual VCD traces, simulator logs and verification reports are also available in the individual repositories. No licensed Cadence Modus execution is claimed.

## Website

An interactive semiconductor-inspired 3D world built with HTML, CSS and JavaScript. Navigate using the stations, map, camera controls and guided tour. The downloadable public résumé omits my personal mobile number.

## ChipSetU

[Early-stage ChipSetU learning-platform prototype](https://chipsetu.netlify.app/).

## Contact

- Email: harshsinghengr@gmail.com
- LinkedIn: https://www.linkedin.com/in/harshsinghengr/
