# ESP32-P4

Quirks of the chip that the ESP-IDF documentation does not name.

## UART: install the driver before you connect the pins

*Verified on hardware (2026-12-23), chip revision v1.3, ESP-IDF v6.1, UART1 at 921600 baud.*

If more than 128 bytes arrive between `uart_set_pin()` and `uart_driver_install()`, the receive FIFO overflows
before an interrupt reads it. Its write address then stays ahead of its read address, while its byte counter
shows 0. From then on, `uart_read_bytes()` gives old bytes first, and each new byte pushes one old byte out. No
error appears. On the mower, the state stayed until the next restart of the chip.

| Order | Opens with moved addresses, while data arrived |
|---|---|
| `uart_param_config`, `uart_set_pin`, `uart_driver_install` | 195 of 400 |
| `uart_driver_install`, `uart_param_config`, `uart_set_pin` | 0 of 400 |

- At 921600 baud, 128 bytes take 1.4 ms. At 115200 baud, they take 11 ms.
- How to see it: when no data arrives, `rx_sram_raddr` and `rx_sram_waddr` in `UARTn.mem_rx_status` must be
  equal.
- The other end does not know that this chip restarted, so it can send at any moment of the start.
