# Traffic Modeling and Queueing Analysis in a Smart Village Base Station

Discrete-event Monte Carlo simulation in MATLAB modeling priority-based traffic (`M/M/1/K/N/PNPN`) at a smart village base station and comparing it against a non-priority `FIFO` baseline[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span).

## Overview
- **Course:** Random Processes in Telecommunications (TE311/202)[span_3](start_span)[span_3](end_span)
- **Author:** Ahmed Mohammed Alhusayni (4405582)
- **Simulation Engine:** Discrete-Event Simulation (DES) with preemptive priority handling and tail-eviction protection for critical Class A traffic[span_4](start_span)[span_4](end_span).

## Base System Parameters
- **Service rate ($\mu$):** 100 packets/sec[span_5](start_span)[span_5](end_span)
- **Simulation horizon:** 150 seconds per run (`numRuns = 5` Monte Carlo replications)[span_6](start_span)[span_6](end_span)
- **Traffic split:** Class A (20%, with 25% critical surgery sub-priority), Class B (35%), Class C (45%)[span_7](start_span)[span_7](end_span)
- **Capacity sweeps:** Fixed $K = 20$ across $\lambda \in [10, 120]$ pkt/s, plus capacity comparison for $K \in \{10, 20, 50\}$ at $\lambda = 95$ pkt/s[span_8](start_span)[span_8](end_span)

## Evaluated Metrics
- Average queue waiting time ($W_q$) per priority class vs. plain FIFO[span_9](start_span)[span_9](end_span)
- Tower utilization ($\rho_{\text{sim}}$ vs. theoretical $\lambda/\mu$)[span_10](start_span)[span_10](end_span)
- Packet drop probability ($P_{\text{drop}}$) across arrival rates and buffer capacities $K$[span_11](start_span)[span_11](end_span)

## Repository Files
- `RandomProjectPlots.txt` — MATLAB discrete-event simulation and plotting script (can be renamed to `.m` for syntax highlighting)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)
- `56ab1be5-e6be-4e92-8c4d-d99ff0f387ab.jpeg` — Project cover image[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)
- `57733c9a-de1f-4649-87bf-e800e402962e.mov` — Project walkthrough video[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span)
