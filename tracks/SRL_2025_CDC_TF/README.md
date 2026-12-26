# SRL_2025_CDC_TF

The SRL 2025 CDC-TF track of the RoboRacer sim-racing league. `SRL_2025_CDC_TF.png` and `SRL_2025_CDC_TF.yaml` are a map this stack made
from the track's model (`tools/import_league_racetrack.py` in GR-roboracer). It is **not an official map**.
`NOTICE.md` has the provenance and licence.

**Accuracy:** not checked against the simulator's track. For the two tracks that also have an official map, the same
converter gives no mirror or rotation and a median wall distance of 0.10 m on Porto (max 0.21 m) and 0.18 m on Berlin
(max 0.86 m).

**Direction:** not confirmed. `config/tracks/srl_2025_cdc_tf.yaml` in GR-roboracer is extracted clockwise with
`--walls drawn`; its header records the command. Use `--walls drawn` on this map.

Layout: `racelines/<optimizer>/<limit set>/` holds the racelines, each with `raceline.csv`, `raceline.yaml` (the
record) and `limits.md`.
