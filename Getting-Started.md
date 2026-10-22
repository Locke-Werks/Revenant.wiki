# Getting Started

This walks you from a fresh install to listening to an FM broadcast station, then points you at the rest of the client.

## 1. Start the client

Open **Revenant** from the Start Menu. The client looks for an engine on port 17690 and starts one beside itself if none answers. An engine the client started stops when you close the client. One you started yourself, such as a headless recorder, is left running.

## 2. Open your radio

The first time you run the client, the **radio** panel opens by itself. After that the client reopens the last radio you used, and you open the panel with **radio** in the top bar.

![The radio panel](images/radio-panel.png)

1. Click **change radio**. The list shows every source the engine can see: each attached RTL-SDR or HackRF by name and serial, and the synthetic wideband scene, which needs no hardware. A backend that cannot be used says why instead of disappearing.
2. Click your radio. It opens, and the spectrum and waterfall start moving.
3. The panel's rows show the current state: sample rate, **front end** (bandwidth and gain mode), **calibration** (ppm correction, DC removal, I/Q correction), loaded **vocoders** and **engine plugins**. Click a row's arrow to expand it.

Click **radio** again, or **hide**, to close the panel. **close source** stops the radio and releases it for other programs.

To play back a file instead, click **open recording...** in the same panel. See [[Capture-and-Playback]].

## 3. Go to the FM band

Click **FM** in the top bar. The band buttons (**2 m**, **70 cm**, **GMRS / FRS**, **Airband**, **NOAA** and the rest under **bands**) retune the radio to a ready-made span. You can also click the frequency dial after **tune** (or press `Ctrl+G`), type a frequency such as `98.1`, and press `Return`. See [[Tuning]].

Broadcast stations appear as wide humps about 200 kHz across. The pink boxes and labels drawn over them are the detector's tracks: every signal it found, with its frequency and SNR. See [[Detection]].

## 4. Set the gain

The **tuner** slider on the second row is the RF gain. Start around 20 dB and adjust:

- Too low: weak signals sink into the noise floor.
- Too high: the noise floor rises with the strongest signal on the band and false signals (intermodulation products) appear between real ones. The front end line beside the gain controls warns you when the floor is following the strongest signal.

**auto** hands the gain to the tuner's own AGC. It sets itself by the loudest signal anywhere in the span, so manual gain usually gives cleaner results.

## 5. Open a receiver

Click a station on the spectrum or waterfall. A receiver opens in the rack at the bottom, tuned to the detector's measured centre, in the mode the band plan suggests (wideband FM here).

![A receiver open on an FM station](images/receiver-panel.png)

The receiver panel shows:

- The receiver's own frequency, with **AFT** and **auto filter** switches.
- Mode buttons: **am**, **nfm**, **wfm**, **usb**, **lsb**, **dsb**, **cw**, **raw**, **sam** and **digital**.
- Filter **width** with **-** and **+**, and **default** to reset it.
- A zoomed spectrum and waterfall of the receiver's passband. Drag an edge to change the filter, shift-drag to move both edges, scroll to tune.
- The audio strip at the bottom, showing the demodulated audio spectrum.
- Decoder output on the right, here **rds** for a broadcast station.

## 6. Listen

The audio controls sit in the bottom-right corner. **listen** turns audio on, the label beside it names the receiver you hear, **mute** silences it, and the slider is the volume. The drop-down picks the output device.

Each receiver card in the rack has its own **M** (mute) and **S** (solo) buttons and a level slider.

## Where to go next

- Run more receivers at once: [[Receivers]].
- Learn the screen: [[The-Main-Window]].
- Leave the band recording and go back later: [[Capture-and-Playback]].
- Follow a P25 trunked system: [[Digital-Voice-and-Trunking]].
- Every key: [[Keyboard-Shortcuts]].
