# Index

| File | Read it when you need… |
|---|---|
| [boards/t-sim7600.md](boards/t-sim7600.md) | LilyGo T-SIM7600 (ESP32 + SIM7600G-H): pins, headers, DIP switch, power, flashing |
| [boards/jc-esp32p4-m3-dev.md](boards/jc-esp32p4-m3-dev.md) | Guition JC-ESP32P4-M3-DEV (ESP32-P4 + C6): pins, headers, UART/RS-485, boot and reset wiring |
| [chips/sim7600.md](chips/sim7600.md) | SIM7600G-H with an ESP32 host: CMUX behaviour, modem-internal MQTT/TLS, sleep (CSCLK/DTR), PSM/eDRX |
| [lessons/2026-10-22-modem-to-p4-link.md](lessons/2026-10-22-modem-to-p4-link.md) | linking the T-SIM7600 to the P4 board: why a thin modem bridge, the two-pin UART map, what rules out SDIO/Ethernet |
| [vendor/README.md](vendor/README.md) | which vendor packages are on disk and where they came from |

## Planned sections

`chips/` (ESP32, ESP32-P4; SIM7600 started), `idf/` (v6 setup, components, pitfalls). Until they exist, the
verified notes are on the Blade of Grass wiki:
[Mower-Gateway-SIM7600](https://github.com/rmx-lt/blade-of-grass/wiki/Mower-Gateway-SIM7600),
[Mower-Gateway-ESP-IDF-Environment](https://github.com/rmx-lt/blade-of-grass/wiki/Mower-Gateway-ESP-IDF-Environment),
[Mower-Gateway-PPP](https://github.com/rmx-lt/blade-of-grass/wiki/Mower-Gateway-PPP).

## Projects that use this hub

Project knowledge (server contracts, plans, decisions) lives with the project, and project work is tracked
in its issues. This hub keeps only reusable facts.

| Project | Code | Knowledge | Work |
|---|---|---|---|
| Blade of Grass: modem bridge (T-SIM7600) | `rmx-lt/rmx-mower-gateway` (`C:\Projects\blade-of-grass\rmx-mower\rmx-mower-gateway`) | [wiki Mower-Gateway-Knowledge](https://github.com/rmx-lt/blade-of-grass/wiki/Mower-Gateway-Knowledge) | [project board](https://github.com/orgs/rmx-lt/projects/1) |
| Blade of Grass: autopilot with all communications (ESP32-P4) | `rmx-lt/rmx-mower-autopilot` | [wiki Mower-Autopilot](https://github.com/rmx-lt/blade-of-grass/wiki/Mower-Autopilot), [Mower-Hardware](https://github.com/rmx-lt/blade-of-grass/wiki/Mower-Hardware) | [project board](https://github.com/orgs/rmx-lt/projects/1) |
