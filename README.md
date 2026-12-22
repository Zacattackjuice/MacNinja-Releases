# MacNinja Releases

Public release channel for **MacNinja**, a free, open-source (MIT) Mac care app
reskin/fork of [PureMac](https://github.com/momenbasel/PureMac). The source
code lives at [Zacattackjuice/MacNinja](https://github.com/Zacattackjuice/MacNinja);
this repository contains only:

- `appcast.json` — the update feed the app reads.
- Release assets (ZIP builds of `MacNinja.app`).
- Licence, third-party notices and disclaimer documents.

## Download & install

Download the latest ZIP from [Releases](../../releases/latest), unzip it and move
`MacNinja.app` to Applications. Builds are currently **unsigned / ad-hoc** (no
paid Apple Developer ID), so macOS Gatekeeper may block the first launch:

- Right-click `MacNinja.app` in Applications → **Open** → confirm, or
- Run: `xattr -dr com.apple.quarantine /Applications/MacNinja.app`

Verify the SHA-256 checksum published in `appcast.json` and the release notes
before installing. Updates installed from inside the app are quarantine-free.

## Disclaimer — use at your own risk

MacNinja is provided **“as is”**, without warranty of any kind, express or
implied, including merchantability, fitness for a particular purpose and
non-infringement. **You use MacNinja entirely at your own risk.**

To the maximum extent permitted by applicable law, the MacNinja authors,
copyright holders and contributors are **not liable** for any claim, damages or
other liability — whether in contract, tort or otherwise — arising from, out of
or in connection with MacNinja or its use, including loss or damage to data,
files, applications, settings, configuration profiles, model files, network
access or system availability, even if advised of the possibility of such
damages.

Some features delete files or make system-level changes after your explicit
confirmation and/or administrator authorisation:

- **Cleanup / Uninstaller / leftovers** can move or permanently delete files.
  Review selections and keep backups.
- **Web Connections host-wide protection** edits `/etc/hosts` and loads a macOS
  packet-filter (`pf`) anchor. Review your rules before enabling it.
- **Apple Intelligence removal** asks macOS to install a configuration profile
  and requests deletion of downloaded Apple Intelligence models through Apple’s
  asset service. Supported features stop working while off; removing the
  profile in System Settings turns them back on.

Full disclaimer: [`DISCLAIMER.md`](DISCLAIMER.md).

## Licence & third-party notices

MacNinja is MIT-licensed — see [`LICENSE`](LICENSE). It is a fork/reskin of
[PureMac](https://github.com/momenbasel/PureMac) by Momen Basel and contributors
(MIT), and bundles or adapts:

- [PureMac](https://github.com/momenbasel/PureMac) — MIT, © 2026 PureMac Contributors
- [PureFence](https://github.com/momenbasel/purefence) — MIT, © 2026 Moamen Basel
- [RemoveMacAI](https://github.com/omlahore/RemoveMacAI) — MIT, © 2026 omlahore
- [pared](https://github.com/4evy/pared) — MIT, © 2026 4evy
- [Phosphor Icons](https://github.com/phosphor-icons/swift) — MIT, © 2023 Phosphor Icons

The complete MIT notices are in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt)
and are also bundled inside `MacNinja.app` (Settings → About → Third-Party
Notices & Disclaimer).

**No affiliation.** MacNinja is not affiliated with, endorsed by or sponsored
by Apple Inc., PureMac, PureFence, RemoveMacAI, pared or Phosphor Icons. Apple,
macOS, Apple Intelligence, Siri, Xcode, Safari and other Apple marks are
trademarks of Apple Inc.

## Publishing an update

From the source checkout:

```sh
./scripts/release.sh 3.5.0
```

The script builds a universal Release app, signs it (when a Developer ID is
configured), uploads the ZIP to a GitHub release here, updates `appcast.json`
with the version, download URL and SHA-256 checksum, and syncs the licence,
disclaimer and third-party notices.
