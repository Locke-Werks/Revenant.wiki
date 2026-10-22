# Modes and Decoders

Every receiver in Revenant runs in one **mode** (the demodulator) and can carry one or more **decoders** that read its output and turn it into text or fields. This page lists both, what each is for, and what Revenant deliberately does not do.

For setting a receiver's mode and passband in the client, see [[Receivers]]. For digital voice and trunking, see [[Digital-Voice-and-Trunking]].

## Demodulator modes

These are the modes a receiver can be opened in, in the client or with `--vrx freq:mode` on the [[Command-Line]]. The default passband is what you get when you name no bandwidth.

| Mode | Name | Use it for | Default passband | What you hear |
| --- | --- | --- | --- | --- |
| AM | `am` | Airband, broadcast AM, shortwave broadcast | -5 kHz to +5 kHz | Envelope-detected audio |
| Synchronous AM | `sam` | AM under selective fading | -5 kHz to +5 kHz | AM audio from a recovered carrier |
| Narrowband FM | `nfm` | Land mobile, ham repeaters, NOAA weather, pagers, packet | -8 kHz to +8 kHz | FM audio |
| Wideband FM | `wfm` | FM broadcast | -100 kHz to +100 kHz | Broadcast audio; RDS on request |
| Upper sideband | `usb` | HF voice above 10 MHz, digital text modes | +300 Hz to +2700 Hz | SSB audio |
| Lower sideband | `lsb` | HF voice below 10 MHz | -2700 Hz to -300 Hz | SSB audio |
| Double sideband | `dsb` | DSB transmissions, AM with a weak carrier | -3 kHz to +3 kHz | Audio from a recovered carrier |
| CW | `cw` | Morse | -600 Hz to +600 Hz | A 700 Hz sidetone |
| Raw | `raw` | Complex baseband for a decoder or the M17 decoder | -6 kHz to +6 kHz | Nothing useful to listen to |
| P25 Phase 1 | `p25p1` | APCO P25 conventional and trunked voice, control channels | 12.5 kHz channel | IMBE voice, decoded in software |
| D-STAR | `dstar` | D-STAR DV on amateur bands | 6 kHz channel | Silent unless a vocoder plugin serves it |
| DMR | `dmr` | DMR Tier II and III | 12.5 kHz channel | Silent unless a vocoder plugin serves it |
| TETRA | `tetra` | TETRA V+D networks | 25 kHz channel | Silent (framing only) |

The CW passband is wide on purpose: the CW decoder finds every keyed tone in the audio, and stations are rarely on the same zero beat. Narrow it if you only want to listen.

TETRA needs a grid with channels of 96 kS/s or more. At 2.4 MS/s with 64 channels each channel is 75 kS/s, which is too narrow; use fewer channels or a faster source.

## Decoders

A decoder attaches to a receiver whose mode it reads. In the client, the decode pane under a receiver offers only the decoders that read that receiver's mode, with **auto** first. Decoding is on by default with **auto** selected, which attaches the decoder named after the mode (for example `p25p1` on a p25p1 receiver), and on a usb, lsb or nfm receiver every decoder that reads it. On the [[Command-Line]] the same names go to `--decode`.

