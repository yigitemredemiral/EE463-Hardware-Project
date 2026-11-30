# RevG simulation and thermal analysis

Same flow as `analysis_RevF4`, with the RevG parts: IPP040N08NF2S (TO-220, VDMOS model fitted to the Infineon datasheet) in Q1/Q2/Q3,
Wurth 74439370330 inductor (L(I) = 33u/sqrt(1+(I/16)^2) from the datasheet curve, DCR 19.8 mOhm max), 11 nH hot loop and 15 nH gate loops
(TO-220 leads), and the RevG board copper with Q1/Q2 heatsinks as lumped nodes in `thermal.py`.
Loop gain: `frbXX.net` (= the FRA variants of gen.py with `.fra` instead of `.tran`), run with `LTspice -b`.
LTspice needs `LTC3895.sub` and `LT6654-1.25.sub` from the ADI library next to the netlists.

Scripts behind the final report (`reports/FinalReport`). Run from this folder with `OUT` set to an output folder.

1. `gen.py` – makes the netlist variants from `base.net` (steady state, light load, load/line step, start-up, overload, FRA) and runs LTspice in batch mode.
2. `analyze.py` – efficiency, ripple and loss breakdown → `results.json`.
3. `figs_circuit.py`, `fra_plot.py` – circuit figures, loop gain.
4. `th_export.py` (KiCad Python, board file as argument) – copper raster of the board → `cu.npz`, `cu.json`.
5. `figs_thermal.py` – 4-layer thermal model (`thermal.py`, `pcbmodel.py`): 5-minute and steady-state temperatures; DC current flow (`irdrop.py`).
6. `make_values.py` – all numbers used in the report → `values.tex`.
