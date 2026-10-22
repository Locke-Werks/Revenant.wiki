# Installation

## Requirements

| | |
| --- | --- |
| OS | Windows 11, x64. macOS and Linux are not supported yet. |
| GPU | Vulkan 1.3 or newer. The tested device is an NVIDIA RTX 4090. Other Vulkan 1.3 GPUs may work and are untested. The integrated Radeon in a Ryzen 9 7950X is not supported: its driver corrupts the spectrum kernel. |
| Radio | Optional. An RTL-SDR v3 works today. HackRF One and Pro open receive-only. See [[Supported-Hardware]]. Without a radio you can still use the synthetic source and IQ recordings. |
| Audio | Any sound card, used in WASAPI shared mode. Only needed to listen. |
| Disk | 1.6 GB free in `%LOCALAPPDATA%` if you turn on speech to text. More for the rolling capture, depending on how much history you keep. |

Keep your GPU driver current. Revenant talks to the GPU through Vulkan, which ships with the NVIDIA, AMD and Intel drivers; nothing else needs installing.

## Install

1. Download `Revenant-Setup.exe` from the [releases page](https://github.com/Locke-Werks/Revenant/releases).
2. Run it. It installs for all users into `C:\Program Files\Revenant`, so Windows asks for administrator rights.
3. Choose whether you want a desktop shortcut. It is off by default. The Start Menu entry is always created.

### Unattended install

```
Revenant-Setup.exe /S
Revenant-Setup.exe /S /O:desktop_shortcut=on
```

## RTL-SDR driver

The RTL-SDR needs the WinUSB driver, the same one SDR#, SDR++ and other librtlsdr software use. If another program already opens your dongle, Revenant will too. If not:

1. Plug in the dongle.
2. Run [Zadig](https://zadig.akeo.ie/), choose **Options > List All Devices**.
3. Select **Bulk-In, Interface (Interface 0)**, choose **WinUSB**, and click **Replace Driver**.

## What gets installed

| File | Purpose |
| --- | --- |
| `revenant-ui.exe` | The client. This is what the Start Menu entry opens. |
| `revenant-engine.exe` | The engine: the GPU signal chain. The client starts it for you. |
| `revenant-rtl-serial.exe` | Reads and writes the serial number in an RTL-SDR's EEPROM, so several dongles can be told apart. |
| `plugins\` | Engine plugins, such as the P25 trunk follower. See [[Digital-Voice-and-Trunking]]. |
| `vocoders\` | Vocoder plugins for digital voice. |

The release page also carries `Revenant-<version>-corresponding-source.zip` and the Qt and FFmpeg source archives, as the GPL requires.

## Upgrading

Close the client, then run the new installer over the old one. Only one Revenant installer can run at a time; a second one exits with code 1618.

## Uninstalling

**Settings > Apps > Installed apps > Revenant > Uninstall**.

Next: [[Getting-Started]].
