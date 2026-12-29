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

An ARM64 Docker image has been built locally but is not yet published.
