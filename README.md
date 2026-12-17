<div align="center">

<img src="snap/gui/ziggity.png" alt="Ziggity logo" width="128" />

# Ziggity

**A keyboard-driven terminal interface for Git**

[![ziggity](https://snapcraft.io/ziggity/badge.svg)](https://snapcraft.io/ziggity)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Ziggity](https://github.com/simoarpe/ziggity), a keyboard-driven Git interface for reviewing diffs and managing changes in the terminal.

</div>

---

## Getting Started

<a href="https://snapcraft.io/ziggity"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install ziggity
```

Run `ziggity` from a Git checkout in your home directory. Repository-local Git configuration is available, including the author set in that repository.

To open a checkout on mounted removable media:

```bash
sudo snap connect ziggity:removable-media
```

## Configure

There are no `snap set` options.

## Limitations

HTTPS remotes use the included Git client. Host Git configuration, SSH keys, external credential helpers, editors and AI commands are outside the snap’s scope.

## Build

```bash
git clone https://github.com/sidalit/ziggity-snap.git
cd ziggity-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/ziggity-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/simoarpe/ziggity/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/ziggity-snap/blob/main/LICENSE).