| Decoder | Name | Reads | What it reports |
| --- | --- | --- | --- |
| P25 Phase 1 | `p25p1` | `p25p1` or `raw` receiver | NAC, data unit type, talkgroup, source, encryption algorithm and key, control channel TSBKs including grants |
| D-STAR | `dstar` | `dstar` or `raw` receiver | The radio header's four callsigns, suffix and flags, then one message per voice superframe |
| DMR | `dmr` | `dmr` or `raw` receiver | Per timeslot: voice header, embedded LC and terminator with talkgroup, source, service options and privacy; CSBKs; data headers; Short LC |
| TETRA | `tetra` | `tetra` or `raw` receiver | Sync bursts: colour code, country code (MCC), network code (MNC), timeslot, frame numbers |
| M17 | `m17` | `p25p1` or `raw` receiver | Link setup callsigns, type, encrypted flag, end of stream |
| RTTY | `rtty` | `usb` or `lsb` | Text at 45.45 baud, 170 Hz shift, mark on 2125 Hz |
| SITOR-B | `sitor_b` | `usb` or `lsb` | Collective FEC text, 100 baud, 170 Hz shift around 1700 Hz |
| NAVTEX | `navtex` | `usb` or `lsb` | Messages with area, subject and serial |
| PSK31 | `psk31` | `usb` or `lsb` | Varicode text, tone at 1000 Hz in the audio, 40 Hz AFC |
| PSK63 | `psk63` | `usb` or `lsb` | As PSK31 at 62.5 baud |
| QPSK31 | `qpsk31` | `usb` or `lsb` | PSK31 with convolutional coding |
| CW | `cw` | `cw`, `usb` or `lsb` | Every keyed tone from 200 to 2800 Hz as its own stream, with pitch and speed in WPM |
| AX.25 and APRS | `ax25` | `nfm` | 1200 baud packet frames with APRS position, Mic-E, status and messages parsed |
| POCSAG | `pocsag` | `nfm` | Pages at 512, 1200 and 2400 bit/s with address, function and message |
| AIS | `ais` | `nfm` | Ship messages 1 to 5, 11, 18, 19, 21 and 24: MMSI, position, speed, course, name, call sign |
| VHF DSC | `dsc` | `nfm` | Channel 70 distress alerts, relays, acknowledgements and calls |

For the PSK decoders, tune so the signal's tone sits at 1000 Hz in the receiver's audio.

### RDS

RDS is handled by the RDS pane on a `wfm` receiver rather than the decoder menu. Turning RDS on rebuilds the receiver at 171000 S/s so the 57 kHz subcarrier survives; the audio you hear stays the station's programme in mono while RDS is on. The pane always shows the decoder's health (locked, no RDS on the station, faulted, or waiting) alongside what it decoded: station name (PS), programme type, radiotext, PI code and, in RBDS regions, the call sign.

Set the region on the [[Command-Line]] with `--rds-region rbds` (North America, the default) or `--rds-region rds` (everywhere else). The two programme-type tables disagree on most entries, so the wrong region mislabels almost every station.

![RDS pane on a WFM receiver showing station name, programme type and radiotext](images/rds-pane.png)

### The decode log

Decoded lines appear in the log under the receiver, newest at the bottom. The log follows new lines until you scroll up, then holds still. Click a line to open its fields; copy and clear work on one line or the whole log. If the engine refuses a decoder on a receiver, a chip says so and its tooltip carries the engine's reason. An encrypted call is shown with a dim **encrypted** chip and is not an error.


## Not supported

| Mode or feature | Why |
| --- | --- |
| Decryption of anything | Out of scope permanently. Encrypted traffic is reported as encrypted and nothing more. |
| DMR, D-STAR, NXDN, dPMR, P25 Phase 2, Yaesu Fusion voice audio | The AMBE and AMBE+2 voice codecs have no published specification, so they cannot be implemented. A hardware vocoder plugin can supply audio; see [[Digital-Voice-and-Trunking]]. Framing and metadata still decode for DMR and D-STAR. |
| P25 Phase 2 | TDMA framing not implemented, and its voice is AMBE+2. |
| TETRA voice audio | Only synchronisation bursts are decoded today. |
| M17 voice audio | Link setup and stream frames decode; Codec 2 audio is not wired in. |
| Yaesu System Fusion, FLEX, MELPe | Blocked until the specification document is obtained. |
| LoRa, LoRaWAN, Meshtastic, DAB+ audio, DRM audio, HD Radio, Sigfox, mioty, DVB-S2X, digital TV | Live patents that a GPL-3.0 project cannot carry. |
| Motorola Capacity Plus, Connect Plus, Capacity Max, Hytera XPT trunk following | No public specification. Capacity Plus bursts still decode as ordinary DMR. |
| EDACS, ProVoice, iDEN, ReFLEX, PDT | Nothing published to work from. Signals can still be detected and classified. |

Signal identification is always in scope: Revenant may tell you a signal is P25, DMR or an unknown FSK carrier even where it cannot decode it. See [[Detection]].
