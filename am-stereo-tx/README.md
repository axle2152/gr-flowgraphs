# am-stereo-tx

Two AM stereo transmitters for a HackRF, both from the 1980s contest
over which AM stereo system the US would use:

| File | System |
|---|---|
| `am_cquam_tx.grc` | **Motorola C-QUAM**, the system that won. The US standard since 1993 (47 CFR 73.128) |
| `kahn_isb_tx.grc` | **Kahn/Hazeltine ISB**: left on the lower sideband, right on the upper |

Author: Michael Foley (KK4EKN).

| | C-QUAM | Kahn ISB |
|---|---|---|
| Envelope (what a mono radio hears) | 1 + (L+R), exactly | 1 + (L+R), exactly |
| Stereo | phase: atan((L−R) / (1 + L+R)). 45° is 100 % L−R | phase: the L−R signal shifted 90°, 1 radian per unit |
| L−R bandwidth | the full audio bandwidth | narrowed to 6 kHz by default |
| Pilot | 25 Hz, ±0.05 rad (5 %) | 15 Hz, 5 % assumed |
| Modulation limits | −100 % / +125 % | −100 % / +125 % |
| Audio bandwidth (Hi Cut) | 10.2 kHz | 10.5 kHz |
| RF channel filter | ±50 kHz | ±30 kHz |
| Carrier frequency | 1.65 MHz | 1.65 MHz |

Both have a **Mode** switch for plain mono AM: no phase modulation and no
pilot.

## Requirements

- GNU Radio 3.10 with gr-soapy and a HackRF (SoapyHackRF). On MSYS2 that's
  `mingw-w64-ucrt-x86_64-gnuradio` plus `mingw-w64-ucrt-x86_64-soapyhackrf`.
- A stereo audio input at **192 kHz**. Both flowgraphs read the device
  `CABLE-A Output` (VB-Audio Virtual Cable A on Windows), fed from Stereo
  Tool. On another setup, change `audio_source_0`'s **Device Name** to your
  input, or clear it for the default device.

## Running them

