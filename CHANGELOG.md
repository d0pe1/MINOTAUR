# Changelog

## 2.0.0 (2026-12-20, first release)

Rack 2 plugins number their versions 2.x.y, so the first release is 2.0.0.

- **MINOTAUR**: a dual-register generative instrument. It starts from the functional
  architecture of the Moog Labyrinth and adds what an analog box can't.
- Two sequencers whose steps each hold a gate and a stored voltage, with separate play and
  write heads, CORRUPT mutation, BIT FLIP, rotation, a write-head offset, CHAIN into one
  shared memory (32 steps), the BUFFER, a 16-scale quantizer and MIDI-style root transpose.
  *Classic* mode behaves like the Labyrinth (8 steps, chain 16); MINOTAUR mode (16 / 32
  steps) is the default.
- Per step (MINOTAUR mode): probability, ratchets 1–4, glide, conditions (A:B, first, not
  first) and up to 8 parameter locks on the sound knobs. Right-click a step to edit it.
- Freeze, mutate once, reverse, invert, drift; 8 snapshot slots with recall now, on the next
  step or on the next bar; every edit is one Ctrl+Z undo step.
- Voice: a sine VCO and a triangle MOD oscillator with thru-zero FM, ring modulation, noise,
  an overdriving mixer, a wavefolder and a state-variable filter in three orders (crossfaded
  on change), two decay envelopes, a VCA per path, a blend and a limiter. Sources can be
  switched off or replaced by external audio.
- CHARACTER: Clean (exact), Analog and Worn (per-unit tolerances, drift, rounded waveforms,
  coloured noise, an asymmetric mixer, envelope rise, VCA bleed).
- 8 factory presets.
- Everything on the panel and in the menus is reachable from agents through RackMCP's
  context-menu tools.
- Checked on Windows (Rack Pro 2.6.6, standalone, live over RackMCP) and on Linux (Ubuntu
  24.04, gcc 13, Rack 2.6.6 Free: builds without warnings, all 202 checks pass with the same
  golden sequencer trace as Windows, Rack loads the module and a preset). macOS is untested.
