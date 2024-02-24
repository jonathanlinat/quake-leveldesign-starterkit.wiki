Welcome to the quake-leveldesign-starterkit wiki!

## Features

The current version of **QLDSK** includes the following set of applications, tools and extras:

### Applications

* **TrenchBroom**, Kristian Duske [[GitHub](https://github.com/TrenchBroom/TrenchBroom)] [[Website](http://kristianduske.com/trenchbroom)] [[Discord](https://discord.gg/txsKc3EARW)]
   - A free, open-source, cross-platform level editor designed explicitly for Quake-engine-based games. It is compatible with games like Quake and Half-Life and can be run on multiple operating systems. It is recognized for its ease of use, offering simple and advanced tools that enable designers to craft complex and engaging levels without much hassle.
* **ericw-tools**, Eric Wasylishen [[GitHub](https://github.com/ericwa/ericw-tools)] [[Website](https://ericwa.github.io/ericw-tools)]
   - A suite of command-line utilities for building levels (maps) for games like Quake and Half-Life represents an evolved branch of Tyrann's original Quake tools. The tools focus on adding advanced lighting features, some of which are borrowed from q3map2, and include bugfixes for the `qbsp` tool, which is used for constructing the block structure of the map.

### Tools

* **Ironwail**, Andrei Drexler [[GitHub](https://github.com/andrei-drexler/ironwail)] [[Twitter](https://twitter.com/andrei_drexler)] 
   - An advanced fork of QuakeSpasm, a popular source port of the Quake engine, aimed at enhancing performance and introducing additional features. It has been optimized for high performance, incorporating modern techniques such as culling, GPU-accelerated lightmap updates, and compute shaders, allowing it to handle highly detailed Quake maps at high framerates.
* **Quake CLI Tools**, Joshua Skelton [[GitHub](https://github.com/joshuaskelly/quake-cli-tools)] [[Usage](https://www.youtube.com/watch?v=zJ0RX62VYaA)] [[Website](https://joshua.itch.io/quake-tools)] [[Discord](https://discord.gg/PyqRPNwnk7)]
   - A collection of command-line utilities to facilitate the creation of content for the Quake game series. These tools can perform various tasks, including managing `.pak` and `.wad` files, adding and extracting files, converting `.bsp` files to `.wad` files, and even creating `.svg` files from `.bsp` files.

### Extras

#### Quake

* **Prototype WAD**, Aleksander Marhall [[Slipseer](https://www.slipseer.com/index.php?resources/prototype-wad.263)]
   - A resource containing Quake textures designed for map prototyping. It features 273 prototype textures that are indexed to Quake's palette. The collection includes basic checker textures in eight base colours, three shades, and four sizes (16x16, 32x32, 64x64, and 128x128). It also contains solid colour textures, including fullbright and specialized textures.
* **Quake Palette**, Spiney [[Quake Wiki](https://quakewiki.org/wiki/Quake_palette)]
   - The original Quake's palette provided in multiple formats: `.lmp`, `.aco`, `.act`, `.ase`, `.pal`, `.png` and `.txt`.
* **TrenchBroom Quake Map Source**, Atul Varma [[The Level Design Book](https://book.leveldesignbook.com/appendix/resources/quake)]
   - A collection of the original Quake `.map` source files, as released by John Romero in 2006. These files have been converted to a modern format compatible with TrenchBroom. The texture references in these files have also been fixed with a repackaged `quake101.wad` file.

#### GoldSrc

* **Digit's Developer Textures**, Digit404 [[GameBanana](https://gamebanana.com/mods/6693)]
   - A curated set of simplified, unobtrusive developer textures designed specifically for map developers, simplifying the process of scene blocking by eliminating the need for texture selection. These textures enhance focus on the layout and structural aspects, facilitating a more productive and uninterrupted mapping experience. Especially suitable for beginners.

---

## Automated Workflow

This project operates on an automated system, meaning the tools are compiled weekly from their source codes available on GitHub. In contrast, additional resources are securely sourced from legitimate and reputable websites.

| 🏗️ Continuous Building Status | 📦 Continuous Packing Status | 🚀 Continuous Releasing Status |
| ----------------------------- | ---------------------------- | ------------------------------ |
| [![Continuous Building](https://github.com/jonathanlinat/quake-leveldesign-starterkit/actions/workflows/continuous-building.yml/badge.svg)](https://github.com/jonathanlinat/quake-leveldesign-starterkit/actions/workflows/continuous-building.yml) | [![Continuous Packing](https://github.com/jonathanlinat/quake-leveldesign-starterkit/actions/workflows/continuous-packing.yml/badge.svg)](https://github.com/jonathanlinat/quake-leveldesign-starterkit/actions/workflows/continuous-packing.yml) | [![Continuous Releasing](https://github.com/jonathanlinat/quake-leveldesign-starterkit/actions/workflows/continuous-releasing.yml/badge.svg)](https://github.com/jonathanlinat/quake-leveldesign-starterkit/actions/workflows/continuous-releasing.yml) |

Two artifacts are released, offering compatibility with the following operating systems:

> [!WARNING]
> Only 64-bit versions are supported.

- **Microsoft Windows**
- **Linux** (specifically for Debian-based distributions)

---

## Acknowledgments

A heartfelt thank you to **Devin 'shark' Smigle**, from the Discord channel [Quake Mapping](https://discord.gg/dh29D3kqrM), for his outstanding contribution, brilliantly bringing the project's vision to life with his unique creativity in the illustration! 👏