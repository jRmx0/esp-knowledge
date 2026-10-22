# Index

| File | Read it when you need… |
|---|---|
| [boards/t-sim7600.md](boards/t-sim7600.md) | LilyGo T-SIM7600 (ESP32 + SIM7600G-H): pins, headers, DIP switch, power, flashing |
| [boards/jc-esp32p4-m3-dev.md](boards/jc-esp32p4-m3-dev.md) | Guition JC-ESP32P4-M3-DEV (ESP32-P4 + C6): pins, headers, UART/RS-485, boot and reset wiring |
| [lessons/2026-10-22-modem-to-p4-link.md](lessons/2026-10-22-modem-to-p4-link.md) | linking the T-SIM7600 to the P4 board: link choice, pin map, what rules out SDIO/Ethernet |
| [vendor/README.md](vendor/README.md) | which vendor packages are on disk and where they came from |

## Planned sections

`chips/` (ESP32, ESP32-P4, SIM7600 quirks), `idf/` (v6 setup, components, pitfalls). Until they exist, the
verified notes are in `rmx-mower-modem-probe/knowledge/` (02 modem, 03 ESP-IDF, 04 esp_modem/PPP).

## Projects that use this hub

| Project | Repo / path |
|---|---|
| Mower modem probe (LTE, MQTT/TLS, HTTPS, OTA) | `rmx-mower-modem-probe` (`C:\Projects\blade-of-grass\rmx-mower\rmx-mower-modem-probe`) |
| Mower comms firmware | `rmx-mower-modem` |
