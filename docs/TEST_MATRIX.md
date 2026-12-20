# Test matrix

Status of the spec's release gates ([IMPLEMENTATION_SPEC.md §15](IMPLEMENTATION_SPEC.md)).
Evidence is the named check in `tests/test_seq.cpp` (run: see the README). Hardware facts
behind each check: [LABYRINTH_REFERENCE.md](LABYRINTH_REFERENCE.md).

| ID | State | Evidence / note |
| --- | --- | --- |
| SEQ-001 | green (M1) | Init: two 8-step banks, aligned heads; 10k ticks of an empty sequence trigger and change nothing |
| SEQ-002 | green (M1) | BIT FLIP off→on stores a CV in [−5, +5]; same seed same value, other seed other value |
| SEQ-003 | green (M1) | on→off keeps the CV [EXT DEFAULT], off→on draws a new one, OFF bit never triggers |
| SEQ-004 | green (M1) | A rest outputs its stored CV without a trigger |
| SEQ-005 | green (M1) | Write offset 2: CORRUPT and BIT FLIP touch only the write step |
| SEQ-006 | green (M1) | BIT SHIFT rotates gate+CV tuples inside LENGTH; BIT SHIFT+RESET restores. Locks: M5 |
| SEQ-007 | green (M1) | RESET keeps the write offset; first clock plays bit 1; ADVANCE then clock plays the new bit |
| SEQ-008 | green (M1) | CHAIN: shared 16 addresses, heads set in phase, independent clocks and CV RANGE, BIT SHIFT 1/2 semantics, unchain keeps data |
| SEQ-009 | green (M1) | MINOTAUR_16 banks independent; reference view hides, never deletes, steps 9–16 |
| SEQ-010 | green (M1) | MINOTAUR_CHAIN_32 traversal |
| MUT-001 | green (M1) | CORRUPT 0: 10⁶ ticks, sequence unchanged, trace repeats |
| MUT-002 | green (M1) | Noon: 0 bit flips; CV renewal 0.2494 over 400k eligible steps (5σ = 0.0034) |
| MUT-003 | green (M1) | Max: bit flips 0.4996, CV renewal 0.5002 over 100k eligible steps |
| MUT-004 | green (M1) | SEQ1's mutations identical whether an analog stream draws or SEQ2 corrupts. Real analog streams arrive in M2/M4 |
| MUT-005 | green (M1) | Snapshot (state + RNG) replays the same future; BUFFER recall is exact |
| QTZ-001 | green (M1) | Range before quantizer; stored CV never overwritten |
| QTZ-002 | green (M1) | 16 names in manual order; every output is the nearest note of its scale; exact ties go down; NaN → 0 V. Six interval maps are [EXT DEFAULT] (ledger §2.6) |
| QTZ-003 | green (M1) | Note On transposes the quantized output only while a scale is on |
| CLK-001 | green (M1) | 3:4 clocks: 60/80 steps, each head on its own phase |
| CLK-002 | green (M1) | Held clock = one step; BIT FLIP held: LEVEL_AT_WRITE flips every step (ledger C1), EDGE flips once |
| CLK-003 | green (M1) | MIDI Start/Stop/Continue; RESET + clock on one sample plays bit 1; RUN/STOP keeps position |
| CLK-004 | green (M1) | Random tempo every 37 ms: steps = whole periods elapsed, no double steps |
| DSP-001…012 | open | M2 (reference graph), M4 (engines) |
| RT-001, RT-002 | open | M3 |
| SER-001, SER-003 | open | M3 (Rack JSON) |
| SER-002 | partial (M1) | Golden sequencer trace pinned (`7364d790cc18d39c`, seed `0x4d494e4f`). Audio part: M2+. Pinned on Windows/MinGW; Linux check pending |
| AGT-001, AGT-002 | open | M6 |

Also checked (no spec ID): LENGTH cycle 8→1→8; BUFFER contents and clear; MIDI clock wins
while active and times out after 5 s; patched CLOCK 1 overrides MIDI for both SEQs;
EG TRIG MIX; one flip when BIT FLIP and CORRUPT coincide (ledger C2); 2 M CORRUPTing
ticks in 0.03 s.
