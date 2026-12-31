# KireiBPM

KireiBPM is an open-source business process management platform forked from
Bonita Community 2024.2.

## Studio 2024.2a Alpha

The first alpha is intended for testing, not production use. A manual macOS
test covered importing and deploying a process, starting it, and completing
its tasks. Automated Studio integration tests are currently blocked by test
environment dependency resolution.

Download the x86_64 builds:

- [Windows](https://github.com/kireibpm/kireibpm-studio/releases/download/2024.2a/KireiStudioCommunity-2024.2-u0-win32.win32.x86_64.zip)
- [Linux](https://github.com/kireibpm/kireibpm-studio/releases/download/2024.2a/KireiStudioCommunity-2024.2-u0-linux.gtk.x86_64.tar.gz)
- [macOS](https://github.com/kireibpm/kireibpm-studio/releases/download/2024.2a/KireiStudioCommunity-2024.2-u0-macosx.cocoa.x86_64.tar.gz)

The Windows and Linux builds have not yet been runtime-tested. The macOS build
requires Rosetta on Apple Silicon and has an unresolved application-signing
problem. Archive filenames retain the internal version `2024.2-u0`.

See the [release notes](https://github.com/kireibpm/kireibpm-studio/releases/tag/2024.2a)
and [project documentation](https://github.com/kireibpm/kireibpm-general).

## Docker image

The [2024.2a Docker image](https://github.com/orgs/kireibpm/packages/container/package/kireibpm)
is available for Linux ARM64:

```sh
docker pull ghcr.io/kireibpm/kireibpm:2024.2a
```

The image includes default monitoring credentials and is for testing only.
Successful login has not yet been verified.

For a local PostgreSQL setup, see the
[Docker Compose example](https://github.com/kireibpm/kireibpm-distrib/tree/main/docker#local-alpha-example-with-postgresql).
It uses PostgreSQL 12, which is end-of-life, and is not intended for production.
