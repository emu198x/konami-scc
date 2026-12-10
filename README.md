# konami-scc

Konami's SCC and SCC-I (SCC+) wavetable sound chips, from the MSX MegaROM and
Sound Cartridges, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-konami-scc`](https://github.com/emu198x/konami-scc/tree/main/crates/emu198x-konami-scc) | [crates.io](https://crates.io/crates/emu198x-konami-scc) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The MSX machines use it for the SCC cartridges and
the Sound Cartridges.

## What it models

The crate models the SCC, from the MSX MegaROM cartridges of Nemesis 2,
Salamander and Space Manbow, and its successor the SCC-I, sold as the SCC+ in
the Snatcher and SD Snatcher Sound Cartridges.

- **Channels:** five, each playing a 32-byte signed waveform at a 12-bit
  frequency and a 4-bit volume, with five enable bits.
- **Registers:** the waveform, frequency, volume, enable and deformation
  registers. The SCC-I has its own map in SCC+ mode and keeps the SCC's map in
  its compatible mode.
- **The deformation register:** it changes how the periods are read and lets
  software rotate the waveforms.
- **Output:** each channel outputs its sample times its volume, shifted right
  by four bits, and the five are summed.

The chip owns no bus and makes no callbacks. The cartridge mapper forwards the
reads and writes of its register window. The machine steps the chip once per
input clock, 3.58 MHz on the MSX, and reads its output.

The two variants are `Variant::Scc` and `Variant::SccI`. Beyond that, the
source does not distinguish silicon revisions, and I have not checked whether
any revision behaves differently.

## Using it

```rust
use emu198x_konami_scc::{Scc, Variant};

let mut scc = Scc::new(Variant::Scc);
scc.write(0x00, 0x7F); // channel 1 waveform, first sample
scc.write(0x80, 0xFD); // channel 1 period, low byte
scc.write(0x81, 0x00); // channel 1 period, high nibble
scc.write(0x8A, 0x0F); // channel 1 volume
scc.write(0x8F, 0x01); // enable channel 1
for _ in 0..1_000 {
    scc.tick();
}
let _sample = scc.output();
```

The [API documentation](https://docs.rs/emu198x-konami-scc) is on docs.rs.

## How it is checked

Each row is a group of unit tests in the crate's
[`src/tests.rs`](https://github.com/emu198x/konami-scc/blob/main/crates/emu198x-konami-scc/src/tests.rs).
The file names no source it is compared with.

| Area | Checked against |
|---|---|
| Power-on state, volume, frequency, the dropped low bits, short periods, disabled channels | The tests name no source |
| SCC and SCC-I register maps, the doubled frequency block | The tests name no source |
| The deformation register and rotating waveforms | The tests name no source |

The crate's documentation says the register map, the output arithmetic, the
power-on state and the deformation register are facts read from openMSX, at a
pinned commit. That is a reference emulator, not a measurement of hardware.
It records measurements by Jon De Schrijder, Manuel Pazos and NYYRIKKI. No
code was taken from it.

No test here compares the crate with a recording from a real SCC.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Akonami-scc),
where this chip's issues carry the `chip:konami-scc` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the cartridge and chip variant, include the
program or register sequence, and say what real hardware does and how you
know: a recording, a measurement, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/konami-scc/blob/main/crates/emu198x-konami-scc/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
