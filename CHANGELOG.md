# Version Four release notes

## 4.0.2

- Retains selected BIN filenames in on-device ROM metadata instead of rom.bin.
- Retains selected system-plugin profile names instead of system.bin. The existing OneROM version display is unchanged.
- Uses OneROM firmware 0.8.2, preserving the corrected emulation address handling.
- Provides USB and Wi-Fi — AirFrog / AirLink connection choices, with matching firmware naming.
- Keeps all seven Standard USB choices; wireless choices are Display Trace with OneROM UART disabled and the board-filtered Honda/Ostrich Z equivalent.
- Keeps DT in firmware for tuning clients; removes the rejected standalone trace viewer/address controls from the programmer.
- Includes dedicated Version Four PDF help, current screenshots, firmware reference and connection diagram.

Rapid Fire reports successful USB identity readback and TunerPro upload/download/verify. Wireless live TunerPro adapter, Commander integration and custom combined-board commissioning remain separate work.

Rebuild from the original BIN and program once to store new identity labels. Older .orfw files retain their embedded metadata and plugins. This repository is separate from Version Three.
