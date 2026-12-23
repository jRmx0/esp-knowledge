# Guition JC-ESP32P4-M3-DEV (ESP32-P4 + ESP32-C6)

Vendor package: [../vendor/JC-ESP32P4-M3-DEV/](../vendor/JC-ESP32P4-M3-DEV/) (schematic PNGs in `5-Schematic/`,
spec in `2-Specification/`, P4 and C6 datasheets in `4-Driver_IC_Data_Sheet/`, IDF demos for board
revisions V1.3 and V3x in `1-Demo/IDF-DEMO/`). Facts below are **from the vendor schematic** (2026-10-22)
unless marked otherwise.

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

The board prints only `1` and `2` above the first row, no GPIO names. Odd pins are the column at the board edge.
With JP1 on the left and the USB ports on the right, row 1 is at the top, next to the red antenna.

| Odd pin (board edge) | Signal | Even pin | Signal |
|---|---|---|---|
| 1 | 3V3 | 2 | 5V |
| 3 | 3V3 | 4 | 5V |
| 5 | GND | 6 | GND |
| 7 | GPIO1 | 8 | not connected |
| 9 | GPIO2 | 10 | GPIO47 |
| 11 | GPIO3 | 12 | GPIO46 |
| 13 | GPIO4 | 14 | GPIO45 |
| 15 | GPIO5 | 16 | GND |
| 17 | GPIO20 | 18 | 3V3 |
| 19 | GPIO32 | 20 | C6_U0RXD |
| 21 | GPIO33 | 22 | C6_U0TXD |
| 23 | ES_I2C_SDA | 24 | C6_IO9 |
| 25 | ES_I2C_SCL | 26 | C6_CHIP_PU |

*From schematic `2_EXPAND_IO&BAT.png` and the vendor photo. Pins 19 and 21 verified on hardware 2026-12-15:* they work
as a UART (TX GPIO32, RX GPIO33) at 921600 baud in both directions at the same time.

The eleven header GPIOs have no other function on the board. GPIO45 also goes to the TF power switch, but
through R10, which is marked NC (not fitted).

## 5 V power path

*From schematics `1_PWR&SPEAKER.png`, `2_EXPAND_IO&BAT.png` and `5_USB&485.png`. Not measured on hardware.*

```
USB1/2/3 VBUS, CN2 VIN (through Q2) -> USB5V_IN -> IP5306 VIN
IP5306 VOUT -> VOUT-BAT -> R22 (marked 1A) -> VCC5V -> JP1 pins 2 and 4
                                                    -> TLV62569 -> VCC3V3
```

- **Do not connect an external 5 V source to JP1 pin 2 or 4 while USB, CN2 VIN or a battery supplies the board.** No diode or
  switch is between these pins and the IP5306 output, only R22. Two sources then drive the same net.
- `VOUT-BAT` also supplies the speaker amplifier and the LCD backlight converter.
- The RS-485 chip, J4 pin 1 and J5 pin 1 are on `USB5V_IN`, before the IP5306. Whether they get power when only JP1 is supplied
  is not verified.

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

## Firmware of the C6

Verified on hardware (2026-12-16), one board:

- The C6 came with the `esp_hosted` firmware 2.3.2. A P4 with `esp_hosted` 2.13.1 still opened an access point
  with it, but logged `Version mismatch` and a warning about RPC timeouts.
- The P4 can update the C6 over SDIO, without a wire to JP1: the example `host_performs_slave_ota` of `esp_hosted`
  2.13.1 wrote version 2.13.1. The SDIO pins and the reset pin in the table above are the defaults of `esp_hosted`.

*Unverified* on hardware, read from the source of `esp_hosted` 2.13.1 (2026-12-23): `esp_wifi_ap_get_sta_list()` on the
P4 reads address 0 when the C6 does not answer in 5 s, and the P4 restarts. The function `rpc_wifi_ap_get_sta_list`
uses the answer before it looks for a missing one.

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

