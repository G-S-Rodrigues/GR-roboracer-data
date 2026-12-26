# autodrive-identified-full-const-window200cm-v2

<!-- limits:begin -->

| Limit | Value |
|---|---|
| limit set | autodrive-identified-full-const-window200cm-v2 |
| vehicle version | autodrive-roboracer-uncapped-v2 |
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
| vehicle file | `config/vehicles/autodrive_roboracer_uncapped.yaml` sha256 `4208ab839de1d2fbee3baea7961e4ac48f055227e1ba7f4731b80fdd61f013c8` |
| ggv.csv sha256 | `431ae26ef9adbbe007297f721691323fda160be2f6eac6f6933b327b770b49d7` |
| ax_max_machines.csv sha256 | `741faf2b01d5036a67f984305b3aad3fb8fd69516319a52eb72ea6cc055128d5` |
| yaw-rate bound (rad/s) | 12.0 |
| planning.yaml sha256 | `668803442a155300581d1ce973d0a6c39bcb8bb4939cb94cf89da5fab9ec087a` |
| curvature window (m) | 2.0 |
| speed reprofile shares the grip | hypot(a_y, a_x + 0.273 v) at most 0.995 x ay |
| lap estimate (s) | 6.925 |
| active limits (share of solver nodes) | grip 92 %, drive 3 %, braking 0 %, steering 0 %, speed cap 0 %, yaw rate 0 %, none 7 % |
| combined grip | max 1.123, 8.8 % of the lap over 1 |
| drive the solver was given (m/s^2) | 5.27 |
| brake the solver was given (m/s^2) | 5.29 |
| line top speed (m/s) | 7.36 |
| line's hardest braking | 5.67 m/s^2 at 5.19 m/s |

<!-- limits:end -->

## Provenance

Simulator: AutoDRIVE (roboracer), Porto; the official map `Porto.pgm`, walls `observed`. Source: `config/vehicles/autodrive_roboracer_uncapped.yaml` (vehicle_parameter_version autodrive-roboracer-uncapped-v2); geometry as `autodrive_roboracer.yaml`.

Caps: none binds. 23.0 m/s and 12.0 rad/s are hand-chosen planning bounds the line does not reach; acceleration and braking are the identified laws of `config/vehicles/autodrive_roboracer/limits_sliding.yaml`, drive 5.38 - 0.273 v and braking 5.4 + 0.273 v, both `inferred`; steering slew 3.2 rad/s. Braking was measured only up to 4.92 m/s, so drive and brake above that speed are extrapolated, up to this line's 7.36 m/s.

Grip: planned at a_y 7.2 m/s^2, `grip.sustained` of the car's `tyres.yaml`, a provisional choice; tyre set gym_fit. **Held in recordings at radii from 1.3 m up. Nothing near it has been shown below 1.3 m.** This line's smallest radius is 0.86 m, and 2.69 m of 29.55 m (9.1 % of the lap) is below 1.3 m.

The speed reprofile shares the grip: the tyres' demand, hypot(a_y, a_x + 0.273 v) with the linear drag taken out, is held to 0.995 x 7.2 = 7.164 m/s^2 at the start of each 0.1 m step. Peak 7.164 m/s^2, first at s 0.0 m. Read also at the far end of each step it peaks at 7.522 m/s^2 at s 0.0 m, is above 7.2 for 1.90 m and above 8.38 (the lowest combined value at which the front let go) for 0.00 m. The table's "combined grip" is the other definition, hypot(a_x, a_y) over 7.2 with drag left in: it peaks at 1.123 at s 29.0 m, where the car brakes and drag does that part of the braking, not the tyres.

Margin 0.4 m per side as asked (no `auto`, no repair); accepted at the first attempt.

Closest approach to an occupied cell of the original map (not the cleaned map the verifier's walls come from): 0.408 m at line point (-6.91, 1.77), s 11.68 m, the cell at (-6.80, 1.35).

Curvature window: 2 m. The line with the other window is `autodrive-identified-full-const-window050cm-v2`.

Lap estimate 6.925 s, from the vehicle model. Driven on the AutoDRIVE simulator (2026-iros-practice) on 2026-12-26 with Pure Pursuit and ground-truth pose, 9 valid drives, 27 flying laps: 6.962 s mean of the laps without a slide, 6.994 s over all laps. **In the first set of drives the front let go in 2 of 36 passes of the corner at s 8-11: once 0.52 m wide without a hit, once 0.74 m wide into the wall.** Highest speed x yaw rate held 0.3 s: 6.2 to 6.5 m/s^2. Over two sets of valid drives the 2 m line slid in 8 of 52 passes of the corner at s 8-11 (2 of 36, then 6 of 16) and the 0.5 m line in none of 48. All 8 slides followed late or slow simulator frames: 5 of 5 passes with a mean frame gap over 30 ms, 3 of 10 with only a single gap over 45 ms, none of 37 with neither. The 0.5 m line met a gap over 45 ms in 14 passes but a mean over 30 ms in only one, so the drives do not show that it slides less under the same frames. The lap times here are the first set's. This is Porto on this simulator only.
