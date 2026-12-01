# stubs CLI releases

Release binaries of `stubs`, the command-line tool for the [Stubs](https://stubs.dev) Protobuf registry. This
repository holds only the releases, the licence and the third-party notices.

## Install
- **Linux and macOS:** `curl -fsSL https://stubs.dev/install.sh | sh`
- **Homebrew** (macOS and Linux): `brew install stubsdev/tap/stubs`
- **Windows:** download `stubs_<version>_windows_amd64.zip` (or `arm64`) from
  [Releases](https://github.com/stubsdev/cli-releases/releases), and put `stubs.exe` on your `PATH`.
- **From an archive:** download `stubs_<version>_<os>_<arch>.tar.gz` and `SHA256SUMS` from
  [Releases](https://github.com/stubsdev/cli-releases/releases), check it (below), and put `stubs` on your `PATH`.
- **Container:** `docker run --rm ghcr.io/stubsdev/stubs-cli:<version> --version`
- **GitHub Actions:** [`stubsdev/setup-stubs`](https://github.com/stubsdev/setup-stubs)

Then run `stubs login`. Documentation: https://stubs.dev/docs

## Verify a download
Each release has a `SHA256SUMS` file, and a Sigstore bundle (`.sigstore.json`) for it and for every archive, signed
keylessly by the release workflow.

    sha256sum --check --ignore-missing SHA256SUMS
    cosign verify-blob --bundle SHA256SUMS.sigstore.json \
      --certificate-identity https://github.com/stubsdev/stubs/.github/workflows/cli-release.yml@refs/heads/main \
      --certificate-oidc-issuer https://token.actions.githubusercontent.com SHA256SUMS

## Licence
`stubs` is free to use, including commercially, under the terms in [LICENSE](LICENSE). The third-party software built
into it, and its licences, are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
