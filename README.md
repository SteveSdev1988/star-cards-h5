# Star Cards Workshop — H5 Game Package

A standalone, single-player browser card-collection and management game. The game interface is in Chinese; this README and the sharing statement are in English.

## Download the game

Download `star-cards-h5-shared.zip` from the [latest release](https://github.com/SteveSdev1988/star-cards-h5/releases/latest). Extract the entire archive before running or deploying it. The release includes the complete playable build, local launchers, English sharing statement, and license files. This repository contains the accompanying documentation; the game runtime is distributed as a release asset.

The SHA-256 checksum is provided beside the download and in `star-cards-h5-shared.zip.sha256`. The `licenses/` directory and `SHA256SUMS.txt` mentioned below are inside the downloaded archive.

## Run locally

Install Node.js from https://nodejs.org/, extract the entire package, and run:

```sh
node game-server.cjs
```

Open http://127.0.0.1:5174/ in your browser. On Windows, you can also double-click `start-h5.cmd`. No npm dependencies or installation step are needed. Do not launch `h5-game/index.html` directly with a `file://` URL.

Use a browser with WebGL 2 and WebAssembly support. The first launch downloads resources and warms up models, which can take some time. Landscape orientation is recommended on phones.

## Deploy

Upload the complete contents of `h5-game/` to a static HTTP/HTTPS host. Keep all relative file paths intact. The host must allow the large `.pck` and `.wasm` files, and serve `.wasm` with the `application/wasm` MIME type. HTTPS is recommended for public hosting.

## Saves and available features

Progress is stored in the browser's localStorage for the current site. Clearing site data or changing browser, domain, or port can make the existing save unavailable. This build uses device time and does not provide multiplayer, cloud synchronization, real-money purchases, or rewarded advertisements.

## Package contents

- `h5-game/`: exported web game, browser adapters, audio, and packaged resources.
- `game-server.cjs` and `start-h5.cmd`: local preview server and Windows launcher.
- `SHARING.md`: English sharing permission and its scope.
- `THIRD_PARTY_NOTICES.md` and `licenses/`: third-party attribution and license information.
- `SHA256SUMS.txt`: checksums for the distributed files, excluding the checksum file itself.

This is an exported playable build, not the original editable Godot project. The separate card catalog and preview tool are not part of this release. Local authorization files, credentials, and browser saves are not included.

## Sharing

The publisher is making this H5 package available free of charge. Broad reuse permission is granted for material the publisher owns or has authority to license, as stated in [SHARING.md](SHARING.md). Third-party components and assets retain their respective rights and terms; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). This package does not represent a verified, uniformly licensed collection of all included artwork and audio.

This game uses [Godot Engine](https://godotengine.org/), distributed under the [MIT license](https://godotengine.org/license/).
