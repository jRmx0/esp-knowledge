# WTRTK-980 (GNSS board with a Unicore UM980)

Sources: the quick guide of the board, a photo of one board (2026-12-22), and a test of that board with an ESP32-P4
(2026-12-22).

## Pins

Two rows of six holes are at the end opposite the USB-C port. With the USB-C port at the top, from left to right:

| 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| EN | GND | TX2 | RX2 | VCC | PPS |

- The inner row is COM2: TX2 is the output of the module, RX2 is its input. *Verified on hardware (2026-12-22).*
- The outer row has the same labels for EN, GND, VCC and PPS. Its two middle pins are COM1 (*from the guide*).
  Which of them is TX1 is *unverified*.
- COM3 is the USB-C port (*from the guide*).
- The module runs with EN and PPS not connected. *Verified on hardware (2026-12-22).*

## Supply and levels

- VCC: 3.4 V to 5 V, 3.7 V recommended (*from the guide*). A 3.3 V rail is below the minimum.
- TX2 is about 3.3 V when idle. *Measured on hardware (2026-12-22).* It connects directly to a 3.3 V chip.

## Serial port COM2

*Verified on hardware (2026-12-22), one board with firmware R4.10 Build11833:*

- 115200 baud, 8N1.
- The board sent no messages by itself on COM2. The host must switch them on.
- `VERSIONA` with CR LF gives `$command,VERSIONA,response: OK*45` and then a line that starts with `#VERSIONA`. This is a
  simple test of both wires. The answer contains the serial number of the module, so do not publish it.

## Commands for the position

*Verified on hardware (2026-12-22), on COM2 of the same board and firmware, with the antenna under the sky.* Each command
ends with CR LF. The module answers `$command,<command>,response: OK*<checksum>` and then sends the data.

| Command | Result |
|---|---|
| `LOG GNGGA ONCE` or `GNGGA` | One GGA sentence |
| `GNGGA 1` or `GNGGA COM2 1` | One GGA sentence each second. `0.2` gives five each second |
| `GNRMC` | One RMC sentence, with speed and direction |
| `BESTNAVA` | One line with solution type, position, accuracy and speed. `BESTNAVA 0.2` gives five each second |
| `UNLOG` | Stops all messages of this port |
| `CONFIG`, `MODE` | The settings and the mode. The board was in the mode `ROVER SURVEY MOW` |

- `GNGGA ONCE` without `LOG` is refused with `can't found device`.
- With `LOG`, `PARSING FAILD` in the answer means that the module did not know the command.
- If the first command follows a start of the host, send an empty line (CR LF) before it. An ESP32-P4 sends a stray byte
  when it sets up its UART pins, and the module takes it as the start of the command. Without the empty line, the module
  refused the first command in 11 of 12 starts. With it, in 0 of 12.
- The result was a single position (quality 1) with 14 to 16 satellites. Quality with corrections is *unverified*.
