# Tools

| Name | Kind | What it does | Date |
| --- | --- | --- | --- |
| render_trace.cpp | reusable | Headless sequencer run → CSV (one row per step) + annotated mutation log; deterministic per seed | 2026-12-20 |
| render_audio.cpp | reusable | Headless instrument (sequencer + voice) → 48 kHz float WAV; three demo patches, Clean/Analog/Worn | 2026-12-20 |
| wavstats.cpp | reusable | Per-second RMS / peak / non-finite report of a float or 16-bit WAV (used on rackhost renders) | 2026-12-20 |
| ../tests/rack/smoke.vcv.json | reusable | Rack smoke patch: Core DAW audio fed by MINOTAUR MAIN, "melody" settings, 4+3 steps. Copy it as `template-plugin.vcv` into a vcv-lab sandbox and render with rackhost `--offline --wav --state-out` (2026-12-20: loads, 20 s at rms 0.053 FS, no non-finite; state reload continues 159 → 318 steps with heads where the lengths predict) | 2026-12-20 |
