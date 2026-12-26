# tec-controller-firmware

Firmware for a Bluetooth-tunable temperature controller (2017). It holds a thermoelectric
cooler (TEC) on a digital micromirror device (DMD) at a set temperature in the lab, running on
an Adafruit Feather M0 Bluefruit LE.

The companion iPhone app is [tec-controller-ios](https://github.com/emv-dev/tec-controller-ios).

![Control loop: the thermistor's resistance feeds a PI controller on the Feather, which sets the TEC driver current through the DAC; the TEC changes the DMD's temperature, which the thermistor reads. The iPhone app sets the setpoint and gains over Bluetooth LE and shows the live reading](docs/control_loop.png)

## How it works

- **Sensing:** a thermistor is read on `A1` and converted to resistance.
- **Control:** a PI loop drives the TEC through the Feather's 10-bit DAC. The proportional gain
  `K` (amps per kΩ of error) and integration time `Ti` are in physical units, and the
  integrator uses the measured loop time, so tuning doesn't depend on the loop rate. An offset
  compensates for the driver's diode drop.
- **Remote tuning over BLE:** the gain, integration time, setpoint and an integrator reset are
  exposed as GATT characteristics, and the live thermistor reading and drive level are
  published, so the loop can be tuned and watched from a phone without reflashing.

## Files

| File | Role |
| --- | --- |
| `dmd_tec_contr.ino` | Setup and the control loop |
| `controller.cpp/.h` | Thermistor conversion, PI update and timing |
| `bluetooth_interface.cpp/.h` | Reading and writing BLE characteristics |
| `bluefruit_initializer.cpp/.h` | Creating the GATT service and characteristics |
| `BluefruitConfig.h` | Pin assignments for the Bluefruit module |

Build with the Adafruit SAMD board package and the `Adafruit BluefruitLE nRF51` library.
