# FormZenithDesk

True next-level 8–64 bar loop-to-form desk for producers stuck in loop-itus.

Your BPM, key, and 4-chord progression come first. Live FluidR3 chairs (drums, bass, piano, guitar, violin, trumpet) write section-aware arrangements (intro / verse / pre / chorus / bridge / outro) with density and full triad voicing in choruses.

**Free.**

## Ship-gate compliance
- Lookahead scheduler on AudioContext clock (LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12)
- Live mutable state — changes take effect within one bar
- OfflineAudioContext WAV: exact length `Math.round(bars * 4 * 60 / bpm * 48000)`, first downbeat at sample 0, folded ring-out tail for seamless loop, 48 kHz 24-bit stereo, peak ≤ −1 dBFS
- Matching multi-track MIDI with tempo and time signature
- Samples pinned to `PreEight@d58301e4a494555f411a2afbc448b724136eee76` (never @main)
- Nearest sample ±4 semitones max
- Sustain envelopes with ≥10 ms release
- Per-chair gain → DynamicsCompressorNode safety limiter
- Tap-to-start AudioContext, visibilitychange stops cleanly
- localStorage persistence
- Hardware MIDI support stub

## Acceptance checks (section 9)
1. Export 92 BPM / 8 bars / 48 kHz → exactly 1,001,739 samples, first transient at sample 0.
2. Seamless loop in DAW at 92 BPM, no clicks or drift.
3. Background tab → clean stop, no stacked notes.
4. Live BPM / mute / chord changes within one bar.
5. Missing sample host → UI names missing instruments.
6. Longest pad sustains full note length.
7. No @main/@gh-pages, no Math.random in export path, voice names match samples.

Drop the WAV on bar 1 of your DAW session. Perfect grid.