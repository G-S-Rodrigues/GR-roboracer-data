# SRL_2025_ICRA - provenance

A map made by this stack from the track model in
`AutoDRIVE-Ecosystem/AutoDRIVE-RoboRacer-Racetracks` at
`cf3cf1e5d37489f4768c8041706e53977e4d6bc7`,
file `Sim Racing Tracks/SRL 2025 ICRA Track/SRL 2025 ICRA Track.fbx`, licensed **BSD-2-Clause**. It is not an official map.
The model itself is not committed.

| File | sha256 |
|---|---|
| upstream model `SRL 2025 ICRA Track.fbx` | `334d4406a6f72c0c5af2127f30b06a2b8d23d17515c5c755907ff677d1c5381c` |
| `SRL_2025_ICRA.png` | `f54c899f76157fcbb7cbe96c03b21574b0d8676834ba448f3986cb7b18988863` |
| `SRL_2025_ICRA.yaml` | `60b2d7417fb639df96767a4c3fa87ec9a30cb1d06f8b8d1a3a6d618b435c8cdf` |
| upstream `LICENSE` (below) | `928db06fa55c94014ac8cc807b7d4ac884ca96ca2977f0f8dc49d7e551f158bb` |

The two map files are produced from the model, in GR-roboracer, by:

```bash
env -u PYTHONPATH uv run --project raceline --locked python -I \
  tools/import_league_racetrack.py "SRL 2025 ICRA Track.fbx" --name SRL_2025_ICRA --out DIR
```

The BSD-2-Clause notice below covers `SRL_2025_ICRA.png` and `SRL_2025_ICRA.yaml`, which derive from the upstream model. It does
not cover `racelines/`, which this stack built.

## Licence

<!-- LICENSE begin -->
BSD 2-Clause License

Copyright (c) 2025, AutoDRIVE

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
<!-- LICENSE end -->
