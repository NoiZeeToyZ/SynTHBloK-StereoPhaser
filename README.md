# STEREO PHASER

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.3, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Stereo.png" height="380" alt="Stereo Phaser in VCV Rack">

Takes a mono sound and gives you a wide, polished stereo one, with tone, compression and clipping along the way.

## First patch

1. Patch a sound into **INPUT**, at the bottom left. It is a mono input. Before 2.4.3 this jack was labelled MAIN.
2. Patch **L** and **R** to your mixer.
3. Turn **WIDTH** past the middle for a wider sound.

## Knobs

Every knob except LEVEL and MIX has its CV jack right below it.

| Knob | What it does |
|---|---|
| **TILT** | Darker to the left, brighter to the right |
| **WIDTH** | Mono to the left, extra wide to the right |
| **AIR** | Adds sparkle at the top |
| **GLUE** | Compression that holds the sound together |
| **PUNCH** | Brings out the start of each hit |
| **CLIP** | Clipping, from gentle to hard |
| **LEVEL** | Output level |
| **MIX** | Clean to processed |

## The screen

The left side shows your sound as dots. A narrow column in the middle is mono, and dots spread towards **L** and **R** as the sound gets wider.

| Readout | What it shows |
|---|---|
| **WIDTH** | Current width, including CV |
| **TILT** | Current tilt, including CV: minus is darker, plus is brighter |
| **GLUE** | How many dB the compressor is pulling down |
| **PHASE** | How alike left and right are. +1 is mono, near 0 is wide. Below 0, parts of the sound get quieter if it is played in mono. |
| **OUT L**, **OUT R** | Output levels |

## In this repo

Module: **Stereo Phaser**. Code as in SynTHBloK 2.4.3:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztLook.hpp`](src/NztLook.hpp)
- [`src/NztSoftKey.hpp`](src/NztSoftKey.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/NztWordKey.hpp`](src/NztWordKey.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/SynTHBloK.hpp`](src/SynTHBloK.hpp)
- [`src/SynTHBloKMix24.hpp`](src/SynTHBloKMix24.hpp)
- [`src/SynTHBloKStereo.cpp`](src/SynTHBloKStereo.cpp)
- [`src/SynTHBloKStereo.hpp`](src/SynTHBloKStereo.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-StereoPhaser/commits): from when STEREO PHASER was its own plugin, then these updates from SynTHBloK
- [Every change to `src/SynTHBloKStereo.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKStereo.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
