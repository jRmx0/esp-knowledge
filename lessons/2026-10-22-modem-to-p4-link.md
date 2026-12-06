# 2026-10-22: linking the T-SIM7600 modem board to the JC-ESP32P4-M3-DEV

Status: design only, not built. Revised on 2026-12-06: the modem board became a thin modem bridge.

## What happened

The first design (2026-10-22) kept LTE, MQTT/TLS and HTTPS on the T-SIM7600's ESP32 and relayed MQTT messages to
the P4 in COBS frames over a UART with RTS/CTS and a reset line. On 2026-12-06 the project dropped that relay. Two
firmwares that both talk MQTT, a relay protocol with its own acks and queues, and identity on the modem board cost
more than they gave.

## Decision (2026-12-06)

The T-SIM7600's ESP32 is a **modem bridge**: it copies the modem's bytes unchanged between the SIM7600 and the P4,
and sets the modem pins (PWRKEY, FLIGHT, DTR, STATUS) on command. The P4 runs esp_modem with CMUX and PPP over the
bridge, plus MQTT/TLS and everything else. Two channels share one UART: the modem bytes and control messages, in
COBS frames with a channel byte and a CRC-16.

| T-SIM7600 | Signal | P4 board (JP1) |
|---|---|---|
| GPIO23 | UART2 TX → RX | GPIO33 |
| GPIO19 | UART2 RX ← TX | GPIO32 |
| GND | | GND |

921600 baud, 8N1, no RTS/CTS and no reset line. The bridge pauses the P4 with a control message when its buffer to
the modem fills, because the link is about 8 times faster than the modem UART (115200 baud). The modem side has no
flow control on this board, so the bridge buffers what the modem sends.

## Why the bridge

- The design is close to one ESP with the modem on its own UART. A later single-board mower changes only the
  transport of the modem bytes and the pin driver on the P4.
- One firmware owns the network, the identity and the updates. The modem board holds no secrets.
- The modem board's firmware is small: no lwIP, TLS, MQTT or OTA.

## Why the other links lost

- **SDIO / ESP-Hosted:** the classic ESP32's SDIO slave pins are fixed (2, 4, 12, 13, 14, 15), and on the
  T-SIM7600 GPIO4 is PWRKEY and 12 the LED. The P4's SDIO is already used by the C6.
- **RMII Ethernet:** the ESP32's RMII needs GPIO25–27, which drive the modem.
- **SPI / CAN:** both possible, but more work for no gain. The real bottleneck is the modem's own UART
  (115200 baud, no flow control, about 11 KB/s).
- **ROM flashing of the P4 from the modem board:** the board's CH340C owns UART0, BOOT and CHIP_PU. The P4
  updates itself over LTE.

## Next time

- Put the network stack on the board that owns the product logic, and keep a modem board as a byte pipe.
- `espressif/esp-serial-flasher` flashes an ESP32-P4 over UART from another MCU (needs UART0 + BOOT + EN), if
  that is ever needed.

Project details (frames, control messages): the Blade of Grass wiki, Mower-Protocol §14.
