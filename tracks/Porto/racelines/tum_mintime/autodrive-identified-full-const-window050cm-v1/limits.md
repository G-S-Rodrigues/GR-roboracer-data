# autodrive-identified-full-const-window050cm-v1

<!-- limits:begin -->

| Limit | Value |
|---|---|
| limit set | autodrive-identified-full-const-window050cm-v1 |
| vehicle version | autodrive-roboracer-uncapped-window050-v1 |
| optimizer | tum_mintime |
| v_max (m/s) | 23.0 |
| ax cap (m/s^2) | 11.7 |
| brake cap (m/s^2) | = ax (GGV) |
| ay, GGV at v=0 (m/s^2) | 9.810000 |
| mue used | 0.98 |
| width_opt (m) | 0.8 |
| safety_width (m) | 1.0700 |
| margin (m per side) | 0.4 |
| curvlim (1/m) | 1.781950314 |
| tyre set | gym_fit |
| vehicle file | `config/vehicles/autodrive_roboracer_uncapped_window050.yaml` sha256 `4092ff77e0f9a030e755d4ba818da20f25a16453b0a08898e33c123da792a3a5` |
| ggv.csv sha256 | `040b0a2ae134ff4ce5eba5d8470f02a5804691ad59616132f4f5829556854844` |
| ax_max_machines.csv sha256 | `71cf690a4557d29fc00ffb6869f2a3cdcce808e585a25a7e3d4f31fee7d96721` |
| yaw-rate bound (rad/s) | 12.0 |
| planning.yaml sha256 | `668803442a155300581d1ce973d0a6c39bcb8bb4939cb94cf89da5fab9ec087a` |
| curvature window (m) | 0.5 |
| lap estimate (s) | 6.296 |
| active limits (share of solver nodes) | grip 75 %, drive 10 %, braking 2 %, steering 0 %, speed cap 0 %, yaw rate 0 %, none 20 % |
| combined grip | max 0.993, 0.0 % of the lap over 1 |
| drive the solver was given (m/s^2) | 5.27 |
| brake the solver was given (m/s^2) | 5.29 |
| line top speed (m/s) | 7.75 |
| line's hardest braking | 5.59 m/s^2 at 7.50 m/s |

<!-- limits:end -->

## Provenance

Simulator: AutoDRIVE (roboracer), Porto. Source: `config/vehicles/autodrive_roboracer_uncapped_window050.yaml` (vehicle_parameter_version autodrive-roboracer-uncapped-window050-v1); geometry as `autodrive_roboracer.yaml`. Caps: none that binds. Speed 23.0 m/s and yaw rate 12.0 rad/s are hand-chosen planning bounds the line does not reach; acceleration and braking are the identified laws of `config/vehicles/autodrive_roboracer/limits_sliding.yaml`, drive 5.38 - 0.273 v and braking 5.4 + 0.273 v, both `inferred`; steering slew 3.2 rad/s (`identified.yaml`). Grip: a_y 9.81 is assumed (mu 1.0 of the prefab, not measured), so `const`; tyre set gym_fit. The measured lateral peaks in `limits_sliding.yaml` are lower, 5.10 to 7.33 m/s^2 at radii 1.21 to 3.08 m (open loop, marked as lower bounds); this line's a_y peaks at 9.71 m/s^2 and is above 7.33 on 24 % of its length.

Curvature window: 0.5 m. The line with the other window is `autodrive-identified-full-const-window200cm-v1`.

Lap estimate 6.296 s: an estimate from the vehicle model, never driven. Combined grip, hypot(a_x, a_y) over the assumed 9.81, peaks at 0.993: inside that circle everywhere. With the braking table as the long axis of an ellipse (a_y 9.81 the other) it peaks at 1.008 and is over 1 on 0.7 % of the length. Top speed 7.75 m/s, hardest braking 5.59 m/s^2 at 7.50 m/s.

The solver braked at 5.29 m/s^2, not the 6.0 of the spec's table. Braking was measured only up to 4.92 m/s (6.04 m/s^2 there), so drive and brake above that speed are extrapolated, up to this line's 7.75 m/s. At 4.92 m/s the braking law gives 6.74 m/s^2 against the 6.04 measured. The final line brakes harder than the solver did because the speed reprofile on the exported path lets it brake up to the braking table, which rises with speed.

The active-limits row is the solver's share of its nodes; on the final line, after the speed reprofile, 28 % of the length is within 2 % of the drive table.

Closest approach to an occupied cell of the original `Porto.pgm` (not the cleaned map the verifier's walls come from): 0.417 m at line point (-6.88, 1.79), s 11.69 m, the cell at (-6.80, 1.35).
