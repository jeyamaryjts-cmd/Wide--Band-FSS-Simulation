# Wide--Band-FSS-Simulation
Wide-band Frequency Selective Surface (FSS) simulation and analysis.
Design Overview

The FSS unit cell is a dual-sided, single-layer design that achieves a massive fractional bandwidth by exciting and merging multiple resonances.

Material Properties
Substrate: FR4 
Permittivity : 4.4
Loss Tangent: 0.018
Thickness: 1.6 mm

Unit Cell Dimensions
The compact unit cell measures 10 mm x 10 mm.
Top Side: A simple circular ring with an inner radius of 4.2 mm and an outer radius of 4.5 mm.
Backside: A combined conductive element consisting of:
A circular ring (Inner radius: 3.5 mm, Outer radius: 4.5 mm).
A central square-shaped element (3.5 mm x 3.5 mm).
Four perpendicular connecting arms (Width: 0.5 mm).

Performance SummaryStop-Band Range: 6.3 GHz to 16.3 GHz (at the -10 dB level).
Resonance Points: Primary resonances are excited at approximately 6.5 GHz and 14 GHz.
Stability: Exhibits a highly stable frequency response for both TE and TM polarizations.

Design EvolutionThe wide-band response was achieved through a 4-step process:
Step 1: Top circular ring (Resonance near 7 GHz).
Step 2: Addition of backside square element (High-frequency resonance at ~19 GHz).
Step 3: Addition of backside circular ring (Merged resonance near 9 GHz).
Step 4: Connecting backside elements via four arms to finalize the wide-band response (Final range: 6.3–16.3 GHz).

ReferenceBashiri, M., Ghobadi, Ch., Nourinia, J., & Majidzadeh, M. (2018). "An explicit single-layer frequency selective surface design with wide stop band frequency response." International Journal of Microwave and Wireless Technologies. https://doi.org/10.1017/S1759078718000260.
