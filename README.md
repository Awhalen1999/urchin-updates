# urchin-updates

[update.urchin.awln.dev](https://update.urchin.awln.dev/appcast.xml), where
installed copies of [Urchin](https://github.com/Awhalen1999/urchin) check for a
new version.

`appcast.xml` names the latest version and where to download it, which is
attached to that release on GitHub.
[`scripts/release.sh`](https://github.com/Awhalen1999/urchin/blob/main/scripts/release.sh)
in Urchin's repo writes it as `dist/appcast.xml`; it goes here once the release
is published.

[download.urchin.awln.dev](https://download.urchin.awln.dev) goes to the latest
release's DMG (`_redirects`).

`changelog.json` is every release's notes, newest first, for the website;
`_headers` lets it read them.
