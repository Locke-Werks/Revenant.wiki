# Digital Voice and Trunking

Revenant receives P25 Phase 1, DMR, D-STAR, TETRA and M17. It decodes the framing of all five in software, plays P25 Phase 1 voice in software, and follows P25 Phase 1 trunked systems. This page covers what you can hear, what you only see, and how to follow a trunked system.

Mode and decoder details are on [[Modes-and-Decoders]].

## What each system gives you

| System | Receiver mode | Metadata | Voice audio |
| --- | --- | --- | --- |
| P25 Phase 1 | `p25p1` | NAC, talkgroup, source unit, encryption, control channel grants | Yes, IMBE decoded in software |
| DMR | `dmr` | Per timeslot talkgroup, source, privacy, CSBKs | Only with a vocoder plugin |
| D-STAR | `dstar` | Callsigns (UR, RPT1, RPT2, MY), suffix, flags | Only with a vocoder plugin |
| TETRA | `tetra` | Colour code, MCC, MNC, timeslot | No |
| M17 | open as `p25p1` | Source and destination callsigns, encrypted flag | No |
| P25 Phase 2, NXDN, dPMR, Fusion | n/a | Not decoded | No |

## Encrypted calls

Revenant never decrypts. When a decoder reads an encrypted header:

- The decode log and the calls pane show the call with a dim **encrypted** chip, the talkgroup and the source where the header carries them.
- The receiver stays silent for that call. Encrypted audio is noise.
- The trunk follower logs encrypted grants and never opens a receiver for them. A call whose grant said clear and whose voice then says encrypted loses its receiver.

## Vocoder plugins for DMR and D-STAR

DMR and D-STAR voice use AMBE or AMBE+2, codecs with no published specification. Revenant cannot implement them and ships no implementation. The route to audio is a vocoder plugin: a DLL written against `core/decode/vocoder_abi.h` that talks to hardware or a library you own, such as a DVSI vocoder chip.

To use one:

1. Put the plugin DLL in a folder named `vocoders` beside `revenant-engine.exe`.
2. Restart the engine. It scans the folder once at startup.
3. Open the radio panel from the top bar. The vocoders section lists each file, whether it loaded, the modes it serves (for example "serves dmr") and, for a refused file, the reason.
4. Open a `dmr` or `dstar` receiver. Its voice goes to the first loaded plugin that serves the mode or its codec.

With no plugin loaded, DMR and D-STAR receivers decode metadata and stay silent.

![Radio panel vocoders section listing one loaded plugin and the modes it serves](images/vocoders-section.png)

## Auto DV

The **auto DV** button in the receiver rack header opens a receiver automatically on every P25, DMR, D-STAR, TETRA or M17 signal the detector verifies, in the mode a click on that signal would set, and keeps it for the session.

- It only acts on detections where `core/identify` verified the protocol's frame sync, at frequencies no receiver already covers.
- It skips P25 control channels, since they carry no voice.
- A receiver you remove by hand stays removed until you turn auto DV off and on again.
- **clear** in the rack header removes every receiver and turns auto DV off.
- The switch is not remembered across a restart.

While auto DV is on, engine plugins (such as `p25trunk`) may not open receivers. Use auto DV or a trunk follower, not both, so one call does not get two receivers.

See [[Detection]] for how protocols are identified.

## The calls pane

The calls pane collects who is talking across every digital voice receiver, not only the focused one. It appears once a digital voice receiver exists, a call has been heard, or trunk following is on.

- **calls** view: one row per transmission, newest first.
- **groups** view: one row per talkgroup (or per station where the protocol has no talkgroups), with a call count.

Each row shows the time last heard, protocol, talkgroup or destination (prefixed `TG` for P25 and DMR talkgroups), source, frequency, chips for **emergency**, **encrypted** and **granted**, then the system, the receiver's owner and the duration. A live row is highlighted. **granted** means the control channel granted the talkgroup a voice channel and no receiver followed it, so you can still see a busy talkgroup you are not following. **clear** empties the table.


## Following a P25 Phase 1 trunked system

The engine has a built-in trunk follower. It reads group voice grants from a control channel you have tuned and opens a `p25p1` receiver on each granted voice channel for the length of the call.

### Before you start

- Find your system's control channel frequency (from a frequency database or by watching the waterfall for a continuous P25 signal).
- The voice channels must be inside the span your radio covers. The follower does not retune the front end, because that would lose the control channel. Grants outside the span are logged as "outside the span" and not followed.
- Centre the radio so the control channel is not on the DC spike in the middle of the span.

### Steps

1. Open your radio and tune the span so it covers the control channel and as many voice channels as possible. See [[Tuning]].
2. Add a receiver on the control channel in mode `p25p1`. Clicking a detection labelled P25 control sets this mode for you.
3. Confirm the decode log shows TSBK messages with a NAC. If it shows nothing, check the frequency, gain and [[Calibration]].
4. With that receiver focused, the **trunking** section appears in the receiver panel. Click **follow**.
5. Calls start appearing in the trunking list and the calls pane. Each followed call gets its own `p25p1` receiver, which plays its IMBE voice.


### Choosing what to follow

Click **lists** in the trunking section to edit:

| Field | What it does |
| --- | --- |
| followers | How many voice receivers can be open at once, 1 to 16 |
| allow | Talkgroups to follow, comma separated. Empty follows every talkgroup not denied |
| deny | Talkgroups never to follow |
| priority | `talkgroup=priority` pairs. When every follower is busy, a grant with a higher priority than the lowest followed call takes that call's receiver |
| aliases | One `talkgroup = label` per line, such as `100 = Fire Dispatch`. Lines in any other form are ignored. Kept by this client only |

The rules are applied in order: encrypted, deny, allow, outside the span, busy. When a call has no receiver, its last column says why: denied, every follower busy, or outside the span.

### When a call ends

A followed call's receiver is released when any of these happens first:

- The voice channel sends a terminator. The receiver is held 2 s in case the same talkgroup keys up again.
- Nothing is heard about the call for 2.5 s: no grant, no update, no voice.
- The channel is granted to another talkgroup.
- Something else removes the receiver, such as a retune that no longer covers it.

### Limits

- P25 Phase 1 only. Phase 2 TDMA grants are not followed.
- One site. Adjacent sites are not followed.
- No front-end retuning, so only voice channels inside the span are reachable.

## The p25trunk engine plugin

`plugins/p25trunk` is an older trunk tracker built as an engine plugin. It loads with every engine and does the same job without a client. While the built-in follower is on, the plugin may not open voice receivers. You only need the plugin to follow a system from a headless engine:

1. Create `p25trunk.ini` beside `p25trunk.dll` in the engine's `plugins` folder.
2. Add `control_frequency_hz=<your control channel in Hz>`, one `key=value` per line.
3. Start `revenant-engine` with a source that covers the system. See [[Command-Line]].

| Key | Default | Meaning |
| --- | --- | --- |
| `talkgroups` | all | Comma-separated talkgroups to follow |
| `follow_encrypted` | `0` | `1` opens receivers on encrypted calls, which stay silent |
| `max_calls` | `6` | Voice receivers open at once |
| `hang_seconds` | `2.5` | Silence before a call is released |
| `control_frequency_hz` | none | A control channel the plugin opens itself whenever a source is open |

The radio panel's "engine plugins" list shows whether it loaded and is running. Start the engine with `--no-plugins` to load none.
