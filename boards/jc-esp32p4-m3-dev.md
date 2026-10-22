# Guition JC-ESP32P4-M3-DEV (ESP32-P4 + ESP32-C6)

Vendor package: [../vendor/JC-ESP32P4-M3-DEV/](../vendor/JC-ESP32P4-M3-DEV/) (schematic PNGs in `5-Schematic/`,
spec in `2-Specification/`, P4 and C6 datasheets in `4-Driver_IC_Data_Sheet/`, IDF demos for board
revisions V1.3 and V3x in `1-Demo/IDF-DEMO/`). Facts below are **from the vendor schematic** (2026-10-22)
unless marked otherwise. Nothing here is verified on hardware yet.

## What it is

| Item | Value |
|---|---|
| Module | JC-ESP32P4-M3 (27 × 27 mm): ESP32-P4 (dual-core RISC-V, 360–400 MHz), 32 MB PSRAM in package, 16 MB flash |
| Wireless | ESP32-C6 on the module (Wi-Fi 6, BLE 5, 802.15.4), wired to the P4 over SDIO: P4 GPIO14–19, C6 reset = P4 GPIO54 |
| Board | 92 × 62 mm, 5 V operating voltage, −20 to +70 °C |
| USB | USB1 = CH340C USB-UART on P4 UART0 (auto-reset); USB2 = full-speed OTG (USB1P1); USB3 = high-speed OTG |
| Other | 10/100 Ethernet (IP101 PHY), microSD, MIPI DSI + CSI, ES8311 codec + NS4150 speaker amp, ES7210 mic ADC, LiPo charger (IP5306) |
| Power in | USB-C 5 V, or `VIN` on the CN2 connector (through a P-FET into the same 5 V rail), or a 1S LiPo on CN4 |

ESPHome's page also lists the pin map: <https://devices.esphome.io/devices/guition-esp32-p4-m3-dev/>.

## 26-pin header JP1

Signals on JP1: 3V3, 5V, GND, **GPIO1, 2, 3, 4, 5, 20, 32, 33, 45, 46, 47**, ES_I2C SDA/SCL (GPIO7/8),
and the C6's `U0RXD`, `U0TXD`, `IO9` (boot) and `CHIP_PU` (so the C6 can be flashed from the header).
Pin positions: check the silkscreen; the schematic image is hard to align row by row.

The eleven header GPIOs have no other function on the board. GPIO45 also goes to the TF power switch, but
through R10, which is marked NC (not fitted).

## Pins already used on the board

| Function | P4 GPIO |
|---|---|
| UART0 (CH340C, CN2) | 37 TX, 38 RX |
| BOOT button / CH340 auto-reset | 35 (also RMII_TXD1) |
| RST button / CH340 auto-reset | CHIP_PU (not on JP1) |
| C6 over SDIO | 14–19, reset 54; C6_IO2 on 6 |
| Ethernet RMII + MDIO | 28–31, 34, 35, 49–52 (PHY reset 51, 50 MHz clock in on 50) |
| microSD (SDIO 3.0) | 39–44 |
| Codec I2S | 9, 10, 12, 13, 48; amp enable (PA_CTRL) 11 |
| I2C (codec, touch, CN3) | 7 SDA, 8 SCL |
| Touch INT / RST, LCD backlight PWM | 21, 22, 23 |
| UART1 (J5 connector + RS-485) | 26 TX, 27 RX |
| Battery ADC | 53 |
| Strapping | 34–38 (35 low at reset = download mode; 36 has a 10 kΩ pull-up) |

## Serial connectors: gotchas

- **J5 (4-pin, UART1 on GPIO26/27) is not a clean UART.** The onboard MAX485 receiver output also drives
  RX1 (GPIO27) through a 0 Ω link, and the MAX485 runs from 5 V. A 3.3 V UART plugged into J5 fights it.
  Use the RS-485 port (J4: A/B, with TVS and fuses) for RS-485, or remove the 0 Ω link (R70) to use J5 as a
  plain UART. RS-485 direction is automatic: a transistor + 74LVC1G132 circuit drives DE/RE from TX1.
- **CN2 (MX1.25 4-pin):** VIN, UART0 TX (`TX0_BOOT`), UART0 RX, GND. Its RX is diode-ORed (BAT54C, 1 kΩ
  pull-down) with the CH340's TX into UART0 RX. How two sources coexist there is not verified.
- **UART0, BOOT and CHIP_PU are owned by the CH340C**, which is always powered from 3.3 V. An external board
  can't drive them to flash the P4 without fighting it. Flash over USB1.
- **CN3 (4-pin):** I2C (GPIO7/8) + 3V3 + GND.

## Lessons

- [../lessons/2026-10-22-modem-to-p4-link.md](../lessons/2026-10-22-modem-to-p4-link.md): linking this board to the T-SIM7600.
