# nrf7002dk-ds18b20

A Zephyr RTOS application that interfaces a DS18B20 1-Wire temperature sensor with the [nRF7002 DK](https://www.nordicsemi.com/Products/Development-hardware/nRF7002-DK) (nRF5340 SoC).

The DS18B20's 1-Wire protocol (reset/presence, bit read/write, byte read/write) is bit-banged over a single GPIO pin, and the application logs the temperature reading every 2 seconds.

## Hardware

- [nRF7002 DK](https://www.nordicsemi.com/Products/Development-hardware/nRF7002-DK)
- DS18B20 temperature sensor

### Wiring

The sensor's data (DQ) line is connected to `P1.11` on the nRF5340, as defined in the devicetree overlay. A pull-up resistor (typically 4.7 kΩ) between DQ and VCC is required for the 1-Wire bus, in addition to the internal pull-up enabled in software.

| DS18B20 pin | nRF7002 DK |
|---|---|
| VCC | 3V3 |
| GND | GND |
| DQ  | P1.11 (+ pull-up resistor to VCC) |

## Project layout

```
.
├── boards/
│   ├── nrf7002dk_nrf5340_cpuapp.overlay      # Secure build overlay (GPIO alias/pin)
│   └── nrf7002dk_nrf5340_cpuapp_ns.overlay   # Non-secure build overlay (GPIO alias/pin)
├── src/
│   ├── main.c        # Application entry point
│   ├── ds18b20.c      # DS18B20 1-Wire driver (bit-banged over GPIO)
│   └── ds18b20.h
├── CMakeLists.txt
└── prj.conf
```

## Building and flashing

This project is built with the [nRF Connect SDK](https://www.nordicsemi.com/Products/Development-software/nRF-Connect-SDK) / Zephyr toolchain.

```bash
west build -b nrf7002dk_nrf5340_cpuapp .
west flash
```

To build for the non-secure target instead, use:

```bash
west build -b nrf7002dk_nrf5340_cpuapp_ns .
```

## Usage

Once flashed, connect to the board's serial console (e.g. via `west espressif monitor`, a terminal at 115200 baud, or RTT) to see temperature readings logged every 2 seconds:

```
[00:00:01.234,000] <inf> main: nRF7002DK + DS18B20 example
[00:00:02.234,000] <inf> main: Temperature: 23.44 °C
[00:00:04.234,000] <inf> main: Temperature: 23.50 °C
```

A logged temperature of `-1000.00 °C` indicates the DS18B20 was not detected (1-Wire reset/presence check failed) — check the wiring and pull-up resistor.

## License

This project is licensed under the GNU General Public License v3.0 — see [LICENSE](LICENSE) for details.
