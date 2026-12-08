# PurpleMonkey on the M-Vave SMK-37

PurpleMonkey also builds for the M-Vave SMK-37, a 37-key controller with the same AC791N chip as the FM-1. The FM-1
build is unchanged; everything for the SMK-37 is behind `BOARD_SMK37`.

## Supported models

- **SMK-37 Pro**: the default build (package identity `SMK-37 Pro_927`, `build/purplemonkey-smk37.fwsc`).
- **SMK-37 Elite**: `MODEL=elite` (identity `SMK-37 Elite_927`, `build/purplemonkey-smk37-elite.fwsc`).
- **MKE-P37**: `MODEL=mke` (identity `MKE-P37_927`, `build/purplemonkey-smk37-mke.fwsc`).

All of them are the same hardware. Each build carries its model's name, so the stock updater still takes that unit's
stock package later: install the package for your model. The installers take a package only for the connected model
(an Elite package is refused on a Pro, an FM-1 package on any SMK, an SMK package on an FM-1); the unit's own stock
package is the same model, so the way back to stock is always open.

## Controls

The FM-1 PurpleMonkey controls still apply; the SMK-37's controls map onto PurpleMonkey like this.

| SMK-37 | PurpleMonkey |
| --- | --- |
| Keys F3..G5 (the middle 27) | the FM-1's 27 keys (pentatonic scale in SYNTH KEYS, nursery melody in TUNE, alphabet speech in TALK, drum kit in DRUMS), with factory velocity curves |
| Keys C3..E3 and G#5..C6 (the outer 10) | extend the pentatonic range below C3 (E2, G2, A2) and above C6 (D6, E6, G6), pitch-shifted drums in DRUMS, melody in TUNE, and letters in TALK, with velocity |
| 16 RGB pads | the 16 white keys F3..G5, with velocity, low pads on the bottom row; lit in the active world's palette, flashing with held keys and the four beat dots |
| K1 | MASTER (volume) |
| K2 / K3 / K4 | SELECT (PET: Monkey, Cat, Dog, Llama) / ALGORITHM (WORLD: Night, Sea, Balloons, Space, Meadow, Snow) / PRESETS (SOUND: 16 FM6 presets) |
| K5..K8 | KNOB 1..4: TONE, WOBBLE, SPACE, LENGTH in SYNTH (SPEED, WOBBLE, SPACE, LENGTH in TUNE); SPEED, BUSY, BOUNCE, SQUISH in DRUMS |
| FX / SCALE | DRUMS / SYNTH |
| CHORD / NOTE REPEAT / PARA | KEYS / TUNE / TALK (what the keys do in SYNTH) |
| PATCH | HOME (reset sound and beat knobs to the pet's familiar settings) |
| SEQ PLAY | BEAT on / off |
| KNOB BANK | HOME + says the active pet's name (lit while speaking) |
| < / > | previous / next PET (Monkey, Cat, Dog, Llama) |
| FADER BANK | cycles what Faders 1..4 control: follow active mode (LED off), SYNTH macros (TONE, WOBBLE, SPACE, LENGTH), or DRUMS macros (SPEED, BUSY, BOUNCE, SQUISH) |
| Faders 1..4 | continuous control of the 4 active macros with soft takeover |
| Pitch wheel | pitch bend of the synth voice (±2 semitones, self-calibrating) |
| Mod wheel | vibrato / WOBBLE depth of the synth voice (self-calibrating) |
| OCTAVE- + OCTAVE+ + PATCH held 5 s | UPDATE MODE (`UBOOT`, with a 3..1 countdown on screen) |

The SMK-37's TRS jack is a MIDI output and this build does not use it (`PH8` is key matrix row 5 on the SMK-37, so
`FELUCCA_UART` is disabled). USB MIDI IN and USB audio recording work over USB.

## Build

See [BUILDING.md](BUILDING.md) for the toolchain.

```sh
./build.sh smk37                       # build/purplemonkey-smk37.fwsc (SMK-37 Pro)
./build.sh smk37 elite                 # build/purplemonkey-smk37-elite.fwsc
./build.sh smk37 mke                   # build/purplemonkey-smk37-mke.fwsc
./build.sh smk37 all                   # all three SMK-37 models
./build.sh                             # the FM-1 baseline build (build/purplemonkey.fwsc)
```

## Install

Connect the keyboard by USB and run, with the package for your model:

```sh
python3 tools/fm1_install.py build/purplemonkey-smk37.fwsc
```

`fm1_install.py` needs `mido` and `python-rtmidi` (`pip3 install mido python-rtmidi`). It checks that the package is
for the connected model.

## Going back to the stock firmware

Install the manufacturer's firmware package for your model with the manufacturer's updater. It works directly, because
the installed package keeps the keyboard's model name. `tools/fm1_install.py` can also install the stock SMK-37 Pro
V016 package.

## Safety

- Back up first: have the stock package for your model and the manufacturer's updater ready before you install.
- Keep the USB cable connected until the install has finished and the keyboard has restarted.
- The first start tags the shared data area (`"SMK37DATAPMONKEY"` at `0xAF000`) and clears any other firmware's data
  there; PurpleMonkey itself writes no user settings or presets during play.
- The stock firmware's key, knob and fader mapping (in `USRFLASH`) is kept intact.
- The firmware never writes the keyboard's calibration (`USRTRIM`), Bluetooth pairing (`BTIF`), stock resources (`USR`)
  or key areas (`key_mac`); the flash map refuses them at compile time and again in the flash driver.
- Installing other firmware is at your own risk.
