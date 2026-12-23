# Connections and service boundaries

## USB

PC -> OneROM USB-C is the ordinary programming/inspection path. Existing USB emulation and extra UART behavior depend on the selected Standard USB profile. The USB protocol and supplied standard plugin code are retained.

## Wi-Fi programming

PC -> reachable Wi-Fi network -> AirLink running compatible AirFrog firmware -> OneROM control/debug link. Select Wi-Fi — AirFrog / AirLink. Use Find Wi-Fi devices or a configured hostname/IPv4 address and the device password. Discovery may not cross routed networks. The app does not configure the network or install AirFrog firmware.

OneROM complete-image programming uses Piers's existing CLI path and readback verification. Target ownership/capture sessions must be released before programming. OneROM's physical USB/boot access remains useful for initial setup and recovery.

## Direct ALDL on the combined board

ECU single-wire ALDL + ground -> protected ALDL interface -> AirLink local UART TX/RX -> compatible network client. ALDL does not pass through OneROM in this design. One physical UART supports both directions; TX and RX are not two COM ports.

The development combined firmware implements raw binary ALDL on TCP 35000 at 8192 baud, 8N1, with one owning client, echo forwarding and disconnect cleanup. This is a development interface, not a claim that current Commander or TunerPro accepts it directly. The Windows programmer does not install a PC virtual COM bridge, update Commander or flash the custom AirLink firmware. Custom commissioning/OTA policy remains separate.

## Display Trace

OneROM DT reports ROM access information for a compatible tuning client. Map highlighting also depends on the tuning software and definitions. The new wireless DT firmware transport has coupled simulation evidence. A transparent PC/TunerPro Wi-Fi serial adapter is separate work; live wireless TunerPro operation has not been physically verified by this release. The programmer deliberately has no standalone trace viewer.

![Signal paths](../images/connection-overview.png)

This diagram is conceptual. Exact headers, ribbon orientation, logic levels, power and electrical wiring must match the actual board. It is not a finished cable schedule.
