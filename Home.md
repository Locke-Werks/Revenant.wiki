# Revenant

Revenant is a software defined radio for Windows that runs the whole receive chain on the GPU. Samples cross the USB bus once, into GPU memory, and tuning, filtering, demodulation, detection and decoding all happen there. Adding a receiver costs only the arithmetic it needs, so you can run dozens at once across the band, and the band itself can be recorded and searched afterwards.

![The Revenant client tuned to the FM broadcast band](images/main-window.png)

This wiki is the user guide. The repository's `docs/` folder explains how and why the engine is built the way it is; these pages explain how to use it.

## Start here

1. [[Installation]]: what you need and how to install.
2. [[Getting-Started]]: open your radio, find a signal, listen to it.
3. [[The-Main-Window]]: what everything on screen is.

## Using the client

- [[Tuning]]: moving around the band.
- [[Receivers]]: the receiver rack, modes, filters, AFT and the auto filter.
- [[Modes-and-Decoders]]: every demodulator and decoder, and what each needs.
- [[Digital-Voice-and-Trunking]]: P25, the trunk follower, and digital voice.
- [[Detection]]: wideband detection, click-to-tune and signal identification.
- [[Capture-and-Playback]]: the rolling capture, search, and IQ recordings.
- [[Noise-Reduction]]: the impulse blanker, notches and noise reduction.
- [[Calibration]]: frequency correction, DC removal and I/Q correction.
- [[Captions-and-Transcription]]: speech to text on voice receivers.
- [[Keyboard-Shortcuts]]

## Reference

- [[Command-Line]]: `revenant-cli` and `revenant-engine`, every flag and the source URI syntax.
- [[Supported-Hardware]]: radios and GPUs.
- [[Troubleshooting]]

## Getting help

Bugs and feature requests go in [GitHub issues](https://github.com/Locke-Werks/Revenant/issues). Include the release version, your GPU and driver, and the radio you are using.
