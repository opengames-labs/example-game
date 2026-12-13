# example-game

Reference JS/TS multiplayer game demonstrating OpenGames SDKs, Plugin CLI, and releases

## Catalog

[`catalog.json`](catalog.json) lists this game's releases, so an OpenGames instance can install them. An admin registers it as an HTTPS catalog source:

```text
https://raw.githubusercontent.com/opengames-labs/example-game/main/catalog.json
```

The format is defined in [`@opengames-labs/protocol`](https://github.com/opengames-labs/sdk/tree/main/packages/protocol) and published as a [JSON Schema](https://raw.githubusercontent.com/opengames-labs/sdk/main/packages/protocol/schemas/catalog.v1.schema.json), which `catalog.json` references for editor validation. The game's `coverImage` links to a PNG or JPEG preview shown on its catalog card ([`assets/cover.png`](assets/cover.png), 1280×800). Each version entry points to a `.tgz` release archive over HTTPS and gives its `sha256`, its `sizeBytes` and the `sdkApiMajor` it is built against. The instance checks all three against the downloaded archive and its manifest before installing it.

A published version is immutable. To ship a change, release a new version instead of replacing an archive.

### Adding a release

Use the Plugin CLI (`@opengames-labs/plugin-cli`, newer than 0.0.4). After you build the release archive, add it to the catalog. The CLI computes `sha256` and `sizeBytes` from the file:

```bash
pnpm exec opengames-plugin catalog add example-game-0.1.0.tgz --version 0.1.0 \
  --url https://github.com/opengames-labs/example-game/releases/download/v0.1.0/example-game-0.1.0.tgz
```

Upload that exact file to the release, then commit `catalog.json`. To validate the catalog after editing it by hand, run `pnpm exec opengames-plugin catalog check`.
