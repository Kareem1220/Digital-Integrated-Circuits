# Digital Integrated Circuits Project
## Design & Analysis of a Low-Power Conditional Capture Flip-Flop (CCFF) in 32nm CMOS

This project designs, implements, and evaluates a **Conditional Capture Flip-Flop (CCFF)** in 32nm CMOS technology using **Electric VLSI**, targeting ≥20–30% clock power reduction over a conventional master–slave flip-flop.

---

## Project Overview

The core idea of the CCFF is **data-dependent control logic** — when the input data hasn't changed (D = Q), unnecessary internal switching is suppressed, statistically reducing dynamic power while maintaining acceptable timing and area overhead.

---

## Design Versions

### Old Design (`Old Design/`)
The initial CCFF schematic implementation.

| File | Description |
|---|---|
| `Old_SchematicDesign.jpg` | Gate-level schematic of the original CCFF |
| `Old_Simulation.jpg` | Pre-layout transient simulation waveforms |
| `Old_Power_Timing.jpg` | Power and timing analysis results |

### New Design (`New Design/`)
Revised CCFF with optimized control logic and improved power/area tradeoffs.

| File | Description |
|---|---|
| `Design_Code.jpg` | SPICE netlist / design code |
| `New_SchematicDesign.jpg` | Updated gate-level schematic |
| `New_Simulation.jpg` | Pre-layout simulation waveforms |
| `New_Power_Timing.jpg` | Updated power and timing results |

### Layout Design (`Layout Design/`)
Physical layout in Electric with post-layout simulation results.

| File | Description |
|---|---|
| `Layout_Design.jpg` | Full CMOS layout in 32nm technology |
| `Layout_Simulation.jpg` | Post-layout transient simulation |
| `Layout_Power_Timing.jpg` | Post-layout power and timing extraction |

---

## Post-Layout Simulation Results

| Metric | Value |
|---|---|
| Technology Node | 32nm LP CMOS |
| Supply Voltage (VDD) | 1.0 V |
| Clock Period | 20 ns |
| Load Capacitance | 50 fF |
| Clk-to-Q Delay (rise) | 25.5 ns |
| Clk-to-Q Delay (fall) | 25.1 ns |
| Total Dynamic Power | 1.434 µW |
| Clock Power | 1.434 µW |
| Temperature | 27°C |
| Simulation Method | Modified Trap |

---

## Tools Used

- **[Electric VLSI](https://www.gnu.org/software/electric/)** — Schematic entry and physical layout
- **LTspice / 32nm_LP.pm** — Pre and post-layout SPICE simulation
- **LaTeX (IEEE TCAS II template)** — Project report

---

## Reference Papers

1. K. Kang et al., *"Conditional Capture Flip Flop for Statistical Power Reduction"*, IEEE Trans. VLSI Systems, vol. 16, no. 10, Oct. 2008.
2. A. Mahmood et al., *"High Performance and Low Power Conditional Discharge Flip Flop"*, IEEE Trans. VLSI Systems, vol. 12, no. 5, May 2004.
3. S. Roy and S. C. Prasad, *"Low Power Pulse Triggered Flip Flop Design with Conditional Discharge Technique"*, VLSI Design & Communication Systems, vol. 5, no. 4, Aug. 2014.

---

## Files

| File | Description |
|---|---|
| `CCFF (1).jelib` | Electric library file (schematic + layout) |
| `CCFF_TCAS_II_Paper.tex` | IEEE TCAS II format LaTeX report |
| `ENCS333_IC_Project.docx` | Project specification document |
| `Project_document.txt` | Full project brief and deliverables |
| `Information.txt` | Simulation metrics and setup notes |
| `*.pdf` | Reference papers |
