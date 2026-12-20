# MINOTAUR

A dual-register generative instrument for VCV Rack (d0pe.labs), after the functional
architecture of the Moog Labyrinth: two sequencers whose steps each hold a gate bit **and** a
stored voltage, with separate play and write heads, CORRUPT mutation, chaining into a
shared memory, and a parallel wavefolder/filter voice whose sources can be swapped,
switched off or replaced by external audio.

Not affiliated with or endorsed by Moog Music. "Labyrinth" is named only to say what is
being referenced; no Moog code, firmware, circuits or artwork are used.

## Status

| Milestone | State |
| --- | --- |
| M0 reference ledger | done: [docs/LABYRINTH_REFERENCE.md](docs/LABYRINTH_REFERENCE.md) |
| M1 headless sequencer | done: `dsp/include/minotaur/{rng,quantizer,sequencer,clock}.hpp`, 74 checks green |
| M2 reference signal graph | next |
| M3 VCV module · M4 engines · M5 workstation · M6 agent/live | open |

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

g++ -std=c++17 -O2 -Idsp/include tools/render_trace.cpp -o build/render_trace -static
./build/render_trace 1 16 0.6 0.3 0 trace.csv trace.log   # seed, seconds, CORRUPT 1/2, chain
```

Tools: [tools/tools.md](tools/tools.md). The Rack plugin (M3) will live at the repository
root (`plugin.json`, `Makefile`, `src/`, `res/`), because the VCV Library builds there; the
spec's `rack/` folder is not used.

## License

GPL-3.0-or-later.
