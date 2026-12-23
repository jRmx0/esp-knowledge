# WTRTK-980 (GNSS board with a Unicore UM980)

Sources: the quick guide of the board, the Unicore N4 command manual (R1.1), a photo of one board (2026-12-22), and
tests of that board with an ESP32-P4 (2026-12-22 and 2026-12-23).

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
| `BESTNAVA` | One line with solution type, position, accuracy and speed. `BESTNAVA 0.2` gives five each second, `BESTNAVA 0.1` ten |
| `UNLOG` | Stops all messages of this port |
| `CONFIG`, `MODE` | The settings and the mode. The board was in the mode `ROVER SURVEY MOW` |

- `GNGGA ONCE` without `LOG` is refused with `can't found device`.
- With `LOG`, `PARSING FAILD` in the answer means that the module did not know the command.
- If the first command follows a start of the host, send an empty line (CR LF) before it. An ESP32-P4 sends a stray byte
  when it sets up its UART pins, and the module takes it as the start of the command. Without the empty line, the module
  refused the first command in 11 of 12 starts. With it, in 0 of 12.
- The result was a single position (quality 1) with 14 to 16 satellites. Quality with corrections is *unverified*.

## BESTNAVA in detail

*Verified on hardware (2026-12-23), same board and firmware:*

- `BESTNAVA 0.1` gives ten messages each second, about 270 bytes each, so 115200 baud is enough.
- A message has 30 fields after the `;`. An example in the command manual has 29, without the deviation of the
  horizontal speed, which is the last one.
- The checksum is a CRC-32 over the text between `#` and `*`, with the start value 0 and no inversion at the end.
- Without a position, the message says `INSUFFICIENT_OBS,NONE`, but the deviations of the last position stay in it. Look
  at the status and not at the numbers.
- The speed is noisy with weak reception (9 to 14 satellites, accuracy 9 to 20 m). A still antenna showed up to 0.76 m/s.
  In 253 messages, the speed was never more than 2.4 times its deviation in the same message. So a direction is
  useful only when the speed is several times its deviation.

## Restart and checksums

*Verified on hardware (2026-12-23), same board and firmware, except where noted.*

- After each start, the module sends `$devicename,COM2*64` on COM2. Then it sends nothing until a new command comes. So a
  host that sees this line must send its commands again. The module takes them at once.
- The checksum is the XOR of the characters, in hexadecimal. In the sentences of the module itself (`$devicename`,
  `$command`), the `$` counts too. In the NMEA sentence GNGGA it does not, as in the standard.

## Corrections

*From the command manual (R1.4), not tested:* the default mode is a rover, and the module finds the RTCM format by itself.
So a host writes the RTCM messages to the port without a command before them.

## Test without satellites or with a restart

These commands need no person and no change of a wire. *Verified on hardware (2026-12-23), same board and firmware,
except where noted.*

| Command | Result |
|---|---|
| `MASK` | Lists the masks in lines that start with `$CONFIG,MASK`. This board had an elevation mask of 5.0 degrees and a list of masked BDS satellites |
| `MASK 90` | Ignores every satellite below 90 degrees. The position was gone after 2 s |
| `MASK 5.0` | Sets the elevation mask back. The position was back after 1 s |
| `RESET` | Restarts the module. It answers commands again after about 6 s, with 115200 baud and its saved settings. It sends no messages until a command switches them on again. Commands during the restart get no answer |

- Read the elevation mask before you change it, and set the old value again after the test.
- A mask that was not saved ends with `RESET`. Only `SAVECONFIG` saves the settings (*from the command manual*).
- `RESET` with a parameter, such as `RESET ALL`, also clears stored satellite data. `FRESET` clears all saved settings
  (*from the command manual*).
- After `RESET`, the first position came after 17 s once. With weak reception it can take more than 2 minutes.
