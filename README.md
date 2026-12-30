# dotop modules

The signed catalog of the modules of [dotop](https://github.com/GualtieriDev/dotop), the task monitor for the Windows terminal. To install one, open the Settings of dotop (`S`).

There is no code here: each module has its own repository.

| Module | What it adds | Code |
|---|---|---|
| Battery monitor | How long it will last, what it uses and how it ages | [dotop-battery](https://github.com/GualtieriDev/dotop-battery) |
| BIGN | The percentages of CPU, GPU and RAM in large figures, in eight styles | [dotop-numbers](https://github.com/GualtieriDev/dotop-numbers) |
| Disk | What the drives read and write, what is free, and a map of what fills them | [dotop-disk](https://github.com/GualtieriDev/dotop-disk) |
| Extra column | One more column in the list of processes | [dotop-processes](https://github.com/GualtieriDev/dotop-processes) |
| Latency | A ping per second to the router or the server you choose | [dotop-latency](https://github.com/GualtieriDev/dotop-latency) |
| Memory | The committed, cached and compressed memory | [dotop-memory](https://github.com/GualtieriDev/dotop-memory) |
| Network | Data received and sent | [dotop-network](https://github.com/GualtieriDev/dotop-network) |
| NPU | Use and memory of the neural processor | [dotop-npu](https://github.com/GualtieriDev/dotop-npu) |
| Themes | Four more color themes | [dotop-themes](https://github.com/GualtieriDev/dotop-themes) |

## What is here
- **`catalog/modules/ID.txt`**: the card of a module, with its version, the SHA-256 of its file, its name, its description and a signature.
- **`catalog/preview/ID.txt`**: its picture and its link, also signed.
- **`catalog/public-key.bin`**: the public key. dotop has it inside and does not install anything that it does not verify.
- **[Releases](https://github.com/GualtieriDev/dotop-modules/releases)**: the file of each version.

## Your own module
Anyone can write one, in any language, and ask for it to be listed: see [how to publish a module](https://github.com/GualtieriDev/dotop/blob/main/docs/publish-a-module.md).

## License
Copyright © 2026 Exequiel Gualtieri. The content of this repository is [AGPL-3.0-only](LICENSE). Each module has the license of its own repository, also for its file in Releases.
