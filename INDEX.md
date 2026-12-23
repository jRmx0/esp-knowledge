# Index

| File | Read it when you need… |
|---|---|
| [boards/t-sim7600.md](boards/t-sim7600.md) | LilyGo T-SIM7600 (ESP32 + SIM7600G-H): pins, headers, DIP switch, power, flashing |
| [boards/jc-esp32p4-m3-dev.md](boards/jc-esp32p4-m3-dev.md) | Guition JC-ESP32P4-M3-DEV (ESP32-P4 + C6): pins, headers, 5 V power path, UART/RS-485, boot and reset wiring |
| [chips/esp32-p4.md](chips/esp32-p4.md) | ESP32-P4 chip: the UART order that loses the sync of the receive FIFO |
| [chips/sim7600.md](chips/sim7600.md) | SIM7600G-H with an ESP32 host: PWRKEY timing, CMUX behaviour, modem-internal MQTT/TLS, sleep (CSCLK/DTR), PSM/eDRX |
| [modules/pca9685.md](modules/pca9685.md) | PCA9685 PWM board: supply and input levels, OE, power-on state, ALLCALL address |
| [modules/tca9548a.md](modules/tca9548a.md) | TCA9548A I2C switch: addresses, which VCC to use between 3.3 V and 5 V, pull-ups, RESET |
| [modules/as5600.md](modules/as5600.md) | AS5600 angle sensor: address, 3.3 V and 5 V wiring, magnet status, angle registers, DIR |
| [modules/ibt-2.md](modules/ibt-2.md) | IBT-2 motor driver (BTS7960/BTN7960): input levels, enable pins, coast and brake, motor supply |
| [modules/bosch-0390241509.md](modules/bosch-0390241509.md) | Bosch 0 390 241 509 wiper motor (Audi 8E1 955 119): gear ratio, speed by duty and direction without load |
| [modules/wtrtk-980.md](modules/wtrtk-980.md) | WTRTK-980 GNSS board (UM980): pins, supply range, serial speed, a test of the wires, position commands, a test without satellites |
| [vendor/README.md](vendor/README.md) | which vendor packages are on disk and where they came from |

## Projects that use this hub

The CI reads this list. Add a project here when it links to the hub.

| Repo |
|---|
| `rmx-lt/rmx-mower-gateway` |
| `rmx-lt/rmx-mower-autopilot` |
| `rmx-lt/blade-of-grass` |
