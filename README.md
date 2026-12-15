# Bitview for Umbrel

Portable Linux builds of [Bitview](https://bitview.space/) for Umbrel. Each archive contains the `bitviewd` server and the embedded web interface. [Bitcoin Research Kit](https://github.com/bitcoinresearchkit/mono) develops Bitview. This repository distributes community builds maintained by [dennysubke](https://github.com/dennysubke).

## Install on Umbrel

Install [Bitview from the community store](https://github.com/dennysubke/dennys-umbrel-app-store/tree/master/denny-bitview). The package selects the correct CPU architecture, checks the archive against a pinned SHA-256 digest and caches it locally. You need a fully synced, unpruned Bitcoin Node. See the [upstream requirements](https://github.com/bitcoinresearchkit/mono/blob/v0.14.0/crates/bitviewd/README.md#requirements) before installing.

## Downloads

[Bitview 0.14.0, build 1](https://github.com/dennysubke/bitview-umbrel/releases/tag/bitview-v0.14.0-1) comes from [`f488fc33780e`](https://github.com/bitcoinresearchkit/mono/commit/f488fc33780e04f6ccae5da0e8d0903722ba80a6). The original archives, checksums and MIT license were transferred byte for byte. Existing installations can reuse their cached copy.

| Platform | Archive |
| --- | --- |
| Linux AMD64 (x86-64) | [bitviewd-linux-amd64.gz](https://github.com/dennysubke/bitview-umbrel/releases/download/bitview-v0.14.0-1/bitviewd-linux-amd64.gz) |
| Linux ARM64 (AArch64) | [bitviewd-linux-arm64.gz](https://github.com/dennysubke/bitview-umbrel/releases/download/bitview-v0.14.0-1/bitviewd-linux-arm64.gz) |

To verify a manual download, choose the correct architecture and check the compressed file against the [pinned checksums](checksums/bitview-v0.14.0-1.txt).

```sh
arch=amd64  # use arm64 on AArch64
file="bitviewd-linux-$arch.gz"
curl -fLO "https://github.com/dennysubke/bitview-umbrel/releases/download/bitview-v0.14.0-1/$file"
curl -fLo SHA256SUMS "https://raw.githubusercontent.com/dennysubke/bitview-umbrel/bitview-v0.14.0-1/checksums/bitview-v0.14.0-1.txt"
grep -F "  $file" SHA256SUMS | sha256sum --check -
```

## Building and publishing

The [build workflow](.github/workflows/bitview-build.yml) checks out the pinned upstream revision on native AMD64 and ARM64 runners. It uses Rust with the upstream lockfile and portable CPU settings, then checks the reported version in the same runtime image used by Umbrel.

A manual run builds artifacts by default. To publish a new version, update the source revision, version and release tag together. Run the workflow on `main` with publishing enabled. Review the new release, record its checksums and update the package URLs and digests before shipping the Umbrel update. Keep older releases available to clients pinned to those versions.

Bitview is distributed under the [MIT license](LICENSE).
