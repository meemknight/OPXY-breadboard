# breadboard

<img width="1140" height="538" alt="image" src="https://github.com/user-attachments/assets/26d44fde-1281-4eca-bde5-a66e3c3854b8" />

An original OP-XY synth inspired by the publicly documented control behavior
of the OP-1 and OP-1 field **Digital** engine. It is not a binary-accurate
port and contains no Teenage Engineering source, assets or firmware logic.

| Control | Behavior |
| --- | --- |
| W Shaper | OP-XY's eight-character label for the OP-1's **Wave Shaper**: morphs a rounded, fundamental-heavy waveform toward a raw saw. |
| Octave | Transposes the sub oscillator from -3 to +3 octaves; 0 is unison. Positive octave settings receive a small presence boost. |
| DetuneRM | The abbreviated display label for **Detune and Ring Modulation**: `-2%` through `+2%` is neutral; below that the sub lands on musical ratios, while above it an independent modulator snaps through a fifth, octave and twelfth before the final detuned FM-bell range. |
| Digital | The OP-1's **Digitalness** control: adds a per-note, pitch-locked noise texture, a bounded folding curve and increasing bit reduction. |

## Hardware CPU profiling

On an OP-XY running OS 1.2.1, breadboard used **2.280%** of the audio block
budget per voice with all four controls centered. The highest mean across
the sweep was **3.552%**. The highest single block reached **9.769%**.

| Control setting | Mean per block | Highest single block |
| --- | ---: | ---: |
| All controls centered | 2.280% | 3.717% |
| DetuneRM at −100, other controls at defaults | 3.552% | 9.578% |
| DetuneRM at −75, other controls at defaults | 3.499% | **9.769%** |
| Combined settings selected by the SDK | **3.552%** | 9.264% |

The SDK identified the combined settings as W Shaper at 0%, Octave at +2,
DetuneRM at −100 and Digital at 87.5%. The SDK reports DetuneRM as a knob position, so
12.5% corresponds to −75 on the display. Both the highest mean and the
peak exceeded Open-XY’s recommended 3.5% per voice.

Three independent `opxy-synth-c8-sweep-v1` captures each covered the
midpoint, 34 individual settings and the combined test. The table shows
the median of the three means and the highest block across all three
captures for each setting. Each test played MIDI note 60
at velocity 127 for 1,000 blocks, followed by 500 release blocks. The
percentages measure one voice against the 580,352-cycle audio block
budget. They exclude graphics and do not predict total project CPU usage.

[Full hardware report](CPU_PROFILE.md)

Measured [breadboard b17f1b5](https://github.com/meemknight/OPXY-breadboard/commit/b17f1b57eaebf11e582f06c6aeefab9c8c40d4fb)
with [Open-XY a77247ab](https://github.com/etcetc000/open-xy/commit/a77247ab0a5bfff934ecf32e180072799e126f76).
Firmware SHA-256 `a1a1b1efdb6fd939e29f4e2f0baa350ae036b75cba28f3c8fd82ecbc9075f83f`.
