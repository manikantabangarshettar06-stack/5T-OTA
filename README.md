# 5T-OTA
Transistor-level design, hand analysis, and LTspice verification of a 1.8V 5-Transistor CMOS Operational Transconductance Amplifier (5T OTA) in 180 nm technology.

# 5-Transistor CMOS Operational Transconductance Amplifier (5T OTA) — 180 nm

Transistor-level design, small-signal analysis, and SPICE simulation of a single-ended **5-Transistor CMOS Operational Transconductance Amplifier (5T OTA)** implemented in a **180 nm CMOS process** ($V_{DD} = 1.8\text{ V}$) using **LTspice**.

---

## Overview & Architecture
The 5T OTA converts a differential input voltage ($V_{id} = V_{in+} - V_{in-}$) into a single-ended output current ($I_{out} = g_m V_{id}$) suitable for driving on-chip capacitive loads ($C_L = 1\text{ pF}$):
* **M1, M2 (NMOS Input Differential Pair):** Converts differential input voltage into differential small-signal currents.
* **M5, M6 (PMOS Current Mirror Load):** Performs active differential-to-single-ended conversion and doubles the effective transconductance compared to a passive resistive load.
* **M4 (NMOS Tail Current Source):** Biased at $I_{tail} = 40\ \mu\text{A}$ via a diode-connected reference transistor (**M3**) to reject common-mode input variations.

---

##  Transistor Sizing ($V_{DD} = 1.8\text{ V}$, $I_{tail} = 40\ \mu\text{A}$, $C_L = 1\text{ pF}$)

| Transistor | Role | Type | Length ($L$) | Width ($W$) | Bias Current ($I_D$) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **M1, M2** | Differential Input Pair | NMOS (`n180`) | $0.5\ \mu\text{m}$ | $5.0\ \mu\text{m}$ | $20\ \mu\text{A}$ |
| **M5, M6** | Active Current Mirror Load | PMOS (`p180`) | $0.5\ \mu\text{m}$ | $6.0\ \mu\text{m}$ | $20\ \mu\text{A}$ |
| **M3, M4** | Tail Current Source & Mirror | NMOS (`n180`) | $0.5\ \mu\text{m}$ | $4.5\ \mu\text{m}$ | $40\ \mu\text{A}$ |

---

## Hand-Calculated vs. Simulated Performance

| Parameter | Hand Calculation / Target | LTspice Simulated | Testbench Setup |
| :--- | :---: | :---: | :--- |
| **DC Output Voltage ($V_{out}$)** | $0.9\text{ V} - 1.2\text{ V}$ | **1.06 V** | `.op` at $V_{CM} = 0.9\text{ V}$ |
| **DC Differential Gain ($A_{dm}$)** | $\approx 38 - 40\text{ dB}$ | **37.5 dB** | `.ac dec 100 1k 1G` |
| **-3 dB Bandwidth ($f_{p1}$)** | $\approx 700\text{ kHz}$ | **643 kHz** | Open-loop AC sweep |
| **Unity-Gain Bandwidth (UGB)** | $\approx 50\text{ MHz}$ | **36 MHz** | $C_L = 1\text{ pF}$ |
| **Phase Margin (PM)** | $\ge 80^\circ$ | **86°** | Measured at $0\text{ dB}$ UGB |
| **Common-Mode Gain ($A_{cm}$)** | $-30.4\text{ dB}$ | **-31.0 dB** | Equal AC phase on both inputs |
| **CMRR (at 1 kHz)** | $\approx 68 - 70\text{ dB}$ | **68.5 dB** | $A_{dm\text{ (dB)}} - A_{cm\text{ (dB)}}$ |
| **Slew Rate ($\text{SR}^+ / \text{SR}^-$)** | $40\text{ V/}\mu\text{s}$ ($I_{tail}/C_L$) | **33.6 V/µs** | Unity-gain buffer ($0.6\text{ V} \to 1.2\text{ V}$ step, 10%–90%) |
| **Static Power Dissipation** | $144\ \mu\text{W}$ | **144 µW** | $1.8\text{ V} \times (40\ \mu\text{A} + 40\ \mu\text{A})$ |

---

## Key Design Insights & Observations
1. **Differential vs. Common-Mode Gain:** The tail node acts as an AC virtual ground for differential signals , whereas finite tail output resistance ($r_{o4}$) and channel-length modulation in the PMOS mirror ($r_{o5}, r_{o6}$) govern the non-zero common-mode gain ($A_{cm} \approx -\frac{1}{2g_{m5}r_{o4}}$).
2. **Single-Pole Dominance:** With $C_L = 1\text{ pF}$ dominating the output node and the mirror pole ($\omega_{p2} \approx g_{m5}/C_X$) pushed well past $300\text{ MHz}$, the 5T OTA achieves a near-ideal **86° phase margin** without requiring external compensation.
3. **Slew Rate Behavior:** Under large-signal steps, one input transistor steers the full $40\ \mu\text{A}$ tail current into or out of $C_L$. The 10%–90% measurement ($33.6\text{ V/}\mu\text{s}$) is slightly lower than the ideal $I_{tail}/C_L$ limit ($40\text{ V/}\mu\text{s}$) due to mirror gate charging and the exponential settling tail near the end of the transition.

---
---

---

## Schematic & Simulation Waveforms

### 1. LTspice Circuit Schematic
![5T OTA Schematic](circuit.png)

### 2. Differential Frequency Response (Gain & Phase Margin)
![Differential AC Bode Plot](diff.png)

### 3. Common-Mode Gain Response
![Common-Mode AC Response](common.png)

## Repository Contents
* `5ota.asc` — LTspice schematic with embedded 180 nm BSIM3v3 (Level 49) model parameters
* `README.md` — Design derivations, transistor sizing, and simulation results
* `circuit.png` — LTspice 5T OTA schematic capture
* `diff.png` — Differential frequency response (AC gain and phase margin)
* `common.png` — Common-mode frequency response



