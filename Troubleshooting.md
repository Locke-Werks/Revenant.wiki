# Troubleshooting

## The radio will not open

**"no RTL-SDR is attached. librtlsdr sees no device at all"**
The dongle is usually still bound to the Windows DVB-T driver. Bind it to WinUSB with Zadig as described in [[Installation]].

**"the lock ... is held by another process"**
Another program (SDR#, SDR++, a second Revenant engine) has the device open. Close it. If nothing obvious is running, unplug and replug the dongle.

**"no HackRF is attached" / "no attached HackRF has serial X. Attached: ..."**
Check the cable and the serial. The message lists what is attached.

**The dongle opened before and now returns nothing**
Close the client, then unplug and replug the dongle. Without unplugging, you can restart the USB device from an administrator prompt:

```
pnputil /enum-devices /connected | findstr 0BDA
pnputil /restart-device "USB\VID_0BDA&PID_2838\<serial>"
```

## The client and the engine

The client talks to an engine on `127.0.0.1:17690`. When you start the client it:

- uses an engine that already answers on that port, and leaves it running when you close the client; or
- starts `revenant-engine.exe` from beside itself, tied to the client window, and stops it when you close the client.

**"the engine this window started exited with code N: ..."**
The engine stopped. The message includes the engine's last lines of output. Codes from `0xC0000000` up are crashes; `0xFFFFFFFF` means something outside killed it. Please report crashes with the message text.

**A second engine fails to start**
Only one engine can hold port 17690. Start another with `--port 0`, or close the first.

**Seeing engine output**
There are no log files. The client keeps only the engine's last 8 lines of error output. To see everything, close the client and run the engine in a console:

```
"C:\Program Files\Revenant\revenant-engine.exe" "rtlsdr://0?freq=98.1M"
```

Then start the client, which connects to it.

## The display

**The detector readout says "starting"**
The detector has not decided yet. It does not mean the band is empty.

**False signals appear between strong ones**
That is intermodulation from too much gain. Lower the **tuner** gain until the front end line stops reporting that the floor follows the strongest signal. See [Gain](Supported-Hardware#gain).

**A spike sits in the middle of the span**
That is the RTL-SDR's DC offset. Make sure **remove DC** is on under **radio > calibration**, or tune so the signal you want is off centre. See [[Calibration]].

**Signals appear mirrored around the centre**
I/Q imbalance. Turn on **correct I/Q**. See [[Calibration]].

**Stations are a few kHz off frequency**
Set the crystal correction in ppm. See [[Calibration]].

## Audio

**No sound**
Check, in the audio controls: **listen** is on, **mute** is off, the volume is up, the right output device is chosen, and the receiver card's own **M** is off and no other receiver is soloed with **S**. Squelch may also be closed.

**"dropouts", "late audio skipped" or "realigned" chips**
The audio path missed its timing. Occasional chips are harmless. Constant ones point to an overloaded machine or a USB problem with the radio.

## Recordings

**A WAV says it carries no centre frequency**
The file has no `auxi` chunk. Type the centre frequency into the recording panel before opening it. See [[Capture-and-Playback]].

## Speech to text

The first time you turn it on, the engine downloads the Whisper model (about 1.6 GB) to `%LOCALAPPDATA%\Revenant\models` and verifies it. It needs a network connection that once. See [[Captions-and-Transcription]].

## Where Revenant keeps things

| What | Where |
| --- | --- |
| Program files | `C:\Program Files\Revenant` |
| Client settings | Registry, `HKCU\Software\Locke Werks\Revenant` |
| Engine token | `%LOCALAPPDATA%\Revenant\rpc-token` |
| Calibration | `%LOCALAPPDATA%\Revenant\calibration.txt` |
| Whisper model | `%LOCALAPPDATA%\Revenant\models` |
| Rolling capture | `%LOCALAPPDATA%\Locke Werks\Revenant\capture` by default |
| Engine plugins | `C:\Program Files\Revenant\plugins` |
| Vocoder plugins | `C:\Program Files\Revenant\vocoders` |

## Reporting a bug

Open an [issue](https://github.com/Locke-Werks/Revenant/issues) with the Revenant version, your GPU and driver version, your radio, what you did, and the exact text of any message.
