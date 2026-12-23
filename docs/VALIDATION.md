# Version Four validation record

## User-reported hardware result for this release

Rapid Fire tested the delivered 4.0.2 Windows app over USB. He reports that Device information identified the installed system profile and original BIN filename, then TunerPro upload, download and verify passed. This is a report for his USB setup. It is not a claim that every Fire revision, ECU, or wireless path was tested.

## Retained software evidence

- Thirteen stored-name cases passed: all nine plugin choices, no-plugin build, special characters/Unicode, path basename and missing-name fallback. Base firmware, ROM/plugin payload bytes and non-name configuration matched the earlier CLI build path.
- Twenty-eight complete OneROM build cases covered the new wireless variants and seven retained USB profiles. Standard USB profile definitions and plugin bytes were unchanged.
- Twelve compiled plugin/capacity cases covered retained AirFrog normal/Ostrich Z emulation and USB protocol behavior.
- Nineteen coupled wireless DT simulation scenarios exercised commands, transfer, retries, ownership, expiry and cleanup. A separate internal reference client received 100 ordered addresses; that viewer is not shipped in the programmer.
- The combined C3 development image builds with direct ALDL and retained OneROM services. Seven compiled ALDL session cases use simulated UART/socket adapters.

Simulated I2C, USB, capture sources, clocks, UART/network adapters and successful compilation do not establish radio range, electrical timing or physical compatibility. The public app does not include a completed TunerPro Wi-Fi serial adapter or Commander Wi-Fi update. No new test-warning controls were added to the product interface.
