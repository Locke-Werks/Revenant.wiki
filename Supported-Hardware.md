# Supported Hardware

## Radios

| Radio | Status | Source URI | Defaults |
| --- | --- | --- | --- |
| RTL-SDR v3 (RTL2832U with R820T/R820T2) | Works, tested daily | `rtlsdr://<index or serial>` | 2.4 MS/s, 20 dB gain |
| HackRF One, HackRF Pro | Receive only. The backend exists and has not yet been run against a device | `hackrf://<serial>` | 10 MS/s (2 to 20 MS/s), 32 dB |
| Synthetic wideband scene | Always available, no hardware | `synthetic:wideband` | |
| IQ recording | Always available | `file:...` | See [[Capture-and-Playback]] |
| Rolling capture | Replay of the engine's own capture | `capture:...` | See [[Capture-and-Playback]] |

In the client you never type these: the radio panel lists what is attached. They matter for [[Command-Line]] use.

There is no default device. `rtlsdr://` with no index is refused. A number with leading zeros, such as `00000001`, is read as a serial rather than an index.

### Planned

Device support is milestone M5, in this order: HackRF, SDRplay, rtl_tcp and SpyServer, Airspy and HydraSDR, RX888 MkII, Pluto and AD936x, then SoapySDR for the long tail. Two reference receivers, Wraith and Wraith-X, are being designed alongside. See [docs/roadmap.md](https://github.com/Locke-Werks/Revenant/blob/main/docs/roadmap.md) and [docs/hardware.md](https://github.com/Locke-Werks/Revenant/blob/main/docs/hardware.md).

## Several RTL-SDRs

An index is a position in USB enumeration and changes when anything is replugged. Address dongles by serial instead. Dongles from one batch often share a serial such as `00000001`; give each its own with `revenant-rtl-serial.exe`, installed beside the client:

1. Close the client and anything else using the dongles.
2. List the attached dongles with their index, serial and product:
   ```
   "C:\Program Files\Revenant\revenant-rtl-serial.exe" list
   ```
3. Preview the change, then write it. A serial is 1 to 32 ASCII letters, digits, `-` or `_`:
   ```
   "C:\Program Files\Revenant\revenant-rtl-serial.exe" set 1 shack-2 --dry-run
   "C:\Program Files\Revenant\revenant-rtl-serial.exe" set 1 shack-2
   ```
   It changes only the serial descriptor and refuses an EEPROM image it does not fully understand.
4. Unplug and replug the dongle. It now opens as `rtlsdr://shack-2`.

## Gain

`gain=20` is the default because it was measured: on a suburban FM band it improved a station's SNR by 5.7 dB over the tuner's AGC and removed three intermodulation products the AGC caused. It is a starting point. A quiet band wants more; a crowded one wants less. The client's front end line warns when the noise floor starts following the strongest signal, which is the sign you have too much.

## GPUs

| GPU | Status |
| --- | --- |
| NVIDIA RTX 4090 | Tested. Development and CI run on it. |
| Other Vulkan 1.3 GPUs (NVIDIA, AMD, Intel) | Expected to work, untested. The engine targets the Vulkan API, not a vendor toolkit. |
| AMD integrated Radeon in Ryzen 9 7950X | Not supported. Its driver corrupts the spectrum kernel. |

On a machine with more than one GPU, choose one with `--gpu <index>` on the engine or the `REVENANT_GPU_INDEX` environment variable.

If you run Revenant on a GPU other than the 4090, reports of whether it works are welcome in [issues](https://github.com/Locke-Werks/Revenant/issues).

## Audio

Any output device Windows offers, in WASAPI shared mode. Pick it from the drop-down in the audio controls.
