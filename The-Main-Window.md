# The Main Window

Revenant has one main window. From top to bottom it holds the top bar, the control row, the spectrum, the frequency ruler, the waterfall and, docked under them, the receivers panel.

![The main window with a radio open and two receivers in the rack](images/main-window.png)

## Layout

| Area | What it is for |
| --- | --- |
| Top bar | Tuning the radio, picking a band, opening panels, the speech switch and the engine status |
| Control row | Front-end gain and the three detector settings |
| Spectrum | Live power across the visible span, with detection brackets, the noise floor marker and the peak marker |
| Ruler | Frequency ticks for the span, with each receiver's passband marked in its colour |
| Waterfall | Spectrum history, newest row at the top, with detection boxes and speech captions |
| Receivers panel | The receiver rack and the focused receiver's controls. See [[Receivers]] |

The spectrum, ruler and waterfall share one horizontal mapping, so a tick on the ruler sits over the column it names on both displays.

## The top bar

From left to right:

| Control | Does |
| --- | --- |
| **tune** and the frequency dial | Sets the radio's centre frequency. See [[Tuning]] |
| band shortcuts and **bands ▾** | Jump to a band. The shortcuts hide when the bar is too narrow; the menu stays |
| **memories** | Opens the frequency manager (`Ctrl+B`) |
| **capture** | Opens what the rolling capture caught (`Ctrl+Shift+C`). See [[Capture-and-Playback]] |
| **bursts** | Opens the burst timeline window, a lane per frequency |
| **radio** | Chooses a radio or opens a recording (`Ctrl+O`). Reads **radio: none open** in the warning colour when nothing is open. Calibration lives here; see [[Calibration]] |
| **settings** | Detection, display, band plan, radio, speech and capture settings (`Ctrl+,`) |
| **receivers** | Shows or hides the receivers panel (`Ctrl+R`) |
| **speech** | Turns speech to text on or off for every receiver (`Ctrl+Shift+T`). See [[Captions-and-Transcription]] |
| status pill and chips | The engine's state in a word or two. The pill names the first fault; any other faults appear as chips beside it. Hover either for the full sentence. Click the pill for the status drawer |

Panels opened from the top bar are popovers, not dialogs. The span keeps drawing under them, and `Esc` or a click elsewhere closes them.

## The control row

Always visible under the top bar, on one line.

| Control | Does |
| --- | --- |
| gain slider | The front end's gain, labelled with the gain stage's own name and stepped on the tuner's own steps. Reads **auto** while the device's AGC has it. Disabled with a reason (**recording**, **synthetic**, **no radio**) when there is no gain stage |
| **detect** | The engine's detection threshold in dB of SNR in 2500 Hz. Shared with every client of the engine; shown in the warning colour when another client has set something different |
| **held** | This window only: hides detections the tracker has not held for long enough |
| **stronger** | This window only: hides detections that stood only a little above the threshold |
| track count | How many detections the two bars let through |

`Ctrl+Shift+D` puts the arrow keys on the detection threshold. All three detector values are remembered across restarts. More on detection in [[Detection]].

## The spectrum

The spectrum carries:

- **dBFS ticks** up the right edge, with faint gridlines.
- **Detection brackets** with a label plate. A click on a bracket tunes the focused receiver to it. See [[Detection]].
- **The noise marker**, a dashed line with a plate reading `noise ... dBFS`. When the detector has not reported a floor yet, it reads `noise ... dBFS est.`.
- **The peak marker**, a tick with a plate reading `peak ... dBFS ... MHz`. This is the strongest signal across everything the source delivers, held on one signal until another is 3 dB louder.
- **Pin plates** for the ceiling (top) and the floor (bottom). See "Pinning an end" below.
- **`−`, `+` and `full`** zoom buttons beside the ceiling plate.
- **labels**, a toggle that shows band-plan and identified-signal labels on the span. A click on a label tunes there.

## Auto-scaling

Both ends of the colour map follow the signal automatically. You do not need to ride a floor or ceiling slider.

- Each display scales on what it shows. Zoom into part of the span and the scale fits that part.
- The scale tracks the 5th and 99th percentiles, so a dead bin or a single spur does not pin an end.
- It expands within a frame or two when a strong signal appears and contracts over about 30 seconds.
- On the span spectrum the noise is drawn about 12% up from the bottom, and the map is never narrower than 40 dB.
- The span waterfall rescales as a whole: every row on screen is coloured against the same pair of ends, which ease over 3 s when widening and 30 s when narrowing.

