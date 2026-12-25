# breadboard: hardware CPU measurement

Machine commit: `b17f1b57eaebf11e582f06c6aeefab9c8c40d4fb`. Benchmark: `opxy-synth-c8-sweep-v1`. Scope: whole voice, including oscillator/filter.

Heaviest of the midpoint run, 34 measured settings (each control through its positions with the others at their defaults) and every control at its heaviest position, each the median of 3 captures: **3.552%** of the stock 580,352-cycle block budget. Midpoint run: 2.280%. Every control at its heaviest position: 3.552%. Heaviest single setting: DetuneRM 0.0%.

| Setting | Mean block budget (median across captures) | Worst observed block |
| --- | ---: | ---: |
| midpoint (stock) | 2.280% | 3.717% |
| W Shaper 0.0% | 1.978% | 3.709% |
| W Shaper 12.5% | 1.938% | 2.815% |
| W Shaper 25.0% | 1.978% | 3.229% |
| W Shaper 37.5% | 1.938% | 2.794% |
| W Shaper 50.0% | 1.978% | 3.233% |
| W Shaper 62.5% | 1.938% | 2.803% |
| W Shaper 75.0% | 1.978% | 3.255% |
| W Shaper 87.5% | 1.938% | 2.808% |
| W Shaper 100.0% | 1.978% | 3.287% |
| Octave -3 | 3.265% | 4.038% |
| Octave -2 | 3.322% | 4.302% |
| Octave -1 | 3.268% | 3.818% |
| Octave 0 | 1.978% | 3.862% |
| Octave +1 | 3.340% | 3.481% |
| Octave +2 | 3.409% | 4.341% |
| Octave +3 | 3.386% | 3.946% |
| DetuneRM 0.0% | 3.552% | 9.578% |
| DetuneRM 12.5% | 3.499% | 9.769% |
| DetuneRM 25.0% | 3.552% | 9.516% |
| DetuneRM 37.5% | 3.502% | 9.421% |
| DetuneRM 50.0% | 1.961% | 4.721% |
| DetuneRM 62.5% | 3.360% | 9.448% |
| DetuneRM 75.0% | 3.420% | 9.537% |
| DetuneRM 87.5% | 3.395% | 9.689% |
| DetuneRM 100.0% | 3.525% | 9.551% |
| Digital 0.0% | 1.939% | 5.055% |
| Digital 12.5% | 1.978% | 3.111% |
| Digital 25.0% | 2.272% | 2.971% |
| Digital 37.5% | 2.315% | 3.452% |
| Digital 50.0% | 2.280% | 2.980% |
| Digital 62.5% | 2.327% | 3.461% |
| Digital 75.0% | 2.300% | 3.023% |
| Digital 87.5% | 2.361% | 3.507% |
| Digital 100.0% | 2.307% | 2.983% |
| combined (as read from the reports): W Shaper 0.0%, Octave +2, DetuneRM 0.0%, Digital 87.5% | 3.552% | 9.264% |

Worst observed block: **9.769%** (DetuneRM 12.5%), the maximum across every measured setting/workload and every supplied capture. Peaks are never averaged or reduced to a median. This is an observed spike, not a proven worst-case bound for untested settings or live projects.

Recommended mean and worst observed block peak: each at most 3.5%. Exceeding the recommendation is a warning, not a catalog rejection. **Warning: Mean 3.552% of the block budget with every control at its heaviest position is above the recommended 3.5%; make it lighter where you can (docs/profiling.md); Worst observed block peak 9.769% of the block budget across all measured workloads is above the recommended 3.5%; make it lighter where you can (docs/profiling.md).**

This is a synthetic measurement on the USB-MIDI command endpoint, not total device CPU, maximum polyphony or other combinations of control settings. Graphics are excluded. Callback tests exclude sample preparation, allocation, stock mixing and voice processing; they include stopwatch-call overhead and may include interrupt time. See docs/profiling.md for the versioned workloads.

Firmware SHA-256: `a1a1b1efdb6fd939e29f4e2f0baa350ae036b75cba28f3c8fd82ecbc9075f83f`.

Compile report SHA-256: `cd5dfd66a46fe94a716451016cbb6bbca8e6a5db2acdc578afb42b5a0899bca4`.

Attribution uses the user-confirmed installed package, expected case order and exact report count; the device does not attest its firmware hash. Raw captures remain private because they contain device identity.
