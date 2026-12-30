# Project Figures

The figures below document the experimental ball-and-plate platform, controller design, fuzzy supervisor, and experimental evaluation. Links open the original vector PDF files. Experimental observations refer to the displayed test conditions.

## Experimental platform and modeling

1. [Experimental setup](Figure_01.pdf) — Photograph identifying the plate, touchscreen, ball, servo motors, linkages, Arduino, wiring, and power supply.
2. [Control-system architecture](Figure_02.pdf) — Three-layer arrangement of the physical device, controller layer, and fuzzy supervisory layer, with their information flows.
3. [Device geometry](Figure_03.pdf) — Three-dimensional and side views illustrating the plate, pivot, servo arms, linkages, and angular variables.
4. [Open-loop trajectory](Figure_04.pdf) — Comparison of the modeled and measured ball paths after release from a corner with both servos at the same angle.

## Controllers and neural approximations

5. [Individual-controller residence times](Figure_05.pdf) — PID, state-feedback (SF), and integral sliding-mode control (ISMC) compared across nine initial or disturbance conditions; the dashed line marks the 60-second test duration.
6. [MLP controller structure](Figure_06.pdf) — Four inputs, two hidden layers of 16 ReLU units, and two outputs representing servo commands.
7. [MLP training curves](Figure_07.pdf) — Training and validation mean-squared errors for the PID, SF, and ISMC networks, displayed on a logarithmic loss scale.
8. [Individual-controller trajectories](Figure_08.pdf) — Measured ball paths for the original controllers and their MLP versions; samples are colored by speed.

## Fuzzy supervisor and stability analysis

9. [Fuzzy-supervisor architecture](Figure_09.pdf) — The computer calculates controller weights from state information received from the Arduino; the Arduino evaluates and blends the controller outputs.
10. [Fuzzy inputs over time](Figure_10.pdf) — Normalized distance from the target, speed, and acceleration during the 60-second blended-controller test.
11. [Membership functions](Figure_11.pdf) — Five Gaussian membership levels used by the fuzzy inference system.
12. [Fuzzy rule base](Figure_12.pdf) — Controller-output levels across combinations of error, speed, and acceleration levels.
13. [Reachable weights and closed-loop poles](Figure_13.pdf) — Convex hull of sampled controller weights and a comparison of representative closed-loop poles for the model-based system.

## Experimental evaluation

14. [Blended-controller experiment](Figure_14.pdf) — Ball trajectory, position, fuzzy inputs, and controller weights during a 60-second test.
15. [Residence-time comparison](Figure_15.pdf) — Experimental residence times for the original controllers, their MLP versions, and the fuzzy blend; the dashed line marks 60 seconds.
16. [Position-error comparison](Figure_16.pdf) — Error distributions and root-mean-square error after the initial five seconds, for the seven experimental runs.
17. [Operating-region schematic](Figure_17.pdf) — Schematic projections of an invariant operating region and an ultimate neighborhood within the physical plate boundary; the interpretation depends on the assumptions of the associated stability analysis.
