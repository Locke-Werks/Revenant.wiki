# Capture and Playback

Revenant can keep raw IQ from the radio three ways, and play IQ back through the same processing a live radio uses.

| Feature | What it keeps | Where | How long |
| --- | --- | --- | --- |
| Time-shift | The last few minutes of source IQ | RAM | 2 minutes by default |
| Rolling capture | Everything the radio delivers, as SigMF segments | Disk | Until the size or age limit |
| Recordings | Any IQ file you open | Disk | n/a |

## Time-shift

The scrub bar under the waterfall reaches back into the last minutes of IQ the engine holds in memory. Live is at the right, the oldest sample at the left.

1. Drag the handle left. The waterfall slides back through its history while you drag.
2. Release. The span switches to a replay of that moment and the focused receiver moves onto it, so you can click a signal that has already ended and hear it.
3. Click **live** to return the span and the receiver to the radio.

Set how many minutes to keep and the RAM budget in the settings window (defaults 2 minutes and 2 GiB). A retune empties the buffer.

![Time-shift bar dragged back about 40 seconds with the span showing a replay](images/timeshift-bar.png)

## Rolling capture

A rolling capture writes everything the radio delivers to disk as SigMF segments, keeps a bounded window of it, and annotates each segment with the signals the detector tracked and the identifiers decoders read.

### Turning it on in the client

1. Open the settings window and find the capture section.
2. Turn the switch on.
3. Set the folder (default `%LOCALAPPDATA%\Locke Werks\Revenant\capture`), the size to keep (default `50G`) and the age to keep (default none).
4. Apply. The client restarts the engine it started with the new settings and reopens the last radio.

This only works for an engine the client started. An engine you started yourself keeps the flags it was started with, and the section says so.

Storage cost is the radio's native format: an RTL-SDR at 2.4 MS/s writes 4.8 MB/s, about 17 GB an hour.

### What is on disk

```
<folder>\2026-10-12\rev-20261012T203000.000Z-98100000-<epoch>-<index>.sigmf-data
<folder>\2026-10-12\rev-20261012T203000.000Z-98100000-<epoch>-<index>.sigmf-meta
```

One folder per UTC day. Each segment is one centre frequency and one rate with no samples missing; a retune, a rate change, a dropped block or the size limit starts the next one. A segment still being written ends `.open.sigmf-data`. Any SigMF reader can open a finished segment.

### Searching a capture

With capture on, a capture button appears in the top bar. `Ctrl+Shift+C` opens and closes its panel.

1. Pick a window: 15 min, 1 h, 6 h or 24 h. The default is the last hour.
2. Optionally type a band, such as `162.4M:162.6M`. A bare number is read as MHz.
3. Optionally set a minimum length: 1, 5 or 30 s.
4. Read the hit list, newest first. The strip above it shows occupancy over the band for the window, dimmer where nothing was captured.
5. Double-click a hit to replay it. **back to the radio** opens the radio picker. A replay is not itself recorded.


### Searching from the command line

`revenant-capture` works on a capture folder directly. It is not in the installer; build it from source as described on [[Command-Line]].

```
revenant-capture list D:\capture --from -2h
revenant-capture search D:\capture --freq 162.4M:162.6M --from -1d --min-duration 2s
revenant-capture occupancy D:\capture --freq 462.5M:462.75M --from -6h --bucket 10m
revenant-capture search D:\capture --decoder p25p1 --decoded talkgroup=101 --from -1d
revenant-capture index D:\capture
revenant-capture extract D:\capture --from 2026-10-12T20:30:00Z --to 2026-10-12T20:35:00Z --out E:\keep
revenant-capture recover D:\capture
```

