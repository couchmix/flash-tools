# Couchmix flash tools

Prebuilt native USB recovery tools, Windows WinUSB driver packages, and board firmware payloads downloaded on demand by `couchmix flash` in [couchmix/couchmix-launcher](https://github.com/couchmix/couchmix-launcher).

Each release (`flash-tools-vN`) is built and smoke-tested across macOS, Linux, and Windows by [`.github/workflows/flash-tools.yml`](https://github.com/couchmix/couchmix-launcher/blob/main/.github/workflows/flash-tools.yml) and pinned by SHA-256 inside the `couchmix` CLI ([`devkit/kit/flash_tools_pins.py`](https://github.com/couchmix/couchmix-launcher/blob/main/devkit/kit/flash_tools_pins.py)).

Each release includes `LICENSES.txt`, `firmware-sources.txt`, `SHA256SUMS`, and `flash-tools-source.tar.gz` alongside the platform binaries.
