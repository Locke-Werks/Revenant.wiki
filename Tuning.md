# Tuning

Revenant has two things to tune: the **radio** (the front end's centre frequency, which sets the span) and each **receiver** (a channel inside the span). This page covers both.

## The frequency dial

The radio's dial is in the top bar, after the word **tune**. Each receiver has its own dial in the receivers panel. Both work the same way.

![The top bar frequency dial with one digit lit under the pointer](images/frequency-dial.png)

- Digits are in groups of three, megahertz before the point.
- **Point at a digit** and it lights. **Turn the wheel** and that digit steps, with carry and borrow. The dial stops at the source's tuning limits.
- A wheel rolled away from you steps down; rolled towards you steps up.
- A step shows at once in the dial's tint, then the dial returns to the engine's reported value once it arrives (or after two seconds).
- **Click the dial** to type a frequency. Press `Esc` to cancel typing.

### Typing a frequency

1. Click the radio's dial, or press `Ctrl+G`. For the focused receiver, click its dial or press `Ctrl+Shift+G`.
2. Type the frequency, for example `95.1` or `95.1M`.
3. While you type, a preview shows where it will land, or **not a frequency** if it cannot be read.
4. Press `Return`.

If the radio lands somewhere other than where you asked, the top bar reads `asked ... , took ... MHz`.

If the source cannot retune (a recording or a fixed-tuning device), the dial is disabled and a **fixed tuning** chip says why.

### Tuning from the keyboard

| Keys | Does |
| --- | --- |
| `Alt+Up` / `Alt+Down` | Step the radio up or down by the tuning digit |
| `Alt+Left` / `Alt+Right` | Move the tuning digit left (coarser) or right (finer). Starts on the kilohertz digit |
| `PgUp` / `PgDown` | Page the radio up or down a tenth of the span |

The dial marks the tuning digit faintly while the pointer is elsewhere, so you can see which digit the keys will move.

## Picking a band

The top bar has a few one-click band shortcuts (when there is room) and the **bands ▾** menu. `Ctrl+J` opens the bands from the keyboard, and the command palette lists every band too.

![The bands menu open, with a category selected](images/band-menu.png)

1. Click **bands ▾**.
2. Pick a category on the left, then a band on the right. Channel groups (CB, FRS/GMRS) fold under one entry that opens in place.
3. Or type to filter across every category.

Keys inside the menu:

| Keys | Does |
| --- | --- |
| `Up` / `Down` | Move through the rows |
| `PgUp` / `PgDown`, `Home` / `End` | Move by a page, or to the first or last row |
| `Right` / `Left` | Move between the panes, or open and close a channel group |
| `Return`, `Enter` or `Space` | Choose the row |
| `Backspace` | Delete the last typed character |
| `Esc` | Clear the filter, or close the menu |

What happens when you pick a band:

- **If the band (plus 5% each side) fits the span**, the radio goes to the band plan's landing frequency, moved only as far as keeps the whole band on screen, and the view zooms to the band.
- **If it does not fit**, the band's low edge goes near the left of the span and the whole span stays on screen.

Bands the open device cannot reach are greyed, not hidden. The band plan's regions (United States, Canada) are chosen under **settings**, **band plan**.

## Click tuning

On the spectrum, the waterfall or the ruler:

| Gesture | Where | Does |
| --- | --- | --- |
| Click | Inside another receiver's band | Focuses that receiver; retunes nothing |
| Click | Anywhere else | Tunes the focused receiver there, or opens the first receiver |
| Double click | Away from every receiver except the focused one | Adds a new receiver there and focuses it. The focused one goes back to where it was |
| Click | A detection bracket | Tunes the focused receiver to it; a label can also set the mode. See [[Detection]] |

A click that tunes or adds a receiver also brings the receivers panel forward if it was hidden or popped out and minimised.

## Scroll tuning

The wheel does a different job depending on what is under the pointer.

| Over | Wheel does | Step |
| --- | --- | --- |
| Spectrum, waterfall or ruler | Moves the **radio** | One twentieth of the span per notch, at most one retune every 400 ms |
| Fine-tuning display | Moves the **receiver** | A fiftieth of the display's span, rounded to 1, 2 or 5 times a power of ten (for example 200 Hz on a 12 kHz NFM display, 5 kHz on WFM) |
| A dial digit | Steps that digit | One unit of the digit |

Modifiers over the spectrum or waterfall:

| Modifier | Does |
| --- | --- |
| `Ctrl` + wheel | Zooms about the pointer |
| `Shift` + wheel | Pans a zoomed view |

Direction: away from you tunes down, towards you tunes up. A tilt or swipe left tunes down.

### What a radio retune does to receivers

Receivers hold their absolute frequency when the radio moves. A receiver whose frequency falls outside the new span is **removed**, and a notice names the frequency it was on. If a receiver was only refused because its filter shape did not fit the new channel layout, an **add it back** chip puts a new receiver on that frequency in the same mode.

A real radio needs time to settle after a retune (about a third of a second on an RTL-SDR), so wide scrolls are coalesced rather than queued.

## Step sizes at a glance

| Action | Step |
| --- | --- |
| Dial wheel or `Alt+Up` / `Alt+Down` | The selected digit |
| `PgUp` / `PgDown` | A tenth of the span |
| Wheel over span | A twentieth of the span |
| Wheel over fine-tuning display | A fiftieth of the pane, rounded |
| Filter edge keys | 10 Hz; 100 Hz with `Shift`; 1 Hz with `Ctrl` |
| `Ctrl+=` / `Ctrl+-` (filter) | 100 Hz per press |

## Memories

`Ctrl+D` saves the focused receiver as a memory. `Ctrl+B` opens the frequency manager, where `Return` recalls a memory into the focused receiver and `Shift+Return` into a new one. See [[Keyboard-Shortcuts]] for the frequency manager's keys.

See also: [[The-Main-Window]], [[Receivers]].
