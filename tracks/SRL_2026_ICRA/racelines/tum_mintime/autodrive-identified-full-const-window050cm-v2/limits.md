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
| safety_width (m) | 1.0700 |
| margin (m per side) | 0.4 |
| curvlim (1/m) | 1.781950314 |
| tyre set | gym_fit |
| vehicle file | `config/vehicles/autodrive_roboracer_uncapped_window050.yaml` sha256 `1fd61878e00d6ec410699e36c880d5b683c465520b7f39207e5c1305a9411ef3` |
| ggv.csv sha256 | `431ae26ef9adbbe007297f721691323fda160be2f6eac6f6933b327b770b49d7` |
| ax_max_machines.csv sha256 | `741faf2b01d5036a67f984305b3aad3fb8fd69516319a52eb72ea6cc055128d5` |
| yaw-rate bound (rad/s) | 12.0 |
| planning.yaml sha256 | `668803442a155300581d1ce973d0a6c39bcb8bb4939cb94cf89da5fab9ec087a` |
| curvature window (m) | 0.5 |
| speed reprofile shares the grip | hypot(a_y, a_x + 0.273 v) at most 0.995 x ay |
| lap estimate (s) | 11.679 |
| active limits (share of solver nodes) | grip 86 %, drive 8 %, braking 0 %, steering 0 %, speed cap 0 %, yaw rate 0 %, none 8 % |
| combined grip | max 1.016, 0.6 % of the lap over 1 |
| drive the solver was given (m/s^2) | 5.27 |
| brake the solver was given (m/s^2) | 5.29 |
| line top speed (m/s) | 8.81 |
| line's hardest braking | 4.98 m/s^2 at 7.33 m/s |

<!-- limits:end -->

## Provenance

Simulator: AutoDRIVE (roboracer), SRL_2026_ICRA; a map this stack made from the track's model (`NOTICE.md`), not an official map, direction not confirmed; walls `drawn`. Source: `config/vehicles/autodrive_roboracer_uncapped_window050.yaml` (vehicle_parameter_version autodrive-roboracer-uncapped-window050-v2); geometry as `autodrive_roboracer.yaml`.

Caps: none binds. 23.0 m/s and 12.0 rad/s are hand-chosen planning bounds the line does not reach; acceleration and braking are the identified laws of `config/vehicles/autodrive_roboracer/limits_sliding.yaml`, drive 5.38 - 0.273 v and braking 5.4 + 0.273 v, both `inferred`; steering slew 3.2 rad/s. Braking was measured only up to 4.92 m/s, so drive and brake above that speed are extrapolated, up to this line's 8.81 m/s.

Grip: planned at a_y 7.2 m/s^2, `grip.sustained` of the car's `tyres.yaml`, a provisional choice; tyre set gym_fit. **Held in recordings at radii from 1.3 m up. Nothing near it has been shown below 1.3 m.** This line's smallest radius is 0.68 m, and 4.20 m of 52.35 m (8.0 % of the lap) is below 1.3 m.

The speed reprofile shares the grip: the tyres' demand, hypot(a_y, a_x + 0.273 v) with the linear drag taken out, is held to 0.995 x 7.2 = 7.164 m/s^2 at the start of each 0.1 m step. Peak 7.164 m/s^2, first at s 8.3 m. Read also at the far end of each step it peaks at 7.313 m/s^2 at s 24.5 m, is above 7.2 for 0.30 m and above 8.38 (the lowest combined value at which the front let go) for 0.00 m. The table's "combined grip" is the other definition, hypot(a_x, a_y) over 7.2 with drag left in: it peaks at 1.016 at s 24.4 m, where the car brakes and drag does that part of the braking, not the tyres.

Width: narrowest corridor 1.501 m: margin 0.40 m first. Attempts, in order:

- margin 0.40 m: accepted

Margin used 0.4 m per side; not repaired.

Closest approach to an occupied cell of the original map (not the cleaned map the verifier's walls come from): 0.501 m at line point (2.38, 2.96), s 39.17 m, the cell at (2.85, 3.21).

Curvature window: 0.5 m.

Lap estimate 11.679 s, from the vehicle model. No lap of this line has been driven.
