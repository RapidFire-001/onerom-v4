# Performance OneROM Version Four

Created by **Rapid Fire**. A separate Windows x64 application release using **OneROM firmware 0.8.2**, with normal USB operation and the AirFrog / AirLink Wi-Fi programming route.

**[Download Version Four 4.0.2](https://github.com/RapidFire-001/onerom-v4/releases/tag/v4.0.2)** | **[PDF user guide](docs/Performance-OneROM-v4-User-Guide.pdf)** | **[Version Three](https://github.com/RapidFire-001/onerom-v3)**

**Copyright © 2026 Rapid Fire** for the original application additions. [Free for personal, private, non-commercial use only](LICENSE.txt). Business use requires separate written permission from Rapid Fire. The MIT licences for OneROM and [AirFrog](third-party/AIRFROG-LICENSE.txt) cover those components. They do not extend to the entire application. See [third-party notices](NOTICES.md) and [FFmpeg sources and replacement instructions](THIRD-PARTY-SOURCE.md).

[**Windows ZIP with licence**](https://github.com/RapidFire-001/onerom-v4/releases/download/v4.0.2/Performance-OneROM-v4-Rapid-Fire-4.0.2-with-licence.zip) · Extract the ZIP and keep the included `LICENSE.txt` with the app. The separate executable is unchanged.

Open **Performance-OneROM-v4-Rapid-Fire-4.0.2.exe** on 64-bit Windows. Firmware and system plugins are bundled; supply your own authorized BIN. The app works offline and extracts its bundled runtime locally while running. The PDF and PNG references are optional downloads.

![Version Four USB programmer](images/programmer-usb.png)

## What Version Four provides

- OneROM Fire 28A, 28B, 28C, 32A and 32B board profiles using the supplied 0.8.2 firmware.
- Complete-image build, encrypted `.orfw` save/reopen, USB programming and readback verification.
- Wi-Fi discovery/connection and OneROM programming through compatible AirFrog firmware and AirLink hardware.
- All seven Standard USB system profiles, plus two board-filtered wireless choices.
- Device information that retains the original selected BIN filename and the selected system-plugin profile, replacing generic `rom.bin` / `system.bin` labels in newly built images.

The application version is **4.0.2**; the base OneROM firmware version is **0.8.2**. They identify different components. Rebuild from the original BIN and program with this version once to store the new identity labels. Existing saved images retain their old metadata.

## Firmware selection

**Standard USB** choices stay available for users without AirLink and existing USB/UART interfaces. **Wi-Fi - AirFrog / AirLink** choices retain AirFrog and Display Trace while disabling OneROM's unused extra UART. This does not disable the separate UART used by the combined AirLink ALDL design.

![Firmware choices and purpose](images/firmware-reference.png)

The wireless **Display Trace (DT) - UART disabled** choice supports Fire 28A/B/C and 32A/B. **Ostrich Z DT (Honda) - UART disabled** supports Fire 28C and 32B. The app filters unsupported combinations. [Full firmware reference](docs/FIRMWARE.md).

## AirFrog firmware, AirLink board

**AirFrog firmware and tooling were created by Piers Finlayson.** His original copyright and MIT licence are retained in [AIRFROG-LICENSE.txt](third-party/AIRFROG-LICENSE.txt). The AirLink board and Rapid Fire app additions do not replace that credit or imply upstream endorsement.

The connection choice is **Wi-Fi — AirFrog / AirLink**. AirFrog is the firmware; AirLink is the board. Connect the PC to a network that reaches the device, discover it or enter its configured address and password, then connect. The app uses the existing OneROM CLI for inspection, programming and verification. It does not install AirFrog firmware onto AirLink.

![Version Four wireless connection](images/programmer-wifi.png)

![OneROM and ALDL signal paths](images/connection-overview.png)

In the combined-board design, protected ALDL connects directly to AirLink's local UART, while OneROM handles ROM emulation and tracing. This is a conceptual diagram, not a cable pinout. [Connection and service details](docs/CONNECTIONS.md).

## Display Trace and TunerPro

DT is firmware support for compatible tuning clients to display ROM/map activity. The programmer has no separate trace viewer, hexadecimal range fields or trace-capture buttons. ALDL live data is a separate stream and requires the appropriate interface and definitions.

Rapid Fire reports successful USB device-identity readback and TunerPro upload, download and verify on his setup. Software build and simulation evidence is summarized in [VALIDATION.md](docs/VALIDATION.md). A PC/TunerPro Wi-Fi serial adapter remains separate integration work and is not installed by this release. Do not equate Wi-Fi complete-image programming with verified live TunerPro Wi-Fi operation. Commander's custom Wi-Fi ALDL client and combined-board commissioning remain separate work.

## Help, downloads and credits

- [Eight-page PDF guide](docs/Performance-OneROM-v4-User-Guide.pdf)
- [Release notes](CHANGELOG.md)
- [Firmware menu screenshot](images/firmware-menu.png) (expanded for reference)
- [Credits and notices](NOTICES.md)
- [Matching third-party source and library replacement](THIRD-PARTY-SOURCE.md)

This public repository contains downloads and documentation, not private application source, unlock keys, development history or user ROMs. GitHub-generated Source code archives contain the public repository only. Version Four is the newer upgrade, moving to OneROM firmware 0.8.2 from Version Three's 0.8.0. Users can move to Version Four; the separate Version Three download remains available for those who prefer the earlier release.

OneROM originates with Piers Finlayson. Upstream and supplied plugin notices remain in the offline **About & licenses** reader. This is an independent modified utility, not official OneROM Studio; no upstream endorsement is implied.