| Command | What it does | Options |
| --- | --- | --- |
| `list` | Lists segments | `--from`, `--to` |
| `search` | Lists tracked signals and decoded identifiers. Each hit prints a `capture://` URI and a `revenant-cli` line to listen to it | `--from`, `--to`, `--freq`, `--min-confidence`, `--min-snr`, `--min-duration`, `--family`, `--generator`, `--decoder`, `--decoded` |
| `occupancy` | Per time bucket, how much of it something was present in a band | as `search`, plus `--bucket` |
| `index` | Runs the detector over segments captured without it and writes the results into their metadata | `--from`, `--to`, `--gpu`, `--force` |
| `extract` | Copies whole segments out | `--from`, `--to`, `--out` |
| `recover` | Finalises segments left open by a writer that died | none |

`--decoded KEY=VALUE` matches whole values and ignores case, so `talkgroup=101` does not match 1011. Repeat it to require every term. Keys include `talkgroup`, source and destination for P25 and DMR, MMSI and call sign for AIS, AX.25 and M17 sources, POCSAG addresses, D-STAR callers and TETRA country and network codes.

## Opening a recording

A recording is a source like a radio. Opening one closes the current source: receivers, audio and decoders go, and the waterfall starts again.

1. Open the radio panel from the top bar.
2. Under **recording**, click **open recording…** and pick a file. The last ten files you opened are listed below the button; click one to reopen it with the settings it used.
3. Read the preview: file, container, format, rate, channels, length and centre, plus any notes. If the engine would refuse the file, a red chip gives the reason and **open** stays disabled.
4. Fill in what the file cannot supply:
   - **centre** is required when the file does not record one. If the file name contains a frequency, the panel offers it; click **use it** to accept.
   - **rate** and **format** appear for raw files.
5. Click **open**.

While a recording plays, a strip under the top bar shows its name, progress, and the pace: 1x, 2x, 4x or max. A recording plays once. There is no seek or loop. The gain control reads "recording".


### Supported files

| Container | Formats | Centre frequency | Rate |
| --- | --- | --- | --- |
| WAV, RF64, BW64 | 8, 16 and 24-bit PCM, 32-bit float, 2 channels (I and Q) | From an `auxi` chunk (SDR#, HDSDR and similar). Otherwise you must supply it | From the file |
| SigMF (`.sigmf-data` or `.sigmf-meta`) | As declared in the meta | From the meta | From the meta |
| Raw `.cu8`, `.cs8`, `.cs16`, `.cs24`, `.cf32` | Unsigned 8-bit, signed 8, 16 and 24-bit, 32-bit float | You supply it | You supply it |

The format of a raw file is taken from its extension; a raw file with another extension needs the format chosen by hand.

#### 24-bit HF recordings

24-bit PCM WAV files, such as those written by Flex and other HF recorders at 96 kS/s, open natively. The samples are widened on the GPU with no conversion pass and no copy on disk. Many of these files have no `auxi` chunk, so the centre frequency must be typed in. The name of the file often gives the band being listened to, not the exact tuning, so the absolute frequencies you read are only as good as the centre you enter; offsets between signals are exact.

Below 30 MHz the engine chooses a finer channel grid automatically once the centre is known, which is what HF detection needs.

## The file source on the command line

`revenant-cli` and `revenant-engine` open files with a `file:` URI and capture folders with a `capture:` URI:

```
revenant-cli "file:///C:/captures/hf.cf32?rate=2400000&format=cf32&center=7100000" --vrx 7.074M:usb --play
revenant-cli "file:///D:/SDR Recordings/KF4FIC_wideband_14000_14350kHz_20170821_1603UT.wav?center=14175000" --detect
revenant-cli "capture:///D:/capture?from=2026-10-12T20:30:00Z&to=2026-10-12T20:35:00Z" --vrx 162.55M:nfm --play
```

A file source runs as fast as the GPU can process it unless you give it a pace. `--play` implies real time. Every parameter is listed on [[Command-Line]].

## Audio recording

To record demodulated audio rather than IQ, use `revenant-cli --record`, which writes each receiver's audio to WAV. See [[Command-Line]].
