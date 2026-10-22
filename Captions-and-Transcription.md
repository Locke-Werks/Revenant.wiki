# Captions and Transcription

Revenant can turn what its receivers hear into text. The text appears as captions on the waterfall, beside the transmission it came from, and as lines in the decode log.

Speech recognition is whisper.cpp running in the engine on the engine's GPU (Vulkan). Nothing is sent off the machine.


## Turning it on

1. Open a radio and add at least one receiver. See [[Receivers]].
2. Click **speech** in the top bar, or press `Ctrl+Shift+T`. The same switch is under **settings**, **speech**, **speech to text on every receiver**.
3. The first time, the engine downloads the model. Watch the chip beside the switch.
4. When the chip reads **ready**, captions appear as people talk.

The switch belongs to the engine and is shared by every connected client. Revenant remembers your last setting and sends it again when it reconnects to an engine. If the engine cannot transcribe, the switch is greyed with the reason on hover.

## The model download

The model is Whisper large-v3-turbo in whisper.cpp's format, about 1.6 GB. It is not part of the installer. It is downloaded the first time the switch goes on, into `%LOCALAPPDATA%\Revenant\models`, and verified by SHA-256.

The chip beside the switch shows progress:

| Chip | Means |
| --- | --- |
| **model 42%** | Downloading |
| **checking model** | Verifying the download |
| **loading model** | Loading onto the GPU |
| **model failed** | The download or load failed. Hover for the engine's reason. Turn the switch off and on to retry |
| **ready** | Transcribing |
| **N queued** | Utterances are waiting. A number that keeps climbing means recognition is falling behind |

Hover **ready** to see the GPU in use, which receivers are being transcribed, and counters for transcribed, dropped (queue full) and rejected (not speech).

## Which receivers are transcribed

With the switch on, each receiver follows its own **speech** setting (**auto**, **on**, **off**) in the receiver's controls.

| Setting | Does |
| --- | --- |
| **auto** (default) | Transcribes every mode that makes speech, except wfm |
| **on** | Transcribes this receiver whatever its mode. Use it to pick a wfm talk station |
| **off** | Leaves this receiver out |

| Mode | Under auto |
| --- | --- |
| am, sam, nfm, usb, lsb, dsb | Transcribed |
| P25 | Transcribed |
| D-STAR, DMR | Transcribed when a vocoder plugin is loaded; otherwise their audio is silent and nothing is cut |
| wfm | Left out (broadcast FM is mostly music), unless set to **on** |
| raw, TETRA, cw | Never transcribed, even when set to **on** |

A note beside the selector explains the current state, for example **waiting for speech**, **auto leaves wfm out** or **no speech on cw**. A rack strip whose receiver is being transcribed shows **STT** in the receiver's colour.

## How speech is cut into utterances

- **Digital voice** is cut by call.
- **Analogue with a squelch set** is cut by the squelch. Setting a squelch gives cleaner utterances. See [[Receivers]].
- **Analogue with the squelch open** is cut by a level detector that opens 10 dB over the noise and holds for 0.6 s after speech stops.

Anything reaching 28 s is cut there.

## Captions on the waterfall

- A caption is pinned to the waterfall rows where its utterance **ended**, beside the receiver's passband: to the right where it fits, otherwise to the left, with a short leader in the receiver's colour.
- It scrolls down with the rows, so it stays next to the time the speech was on the air.
- At the bottom edge it stops, holds, and fades out over the same time it took to cross the waterfall.
- Captions that would overlap stack rather than being dropped.
- A caption is at most 40 columns and three lines, cut with an ellipsis. Up to 64 are kept on screen.
- A transcript the recogniser was unsure of (confidence under 0.5) is drawn dimmer.
- A retune does not move captions: each keeps the frequency its receiver had. One whose frequency is now off the span is held inside the nearer edge.

**Hover a caption** to open a card in the waterfall's top right corner with the receiver, its mode and frequency, the talkgroup and source where the protocol gave them, the whole text, the confidence and how long the text took.

Under **settings**, **display**, **caption hover zoom** sets how far a hovered caption grows. At **none** it keeps its size and only unfolds to its full text.

## In the decode log

Every transcript is also a line in the decode log, with decoder **speech**, under the receiver it came from. The log appears under any receiver while it holds lines, including am and wfm receivers that have no decoder. Click a line for its details: passband, timing, confidence, no-speech probability, latency and call fields. A doubtful line is dim and carries an **unsure** chip.

## Relation to auto DV

The speech switch is independent of the rack's **auto DV** switch. Auto DV only opens receivers on digital voice; speech to text then transcribes them like any other receiver. See [[Digital-Voice-and-Trunking]].

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Switch greyed | The engine has no recogniser, or is older than speech to text. Hover for the reason |
| Stuck at **model failed** | Hover for the reason, then toggle the switch off and on |
| No captions on a wfm station | Set the receiver's **speech** to **on** |
| No captions on a D-STAR or DMR receiver | No vocoder plugin is loaded. Check **radio**, vocoders |
| Queue keeps growing | Fewer receivers, or set busy ones to **off** |

See also: [[Troubleshooting]].
