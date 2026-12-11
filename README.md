# NoETL APT Repository

This repository hosts the Debian/Ubuntu APT index for the maintained NoETL
Rust CLI.

Source repository:

```text
https://github.com/noetl/cli
```

## Install

```bash
echo 'deb [trusted=yes] https://noetl.github.io/apt jammy main' | sudo tee /etc/apt/sources.list.d/noetl.list
sudo apt-get update
sudo apt-get install noetl
noetl --version
```

Use `noble` instead of `jammy` on Ubuntu 24.04.

## Current Index

- Package: `noetl`
- CLI source: `noetl/cli`
- Indexed versions: all published noetl releases; `apt-get install noetl` installs the latest
  - Check the available version: `sudo apt-get update && apt-cache policy noetl` (the `Candidate:` line)
  - Or read a Packages index, e.g. <https://noetl.github.io/apt/dists/noble/main/binary-amd64/Packages>, where the highest `Version:` entry is the latest
- Indexed architectures: `amd64`, `arm64`
- Suites: `jammy`, `noble`
