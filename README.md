# High-Fidelity 3-Channel Hybrid Audio Mixer Amplifier

A simulation-based analog electronics project designing a 3-channel audio mixer pre-amplifier using a low-noise, hybrid JFET and Operational Amplifier topology in LTspice.

## Core Specifications
* **Inputs:** 3 independent audio channels (100 mV peak-to-peak each).
* **Passive Summing:** High-isolation resistor network combining channels to a single node with minor insertion loss (~91 mV at node).
* **Discrete JFET Stage:** Common-source JFET configuration handling low-noise initial pre-amplification and signal filtering.
* **Integrated Op-Amp Stage:** High-gain inverting amplifier stage utilizing negative feedback to scale the final output to ~366 mV (approx. 66x stage gain).
* **Frequency Range:** Fully stable across the entire audible spectrum (20 Hz to 20 kHz).

## Repository Contents
* `audio_mixer_preamp.asc`: Complete LTspice schematic circuit file.
* Visual verification plots capturing transient analysis, stage-by-stage voltage drops, and final phase relationships.

## Future Optimization Roadmap
* Transition the passive resistor mixer into an Active Summing Operational Amplifier configuration to achieve absolute channel isolation ("virtual ground" mixing).
* Integrate a per-channel active 2-Band Baxandall EQ tone control network for independent acoustic frequency equalization.
* Design a complementary Class-AB power stage to safely deliver current to a low-impedance (8 Ω) speaker load.
