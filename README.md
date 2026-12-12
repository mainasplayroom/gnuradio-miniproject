# GNU Radio Companion Signal Processing & AM/DSB-SC Modulation Mini-Project

Signal generation, Double-Sideband Suppressed-Carrier (DSB-SC) modulation/demodulation, and Amplitude Modulation (AM) experiments built and simulated in **GNU Radio Companion 3.10.x**.

## Project Overview

This repository contains flowgraphs, generated Python scripts, captured time/frequency plots, and the technical report exploring analog modulation techniques, coherent detection sensitivity, and envelope distortion.

### Key Experiments Covered
1. **Signal Generation & Verification (`part1_sine_verify`)** – Synthesis and time/spectrum verification of a 1 kHz sinusoidal test tone.
2. **DSB-SC Modulation & Demodulation (`dsbsc_lab1`, `dsbsc_lab2`)** – Carrier suppression, time-domain zero-crossing behavior, receiver spectra analysis, and coherent message recovery.
3. **Phase & Frequency Error Effects** – Analysis of local oscillator phase offset (including the 90° quadrature null effect) and frequency offset beat phenomena (50 Hz and 100 Hz beat notes).
4. **Conventional AM & Overmodulation** – Observation of envelope distortion when modulation index exceeds unity ($\mu > 1$).

---

## Repository Structure

```text
gnuradio-miniproject/
├── flowgraphs/
│   ├── part1_sine_verify.grc       # 1 kHz sine wave verification flowgraph
│   ├── part1_sine_verify.py        # Generated Python script for Part 1
│   ├── dsbsc_lab1.grc              # DSB-SC modulation & coherent demodulation flowgraph
│   ├── dsbsc_lab1.py               # Generated Python script for Lab 1
│   └── dsbsc_lab2.grc              # Phase/frequency offset & AM modulation experiments
├── figures/
│   ├── The GNU Radio 3.10.x version output.png
│   ├── The running 1 kHz sine wave.png
│   ├── fig02_part2_flowgraph.png
│   ├── fig03_part2_time_and_spectrum.png
│   ├── fig04_part2_zero_crossing_zoom.png
│   ├── fig05_part3_receiver_spectra.png
│   ├── fig06_part3_recovered_message.png
│   ├── fig06b_part4_quadrature_null_90deg.png
│   ├── fig07_part4_phase_error_plot.png
│   ├── fig08_part5_beat_50Hz.png
│   ├── fig08_part5_beat_100Hz.png
│   └── fig09_part6_overmodulated_AM.png
├── Final Report.pdf                # Full technical report and analysis
└── .gitignore
