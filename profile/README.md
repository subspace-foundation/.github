# SubSpace Foundation

Open tools for [SubSpace](https://subspacefoundation.com), the 1997 top-down multiplayer space shooter that its players have kept alive ever since.

You can play in the browser at **[subspacefoundation.com/play](https://subspacefoundation.com/play)**.

## What's here

| Repo | What it is | Licence |
|---|---|---|
| [dare-client](https://github.com/subspace-foundation/dare-client) | Rust game client and browser port (a fork of [oss-client](https://github.com/DangerMouseUK/oss-client)). This is the source of the game served at /play | GPL-2.0 |
| [oss-core](https://github.com/subspace-foundation/oss-core) | Shared Rust crates: protocol, transport, file formats (a fork of [oss-core](https://github.com/DangerMouseUK/oss-core)) | MIT |
| foundation-modules | Self-contained features (gameplay, UI, server, art) that any zone or client can drop in. Coming soon | to be decided |

## Build on it

Each zone keeps its own repo. Features worth sharing get pulled out into a **module**: one folder with a short README that says what the feature does and how to hook it in. Other zones then adopt only the modules they want, without merging whole games together.

If you've made something that plugs into SubSpace, add the GitHub topic `subspace-foundation-module` to its repo so others can find it.

Credit to DangerMouseUK for oss-client and oss-core, and to everyone who has kept SubSpace running.
