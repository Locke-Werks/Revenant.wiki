# Detection

Revenant runs a wideband detector over the whole span the radio delivers. It finds signals, tracks them over time, tries to identify what each one is, and lets you click any of them to tune a receiver with the right mode and bandwidth.

## How it works

1. **Detect.** Every spectrum frame, the detector looks for energy above the threshold you set, measured as SNR in a 2500 Hz reference bandwidth. Using a reference bandwidth makes one number mean the same thing for a 50 Hz carrier and a 200 kHz broadcast.
2. **Track.** Detections that persist from frame to frame become tracks. A track that drops out is held for a while and then decays, so a signal that pauses does not vanish at once.
3. **Identify.** The engine places a probe receiver on live tracks, oldest unidentified first, collects about two seconds of baseband, and characterises it. Where the family and width make a protocol plausible, it runs the matching decoder over the extract and claims a protocol only when the decoder verifies it.
4. **Label.** The result travels with the track as its label, which the client draws on the span.

The engine runs 4 probe receivers by default (`--probes` on `revenant-engine`, at most 16, 0 for none). With no probes, every detection is unlabelled.

## The detector controls

The detector's three settings sit in the control row under the top bar.

| Control | What it does | Scope |
| --- | --- | --- |
| **detect** | The detection threshold in dB of SNR in 2500 Hz, -3 to 40 dB. Lower finds more and invents more. The number beside it is the value in force. | The engine. Every client sees the result and the last writer wins. The number turns the warning colour if another client set something else. |
| **held** | Hides tracks that have not been detected continuously for long enough. Reads "saturated" at the right-hand stop, where only an unbroken carrier of about 8 s qualifies. | This window only. |
| **stronger** | Hides detections that stood only a little above the threshold. Anything below 0.5 shows everything, labelled "all". | This window only. |

The readout after them shows how many of the detector's tracks clear both bars, such as `12/30`. **starting** means the detector has not decided yet, which is not the same as an empty band. **stopped** means no stream is running.

All three settings are remembered across restarts. `Ctrl+Shift+D` puts the arrow keys on the threshold. See [[Keyboard-Shortcuts]].

![Control row showing the detect, held and stronger sliders and a 12/30 count](images/detector-controls.png)

### What "held" is not

The value behind **held** is called confidence in the engine, but it measures only how long a track has been detected without a break. It reads no SNR and no shape and reaches about 1.0 in 1.3 s for anything that stays put. It does not say a signal is real. A strong intermodulation product clears it as easily as a station. To hide weak signals, use **stronger**; to deal with interference, look at the gain and the front-end notes in the status drawer.

## What the overlay shows

Each detection that clears both bars is bracketed on the spectrum in magenta. The bracket covers the bandwidth the detector measured, not a default width. Its label names what the signal is:

| Label kind | Examples | Where it comes from |
| --- | --- | --- |
| Verified protocol | P25, P25 control, DMR, D-STAR, TETRA, M17, POCSAG, AX.25, RTTY, SITOR-B, PSK31, CW (Morse) | A decoder verified frames on the probe's extract |
| Modulation family | AM, NFM, WFM, CW (carrier), 2FSK, BPSK, OFDM | The characteriser's reading of the extract |
| Sideband | USB, LSB | A talker on a suppressed carrier, by the side it sits on |
| None | (no label) | The probe ran and could not place it, or no probe has reached it yet |

Hover a bracket for its card: frequency, bandwidth, SNR, how long it has been held, and the label with how it was reached.

An unlabelled signal is a real answer. Revenant does not guess the nearest label. You can still click it and listen.

![Span with three labelled detection brackets and the hover card open on a P25 signal](images/detection-overlay.png)

### Known limits of identification

- **WFM is only labelled where a probe fits.** A probe runs at four times the detection's width, so on a 2.4 MS/s span a 200 kHz broadcast is too wide and stays unlabelled.
- **TETRA needs channels of 96 kS/s or more** (see [[Modes-and-Decoders]]).
- **A PSK label with no symbol rate on a weak signal is often a carrier.** Treat it with suspicion.
- On a recording played faster than real time, probes fall behind; play it at 1x when labels matter. See [[Capture-and-Playback]].

## Click to tune

Click a detection bracket on the spectrum or waterfall to tune the focused receiver to it. The click sets:

- The **frequency** to the detection's centre.
- The **mode** from the label: a protocol goes to the mode its decoder reads (P25 and M17 to `p25p1`, DMR to `dmr`, D-STAR and TETRA to their own modes, POCSAG and AX.25 to `nfm`, RTTY, SITOR-B and PSK31 to `usb`, Morse to `cw`, RDS to `wfm`). An analogue label sets that mode by name.
- The **decoder** for a verified protocol, so decoding starts at once.
- A narrow digital family with no protocol gets `usb`, so its tones land in the audio.

If the label is unknown, the click falls back to choosing a mode from the signal's width with that mode's default passband. If the click hits no detection at all, the receiver opens in the mode the band plan gives that frequency. If you already set the receiver's mode yourself, a click retunes it without changing the mode.

If a signal is wider than one channel can carry, the receiver is narrowed to what fits and the client says so.

Tuning and receiver handling in general are on [[Tuning]] and [[Receivers]].

## Auto DV

**auto DV** in the receiver rack header opens a held receiver on every verified P25, DMR, D-STAR, TETRA or M17 signal on the span, in the mode a click would set. It skips control channels, opens one receiver where two such signals sit within half a channel of each other, and is off at every launch. Details and its interaction with trunk following are on [[Digital-Voice-and-Trunking]].

## Detection on the command line

`revenant-cli --detect` prints the live track list instead of drawing it: centre, bandwidth, SNR, confidence, margin, age, and a last column with the probe's reading ("-" before a probe has run, "unknown" when it named nothing). `--characterise <hz>` asks what modulation is at one frequency. Every tuning flag is on [[Command-Line]].