Connect the HackRF to a receiver or analyser by coax, through attenuators
(see [Legal](#legal)). Open the flowgraph in GNU Radio Companion, set
`carrier_freq` (a variable, 1.65 MHz by default), and run it. The HackRF
itself tunes 100 kHz above the carrier by default (see
[The 100 kHz offset](#the-100-khz-offset)), so tune the receiver to
`carrier_freq`, not to the HackRF.

| Control | What it does |
|---|---|
| Mode | stereo, or mono AM |
| Mod level | audio level into the modulator. Calibrate it (below) |
| Hi Cut | audio low-pass for L and R |
| Pilot | pilot level, as a fraction of 100 % L−R. 0.05 is 5 % |
| TX GAIN | HackRF VGA gain: 47 dB (the maximum) on C-QUAM, 6 dB on Kahn |
| HackRF centre above the carrier | +100 kHz (default), 0 (the carrier on the HackRF's centre, as before), or −100 kHz |
| L−R bandwidth (Kahn only) | L−R low-pass. Kahn's separation faded above 5 kHz and was gone by 7 |

The C-QUAM window also shows the carrier's phase, in degrees, straight
from the modulator: L−R and the 25 Hz pilot.

**Calibrating the modulation level.** At a level of 0.5, full-scale L = R =
1.0 is 100 % modulation. Stereo Tool's asymmetric output (+125 % at full
scale) puts −100 % at 0.8 of full scale, which makes 0.625 the nominal
setting. The defaults (1.865 for C-QUAM, 1.85 for Kahn) are calibrated for
the author's audio chain, and yours will differ. On a modulation monitor,
set it for negative peaks of 95–100 % on dense program.

## How they work

Both build the signal at 192 kHz complex baseband with the carrier at 1.0,
then share the same back end:

```
modulator ─▶ RF channel filter ─▶ × 0.3 ─▶ resample 125/12 to 2 Msps ─▶ rotator ─▶ HackRF at carrier_freq + tx_offset
```

The 0.3 scaling puts the +125 % peaks at 0.675 of the HackRF's full scale.
Kahn also has a 0.25 s delay after the filter (`tx_cushion`) that pre-fills
the buffers ahead of the HackRF, to ride out audio timing jitter.

**C-QUAM** (`epy_block_cquam`, an embedded Python block):

```
L, R ─▶ Hi Cut LPF ─▶ × level ─▶ envelope = clamp(1 + L+R, 0, 2.25)
                                 phase    = atan2(L−R + 25 Hz pilot, 1 + L+R)
                                 out      = envelope · e^(j·phase)
```

That's the 47 CFR 73.128 definition. A plain QUAM signal, (1 + L+R) +
j(L−R), would have the right phase but a distorted envelope for mono radios.
C-QUAM keeps QUAM's phase and replaces the envelope with exactly 1 + (L+R).

**Kahn ISB:**

```
L, R ─▶ Hi Cut LPF ─▶ × level ─┬─▶ L+R ─▶ delay 2209 ─▶ +1 ─▶ clamp 0 to 2.25 ─▶ envelope ─┐
                               └─▶ L−R ─▶ 6 kHz LPF ─▶ Hilbert (90°) ─▶ × −1 ─▶ + 15 Hz pilot ─▶ e^(j·phase) ─▶ ×
```

For small signals, (1 + S)·e^(jφ) ≈ 1 + S + jφ, and with φ = −H(L−R), that's
an independent-sideband signal: left on the lower sideband, right on the
upper. The phase modulator is linear (no corrector), and the envelope is
exactly 1 + (L+R), as in Kahn's own system. The Hilbert transformer has 4097
taps (an FFT filter) and holds its 90° down to about 150 Hz, so
separation falls off below that (see the table below). The L+R delay is the
L−R low-pass's and the Hilbert's group delay together, 161 + 2048 samples.
To put left on the upper sideband instead, change `lsb_left`'s constant from
`-stereo` to `stereo`.

### The 100 kHz offset

The HackRF is a direct-conversion transmitter. Two of its flaws land on the
frequency it's tuned to, or mirrored around it:

- **LO leak:** a small unmodulated carrier at the HackRF's centre frequency.
  With the station's carrier on the centre, the leak adds to it and shifts
  its amplitude and phase by a fixed amount. C-QUAM and Kahn decoders read
  the phase, so that's crosstalk and distortion.
- **IQ image:** a weak mirror image of the signal, flipped around the
  centre. Centred on the station, it swaps a little of the lower and upper
  sidebands: crosstalk between L and R for both systems.

So the HackRF tunes `tx_offset` (+100 kHz by default) above `carrier_freq`,
and a rotator moves the signal back down onto `carrier_freq`. The leak ends
up at the HackRF's centre, 100 kHz from the station, and the image 200 kHz
away on the same side. At 1.65 MHz with +100 kHz, that's 1.75 and 1.85 MHz
(1.8–2.0 MHz is the 160 m amateur band). With −100 kHz it's 1.55 and
1.45 MHz, inside the AM band. 0 puts the carrier back on the centre, for
comparison.

### The RF channel filter

`chan_filter` band-limits the modulated signal: a low-pass at ±`chan_bw`
around the carrier, with a 2 kHz transition. It's there for clipping
splatter. When the audio overdrives the modulator, the envelope clips at
−100 % and the phase jumps there, and that spreads energy far from the
carrier.

The widths are set by what each system needs:

- **C-QUAM, ±50 kHz.** C-QUAM's phase, atan((L−R)/(1 + L+R)), swings
  hard near −100 %, so loud high-frequency stereo has sidebands well
  beyond the audio bandwidth, and the decoder needs them. A filter just
  outside the audio band (±12 kHz) left a 5 kHz left-only tone at 80 % with
  1 dB of separation. At ±50 kHz it only touches the extreme case below.
- **Kahn, ±30 kHz.** Kahn's decoding doesn't care about the filter, but
  mono radios do: below ±20 kHz the envelope picks up distortion. ±30 kHz
  doesn't touch the signal at all.

Change `chan_bw` to try other widths.

## Simulated results

Each flowgraph run with test tones in place of the sound card and its
output (the 2 Msps stream, offset and all) in place of the HackRF. The
offset was checked at all three settings: the carrier lands on
`carrier_freq` each time.

**C-QUAM**, decoded with an ideal C-QUAM decoder, left-only tone. The
pilot measures 0.0500 rad at 25 Hz, and in mono there's no phase modulation.

| Tone | Separation | Decoded THD | Mono (envelope) THD |
|---|---|---|---|
| 1 kHz at 30 % | 104 dB | −117 dB | −126 dB |
| 1 kHz at 80 % | 103 dB | −96 dB | −116 dB |
| 5 kHz at 80 % | 79 dB | −80 dB | −95 dB |
| 9 kHz at 30 % | 110 dB | −126 dB | −114 dB |
| 9 kHz at 80 % | 64 dB | −43 dB | −63 dB |

The last row is the one the filter touches; without it, it's 102 dB,
−85 dB and −109 dB.

**Kahn**, with a left-only tone (right-only is the mirror image), at 9 %
and 28 % modulation. Mono (envelope) THD is −104 dB or better throughout.

| Tone | Upper sideband (should be empty) |
|---|---|
| 50 Hz | 14 dB down |
| 100 Hz | 33 dB down |
| 150 Hz | 65 dB down |
| 300 Hz | 96 dB down |
| 1 kHz | 103 dB down |
| 3 kHz | 83 dB down |
| 5 kHz | 36 dB down (the 6 kHz L−R low-pass is starting to cut in) |

In mono the two sidebands are equal.

**Splatter**, against the US AM emission mask (47 CFR 73.44: −25 dB at
10.2–20 kHz from the carrier, −35 dB at 20–30 kHz, sliding to −65 dB at
60 kHz, then −65 dB to 75 kHz and up to −80 dB beyond). Gaussian noise
stood in for program, at two levels: clipping now and then (about 0.3 % of
the time), and overdriven (about 9 %). This is an averaged spectrum, not the
rule's 10-minute peak hold, so treat it as a guide.

- Clipping now and then: both stay under the mask everywhere, with or
  without the filter.
- Overdriven, unfiltered: C-QUAM goes about 2 dB over at 30–75 kHz and
  13 dB over the −80 dB limit beyond 75 kHz. Kahn goes 9 dB over the
  −80 dB limit beyond 75 kHz. (Below 158 W, the limit beyond 75 kHz is
  −65 dB, which both meet.)
- Overdriven, filtered: C-QUAM stays under the mask everywhere. Kahn does
  too, except just above 10.2 kHz (below).

The closest either comes to the mask is just above 10.2 kHz, and that's
the audio itself: the audio filter's stopband starts 0.5 kHz above Hi Cut.
At C-QUAM's 10.2 kHz, overdriven audio stays under by 0.2 dB. At Kahn's
10.5 kHz it went 1 dB over. Setting Kahn's Hi Cut to 10.2 kHz matches the
two.

## Notes

- **Two clocks.** The sound card and the HackRF have separate clocks, so a
  long run can show an occasional audio overrun or underrun (`aO`/`aU`).
  Kahn's 0.25 s cushion covers jitter; C-QUAM doesn't have one.
- **Kahn's pilot level** isn't documented anywhere we found; the 5 % default
  is an assumption. Its 15 Hz frequency is.
- **The gain check runs once.** `tx_check` looks at `carrier_freq` and TX
  GAIN when the flowgraph starts. Raising TX GAIN while it runs isn't
  checked.
- **HackRF sample rate.** The HackRF runs at 192 kHz × 125/12 = 2 Msps. The
  Soapy HackRF sink only runs at whole-MHz rates, so keep it that way if you
  change `samp_rate`.

## Legal

Transmit only into a dummy load, or into a receiver or analyser by coax with
attenuators (30-60 dB). The AM broadcast band (530–1700 kHz) is licensed
spectrum. Unlicensed AM in the US (Part 15.219) is 100 mW into the final
stage, with no more than 3 m of antenna, feed line and ground lead
together, and a HackRF isn't a certified transmitter. The LO leak and IQ
image (100 and 200 kHz from the station) go wherever the station goes.

Both flowgraphs warn you before they start (a Python Snippet block,
`tx_check`) when `carrier_freq` is outside the AM band (naming shortwave,
aircraft radio, or 608 MHz and up), and when TX GAIN is above 20 dB. At
C-QUAM's default of 47 dB that's every start. It only warns; on a terminal
it waits 5 seconds first.
