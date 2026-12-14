# Tingins-pubg-audio

Equalizer APO configs that make **footsteps in PUBG** easier to hear, without
turning the whole game up and hurting your ears.

PUBG's footsteps are quiet and its guns are loud. Most players just crank the
volume to hear steps, and then every gunshot is painfully loud. These configs
use an **upward compressor**: it makes quiet sounds (far footsteps) louder and
leaves loud sounds (guns, close footsteps) about where they were.

> [!NOTE]
> All configs are free to use. Everything they need is free.

**Contents:** [Configs](#configs) · [Install](#install) ·
[How it works](#how-it-works) · [Measured results](#measured-results) ·
[Notes](#notes)

## Configs

| File | What it does | Pick it if |
|---|---|---|
| [`01-small-boost.txt`](configs/01-small-boost.txt) | Upward compressor only, far footsteps **+14 dB** | You want a gentle lift that still sounds like the normal game |
| [`02-medium-boost.txt`](configs/02-medium-boost.txt) | Upward compressor only, far footsteps **+25 dB** | Good all-round starting point |
| [`03-max-boost.txt`](configs/03-max-boost.txt) | Upward compressor + clip guard, far footsteps **+39 dB** | You want to hear everything, and accept less sense of distance |
| [`04-medium-boost-wind-filter.txt`](configs/04-medium-boost-wind-filter.txt) | Wind filter + upward compressor, far footsteps **+24 dB** | Medium boost, but wind and ambience rumble bother you |
| [`05-max-boost-wind-filter.txt`](configs/05-max-boost-wind-filter.txt) | Wind filter + upward compressor + clip guard, far footsteps **+40 dB** | Max boost with the wind rumble cut |
| [`06-EXPERIMENTAL.txt`](configs/06-EXPERIMENTAL.txt) | Upward compressor + downward compressor for guns + LoudMax limiter | The most complete chain: loud steps and keeps gun distance cues |

> [!TIP]
> Start with **02** (or **04** on windy maps). Try **06** after that.

## Install

1. **Equalizer APO** (free): download it from
   [sourceforge.net/projects/equalizerapo](https://sourceforge.net/projects/equalizerapo/).
   In the Configurator that opens after install, tick the device you play on
   (your headphones / headset). Restart Windows.

2. **ToneBoosters legacy plugins** (free): on
   [toneboosters.com → Support](https://www.toneboosters.com/support.html),
   in the FAQ, find the question about where to get the legacy plugins and
   download **BusTools & TrackEssentials v3, 64 bits** for Windows.
   Install it to `C:\Program Files\Common Files\VST2\`.
   The configs expect the compressor at:

   ```
   C:\Program Files\Common Files\VST2\ToneBoosters\BusTools_v3\TB_BusCompressor_v3.dll
   ```

   If you installed it somewhere else, change the `Library "..."` path in
   the config file.

3. **LoudMax** (free, only for 03, 05 and 06): download it from
   [loudmax.blogspot.com](https://loudmax.blogspot.com/) and copy
   `LoudMax64.dll` to:

   ```
   C:\Program Files\EqualizerAPO\VSTPlugins\
   ```

4. **Lower your volume first.** Quiet sounds get a lot louder, so start with
   your Windows or headset volume turned down, then raise it until far
   footsteps are clear. With these configs you should need *less* volume
   than before, not more. That is the point.

## How it works

| Part | Used in | What it does |
|---|---|---|
| **Upward compressor**<br>ToneBoosters BusCompressor v3, `Upward 1` | all | Every sound below the threshold is pushed up toward it, up to the "max boost". Far footsteps are far below the threshold, so they get the most boost. Close footsteps and guns are near or above it, so they get little or none. The left and right channels are linked, so direction is not changed. |
| **Wind filter**<br>Equalizer APO's own filters | 04, 05 | A high-pass plus a low-shelf cut below about 800 Hz. Wind and ambience rumble live down there, while the part of a footstep you locate it by is at 1 to 5 kHz. The filter runs *before* the compressor, so the rumble is not boosted along with the steps. Bass-heavy sounds (explosions, vehicles, gun "body") get thinner. |
| **Clip guard**<br>LoudMax limiter, -1 dBFS ceiling | 03, 05 | At +40 dB the compressor cannot pull the boost back fast enough when a shot hits, and the shot clips (crackle). The limiter catches only those peaks. It works on about 1 % of the audio and does not compress anything else. |
| **Downward compressor**<br>a second BusCompressor | 06 | Turns loud sounds (guns) down a bit, so footsteps can be boosted more while guns keep their distance and direction. |

## Measured results

Every config was measured on the same audio, with the real plugins:
11.7 minutes of real PUBG gameplay (783 footsteps from close to far,
353 gunshots), plus a bot walking circles at about 40 m.

| | 01<br>small | 02<br>medium | 03<br>max | 04<br>medium + wind | 05<br>max + wind | 06<br>EXPERIMENTAL |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Far footsteps** (quieter than -45 dBFS) | **+14.4 dB** | **+24.8 dB** | **+39.2 dB** | **+24.0 dB** | **+40.0 dB** | **+34.2 dB** |
| Medium-distance footsteps | +14.4 dB | +23.4 dB | +32.2 dB | +23.7 dB | +32.3 dB | +27.4 dB |
| Close footsteps | +6.5 dB | +8.9 dB | +17.8 dB | +13.0 dB | +18.7 dB | +13.9 dB |
| Guns | 0.0 dB | 0.0 dB | +1.9 dB | -1.6 dB | +1.7 dB | +1.7 dB |
| Close steps louder than far steps by<br>*(game: 28.3 dB)* | 20.2 dB | 12.1 dB | 7.1 dB | 17.4 dB | 7.7 dB | 7.6 dB |
| A shot 40 dB farther away sounds quieter by<br>*(game: 39.9 dB)* | 25.7 dB | 15.5 dB | 8.0 dB | 14.9 dB | 8.9 dB | 13.6 dB |
| Low rumble vs far steps, change | 0 dB | 0 dB | 0 dB | **12.7 dB less** | **11.9 dB less** | 1.1 dB more |
| Boost back after a full-auto burst | 35 ms | 195 ms | 175 ms | 90 ms | 195 ms | 325 ms |
| Left/right cue change (99th percentile) | 0.58 dB | 0.65 dB | 0.80 dB | 0.72 dB | 0.80 dB | 0.65 dB |
| Peak level (no clipping) | -1.0 dBFS | -0.5 dBFS | -1.0 dBFS | -0.8 dBFS | -1.0 dBFS | -1.0 dBFS |
| Added latency | 10.7 ms | 10.7 ms | 12.0 ms | 10.7 ms | 12.0 ms | 22.7 ms |

How to read it:

- **The more boost, the less sense of distance.**
- **Direction is kept.** In every config the left/right difference of
  footsteps changes by less than 1 dB.
- **"Boost back after a burst"**: after a burst of gunfire the compressor
  needs a moment before it boosts quiet sounds again. Shorter is better:
  you hear the footsteps right after a fight.

## Notes

- These are made for PUBG, but they work on any game with quiet footsteps.
- Hearing safety: the goal is to hear steps at a *lower* overall volume. If
  you find yourself turning the volume up again, lower the boost instead.
