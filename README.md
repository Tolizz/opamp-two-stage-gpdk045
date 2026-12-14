# Two-Stage Miller-Compensated CMOS Op-Amp (GPDK045, 1 V)

A low-power two-stage operational amplifier designed and verified in **Cadence Virtuoso** (Spectre, ADE Explorer) on the **Cadence GPDK045** 45 nm generic process.
Designed for the *Electronics III* course, Aristotle University of Thessaloniki (2026).

**Highlights:** 53.5 dB open-loop gain, 6.6 MHz GBW, 56.6° phase margin and 48 µA supply current at 1 V. Every spec passes across PVT corners and in 200-sample Monte Carlo runs (100 % yield).

![Op-amp schematic](docs/img/opamp_schematic.png)

## Specifications and results

The op-amp drives a 4 pF load from a 1 V supply. Tests use a unity-gain buffer with the input common mode at 0.8 V.

| Parameter | Spec | Min | Typical (TT, 27 °C) | Max |
| --- | --- | --- | --- | --- |
| Open-loop gain A0 | ≥ 30 dB | 51.18 dB | 53.45 dB | 54.06 dB |
| Gain-bandwidth (GBW) | ≥ 500 kHz | 4.90 MHz | 6.63 MHz | 8.21 MHz |
| Phase margin | ≥ 45° | 49.2° | 56.6° | 64.7° |
| Supply current Isup | ≤ 50 µA | 47.23 µA | 48.24 µA | 49.57 µA |
| Offset (systematic) | < 20 mV | 2.90 mV | 3.54 mV | 5.04 mV |
| Slew rate | ≥ 1 V/ms | 3.12 V/µs | 3.78 V/µs | 4.61 V/µs |

Min and max cover the FF and SS process corners at −40 °C and 125 °C.

![ADE Explorer results](docs/img/pvt_results.png)

## Architecture

- **Stage 1:** NMOS differential pair (NM0/NM1) with a PMOS current-mirror active load (PM0/PM1) and an NMOS tail current source (NM2).
- **Stage 2:** PMOS common-source amplifier (PM4) with an NMOS current-sink load (NM3).
- **Compensation:** Miller capacitor Cc ≈ 2 pF (MIM cap) between the first-stage output and the output node.
- **Bias:** an external reference current into the diode-connected NM4, mirrored to NM2 and NM3.

All transistors use L = 1 µm and unit W = 5 µm. Device ratios are set with the multiplier `m`.

| Instance | Role | Type | m | Total W | Drain current |
| --- | --- | --- | --- | --- | --- |
| NM0, NM1 | Input differential pair | NMOS | 10 | 50 µm | 4 µA each |
| PM0, PM1 | Active load (current mirror) | PMOS | 16 | 80 µm | 4 µA each |
| NM2 | Tail current source | NMOS | 2 | 10 µm | 8 µA |
| PM4 | Second-stage driver | PMOS | 30 | 150 µm | 32 µA |
| NM3 | Second-stage current sink | NMOS | 8 | 40 µm | 32 µA |
| NM4 | Bias reference (diode) | NMOS | 1 | 5 µm | 4 µA |
| C0 | Miller compensation | MIM cap | 53 | 5.6 × 5.6 µm unit | ≈ 2 pF |

### Design flow (hand calculations)

1. **Cc:** for a 60° phase margin Cc > 0.22·CL = 0.88 pF; 2 pF was chosen for margin.
2. **Tail current:** the slew-rate spec alone needs only nA, so I5 = 8 µA was set for speed and matching.
3. **Input pair:** gm1 = 2π·GBW·Cc ≈ 250 µS for a 20 MHz target GBW, giving (W/L)1,2 ≈ 50.
4. **Active load:** (W/L)3,4 ≈ 75 keeps V_SG3 ≈ |Vthp| + 50 mV, leaving room for the input common-mode range.
5. **Second stage:** gm6 ≥ 10·gm1 pushes the output pole out. I6 = 32 µA was set by the slew rate. (W/L)6 = 150 was enough for PM > 45°.
6. **Tail source and mirrors:** V_DS5,sat < 0.15 V gives (W/L)5 ≥ 4.6, so 10 was used. NM3 and NM4 are scaled from NM2 by their current ratios.

The full derivation (in Greek) is in [`docs/opamp_report_gr.pdf`](docs/opamp_report_gr.pdf).

## Verification

**Testbench:** the op-amp is wired as a unity-gain follower with CL = 4 pF. An `iprobe` breaks the loop for the `stb` analysis. A transient pulse measures the slew rate, and a DC operating point gives the offset and supply current.

![Testbench](docs/img/testbench.png)

**PVT:** TT/FF/SS corners from −40 °C to 125 °C.

| | |
| --- | --- |
| ![A0 and GBW vs temperature](docs/img/a0_gbw_vs_temp.png) | ![PM and Isup vs temperature](docs/img/pm_isup_vs_temp.png) |
| ![Offset and SR vs temperature](docs/img/offset_sr_vs_temp.png) | |

**Monte Carlo (200 samples, offset):** yield is 100 % in every run.

| Run | Mean | Std. dev. |
| --- | --- | --- |
| Process only | 3.54 mV | 114 µV |
| Process + mismatch (27 °C) | 3.55 mV | 321 µV |
| Mismatch, TT 27 °C | 3.54 mV | 342 µV |
| Mismatch, FF 125 °C | 4.92 mV | 320 µV |
| Mismatch, SS −40 °C | 2.95 mV | 393 µV |

Even at mean + 3σ the offset stays below 5 mV, far under the 20 mV spec.

![Monte Carlo, process + mismatch](docs/img/monte_carlo/process_mismatch.png)

More histograms are in [`docs/img/monte_carlo`](docs/img/monte_carlo).

## Repository layout

```
cadence/opamp2026/     Virtuoso library (OpenAccess)
  opamp/               op-amp schematic + symbol
  opamp_tb/            testbench schematic + ADE Explorer (maestro) setup
docs/
  opamp_report_gr.pdf  design report (Greek)
  img/                 schematics, PVT and Monte Carlo plots
```

## Opening the design

You need Cadence Virtuoso IC6.1.8 (or newer) with GPDK045 installed. The PDK itself is not included.

1. Copy `cadence/opamp2026` into your Virtuoso work area.
2. Add it to `cds.lib`:
   ```
   DEFINE opamp2026 ./opamp2026
   ```
3. Open `opamp2026 / opamp_tb / maestro` to rerun the PVT corners and the Monte Carlo analysis. Update the model file paths to match your PDK installation.

## Tools

Cadence Virtuoso IC6.1.8 · Spectre · ADE Explorer · GPDK045
