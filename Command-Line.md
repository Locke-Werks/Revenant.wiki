# Command Line

Two command-line programs drive the engine without a window:

- **revenant-engine** serves one engine to clients such as `revenant-ui` over the network. The installer puts it in `C:\Program Files\Revenant`. The client normally starts it for you; run it yourself for a headless recorder or a remote radio.
- **revenant-cli** opens one source, places receivers on it, and records, plays, decodes or detects.

A third, `revenant-capture`, searches rolling capture folders and is covered on [[Capture-and-Playback]].

The installer does not include `revenant-cli` or `revenant-capture`. Build them from source (`tools/cli` and `tools/capture`); see [docs/building.md](https://github.com/Locke-Werks/Revenant/blob/main/docs/building.md).

Both programs take an option as `--name value` or `--name=value`. Exit codes: 0 finished cleanly, 1 an error, 2 bad usage.

## Frequencies

Anywhere a frequency or bandwidth is asked for, you can write `7100000`, `7.1M`, `162.550M`, `14074k` or `500`. The value is exact integer hertz.

## Source URIs

Every run names one source as a URI. Run `revenant-cli --list` to see attached devices and the URI for each. An unknown query parameter is an error, not a warning, so a typo cannot silently fall back to a default.

### rtlsdr://

```
rtlsdr://<index or serial>?freq=&rate=&gain=&ppm=&agc=&bias=&direct=&offset=&bw=
```

The device is required. A plain number with no leading zero is a position in the device list (`rtlsdr://0`); anything else is a USB serial (`rtlsdr://00000001`).

| Parameter | Takes | Default | Meaning |
| --- | --- | --- | --- |
| `freq` | frequency | none | Centre frequency |
| `rate` | frequency | `2400000` | Sample rate |
| `gain` | dB or `auto` | `20` | Tuner gain. A number lands on the nearest tuner step and the step taken is reported. `auto` is the tuner's AGC |
| `ppm` | integer | 0, or the stored calibration | Frequency correction. See [[Calibration]] |
| `agc` | yes/no | no | The RTL2832's digital AGC |
| `bias` | yes/no | no | 4.5 V bias tee on the antenna port. Only for an LNA or active antenna |
| `direct` | `off`, `i`, `q`, `auto` | `off` | Direct sampling for HF. An RTL-SDR v3 uses `q`. `auto` uses `q` below the tuner's range |
| `offset` | yes/no | no | Offset tuning |
| `bw` | frequency, 0 to 10 MHz | 0 | Tuner IF filter. 0 follows the sample rate |

Yes/no parameters take `1`, `true`, `on`, `yes`, `0`, `false`, `off` or `no`.

### hackrf://

```
hackrf://<serial>?freq=&rate=&gain=&amp=
```

Always a serial, as `--list` shows it. Receive only.

| Parameter | Takes | Default | Meaning |
| --- | --- | --- | --- |
| `freq` | frequency | none | Centre frequency |
| `rate` | frequency, 2 to 20 MS/s | `10000000` | Sample rate |
| `gain` | dB | `32` | Split across the LNA and VGA. There is no automatic gain |
| `amp` | yes/no | no | The front-end RF amplifier |

### file://

```
file:///C:/captures/hf.cf32?rate=&format=&center=&container=&meta=&segment=&anchor_ns=&anchor_accuracy_ns=&ppm_uncertainty=&name=&pace=&flow=
```

Use forward slashes and three slashes before a drive letter. `file://server/share/x.cf32` opens a UNC path. Spaces in a path work inside quotes; percent escapes are decoded.

| Parameter | Takes | Default | Meaning |
| --- | --- | --- | --- |
| `rate` | integer S/s | from the container | Sample rate. Required for raw files. Plain digits, no `M` or `k` |
| `format` | `cu8`, `cs8`, `cs16`, `cs24`, `cf32` | from the container, or the extension | Sample format of a raw file |
| `center` | integer Hz | from the container | Centre frequency. Required for a WAV with no `auxi` chunk and for raw files |
| `container` | `auto`, `raw`, `sigmf`, `wav` | `auto` | Override container detection |
| `meta` | path | `<data>.sigmf-meta` | A SigMF meta file somewhere else |
| `segment` | 0 to 65535 | 0 | Which SigMF capture segment to play |
| `anchor_ns` | integer | file time | Wall-clock time of the first sample, Unix nanoseconds |
| `anchor_accuracy_ns` | integer | wide | How accurate that anchor is |
| `ppm_uncertainty` | number | 0 | Clock uncertainty of the recording |
| `name` | text | file name | Display name |
| `pace` | number, or `max` | unthrottled | Multiple of real time. `1` to listen, `0` or `max` as fast as possible |
| `flow` | `demand`, `paced` | `demand` | `paced` plays the file like a radio that drops what the engine cannot take. Needs a positive `pace` |

Supported containers are WAV (including RF64 and BW64), SigMF and raw. See [[Capture-and-Playback]].

### capture://

```
capture:///D:/capture?from=&to=&pace=&name=
```

Replays a rolling capture folder from a wall-clock time.

| Parameter | Takes | Meaning |
| --- | --- | --- |
| `from` | ISO 8601 UTC (`2026-10-12T20:30:00Z`) or Unix nanoseconds | Start. A time with no zone is refused |
| `to` | same | End |
| `pace` | as `file:` | Playback speed |
| `name` | text | Display name |

### synthetic:

```
synthetic:wideband?rate=&center=&duration=&samples=&seed=&anchor_ns=&emitters=&bursts=&span_low=&span_high=&snr_min=&snr_max=&min_burst=&max_burst=&noise=&noise_dbfs=&modes=&name=
```

A generated scene of many emitters, for testing without a radio.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `rate` | `20000000` | Sample rate, integer |
| `center` | 0 | Centre frequency, integer Hz |
| `duration` | unbounded | Length in seconds. Give this or `samples`, not both |
| `samples` | unbounded | Length in samples |
| `seed` | 0 | Random seed; the same seed gives the same scene |
| `anchor_ns` | 0 | Wall-clock time of sample zero |
| `emitters` | 32 | Number of emitters |
| `bursts` | 1 | Bursts per emitter |
| `span_low`, `span_high` | whole span | Placement window in Hz from centre; give both or neither |
| `snr_min`, `snr_max` | 5, 35 | SNR range in dB |
| `min_burst`, `max_burst` | 0.05, 2.0 | Burst length range in seconds |
| `noise` | yes | Add noise |
| `noise_dbfs` | -60 | Full-band noise power |
| `modes` | all | Comma-separated modulations to use |
| `name` | | Display name |

## revenant-cli

```
revenant-cli <source-uri> [options]
```

A run needs something to do: at least one of `--vrx`, `--rds`, `--spectrum`, `--detect`, `--characterise` or `--capture`. A `--vrx` receiver also needs a destination: `--record`, `--play`, `--decode` or `--spectrum`. `Ctrl+C` stops cleanly and finalises any WAV files.

Before samples flow, the CLI prints where each receiver landed on the channel grid: the channel, its exact centre and the residual offset. A receiver one channel off or clamped narrower than asked sounds the same as a dead band, so read this block if a receiver is silent.

### Receivers

| Flag | Meaning |
| --- | --- |
| `--vrx <spec>` | Add a receiver. Repeatable. `freq[:mode[:bandwidth]]`, or `freq:mode:low:high` for an asymmetric passband in signed hertz from `freq`. Default mode `nfm`. A leading `+` or `-` on `freq` makes it an offset from the source centre |

Modes: `raw`, `am`, `sam`, `nfm`, `wfm`, `usb`, `lsb`, `dsb`, `cw`, `p25p1`, `dstar`, `tetra`, `dmr`. Default passbands are on [[Modes-and-Decoders]].

Examples: `--vrx 162.550M:nfm:16k`, `--vrx 7.1M:lsb:2.8k`, `--vrx 7.074M:usb:300:2700`, `--vrx +12.5k:nfm`, `--vrx 453.1M:p25p1`.

### Listening and recording

| Flag | Default | Meaning |
| --- | --- | --- |
| `--play [n]` | 1 | Send receiver n (counting from 1) to the speakers. Repeatable. Implies real-time pacing |
| `--audio-device <id>` | system default | Output endpoint, from `--list-audio` |
| `--volume <x>` | 1.0 | Monitor gain. Does not affect recordings |
| `--record <path>` | | Write WAV. One receiver: a file. Several: a folder, with `vrx<N>-<freq>-<mode>.wav` per receiver |
| `--record-format <f>` | `float32` | `float32` or `pcm16` |
| `--audio-rate <hz>` | 48000 | Audio sample rate |
| `--squelch <dBFS>` | off | Squelch every receiver at this channel power, such as `-70` |

A receiver can have both `--record` and `--play`.

### Decoding

| Flag | Default | Meaning |
| --- | --- | --- |
| `--decode <name>` | | Attach a decoder to every `--vrx` it reads and print each message: stream time, receiver, decoder, kind, text. Repeatable. `auto` attaches the decoder named after each receiver's mode, and every decoder that reads a usb, lsb or nfm receiver |
| `--rds <freq>` | | Decode RDS from a broadcast FM station. Repeatable. Adds its own receiver, which is not offered to `--record` or `--play`; add `--vrx <freq>:wfm --play` to listen too |
| `--rds-region <r>` | `rbds` | `rbds` for North America, `rds` elsewhere |

Decoder names: `p25p1`, `dstar`, `dmr`, `tetra`, `m17`, `rtty`, `sitor_b`, `navtex`, `psk31`, `psk63`, `qpsk31`, `cw`, `ax25`, `pocsag`, `ais`, `dsc`. Nothing is decrypted.

### Watching and detection

| Flag | Default | Meaning |
| --- | --- | --- |
| `--spectrum[=n]` | 2048 | ASCII waterfall of the span, one row per status interval. `n` is points per channel, a power of two |
| `--spectrum-floor <dBFS>` | automatic | Pin the bottom of the colour map. Needs `--spectrum` |
| `--spectrum-ceiling <dBFS>` | automatic | Pin the top. Must be above the floor |
| `--detect` | | Print the live track list: centre, bandwidth, SNR, confidence, margin, age, and the probe's identification |
| `--detect-threshold <dB>` | 6 | Threshold in dB SNR in 2500 Hz, -60 to 120 |
| `--detect-confidence <x>` | 0.5 | How long a track must have been held before it is listed, 0 up to but not including 1 |
| `--detect-probes <n>` | 4 | Probe receivers for identification, 0 for none |
| `--detect-groups <hz>` | | Group tracks whose centres chain within this gap, and print each group |
| `--detect-occupied <fraction>` | 0.99 | Share of power a detection's reported bandwidth holds, 0.01 to 1 |
| `--detect-split-gap <bins>` | 8 | Bins at the noise floor that separate two detections, 1 to 65535 |
| `--characterise <hz>` | | Report the modulation family and symbol rate at one frequency |
| `--characterise-seconds <s>` | just over 16384 samples | Baseband to collect. The answer depends on this |
| `--characterise-width <hz>` | whole channel | Filter the extract to this width first |
| `--characterise-drift <hz>` | 5 | How far a carrier may drift and still count as concentrated |

Every `--detect-*` flag turns `--detect` on. On a file source, give `--pace 1` or `--realtime` when the identification column matters, because probes are placed on wall-clock time.

### Capture

| Flag | Default | Meaning |
| --- | --- | --- |
| `--capture <dir>` | off | Write rolling SigMF segments under `dir`. With `--detect`, tracks are annotated into the segments |
| `--capture-segment <size or secs>` | `256M` | Close a segment past this size, or past this many seconds when it ends in `s` (`60s`) |
| `--capture-retain <size>` | keep all | Delete the oldest segments to stay under this, such as `50G` |
| `--capture-max-age <age>` | keep all | Delete segments older than this, such as `24h` or `7d` |

### Run control

| Flag | Default | Meaning |
| --- | --- | --- |
| `--duration <sec>` | until the source ends or Ctrl+C | Stop after this many seconds of source time |
| `--realtime` | | Deliver a file or synthetic source at 1x |
| `--pace <x>` | 0 (unthrottled) | Deliver at x times real time. A live radio ignores this |
| `--channels <n>` | 64 above 30 MHz, engine's choice below | Channelizer channel count, a power of two from 2 to 65536, or 0 for the engine's choice. More channels means a narrower widest receiver |
| `--no-excision` | | Leave impulse noise in. See [[Noise-Reduction]] |
| `--no-comb` | | Leave a comb of interference lines in |
| `--gpu <n>` | -1 | GPU index. -1 honours `REVENANT_GPU_INDEX` |
| `--status-ms <n>` | 500 | Status line interval, at least 10 |
| `--quiet` | | No periodic status line |
| `--list` | | List sources and exit |
| `--list-audio` | | List audio output devices and exit |
| `-h`, `--help` | | Usage |

A file or synthetic source runs as fast as the GPU allows unless paced. Listening to one unpaced drops audio and the summary says how much; recording does not.

At the end of a run the CLI prints counters. Any counter in capitals is not zero, meaning audio was lost, filled or faulted.

## revenant-engine

```
revenant-engine <source-uri> [options]
revenant-engine --no-source [options]
```

Receivers are not set here. Clients add and remove them over the session.

### Serving

| Flag | Default | Meaning |
| --- | --- | --- |
| `--no-source` | | Start with no source. A client opens one. This is how the client starts the engine |
| `--bind <address>` | `127.0.0.1` | Interface to listen on. The wire is plaintext, so off loopback use a tunnel |
| `--port <n>` | 17690 | Port. 0 binds any free port. The bound port is printed either way |
| `--token-file <path>` | `%LOCALAPPDATA%\Revenant\rpc-token` | Pre-shared token, created on first run, readable only by you and SYSTEM |
| `--new-token` | | Mint a new token. Existing sessions stay connected; restart the engine to end them |
| `--calibration-file <path>` | `calibration.txt` beside the token | Per-device calibration. See [[Calibration]] |
| `--plugin-dir <path>` | `plugins` beside the exe | Engine plugin folder |
| `--no-plugins` | | Load no engine plugins |

### Engine

| Flag | Default | Meaning |
| --- | --- | --- |
| `--channels <n>` | from the rate (8 at 2.4 MS/s, 64 at 20 MS/s) | Channel count, a power of two |
| `--taps <n>` | 17 | Taps per polyphase branch |
| `--audio-rate <hz>` | 48000 | Default audio rate |
| `--gpu <n>` | -1 | GPU index |
| `--ring-seconds <x>` | 8 | Device-side IQ ring |
| `--block-samples <n>` | 65536 | Samples per GPU submission |
| `--pace <x>` | 0 | Pace for a file source given on the command line. A file a client opens plays at 1x |

### Spectrum and identification

| Flag | Default | Meaning |
| --- | --- | --- |
| `--spectrum <n>` | 2048 | Points per channel in the span transform |
| `--no-spectrum` | | No spectrum stage: no waterfall and no detection |
| `--passband <n>` | 512 | Points in each receiver's passband display |
| `--no-passband` | | No passband stage |
| `--rows <n>` | 30 | Fewest spectrum rows per second; 0 is one per block |
| `--probes <n>` | 4 | Probe receivers for identification, at most 16 |
| `--spectrum-floor`, `--spectrum-ceiling <dBFS>` | automatic | Pin the colour map |
| `--detector-cpu <x>` | 0.25 | Share of one core for the detector |
| `--probe-cpu <x>` | 0.5 | Share of one core for identification |
| `--decode-lanes <n>` | 2 | Decoder threads, 1 to 16 |

### Capture and run

| Flag | Default | Meaning |
| --- | --- | --- |
| `--capture <dir>` and the other `--capture-*` flags | | As in revenant-cli. Every source a client opens is captured |
| `--duration <sec>` | | Stop after this much source time |
| `--status-ms <n>` | 2000 | Status line interval |
| `--quiet` | | No status line |
| `--transcribe` | | Turn speech to text on at startup. See [[Captions-and-Transcription]] |
| `--list` | | List sources and exit |

## Worked examples

Listen to a NOAA weather station on an RTL-SDR:

```
revenant-cli "rtlsdr://0?freq=162.4M&rate=2400000&gain=30" --vrx 162.550M:nfm --play
```

Record two SSB receivers from an HF recording into a folder, and listen to the second:

```
revenant-cli "file:///C:/captures/hf.cf32?rate=2400000&format=cf32&center=7100000" --vrx 7.1M:lsb --vrx 7.074M:usb --record C:/out --play 2
```

Play an FM station and decode its RDS:

```
revenant-cli "rtlsdr://0?freq=98.5M&rate=2400000&gain=20" --channels 8 --rds 98.5M --vrx 98.5M:wfm --play
```

Decode a P25 control channel and print its messages:

```
revenant-cli "rtlsdr://0?freq=852.5M&rate=2400000" --vrx 853.0501M:p25p1 --decode p25p1
```

Decode APRS on 144.390 MHz:

```
revenant-cli "rtlsdr://0?freq=144.5M" --vrx 144.390M:nfm --decode ax25
```

List what is on an HF band from a 24-bit WAV with no stated centre:

```
revenant-cli "file:///D:/SDR Recordings/KF4FIC_wideband_14000_14350kHz_20170821_1603UT.wav?center=14175000" --detect --realtime
```

Run a headless recorder that keeps a week of FM band on disk:

```
revenant-engine "rtlsdr://0?freq=98.1M&rate=2400000&gain=20" --capture D:\capture --capture-retain 200G --capture-max-age 7d
```

Test without a radio:

```
revenant-cli "synthetic:wideband?rate=2400000&emitters=8&seed=4242" --spectrum --duration 5
```
