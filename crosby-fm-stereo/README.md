# crosby-fm-stereo

A GNU Radio transmitter and receiver for **Crosby FM-FM stereo**, the 1958
multiplex system proposed by Murray Crosby. It was one of the systems the FCC considered
before adopting today's pilot-tone stereo in 1961. Instead of a 19 kHz pilot
and an AM subcarrier, the L−R signal frequency-modulates a 50 kHz
subcarrier.

| File | What it is |
|---|---|
| `crosby_tx.grc` | Transmitter, for a HackRF |
| `crosby_rx.grc` | Receiver, for an RTL-SDR (see [The receiver](#the-receiver)) |

Author: Michael Foley (KK4EKN).

| | |
|---|---|
| Main channel | (L+R)/2 at 50 % of the 75 kHz deviation in stereo, 100 % in mono |
| Stereo subchannel | (L−R)/2 frequency-modulates a 50 kHz subcarrier, ±25 kHz |
| Subcarrier injection | 50 % of the 75 kHz deviation, band-limited to about 19–81 kHz so its sidebands stay out of the mono channel |
| Pilot | none |
| Pre-emphasis | none in the flowgraph; done upstream (e.g. in Stereo Tool) |

Mono listeners hear the L+R channel 6 dB quieter than with a mono
transmitter. That's the price of the Crosby system's 50 % main-channel
injection. The **Stereo** checkbox in the GUI switches to plain mono at full
level and turns the subcarrier off.

## Requirements

- GNU Radio 3.10 with gr-soapy.
- Transmitter: a HackRF (SoapyHackRF). On MSYS2 that's
  `mingw-w64-ucrt-x86_64-gnuradio` plus `mingw-w64-ucrt-x86_64-soapyhackrf`.
  It also needs an audio input at **192 kHz** stereo. The composite is built
  at the audio rate, and the 50 kHz subcarrier with its sidebands needs
  192 kHz. Stereo Tool into a virtual audio cable works well.
- Receiver: an RTL-SDR (SoapyRTLSDR; on MSYS2,
  `mingw-w64-ucrt-x86_64-soapyrtlsdr`) and a sound card.

## Running the transmitter

Open `crosby_tx.grc` in GNU Radio Companion, set `tx_freq` and `hackrf_vga`
(and `hackrf_amp`, the +14 dB amplifier, off unless you need it), then run
it. Before it starts it warns you if the frequency is outside the FM band or
the gain is high enough for an antenna to put it on the air (see
[Legal](#legal)). The GUI shows the composite spectrum. You should see L+R below
15 kHz and the subcarrier around 50 kHz.

## Signal flow

```
audio 192k ─▶ 15 kHz LPF (L, R) ─┬─▶ (L+R)/2 × main_inj ─▶ delay ───────────────────────────────┐
                                 └─▶ (L−R)/2 ─▶ ½-sample delay ─▶ FM ±25 kHz ─▶ band-limit ±31 kHz ─▶│
                                                          × 50 kHz LO (× sub_inj) ─▶ real ─▶+─▶ composite
composite 192k ─▶ resample to 2 Msps ─▶ FM ±75 kHz ─▶ HackRF (Soapy, whole-MHz rates only)
```

The L+R path is delayed by the subcarrier filter's group delay so the two
line up. The resampling ratio is worked out from `mpx_rate` and `rf_rate`, so
changing either one keeps them consistent.

The half-sample delay (`sub_align`, a two-tap average `[0.5, 0.5]`) is there
because GNU Radio's Frequency Modulator gives each sample's frequency to the
half sample before it, so L−R would otherwise lead L+R by half a sample:
2.6 µs at 192 kHz. That costs stereo separation in any receiver that measures
the subcarrier's frequency exactly, worst at high frequencies.

## Notes

- **Two clocks.** The sound card and the HackRF have separate clocks, so a
  very long run can show an occasional audio overrun or underrun (`aO`/`aU`)
  as they drift apart. That's normal for this kind of flowgraph.
- **Subcarrier bandwidth.** Band-limiting the subcarrier to ±31 kHz is
  narrower than its Carson bandwidth at full deviation (about ±40 kHz).
  Loud, high-frequency stereo content therefore picks up a little
  distortion: about −46 dB THD+N on a 10 kHz left-only tone at 90 % level, in
  simulation. Without that limit the lower sideband would fall into the mono
  channel.
- **HackRF sample rate.** The Soapy HackRF sink only runs at whole-MHz rates
  (2, 3, 4 Msps and so on). An earlier version of this flowgraph used
  3.84 Msps, which doesn't work: the station came out at about half its
  deviation. Keep `rf_rate` at a whole MHz; `up_rf` follows it.
- **Simulated results.** This flowgraph, run with a tone in place of the sound
  card and played through this folder's receiver: see
  [Measured separation](#measured-separation). Played through the
  [all-mode-receiver](https://github.com/axle2152/all-mode-receiver)'s Crosby
  add-on: subcarrier 50% at 50.0 kHz, and stereo separation of 60 dB at 1 kHz
  and 45 dB at 10 kHz (a left-only tone at 90%). Without the half-sample
  delay it was 42 dB and 22 dB. A receiver that runs at the same 192 kHz,
  with the same half sample in its own discriminator, cancels it and hides
  the difference.

## The receiver

`crosby_rx.grc` receives a Crosby station on an RTL-SDR and plays it in
stereo. It undoes what the transmitter does: one FM discriminator for the
station, a second one for the 50 kHz subcarrier, then the matrix.

```
RTL-SDR 1.92 Msps ─▶ channel LPF ±160 kHz, ÷5 ─▶ FM discriminator (75 kHz = 1.0) ─▶ composite 384k
composite ─┬─▶ 15 kHz LPF ─▶ ½-sample delay ─▶ delay ─▶ × sum_k ──────────────────────────┬─▶ L = sum + diff
           └─▶ 19–81 kHz channel filter, 50 kHz to DC ─▶ FM discriminator ±25 kHz ─▶ 15 kHz LPF ─▶ × lmr_k ─┘   R = sum − diff
                      └─▶ power, 50 ms average ─▶ dB ─▶ subcarrier meter and stereo detect
L, R ─▶ 75 µs de-emphasis ─▶ ÷8 to 48 kHz ─▶ sound card
```

Open it in GNU Radio Companion and run it. The window shows the mode, the
subcarrier level, the composite spectrum (L+R below 15 kHz and the
subcarrier around 50 kHz) and the decoded audio spectrum.

| Control | What it does |
|---|---|
| Frequency | the station, in 200 kHz steps (US odd tenths, 88.1–107.9 MHz) |
| RTL gain | the tuner gain, 30 dB by default |
| Stereo allowed | untick for mono. The level stays the same either way |
| Stereo detect threshold | subcarrier level above which the station counts as stereo, −6 dB by default |
| L−R gain | separation trim. 1.0 for this folder's transmitter |
| Delay trim | moves L+R by whole samples at 384 kHz. 0 for this folder's transmitter |

**Stereo detection.** Crosby has no pilot, so the subcarrier itself is the
stereo indicator. The meter reads the subcarrier's power after the channel
filter, scaled so that full 50 % injection reads 0 dB. In simulation a
Crosby stereo station reads −0.2 dB and a clean mono station −60 dB. Noise
also lands in the subcarrier band: a mono station with noise reads about
minus its carrier-to-noise ratio (in 200 kHz), so −20 dB at 20 dB CNR. It
only reaches the −6 dB threshold at the edge of reception. There's no
hysteresis, so a signal right at the threshold can flip between stereo and
mono a few times a second. If that happens, raise the threshold (see
[To do](#to-do)).

When the station is in stereo, L+R arrives at half level (the Crosby 50 %
main-channel injection), so the receiver doubles it. That follows whether
the station is sending the subcarrier, not the **Stereo allowed** box, so
forced mono on a stereo station plays at the same level as stereo.

**Timing.** The L+R and L−R paths must line up to a fraction of a sample.
The two 15 kHz filters are identical, so the difference is the subcarrier
channel filter (115 samples, matched by `rx_delay`) plus half a sample from
the subcarrier discriminator. The discriminator measures frequency between
two samples, so it reports it half a sample late: 1.3 µs at 384 kHz.
`sum_align`, a two-tap average `[0.5, 0.5]`, delays L+R by the same half
sample. It's the receiving end of the transmitter's `sub_align`.

### Measured separation

The transmitter (a tone in place of the sound card, left only at 90 %) into
the receiver, in simulation, with no noise:

| Tone | Separation | Without `sum_align` |
|---|---|---|
| 1 kHz | 92 dB | 48 dB |
| 5 kHz | 62 dB | 34 dB |
| 10 kHz | 46 dB | 28 dB |
| 15 kHz | 35 dB | 24 dB |

What's left at high frequencies comes mostly from the transmitter: its
half-sample delay is also a two-tap average, which is 0.26 dB down at 15 kHz
at 192 kHz, and the subcarrier band-limit.

### Receiver notes

- **Two clocks.** The RTL-SDR and the sound card have separate clocks, so a
  long run can show an occasional `aU` or `aO` from the audio sink.
- **De-emphasis** is 75 µs (North America), applied to L and R after the
  matrix, to match pre-emphasis done on L and R before the transmitter.
  Elsewhere change `deemph_l` and `deemph_r` to 50 µs.
- **Other stations.** On an ordinary pilot-tone stereo station, the 38 kHz
  L−R subcarrier and RDS fall inside the 19–81 kHz filter too, so they show
  on the meter. They're not FM subcarriers, so if one ever crossed the
  threshold the receiver would decode noise as L−R and double L+R. Raise the
  threshold above that station's reading.

### To do

- **Stereo detection.** It's a plain level threshold with no hysteresis,
  polled 4 times a second, so a reading right at the threshold flips
  between stereo and mono, with a 6 dB jump in L+R each time. It also
  can't tell a Crosby subcarrier from noise, or from a pilot-tone station's
  38 kHz subcarrier, by anything but level. To revisit: hysteresis (or a
  hold time), and a test that the subcarrier is a constant-envelope FM
  carrier, which noise and DSB-SC aren't.

## Legal

Transmit only into a dummy load or a shielded/cabled setup, or within your
local low-power rules. The FM broadcast band is licensed spectrum, and the
unlicensed allowance is tiny: US Part 15 allows 250 µV/m at 3 m, about
19 nW, on a 200 kHz channel (Crosby's 20 dB bandwidth fits it, at about
180 kHz). A HackRF isn't a certified Part 15 transmitter, and it can put out
thousands of times that, so a HackRF on an antenna isn't a Part 15 station.

The flowgraph warns you before it starts (a Python Snippet block, `tx_check`)
when `tx_freq` is outside the FM band (108 to 137 MHz above it is aircraft
radio), at 608 MHz and up, or when `hackrf_vga` is above 20 dB or
`hackrf_amp` is on. It only warns; on a terminal it waits 5 seconds first.
