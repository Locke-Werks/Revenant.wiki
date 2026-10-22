# Noise Reduction

Revenant has noise controls at two levels:

- **Per receiver**, under the receiver's **filter ▸** expansion: noise blanker, manual notches, automatic notch, noise reduction and noise profile. All are off by default.
- **Across the span**, under **settings**, **radio**: impulse removal, comb cancellation and spur cancellation. These clean the stream before the spectrum, waterfall, detector and every receiver see it.

![The filter expansion open, showing the noise controls](images/noise-controls.png)

## Which controls each mode offers

| Mode | Blanker | Notch | Automatic notch | Noise reduction |
| --- | --- | --- | --- | --- |
| am, sam, usb, lsb, dsb | yes | yes | yes | yes |
| cw | yes | yes | yes, guarded at the pitch | yes |
| nfm | yes | yes | yes | yes |
| wfm | yes | no | no | yes |
| raw, P25, D-STAR, TETRA, DMR | no | no | no | no |

Controls a mode does not offer are greyed, with the reason beside them. A stereo WFM receiver runs the blanker only. When you change mode, settings the new mode offers are kept.

## Noise blanker

Removes short impulses: ignition noise, electric fences, switching clicks. It works on the receiver's channel before the filter, where an impulse is still short.

1. Open **filter ▸** on the receiver.
2. Tick **on** next to **noise blanker**, or press `Ctrl+Shift+B` (see the note on [[Keyboard-Shortcuts]] about that key).
3. Adjust the threshold slider (3 to 40 dB, default 12 dB). Lower catches weaker impulses but risks cutting the signal.

The blanker zeroes the samples around each impulse; it does not interpolate across them.

## Manual notches

A notch cuts a narrow band out of the audio: a heterodyne, a carrier, a CTCSS tone. Each receiver has four notch slots.

### Placing a notch

1. Find the interfering carrier on the fine-tuning display.
2. **Right-click it.** The next free slot is filled and a dark band appears on the display.
3. Or open **filter ▸**, pick a slot (**1** to **4**), tick **on**, and move the frequency slider.

### Adjusting a notch

| To | Do |
| --- | --- |
| Move it | Drag its band on the fine-tuning display, or use the frequency slider |
| Choose which notch the sliders edit | The **1 2 3 4** selector. A slot that is on reads bold |
| Set the depth | **depth** slider, 3 to 80 dB, default 40 dB |
| Set the width | **width** slider, 10 to 2000 Hz, default 100 Hz |
| Turn one off | Untick **on** for that slot |
| Turn all off | **clear all** |
| Notch every steady carrier the display found | **notch all (N)** on the fine-tuning display, shown when carriers are found |

A filter edge is easier to grab than a notch under it, so drag the notch from away from the edges.

A notch outside the passband is kept but has no effect. A notch on the discarded side of a sideband is refused.

## Automatic notch

Finds and removes steady tones by itself. Use it when there is a whistle you cannot place by hand, or one that moves.

1. Open **filter ▸**.
2. Tick **on** next to **automatic notch**, or press `Ctrl+Shift+A`.

It costs a voice some quality when there is no tone to remove, so turn it off when the whistle is gone. On cw it leaves your tone alone (it is guarded at the CW pitch) and removes a heterodyne beside it.

## Noise reduction

Lowers steady background hiss in the audio.

1. Open **filter ▸**.
2. Tick **on** next to **noise reduction**, or press `Ctrl+Shift+R`.
3. Set the strength slider (0 to 100%, default 50%). Higher takes more noise out of the pauses and more out of the voice.

It adds about 10 ms of latency. Turning it on or off makes one short step in the audio.

## Noise profile

Learns steady hum and whine from quiet passages and subtracts it.

1. Open **filter ▸**.
2. Tick **on** next to **noise profile**.
3. Set the strength (0 to 20 dB).
4. Either tick **auto learn** to let it learn from quiet passages, or wait for a gap with only the noise present and press **learn now**.
5. **reset** forgets what it learned.

## A suggested order

For a dirty signal, add one stage at a time and listen:

1. **Noise blanker** if you hear clicks or pops.
2. **Manual notch** or **automatic notch** if you hear a whistle.
3. **Noise reduction** for the hiss that is left.

The stages work together better than any one alone.

## Remembering per band

Under **settings**, **display**, **remember notch and filter per band** keeps the notches and filter you leave on each mode and band, and puts them back when you tune into that band again. A memory that holds notches still wins on recall.

## Span-wide controls

Under **settings**, **radio**:

| Setting | Default | Does |
| --- | --- | --- |
| remove impulse noise across the span | on | Cuts wideband impulses at the source rate, before anything else sees them. A longer burst is treated as a signal and left alone |
| cancel comb interference across the span | | Cancels comb-shaped interference across the span |
| cancel spurs (unkeyed carriers) | | Cancels steady carriers that never key, such as the receiver's own spurs |

The span-wide impulse removal helps the waterfall and the detector as well as every receiver. The per-receiver blanker only helps the receiver it is on.

See also: [[Receivers]], [[Calibration]].
