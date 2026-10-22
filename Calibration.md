# Calibration

Cheap receivers get three things wrong. Revenant corrects each one, per device, and restores the corrections when the device opens.

| Problem | Symptom | Correction |
| --- | --- | --- |
| Crystal error | Every station reads a little high or low. At 20 ppm a station on 162.550 MHz reads about 3.25 kHz low | **crystal** (ppm) |
| DC offset | A spike at the exact centre of the span | **remove DC** |
| I/Q imbalance | A faint mirror image of strong signals on the other side of the centre | **correct I/Q** |

All three are in the radio panel. Click **radio** in the top bar (`Ctrl+O`) and open **▸ calibration** under the device list. The collapsed line shows what is in force, for example `+1.250 ppm · DC removed · rtlsdr:00000001`.

![The calibration section of the radio panel, expanded, with a known carrier typed in](images/calibration.png)

## Remove DC

1. Open **radio**, then **▸ calibration**.
2. Tick **remove DC**.

The centre spike disappears. The stage subtracts a running mean with a 0.1 s time constant, so it follows changes within about half a second. Signals off the centre are not affected.

After a large gain decrease you may see a brief flicker at the centre for a fraction of a second while the estimate settles.

## Correct I/Q

1. Open **radio**, then **▸ calibration**.
2. Tick **correct I/Q**.

The estimate settles over about a second. It is blind: it needs no test signal. If the measured imbalance is implausibly large (past 6 dB or 30 degrees), it is reported and not applied.

## Crystal correction

The correction is in ppm. Positive means the crystal runs fast and frequencies read low. This is the same sign as librtlsdr's `ppm=`.

Setting a correction does not retune the radio. The radio keeps listening where it was, receivers stay on their signals, and the displayed numbers move to what they should have read. Detections are cleared and rebuilt against the new centre.

### If you already know the value

1. Open **radio**, then **▸ calibration**.
2. Type the value in the **crystal** field, for example `1.5` or `-1.25 ppm`. Up to three decimals; the limit is 1000 ppm either way.
3. Press `Return` or **set**. If the text cannot be used, the reason appears to the right.

### Measuring it against a known carrier

Use a steady narrowband carrier whose true frequency you know: NOAA weather radio, a beacon, a GSM or DVB pilot. A wideband FM station is a poor reference, because its detection is the middle of its occupied band.

1. Open a radio and tune so the reference carrier is in the span, **away from the centre** (at the centre it sits on the DC spike unless **remove DC** is on).
2. Make sure the carrier is being detected (a bracket over it on the spectrum). Lower the **detect** threshold if needed.
3. Open **radio**, then **▸ calibration**.
4. Type the carrier's true frequency in **known carrier**, for example `162.55M`.
5. The line beside the field names the detection it found and what it would set. Revenant takes one reading per detection pass for ten seconds and shows the median, with the spread of the readings.
6. When the window is full, **use** becomes available. Click it.

The measurement replaces the correction in force rather than adding to it, so you can repeat it at any time. It is good to about 20 Hz at the carrier: about 0.12 ppm at 162.55 MHz. A higher reference frequency gives a finer result.

## Where corrections are kept

The engine keeps calibration per device, keyed by backend and serial (for example `rtlsdr:00000001`), in `%LOCALAPPDATA%\Revenant\calibration.txt`. One line per device:

```
rtlsdr:00000001	ppb=-1250	dc=on	iq=off
```

The file belongs to the engine, so the same corrections apply whichever client is connected.

### Things to know

- **Stock RTL-SDR dongles share the serial `00000001`.** Two of them would share one calibration. Give each its own serial (the radio panel has a **serial** field with **write to dongle**, or use `rtl_eeprom -s <serial>`).
- **Recordings and synthetic sources** have no serial. Calibration set on them lasts for the session only.
- **`ppm=` on an rtlsdr URI** makes the device correct its own crystal. The engine then holds the stored correction but does not apply it, so the crystal is not corrected twice. The calibration note says so.
- **revenant-cli** starts its engine without a calibration file, so a dongle opened there runs uncorrected. See [[Command-Line]].
- If the calibration file cannot be read, the device opens uncalibrated and the panel says why. The file is never overwritten in that case.

See also: [[Supported-Hardware]], [[Troubleshooting]].
