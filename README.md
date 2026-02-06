# Single-Stage Operational Amplifier – Schematic & AC Analysis

This repository presents the schematic-level design and AC (frequency
domain) analysis of a single-stage operational amplifier implemented
using Cadence Virtuoso. The project focuses on circuit topology,
biasing, and small-signal behavior without physical layout
implementation.

## Project Overview
A single-stage operational amplifier is a fundamental analog building
block used to study differential amplification and frequency response.
In this project, the op-amp is designed at schematic level to analyze
gain and bandwidth characteristics using AC analysis.

The objective is to understand the core analog concepts before moving
to layout and post-layout analysis in advanced designs.

## Architecture
The single-stage op-amp consists of:
- Differential input pair (NMOS)
- Active load implemented using PMOS current mirror
- Tail current source for biasing
- Bias network to establish proper operating point

This architecture provides moderate voltage gain and is well-suited
for studying small-signal behavior.

## Design Flow Covered
The following steps are implemented in this project:
- Schematic design of single-stage op-amp using Cadence Virtuoso
- Biasing and DC operating point verification
- AC analysis for frequency response evaluation

## Key Concepts Demonstrated
- Differential amplification
- Current mirror operation
- Biasing and operating point stability
- Small-signal voltage gain
- Frequency response and bandwidth
- Gain–bandwidth trade-off

## AC Analysis (Frequency Response)
AC analysis is performed to evaluate the small-signal behavior of the
op-amp. The following parameters are observed:
- Low-frequency voltage gain
- Gain roll-off with frequency
- -3 dB bandwidth

The AC response is analyzed using Bode plots to understand how the
amplifier behaves across frequency and to identify its limitations at
schematic level.

## Project Files
- `schematic.png` – Single-stage op-amp schematic
- `ac_response.png` – AC analysis (gain vs frequency) plot

## Tools Used
- Cadence Virtuoso


## Outcome
The single-stage op-amp schematic demonstrates expected gain and
frequency response characteristics. This project provides a strong
foundation in analog amplifier design and analysis.

## Future Work
- Custom layout implementation
- DRC/LVS verification
- Parasitic RC extraction
- Post-layout AC and transient analysis

## Applications
- Analog circuit design study
- Frequency response analysis
- Fou
