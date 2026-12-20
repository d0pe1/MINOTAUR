# MINOTAUR

A dual-register generative instrument for VCV Rack (d0pe.labs). It starts from the
functional architecture of the Moog Labyrinth and goes where an analog box can't: two
sequencers whose steps each hold a gate bit **and** a stored voltage, with separate play
and write heads, CORRUPT mutation, chaining into a shared memory, 16 or 32 steps, and a
parallel wavefolder/filter voice whose sources can be swapped, switched off or replaced by
external audio.

The DSP is designed digital-first. **CHARACTER** adds what analog hardware does, as in
FDAM: *Clean* (exact, repeatable), *Analog* and *Worn* (per-unit tolerances, drifting
pitch, rounded waveforms, coloured noise, an asymmetric mixer, a filter that sings and
self-oscillates, envelope rise time, VCA bleed). *Classic* sequencer modes behave like the
Labyrinth for anyone who wants that; MINOTAUR's own modes are the default.

Not affiliated with or endorsed by Moog Music. "Labyrinth" is named only to say what is
being referenced; no Moog code, firmware, circuits or artwork are used.

## Status

| Milestone | State |
| --- | --- |
| M0 reference ledger | done: [docs/LABYRINTH_REFERENCE.md](docs/LABYRINTH_REFERENCE.md) |
| M1 headless sequencer | done: `dsp/include/minotaur/{rng,quantizer,sequencer,clock}.hpp`, 74 checks green |
| M2 signal graph + CHARACTER | done: `voice.hpp`, `instrument.hpp`, 40 checks green, ~2.5 % of a core |
| M3 VCV module | next |
| M4 engines · M5 workstation · M6 agent/live | open |

Gate status per test ID: [docs/TEST_MATRIX.md](docs/TEST_MATRIX.md).

## Documents

- [docs/IMPLEMENTATION_SPEC.md](docs/IMPLEMENTATION_SPEC.md): the engineering spec (v0.1.0).
  Where it and the ledger disagree, the ledger's §1 "Corrections" wins: it is checked
  against the manual's text and figures.
- [docs/LABYRINTH_REFERENCE.md](docs/LABYRINTH_REFERENCE.md): every control, jack, normal,
  scale and transport rule with its manual page, and what MINOTAUR does where the manual
  is silent.
- [docs/research/](docs/research/): the research notes the spec was written from.

## Build and test

C++17, header-only DSP, no dependencies. Windows: MSYS2 MINGW64.

```sh
g++ -std=c++17 -O2 -Wall -Wextra -Idsp/include tests/test_seq.cpp -o build/test_seq -static
./build/test_seq

g++ -std=c++17 -O2 -Wall -Wextra -Idsp/include tests/test_voice.cpp -o build/test_voice -static
./build/test_voice

g++ -std=c++17 -O2 -Idsp/include tools/render_trace.cpp -o build/render_trace -static
./build/render_trace 1 16 0.6 0.3 0 trace.csv trace.log   # seed, seconds, CORRUPT 1/2, chain

g++ -std=c++17 -O2 -Idsp/include tools/render_audio.cpp -o build/render_audio -static
./build/render_audio demo.wav 0 1 20                      # patch 0..2, character 0..2, seconds
```

Tools: [tools/tools.md](tools/tools.md). The Rack plugin (M3) will live at the repository
root (`plugin.json`, `Makefile`, `src/`, `res/`), because the VCV Library builds there; the
spec's `rack/` folder is not used.

## License

GPL-3.0-or-later.
