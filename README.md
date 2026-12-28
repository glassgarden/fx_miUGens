# fx_miUGens

_Eurorack-born effects for the norns [fx mod](https://github.com/sixolet/fx)_

Seven effects built on [mi-UGens](https://github.com/glassgarden/mi-UGens). Each one can
sit on send A, send B or the insert slot, under any script.

| Effect        | What it does                                                                                                                                                          |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **granular**  | Granular processor with four quality modes (hi-fi to dirty tape) and a built-in reverb                                                                                |
| **texture**   | Texture processor: granular, stretch, looping delay and spectral modes                                                                                                |
| **reverb**    | Reverb with freeze                                                                                                                                                    |
| **lowpass**   | 4-pole analog-style lowpass, one per channel. _stereo spread_ moves the two cutoffs apart                                                                              |
| **mulaw**     | µ-law companding: 8-bit crunch. The harder you drive it, the more crunch                                                                                              |
| **metamod**   | Cross-modulation, ring mod, vocoder. The carrier is a built-in oscillator at _note_, modulated by the input. Or set carrier to _input left_ to modulate left by right |
| **resonator** | Strings and modal resonator excited by the input. Loud transients strum it. Raise _strum threshold_ to stop that                                                      |

## Install

1. Install the [fx mod](https://github.com/sixolet/fx).
2. In maiden: `;install https://github.com/glassgarden/fx_miUGens`
3. SYSTEM > MODS: enable **fx** and **fx_miUGens**, then SYSTEM > RESTART.
4. Load any script. If mi-UGens is missing, or is an older copy without MiBeads or MiWarps, an
   install screen opens. Press K3 to install, then K3 again to restart norns.

### About the mi-UGens install

- The install screen comes from [norns-deps](https://github.com/vehka/norns-deps). It downloads
  a pinned, checksum-verified [mi-UGens](https://github.com/glassgarden/mi-UGens) release and
  moves older copies aside.
- The screen opens only once. If you said "not now" (K2), open SYSTEM > MODS > `FX_MIUGENS` and
  press K3 on **install mi-UGens** at the bottom.
- [terrarium](https://github.com/glassgarden/terrarium) shares the same mi-UGens. If you
  already installed them for terrarium, there's nothing to do.
- After this mod installs mi-UGens, a **remove mi-UGens** row appears below the install row. It
  only removes what this mod installed.

## Use

Load any script. Under PARAMETERS > EDIT, the **fx miugens** section has one folder per effect.
Set its **slot** to send a, send b or insert. Scripts that support fx sends have send a / send
b levels. Insert processes everything.

**Pick your effects:** SYSTEM > MODS > `FX_MIUGENS` lists every effect. Turn E2 to move, use E3
or K3 to switch an effect on or off, and press K2 to leave. Switched-off effects don't add
params. Changes apply the next time a script loads.

Effects whose UGen isn't installed show as **missing**. A row at the bottom installs or updates
mi-UGens. After this mod installs them, a row below it removes them.

## Good to know

- **CPU:** granular, texture and resonator use a lot of CPU. Two of them at once on a norns
  (CM3) are likely to crackle.
- **fx_grains and fx_resonator** can stay installed. fx_miUGens uses its own names, so they
  don't clash.
- A missing UGen only disables that effect. The rest still load. But if the fx mod itself is
  missing, SuperCollider can't compile these classes and norns' audio won't start, as with any
  fx effect.
- A script loads its PSET before mods add their params, so these settings aren't restored from
  it, as with other fx effects.

## Credits

The DSP is Émilie Gillet's code for the Mutable Instruments eurorack modules, which she
released as open source. Volker Böhm ported it to SuperCollider as
[mi-UGens](https://github.com/v7b1/mi-UGens). This project isn't affiliated with or endorsed by
Mutable Instruments.

| Effect    | Based on                         | UGen      |
| --------- | -------------------------------- | --------- |
| granular  | Beads                            | MiBeads   |
| texture   | Clouds                           | MiClouds  |
| reverb    | the reverb from Clouds and Rings | MiVerb    |
| lowpass   | Ripples                          | MiRipples |
| mulaw     | Mu                               | MiMu      |
| metamod   | Warps                            | MiWarps   |
| resonator | Rings                            | MiRings   |

## License

GPL-3.0, like mi-UGens. `lib/deps.lua` and `lib/deps/` are
[norns-deps](https://github.com/vehka/norns-deps) (MIT, by vehka), vendored.
