# Description

The serial transceiver allows the microcontroller to communicate with
other systems, send commands to some peripherals, and display
debugging information to a text console.

The transceiver is capable of sending and receiving 8-bit characters
to a remote terminal. The transmit and receive paths are backed by buffers
that can store 4096 characters. If new characters are sent or received when the
respective buffer is full, they will be discarded but no existing buffered data will be changed.

# Registers

Register addresses are given as offsets from the serial transceiver base address.

## `0x0` (write): Transmit Data Register

## `0x0` (read): Receive Data Register

## : Line Control Register

- Bit 1: Ready To Send
- Bit 0: Clear To Send

## : Line Status Register

- Bit 1: Remote Ready To Send
- Bit 0: Remote Clear To Send

## : FIFO Control Register

- Bits 31 - 28: reserved
- Bits 27 - 16: Transmit FIFO Threshold
- Bits 15 - 12: reserved
- Bits 11 - 0: Receive FIFO Threshold

## : FIFO Status Register

This register is read-only.

- Bits 31 - 28: reserved
- Bits 27 - 16: Transmit FIFO Capacity
- Bits 15 - 12: reserved
- Bits 11 - 0: Receive FIFO Capacity

## : Interrupt Enable Register

- Bit 2: Modem Status Interrupt
- Bit 1: Transmit Threshold Interrupt
- Bit 0: Receive Threshold Interrupt

## : Interrupt Status Register

## : Transceiver Period Register

- Bits 31 - 16: reserved
- Bits 15 - 0: clock divider
  - This field is interpreted as a 16-bit unsigned integer N.
  - The transceiver will send the next available character in the
  transmit buffer every N clock cycles, and will place a character
  into the receive buffer (if one is available) every N clock cycles.