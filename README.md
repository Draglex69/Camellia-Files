# Camellia Files

A fast file manager for Windows: tabs, two panes, previews of almost any file, ZIP/7z/RAR/tar/ISO opened like folders,
copying you can pause and that carries on after a crash, and quick search.

Written, designed and vibecoded by Alexander Tea.

Camellia Files is built on [RustyFiles](https://github.com/gelenmedya/rustyfiles) by Özer Güzel (MIT licence, see
[LICENSE](LICENSE)); its original README is in [README.rustyfiles.md](README.rustyfiles.md). The look (the camellia
folder, forest green and gold) and the name are Camellia Files' own.

## Download

[Camellia-Files-Setup.exe](https://github.com/Draglex69/camellia-files/releases/latest/download/Camellia-Files-Setup.exe)
installs it for your user (no administrator needed). It updates itself from this repository's releases.

## Building

`.github/workflows/build.yml` builds it on every push to `main`, takes screenshots of it running (branch `shots`), and
for a tag `v*` publishes a release.
