# Keyboard Shortcuts

Every frequent action has a key, and every action is in the command palette (`Ctrl+K`). `F1` shows this map inside Revenant.

Window keys work in the main window and the popped-out receivers window, whatever has focus, except that a text field keeps the keys it types with. Receiver keys act on the focused receiver.

![The key map opened with F1](images/key-map.png)

## Anywhere

### Tuning

| Keys | Action |
| --- | --- |
| `Alt+Up` | Step the radio up by the tuning digit |
| `Alt+Down` | Step the radio down by the tuning digit |
| `Alt+Left` | Move the tuning digit left |
| `Alt+Right` | Move the tuning digit right |
| `PgUp` | Page the radio up a tenth of the span |
| `PgDown` | Page the radio down a tenth of the span |
| `Ctrl+G` | Type a frequency for the radio |
| `Ctrl+J` | Jump to a band |

### Receiver

| Keys | Action |
| --- | --- |
| `Ctrl+N` | Put a new receiver on the span centre |
| `Ctrl+PgDown` | Focus the next receiver |
| `Ctrl+PgUp` | Focus the previous receiver |
| `Ctrl+Shift+S` | Solo the receiver or stop soloing |
| `Ctrl+Shift+G` | Type a frequency for the receiver |
| `Ctrl+Del` | Remove the receiver |
| `Ctrl+T` | Turn AFT on or off |
| `Ctrl+Shift+F` | Turn the auto filter on or off |

"Move the receiver to the span centre" has no default key; run it from the palette.

### Noise

| Keys | Action |
| --- | --- |
| `Ctrl+Shift+B` | Turn the noise blanker on or off (see the note below) |
| `Ctrl+Shift+N` | Turn the notch on or off |
| `Ctrl+Shift+A` | Turn the automatic notch on or off |
| `Ctrl+Shift+R` | Turn noise reduction on or off |

### Mode

| Keys | Action |
| --- | --- |
| `Alt+1` | am |
| `Alt+2` | nfm |
| `Alt+3` | wfm |
| `Alt+4` | usb |
| `Alt+5` | lsb |
| `Alt+6` | dsb |
| `Alt+7` | cw |
| `Alt+8` | raw |
| `Alt+9` | sam |

P25, D-STAR, TETRA and DMR have no default keys; use the palette.

### Filter

| Keys | Action |
| --- | --- |
| `Ctrl+=` | Widen the filter |
| `Ctrl+-` | Narrow the filter |
| `Ctrl+0` | Put the mode's default filter back |
| `Ctrl+E` | Put the arrow keys on the filter edges |

### Audio and speech

| Keys | Action |
| --- | --- |
| `Ctrl+M` | Mute or unmute the audio |
| `Alt+=` | Turn the volume up |
| `Alt+-` | Turn the volume down |
| `Ctrl+Shift+T` | Turn speech to text on or off |

### Display

| Keys | Action |
| --- | --- |
| `Ctrl+[` | Pin or unpin the spectrum floor |
| `Ctrl+]` | Pin or unpin the spectrum ceiling |
| `Ctrl+Alt+Up` | Zoom the span in |
| `Ctrl+Alt+Down` | Zoom the span out |
| `Ctrl+Alt+Right` | Move the zoomed view up |
| `Ctrl+Alt+Left` | Move the zoomed view down |
| `Ctrl+Home` | Show the full span |
| `Ctrl+Shift+D` | Put the arrow keys on the detection threshold |

### Panels

| Keys | Action |
| --- | --- |
| `Ctrl+O` | Open the radio picker |
| `Ctrl+B` | Open the frequency manager |
| `Ctrl+,` | Open the settings |
| `Ctrl+Shift+C` | Open the capture |
| `Ctrl+D` | Save the receiver as a memory |
| `Ctrl+R` | Show or hide the receivers |
| `Ctrl+Shift+W` | Pop the receivers out or dock them |

### Help

| Keys | Action |
| --- | --- |
| `Ctrl+K`, `Ctrl+Shift+P` | Open the command palette |
| `F1` | Show the key map |

## On the filter display

After a click on the fine-tuning display, or `Ctrl+E` from anywhere. A step is 10 Hz, 100 Hz with `Shift` and 1 Hz with `Ctrl`.

| Keys | Action |
| --- | --- |
| `[` | Select the low edge |
| `]` | Select the high edge |
| `\` | Select both edges |
| `Left` | Move the selection down |
| `Right` | Move the selection up |
| `Up` | Widen both edges |
| `Down` | Narrow both edges |
| `Home` | Put the mode's default filter back |
| `Esc` | Cancel a drag |

## In the command palette and the key map

| Keys | Action |
| --- | --- |
| `Down` | Next entry |
| `Up` | Previous entry |
| `Return`, `Enter` | Run the chosen entry |
| `Esc` | Close |

## In the frequency manager

Its search field keeps `Del` and `Ctrl+Z` for its own text, and `Down` moves from the field into the list.

| Keys | Action |
| --- | --- |
| `Down` | Next memory |
| `Up` | Previous memory |
| `Return`, `Enter` | Recall to the focused receiver |
| `Shift+Return`, `Shift+Enter` | Recall into a new receiver |
| `F2` | Rename the memory |
| `Del` | Delete the memory |
| `Ctrl+Z` | Undo the last delete |
| `Ctrl+F` | Search the memories |
| `Esc` | Close the frequency manager |

## In the bands menu

| Keys | Action |
| --- | --- |
| `Up` / `Down` | Previous / next row |
| `PgUp` / `PgDown` | Up / down a page |
| `Home` / `End` | First / last row |
| `Right` | Into the band list, or open a channel group |
| `Left` | Back to the categories, or close a channel group |
| `Return`, `Enter`, `Space` | Choose the row |
| `Backspace` | Delete the last filter character |
| Any character | Filter the bands |
| `Esc` | Clear the filter, or close the menu |

## In a frequency dial while typing

| Keys | Action |
| --- | --- |
| `Return` | Tune to the typed frequency |
| `Esc` | Stop typing |

## Mouse

| Gesture | Over | Does |
| --- | --- | --- |
| Wheel | Spectrum, waterfall, ruler | Tunes the radio |
| `Ctrl` + wheel | Spectrum, waterfall | Zooms about the pointer |
| `Shift` + wheel | Spectrum, waterfall | Pans a zoomed view |
| Wheel | Fine-tuning display | Moves the receiver |
| Wheel | A dial digit | Steps that digit |
| Click | Span | Tunes or focuses a receiver. See [[Tuning]] |
| Double click | Span | Adds a receiver |
| Drag an edge | Fine-tuning display | Moves that filter edge |
| `Shift`-drag | Fine-tuning display | Moves both edges |
| Right click a carrier | Fine-tuning display | Puts a notch on it. See [[Noise-Reduction]] |

## Known conflict

`Ctrl+Shift+B` is bound twice: to the noise blanker in the key table, and to the **bursts** window in the main window. Until this is resolved, prefer the **noise blanker** checkbox under **filter ▸** and the **bursts** button in the top bar.

See also: [[The-Main-Window]], [[Tuning]], [[Receivers]].
