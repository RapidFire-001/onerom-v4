# Version Four firmware choices

The app uses OneROM 0.8.2. System-plugin choices select extra behavior without changing that base version. All supplied profiles retain emulation and DT support.

## Standard USB

| Menu choice | Purpose |
| --- | --- |
| NORMAL DT | Generic 38400-baud UART bridge. |
| DISABLED DT | OneROM UART bridge disabled. |
| ALDL 808 DT | 8192-baud ALDL UART configuration. |
| ALDL 808 TX Inv DT | ALDL with transmit-byte inversion. |
| ALDL 808 RX Inv DT | ALDL with receive-byte inversion. |
| ALDL 808 TXRX Inv DT | ALDL with both byte-inversion variants. |
| OSTRICH Z DT | Retained Honda/Ostrich Z mode. |

These choices remain for existing USB/UART installations. Inversion transforms bytes in software, not electrical voltage levels; choose only the variant that matches the working interface. A protected ALDL electrical interface is still required.

## Wi-Fi — AirFrog / AirLink

| Menu choice | Boards | Behavior |
| --- | --- | --- |
| Display Trace (DT) — UART disabled | Fire 28A/B/C, 32A/B | AirFrog + DT, OneROM UART off |
| Ostrich Z DT (Honda) — UART disabled | Fire 28C, 32B | AirFrog + Honda/Ostrich Z + DT, OneROM UART off |

UART disabled refers to OneROM. The combined AirLink board's local UART handles ALDL independently, preserving OneROM's AirFrog debug/control connections. Do not select a UART-enabled USB profile for a wireless installation with conflicting pin use.

The app supports a no-system-firmware selection as an explicit advanced choice; that removes the supplied plugin services. No separate selectable user-plugin package is included. The Device information heading can display either system or user plugin records supported by the underlying format.

![Firmware menu](../images/firmware-menu.png)
