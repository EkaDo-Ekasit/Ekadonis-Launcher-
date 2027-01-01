# Circuit Integration

The launcher links to the circuit telemetry node maintained in [ForyouMyson](https://github.com/EkaDo-Ekasit/ForyouMyson). The repository relationship is registered in [Update-Hub](https://github.com/EkaDo-Ekasit/Update-Hub).

## Operator workflow
1. Flash `hardware/arduino/ekadonis_circuit.ino` from ForyouMyson to the supported Arduino board.
2. Connect the board by USB.
3. Start the ForyouMyson serial bridge with the actual serial device path and a private bridge token.
4. Select Arduino mode 3 for read-only ADC telemetry.
5. Consume only authenticated telemetry from the bridge. The bridge emits numeric ADC counts, not calibrated lux values.

## Boundary
This launcher repository does not directly access USB hardware in this integration. ForyouMyson owns the serial adapter; Update-Hub records repository links and evidence status. Hardware remains unverified until a physical test is performed.
