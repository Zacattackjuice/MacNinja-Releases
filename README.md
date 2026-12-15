# MacNinja Releases

Public release channel for [MacNinja](https://github.com/Zacattackjuice/MacNinja).

The source repository is private. This repository only contains:

- `appcast.json` — the update feed the app reads.
- Release assets (ZIP builds of `MacNinja.app`).

## Publishing an update

From the source checkout:

```sh
./scripts/release.sh 3.5.0
```

The script builds a universal Release app, signs it (when a Developer ID is
configured), uploads the ZIP to a GitHub release here, and updates
`appcast.json` with the version, download URL and SHA-256 checksum.
