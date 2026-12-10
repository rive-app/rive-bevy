> [!WARNING]
> Rive no longer supports or maintains this runtime. It gets no fixes or support, and there is no guarantee it can read files made with current versions of the Rive editor. Rive does not review issues or pull requests. The repository stays public for reference. It depends on [rive-rs](https://github.com/rive-app/rive-rs), which is also no longer maintained.
>
> For a supported runtime, see [Rive's runtimes](https://rive.app/docs/runtimes/getting-started).

![CI Rive Rust](https://github.com/rive-app/rive-rs/actions/workflows/ci.yml/badge.svg)
![Discord badge](https://img.shields.io/discord/532365473602600965)
![Twitter handle](https://img.shields.io/twitter/follow/rive_app.svg?style=social&label=Follow)

# rive-bevy

![Rive hero image](https://github.com/rive-app/rive-bevy/assets/13705472/bfa78329-4652-4330-8f46-70c7f365e7bd)

A Bevy runtime library for [Rive](https://rive.app).

> [!NOTE]  
> This runtime uses [Vello](https://github.com/linebender/vello) as a render back-end, which has certain limitations. Refer to [Known Issues](#known-issues) for details.

## Table of contents

- ⭐️ [Rive Overview](#rive-overview)
- 🚀 [Getting Started](#getting-started)
- ❓ [Known Issues](#known-issues)

## Rive Overview

[Rive](https://rive.app) is a real-time interactive design and animation tool that helps teams
create and run interactive animations anywhere. Designers and developers use our collaborative
editor to create motion graphics that respond to different states and user inputs. Our lightweight
open-source runtime libraries allow them to load their animations into apps, games, and websites.

🏡 [Homepage](https://rive.app/)

📘 [General help docs](https://help.rive.app/)

🛠 [Learning Rive](https://rive.app/learn-rive/)

👾 [Rive for Game UI](https://rive.app/game-ui)

## Getting Started

The Rive Bevy runtime makes use of the [Rive Rust runtime](https://github.com/rive-app/rive-rs).

You will need a Rust toolchain and a C compiler to build. You can can install
the Rust toolchain using [rustup].

Run one of the example projects:

```bash
git clone https://github.com/rive-app/rive-bevy
cd rive-bevy/
cargo run --example ui-on-cube
```

There are a number of demos/games in the examples folder that showcase various Rive features.

To build against a local copy of the [Rive Rust runtime](https://github.com/rive-app/rive-rs), point the dependency at its path:

```TOML
rive-rs = { path = "/local/path/to/rive-rs/rive-rs", features = [
    "vello",
] }
```

### Awesome Rive

For even more examples and resources on using Rive at runtime or in other tools, checkout the [awesome-rive](https://github.com/rive-app/awesome-rive) repo.

## Known Issues

The [Vello](https://github.com/linebender/vello) render back-end may lead to some inconsistencies in comparison to the original design:

- Image meshes: They can exhibit small inconsistencies at triangle borders, there can be gaps between triangles, transparent meshes will overdraw at triangle borders.
- Very high number of clips: Vello renders very high numbers of clips incorrectly.
- All strokes will have round joins and caps.
