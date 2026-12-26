# autodrive-identified-full-const-window050cm-v2

<!-- limits:begin -->

| Limit | Value |
|---|---|
| limit set | autodrive-identified-full-const-window050cm-v2 |
| vehicle version | autodrive-roboracer-uncapped-window050-v2 |
| optimizer | tum_mintime |
| v_max (m/s) | 23.0 |
| ax cap (m/s^2) | 11.7 |
| brake cap (m/s^2) | = ax (GGV) |
| ay, GGV at v=0 (m/s^2) | 7.200000 |
| mue used | 0.7192660550458715 |
| width_opt (m) | 0.8 |
| safety_width (m) | 0.9700 |
| margin (m per side) | 0.35 |
| curvlim (1/m) | 1.781950314 |
| tyre set | gym_fit |
| vehicle file | `config/vehicles/autodrive_roboracer_uncapped_window050.yaml` sha256 `1fd61878e00d6ec410699e36c880d5b683c465520b7f39207e5c1305a9411ef3` |
| ggv.csv sha256 | `431ae26ef9adbbe007297f721691323fda160be2f6eac6f6933b327b770b49d7` |
| ax_max_machines.csv sha256 | `741faf2b01d5036a67f984305b3aad3fb8fd69516319a52eb72ea6cc055128d5` |
| yaw-rate bound (rad/s) | 12.0 |
| planning.yaml sha256 | `668803442a155300581d1ce973d0a6c39bcb8bb4939cb94cf89da5fab9ec087a` |
| curvature window (m) | 0.5 |
| speed reprofile shares the grip | hypot(a_y, a_x + 0.273 v) at most 0.995 x ay |
| repaired | yes: one min-curvature run in a 0.1 m band, the min-time line having been rejected |
| lap estimate (s) | 9.263 |
| active limits (share of solver nodes, before the repair) | grip 74 %, drive 7 %, braking 9 %, steering 0 %, speed cap 0 %, yaw rate 0 %, none 16 % |
| combined grip | max 1.073, 2.9 % of the lap over 1 |
| drive the solver was given (m/s^2) | 5.27 |
| brake the solver was given (m/s^2) | 5.29 |
| line top speed (m/s) | 8.81 |
| line's hardest braking | 7.73 m/s^2 at 8.76 m/s |

<!-- limits:end -->

## Provenance

Simulator: AutoDRIVE (roboracer), SRL_2025_CDC_TF; a map this stack made from the track's model (`NOTICE.md`), not an official map, direction not confirmed; walls `drawn`. Source: `config/vehicles/autodrive_roboracer_uncapped_window050.yaml` (vehicle_parameter_version autodrive-roboracer-uncapped-window050-v2); geometry as `autodrive_roboracer.yaml`.

Caps: none binds. 23.0 m/s and 12.0 rad/s are hand-chosen planning bounds the line does not reach; acceleration and braking are the identified laws of `config/vehicles/autodrive_roboracer/limits_sliding.yaml`, drive 5.38 - 0.273 v and braking 5.4 + 0.273 v, both `inferred`; steering slew 3.2 rad/s. Braking was measured only up to 4.92 m/s, so drive and brake above that speed are extrapolated, up to this line's 8.81 m/s.

Grip: planned at a_y 7.2 m/s^2, `grip.sustained` of the car's `tyres.yaml`, a provisional choice; tyre set gym_fit. **Held in recordings at radii from 1.3 m up. Nothing near it has been shown below 1.3 m.** This line's smallest radius is 0.57 m, and 2.69 m of 40.72 m (6.6 % of the lap) is below 1.3 m.

The speed reprofile shares the grip: the tyres' demand, hypot(a_y, a_x + 0.273 v) with the linear drag taken out, is held to 0.995 x 7.2 = 7.164 m/s^2 at the start of each 0.1 m step. Peak 7.164 m/s^2, first at s 16.0 m. Read also at the far end of each step it peaks at 7.190 m/s^2 at s 16.0 m, is above 7.2 for 0.00 m and above 8.38 (the lowest combined value at which the front let go) for 0.00 m. The table's "combined grip" is the other definition, hypot(a_x, a_y) over 7.2 with drag left in: it peaks at 1.073 at s 7.3 m, where the car brakes and drag does that part of the braking, not the tyres.

Width: narrowest corridor 1.103 m: margin 0.40 m first. Attempts, in order:

- margin 0.40 m: rejected by the verifier; psi: differs from the path heading by -0.0132 rad at idx 369 xy (4.228, 4.426); kappa: |kappa| 2.0299 > 1.7820 at idx 368 xy (4.274, 4.335); kappa column: differs from the path's curvature by 0.0759 > 0.05 at idx 375 xy (4.272, 5.008); clearance input: min 0.505 < required 0.510 at idx 222 xy (17.191, 1.813)
- margin 0.40 m, repaired: the solver: Problem not solvable
- margin 0.35 m: rejected by the verifier; kappa: |kappa| 2.3653 > 1.7820 at idx 372 xy (4.264, 4.972); kappa column: differs from the path's curvature by 0.0616 > 0.05 at idx 372 xy (4.264, 4.972); clearance input: min 0.456 < required 0.460 at idx 220 xy (17.249, 1.784)
- margin 0.35 m, repaired: accepted

Margin used 0.35 m per side; repaired.

Closest approach to an occupied cell of the original map (not the cleaned map the verifier's walls come from): 0.461 m at line point (17.27, 1.70), s 21.96 m, the cell at (17.71, 1.92).

Curvature window: 0.5 m.

Lap estimate 9.263 s, from the vehicle model. No lap of this line has been driven.
