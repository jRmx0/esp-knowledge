# IBT-2 motor driver (2 x BTS7960 or BTN7960)

An unbranded H-bridge board with two half-bridge chips and one logic buffer. Nothing here is verified on hardware yet.

| Source | Used for |
|---|---|
| [Infineon BTS7960 data sheet, Rev. 1.1, 2004-12-07](https://www.infineon.com/dgdl/Infineon-BTS7960-DS-v01_01-en.pdf) | half-bridge chip |
| [TI SN74HC244 data sheet, SCLS130I](https://www.ti.com/lit/ds/symlink/sn74hc244.pdf) | input buffer |
| [Board notes and traced schematic, Arduino forum, 2023](https://forum.arduino.cc/t/bts7960-btn7960n-ibt-2-motor-drive-module/1142926) | board wiring: one user's board, *unverified* on others |

The BTN7960 data sheet was not available. The [data sheet of its sister chip BTN7970](https://nonprod.docs.rs-online.com/69cd/0900766b810740fd.pdf)
(Rev. 1.1, 2007-11-21) gives the same input thresholds as the BTS7960. That they also hold for the BTN7960 is *unverified*.

## Inputs go through a 74HC244

RPWM, LPWM, R_EN and L_EN go to a 74HC244, and its outputs drive IN and INH of the two chips (forum source). The board pin
VCC supplies only this buffer. Read the marking on your board: the same source reports boards with an HCT14, and a
published schematic shows a 74AHC244.

| Buffer supply VCC | VIH min | 3.3 V signal is a valid high | Source |
|---|---|---|---|
| 3.3 V | about 2.4 V | yes | interpolated between 1.5 V at 2 V and 3.15 V at 4.5 V |
| 4.5 V | 3.15 V | only with a margin of 0.15 V: do not rely on it | section 5.3 |
| 5.0 V | 3.5 V | **no** | interpolated between 3.15 V at 4.5 V and 4.2 V at 6 V |

- A 3.3 V signal can seem to work on a 5 V board. The data sheet does not guarantee it.
- The input pull-downs take some of that margin. The forum source found 30 kΩ on its board and 1 kΩ in the schematic. With
  1 kΩ and a 220 Ω series resistor in the signal, 3.3 V drops to 2.7 V.
- The half-bridge chip itself needs only 2.15 V on INH and 2.0 V on IN (BTS7960 section 4.4.6). The buffer works from 2 V to 6 V.
  So **3.3 V on the board pin VCC makes a 3.3 V signal valid at both stages**. *From the datasheets; not tested on a board.*
- Other fixes: drive the inputs with 5 V signals, or use a 74HCT244 at 4.5 V to 5.5 V, which needs only 2 V as a high
  ([TI SN74HCT244](https://www.ti.com/lit/ds/symlink/sn74hct244.pdf), recommended operating conditions).
- Keep VCC at 5.3 V or less, the absolute maximum of IN and INH (BTS7960 section 3).

## Enable pins and stop modes

R_EN and L_EN go to the INH pins: high enables one half-bridge, low switches off both of its transistors (BTS7960 sections 4.4.1
and 4.4.5). The motor states below follow from that truth table:

| R_EN, L_EN | RPWM, LPWM | Motor |
|---|---|---|
| both low | any | both terminals open: the motor coasts |
| both high | both low | both terminals connected to ground: the motor **brakes** |
| both high | one PWM, one low | runs in one direction, and brakes in the PWM off time |
| both high | both high | both terminals connected to the motor supply: the motor brakes |

After an overtemperature or short-circuit shutdown, the chip stays off until its EN goes low for at least 3 µs (sections 4.3.3 and 4.3.6).

## Motor supply

| Item | Value | Source (BTS7960) |
|---|---|---|
| Range for the data sheet values | 8 V to 18 V | section 4 |
| Undervoltage shutdown, outputs off | 5.4 V or less, falling | section 4.3.6 |
| Overvoltage lockout | starts between 27.6 V and 30 V, rising. The high-side transistors go on | sections 4.3.1 and 4.3.6 |
| Absolute maximum | 45 V | section 3 |

The BTN7970 sheet gives 5.5 V to 28 V as an extended range with possible parameter deviations (section 4.2). The input capacitor
of the board can have a lower voltage limit: read its marking.
