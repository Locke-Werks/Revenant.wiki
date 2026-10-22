# Receivers

A receiver demodulates one channel inside the span. You can run up to 64 at once. They live in the receivers panel, docked under the waterfall by default.

![The receivers panel docked, with three receivers in the rack and the focused one's controls](images/receivers-docked.png)

## The rack

The rack is the left column of the receivers panel. Each receiver has a strip:

| Part of the strip | Does |
| --- | --- |
| Colour bar | The receiver's colour, also used for its marker on the span, its band on the ruler and its fine-tuning display. Eight colours repeat past the eighth receiver; the strip's number tells them apart |
| Label and frequency | Where it is tuned |
| Mode | Its demodulator |
| Meter | Its live level |
| Gain slider | Its level in the mix, from 0 dB down to -40 dB, then off |
| **M** | Mute this receiver |
| **S** | Solo this receiver. While a solo is on, only the soloed receiver is heard. A new solo replaces the old one |
| **×** | Remove this receiver |
| **STT** | Shown in the receiver's colour while it is being transcribed |

The rack header has:

- **+ add**: put a new receiver on the span centre (`Ctrl+N`).
- **clear**: remove every receiver the rack can remove, and turn **auto DV** off so it does not reopen them.
- **auto DV**: while on, every verified P25, DMR, D-STAR, TETRA or M17 detection that no receiver covers gets a receiver of its own. See [[Digital-Voice-and-Trunking]].
- **pop out** / **dock**: move the panel to its own window and back.

One receiver is **focused**. The rest of the panel (dial, mode, filter, fine-tuning display, decoding, RDS) is about the focused one. The others keep running and keep playing, but nothing retunes them until you focus them.

Receivers opened by an engine plugin, such as a trunk tracker's voice calls, can be muted, soloed and turned down, but not focused or removed. The plugin closes them when the call ends.

The rack is not restored after a restart. The radio is reopened; the receivers are not.

## Adding, focusing and removing

| To | Do |
| --- | --- |
| Add a receiver on the span centre | **+ add** or `Ctrl+N` |
| Add a receiver at a frequency | Double click on the spectrum or waterfall away from other receivers |
| Open the first receiver | Click on the span with an empty rack |
| Focus a receiver | Click its strip, or click inside its band on the span |
| Focus next / previous | `Ctrl+PgDown` / `Ctrl+PgUp` |
| Solo the focused receiver | `Ctrl+Shift+S` |
| Remove the focused receiver | `Ctrl+Del`, **remove** in its controls, or **×** on its strip |

A double click on a full rack keeps the first click's retune and says the rack is full.

## Mode

The mode selector shows `am`, `nfm`, `wfm`, `usb`, `lsb`, `dsb`, `cw`, `raw` and `sam` in a row, and **P25**, **D-STAR**, **TETRA** and **DMR** behind the last segment, which reads **digital** (or the digital mode in force).

`Alt+1` to `Alt+9` switch to the nine row modes in that order. The digital modes have no default keys; use the selector or the command palette (`mode p25`, for example).

Changing mode keeps the receiver; its filter goes to the new mode's default unless you set edges by hand. For what each mode and decoder does, see [[Modes-and-Decoders]].

## Filter width

Next to the mode is **width**, with `−`, `+` and **default**.

| To | Do |
| --- | --- |
| Widen / narrow by 100 Hz | `+` / `−`, or `Ctrl+=` / `Ctrl+-` |
| Go back to the mode's default | **default** or `Ctrl+0` |
| Move one edge | Drag it on the fine-tuning display |
| Move both edges | `Shift`-drag on the fine-tuning display |
| Use the keyboard on the edges | Click the fine-tuning display or press `Ctrl+E`, then use the keys below |

Filter display keys (10 Hz per step, 100 Hz with `Shift`, 1 Hz with `Ctrl`):

| Keys | Does |
| --- | --- |
| `[` / `]` / `\` | Select the low edge / high edge / both |
| `Left` / `Right` | Move the selection down / up |
| `Up` / `Down` | Widen / narrow both edges |
| `Home` | Mode's default filter |
| `Esc` | Cancel a drag |

The fine-tuning display draws what you asked for and, when it differs, what the engine granted in a dimmer pair of rules.

## The filter expansion

Click **filter ▸** to open the rest of the receiver's settings:

| Item | What it is |
| --- | --- |
| demodulation rate, edge limit, granted | What the engine reports about the filter |
| **AGC** | The receiver's automatic gain. Turning it off holds the gain it had |
| **squelch** | See below |
| noise controls | Blanker, notches, noise reduction and noise profile. See [[Noise-Reduction]] |

### Squelch

The squelch slider runs in whole dBFS from -119 to -10, with **open** at the bottom stop. Open never shuts.

1. Open **filter ▸**.
2. Watch the receiver level shown beside the slider while no one is transmitting.
3. Set the slider just above that level.
4. A **gate shut** or **gate open** chip shows the current state.

A shut gate mutes everything fed from that receiver, decoders included. The meter and displays carry on.

## Volume and audio

![The audio controls](images/audio-controls.png)

The audio section of the panel is the master for every receiver:

| Control | Does |
| --- | --- |
| **listen** | Turns the audio on. Stays on across a retune, a mode change and a reconnect |
| volume slider | Output volume. `Alt+=` / `Alt+-` from the keyboard |
| **mute** | Mutes the output. `Ctrl+M` |
| **DV** | Boosts decoded digital voice (P25, D-STAR, DMR) by 0 to 30 dB, since it is not levelled by the engine |
| sound card | The output device |

Every receiver that is heard is mixed together, each at its strip gain. The section also shows counters such as **late audio skipped** and **realigned** when the mix has had to correct timing. TETRA and raw receivers make no audio.

## AFT

AFT (automatic frequency tracking) follows a slowly drifting carrier by nudging the receiver's centre.

1. Tune the receiver onto the signal.
2. Tick **AFT** beside the receiver's dial, or press `Ctrl+T`.
3. A chip beside it says what AFT last did.

AFT has a deadband and a rate limit. It only acts on a signal confirmed across several analysis windows, and it never chases fast moves. Tuning by hand always wins; AFT resumes from where you leave it. It is off by default.

## Auto filter

The auto filter fits the passband to the signal once, when you tune onto it.

1. Tick **auto filter** beside AFT, or press `Ctrl+Shift+F`.
2. Click a detection, or tick the box while already on a signal.
3. The filter is measured from the fine-tuning display over about half a second, then the edges ease to the fit. A chip says what the fit did.

It is armed only by a click on a detection or by ticking the box. Tuning by hand, the wheel, a mode change, or touching the filter cancels a fit still measuring. A click on a labelled detection fits the filter whether or not the box is ticked. It is off by default and not remembered.

| Mode | Fit |
| --- | --- |
| AM | Symmetric about the carrier, out to the outermost mirrored sideband lines |
| USB, LSB | From the suppressed carrier to the far edge of the occupied band, on whichever side holds more power |
| CW, and sideband signals under 500 Hz | A window on the tone, at least 100 Hz |
| NFM, WFM, DSB | Symmetric about the centre, out to the occupied band's edge |
| raw | Nothing |

The fine-tuning display must be open for a fit, since the fit reads it.

## Docking and popping out

The panel starts docked under the span, behind a divider you can drag.

| To | Do |
| --- | --- |
| Pop the panel into its own window | **pop out** in the rack, or `Ctrl+Shift+W` |
| Dock it again | **dock**, `Ctrl+Shift+W`, or close the receivers window |
| Hide or show it | **receivers** in the top bar, or `Ctrl+R` |

![The receivers popped out into their own window](images/receivers-popped-out.png)

Docked, RDS, decoding and audio sit in a column to the right. Popped out, they stack under the fine-tuning display. The fine-tuning waterfall keeps its history across a pop. Whether the panel is popped out, shown, and how tall the dock is are remembered across restarts.

All keys work in either window.

## Decode log

Under RDS sits the decode section, for modes a decoder reads.


1. Pick a decoder from the menu. **auto** attaches the decoder named after the mode, or every audio decoder that reads it.
2. Turn the decode switch on.
3. Lines appear newest at the bottom. Scroll up to pause following; **newest** jumps back.

Each line has a time (in the receiver's own stream, `hh:mm:ss.t`), the decoder, and the text. Click a line to see its fields. Copy acts on one line or the whole log; clear empties it. The log keeps 2000 lines.

The decoder menu is absent on `am`, `dsb`, `wfm` and `sam`, though the log still appears there if speech to text has written to it. On sideband receivers, picking a decoder by name gives a quieter log than **auto**, which runs seven decoders at once. Which decoders each mode offers is on [[Modes-and-Decoders]].

## Speech per receiver

The **speech** selector (**auto**, **on**, **off**) in the receiver's controls decides whether this receiver is transcribed while the top bar's **speech** switch is on. See [[Captions-and-Transcription]].

## Recording audio

The receivers panel has no control for recording a receiver's demodulated audio to a file. To keep what was received, use the rolling capture of the raw stream; see [[Capture-and-Playback]].