### Pinning an end

Pin an end when you need a fixed scale, for example to compare two captures.

1. Click the pin beside the ceiling or floor plate, or press `Ctrl+]` (ceiling) or `Ctrl+[` (floor).
2. The plate reads **pinned** and the end stays exactly where it was drawn. Two small buttons beside it move it one decibel at a time.
3. To release it, click the pin again or press the same key.

When one end is pinned and the other is automatic, any adjustment comes out of the automatic end.

### Display settings

![The settings panel: detection and display](images/settings-panel.png)

Open **settings** (`Ctrl+,`) and look under **display**:

| Setting | Does |
| --- | --- |
| waterfall contrast | Above 100%, bends the colour map into an S about the pivot so noise sinks and weak signals lift. Pins still win |
| contrast pivot | Where that S bends. Set it just above the noise. Only acts past 100% contrast. It can also be moved from the strip on the waterfall's edge |
| automatic pivot | Sets the pivot from the waterfall history itself |
| time markers | A tick and the clock time down the edge of both waterfalls |
| persistence decay | How the spectrum trace fades |
| spectrum range fit | From padded to tight. At tight, the noise floor sits on the bottom edge and the strongest peak on the top edge |
| spectrum smoothing | Averages the noise so the floor reads flat. Signals still appear at once; this sets how slowly they fade |
| also smooth the noise floor across frequency | Smooths across bins as well as over time |
| caption hover zoom | How far a hovered caption grows. See [[Captions-and-Transcription]] |

## Zoom

Zoom is a display zoom: the engine computes the same FFT over the whole span, and the view draws fewer bins across the same columns.

| To | Do |
| --- | --- |
| Zoom in or out about the pointer | `Ctrl` + wheel over the spectrum or waterfall |
| Pan a zoomed view | `Shift` + wheel |
| Zoom in / out from the keyboard | `Ctrl+Alt+Up` / `Ctrl+Alt+Down` |
| Pan from the keyboard | `Ctrl+Alt+Right` / `Ctrl+Alt+Left` |
| Show the full span | `Ctrl+Home`, or **full** beside the ceiling plate |

The view is clamped to the span and to at least 32 bins. Changing the zoom clears the waterfall history; panning slides it. Past one bin per pixel column the trace steps rather than gaining detail.

Picking a band also zooms: when the band fits the span the view narrows to it. See [[Tuning]].

## The waterfall

- The newest row is at the top and history scrolls down.
- A detection is drawn as a box covering the rows the signal was present in. Boxes stay where they were drawn and scroll off with their rows.
- On a retune the history slides sideways to stay in absolute frequency, rather than being wiped.
- Speech captions are pinned to the rows where the speech ended. See [[Captions-and-Transcription]].

## The fine-tuning display

The fine-tuning display is the second spectrum and waterfall in the receivers panel, under the focused receiver's controls. It shows the receiver's passband and the air around it at much finer resolution than the wide span.

![The fine-tuning display with a USB filter over a signal](images/fine-tuning-display.png)

- It is its own transform of the receiver's stream, not a zoom of the wide spectrum. The receiver's filter is not applied to it, so you see what is on the air on both sides.
- The filter is drawn over it as two edge rules and a fill. Drag an edge to move it, or `Shift`-drag to move both.
- If the engine granted narrower edges than you asked for, the granted edges are drawn in a second, dimmer pair.
- The pane's width steps by factors of two as the filter's reach changes. While you drag, the mapping is frozen so the edge stays under the pointer, then eases to the new span over about 150 ms.
- The wheel over it moves the receiver. See [[Tuning]].
- It scales automatically on the passband, independently of the span.
- Notches are drawn on it as dark bands. See [[Noise-Reduction]].

## Command palette and key map

`Ctrl+K` or `Ctrl+Shift+P` opens the command palette over whichever window is in front. Type to filter; each word must appear in an entry with its letters in order, so `wid fil` finds "widen the filter" and `20m` finds the 20 m band. `Return` runs the top entry. Entries that cannot run now stay in the list, dimmed, saying what they need.

![The command palette with a query typed](images/command-palette.png)

`F1` shows the key map. The full list is on [[Keyboard-Shortcuts]].
