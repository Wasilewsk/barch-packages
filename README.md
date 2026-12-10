# barch-packages

The PKGBUILDs of the barch packages.

| Package | Source | What it is |
| --- | --- | --- |
| `barch-installer` | [barch](https://github.com/Wasilewsk/barch) | The graphical installer and the install engine, as commands on a live system or an installed barch. |
| `barch-store` | [barch-store](https://github.com/Wasilewsk/barch-store) | The store command and the catalogue that comes with it. |

Both packages are `any`, because they are scripts and Python.

## How a package gets to users

1. Push here, or run the **Packages** workflow. It checks and builds both
   packages in an `archlinux` container.
2. The [barch-repo](https://github.com/Wasilewsk/barch-repo) workflow clones
   this repository, builds the packages and publishes them in a pacman
   database on GitHub Pages. It runs on its own push, every week, and by hand.
3. Users add the repository and run `sudo pacman -Sy barch-installer barch-store`.

## Build one by hand

On Arch Linux:

```sh
cd barch-installer
makepkg -s
```

A PKGBUILD takes its source from a tag of its repository, so the tag must
exist. `barch-installer` uses tag `v0.1.0` of `barch`, and `barch-store` uses
tag `v0.1.0` of `barch-store`. When you make a new release, change `pkgver` in
the PKGBUILD and make the matching tag.

## Install

```
[barch]
SigLevel = Optional TrustAll
Server = https://wasilewsk.github.io/barch-repo/x86_64
```

The packages are not signed. That is why `SigLevel` says `TrustAll`. A signed
repository needs a key of its own, which barch does not have yet.
