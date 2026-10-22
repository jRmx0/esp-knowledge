# 2026-10-22: linking the T-SIM7600 modem board to the JC-ESP32P4-M3-DEV

Status: design only, not built. Full write-up (Claude Doc): <https://claude.ai/artifact/RpZy45cQh4wLToUZwrKbXy>.

## Decision

UART with RTS/CTS, message frames (COBS + CRC-16, nanopb). The modem board keeps LTE, MQTT/TLS and HTTPS;
the P4 owns motors and safety.

| T-SIM7600 | Signal | P4 board (JP1) |
|---|---|---|
| GPIO23 | UART2 TX → RX | GPIO33 |
| GPIO19 | UART2 RX ← TX | GPIO32 |
| GPIO18 | RTS → CTS | GPIO47 |
| GPIO22 | CTS ← RTS | GPIO46 |
| GPIO21 | reset (optional, open-drain) | CHIP_PU (solder to RST button pad) |
| GND | | GND |

## Why the other options lost

- **SDIO / ESP-Hosted:** the classic ESP32's SDIO slave pins are fixed (2, 4, 12, 13, 14, 15), and on the
  T-SIM7600 GPIO4 is PWRKEY and 12 the LED. The P4's SDIO is already used by the C6.
- **RMII Ethernet:** the ESP32's RMII needs GPIO25–27, which drive the modem.
- **SPI / CAN:** both possible, but more work for no gain. The real bottleneck is the modem's own UART
  (115200 baud, no flow control, about 11 KB/s).
- **ROM flashing of the P4 from the modem board:** the board's CH340C owns UART0, BOOT and CHIP_PU.
  P4 updates go over the link into its OTA slot with rollback instead.

## Useful components

- `espressif/eppp_link`: PPP/TUN between two ESPs over UART/SPI/SDIO/Ethernet (measured 2 Mbit/s TCP over
  UART at 3 Mbaud). The option if the P4 ever needs its own sockets.
- `espressif/esp-serial-flasher`: flashes an ESP32-P4 over UART from another MCU (needs UART0 + BOOT + EN).
