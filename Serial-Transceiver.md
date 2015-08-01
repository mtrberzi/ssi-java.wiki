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

## `0x4`: Line Control Register

- Bit 31: Automatic Transmit Flow Control
- Bit 30: Automatic Receive Flow Control
- Bit 1: Ready To Send
- Bit 0: Clear To Send

## `0x8`: Line Status Register

This register is read-only.

- Bit 31: Carrier Detect Status
  - This bit will be read as 1 if a data cable is connected to this transceiver and to a remote transceiver,
    and the remote transceiver is powered on. Otherwise it will be read as 0.
- Bit 1: Remote Ready To Send
- Bit 0: Remote Clear To Send

## `0xC`: Buffer Control Register

- Bit 31: Flush Transmit Buffer
  - Writing a 1 to this bit immediately discards the contents of the transmit buffer.
- Bits 30 - 28: reserved
- Bits 27 - 16: Transmit Buffer Threshold
  - This value is interpreted as a 12-bit unsigned integer N.
  - If the Transmit Threshold Interrupt is enabled, an interrupt request will be raised
    when there are N or fewer characters in the transmit buffer.
- Bit 15: Flush Receive Buffer
  - Writing a 1 to this bit immediately discards the contents of the receive buffer.
- Bits 14 - 12: reserved
- Bits 11 - 0: Receive Buffer Threshold
  - This value is interpreted as a 12-bit unsigned integer N.
  - If the Receive Threshold Interrupt is enabled, an interrupt request will be raised
    when there are N+1 or more characters in the receive buffer.

## `0x10`: Transmit Buffer Status Register

This register is read-only.

- Bits 31 - 13: reserved
- Bits 12 - 0: Transmit Buffer Capacity
  - This field is interpreted as a 13-bit unsigned integer.
  - The value in this field counts the number of characters waiting to be sent
    from the transmit buffer.
  - The value in this field will always be between 0 and 4096, inclusive.

## `0x14`: Receive Buffer status Register

This register is read-only.

- Bits 31 - 13: reserved
- Bits 12 - 0: Receive Buffer Capacity
  - This field is interpreted as a 13-bit unsigned integer.
  - The value in this field counts the number of characters waiting to be read
    from the receive buffer.
  - The value in this field will always be between 0 and 4096, inclusive.

## `0x18`: Interrupt Enable Register

- Bit 2: Modem Status Interrupt
- Bit 1: Transmit Threshold Interrupt
- Bit 0: Receive Threshold Interrupt

## `0x1C`: Interrupt Status Register

This register is read-only.

- Bit 2: Modem Status Interrupt Asserted
- Bit 1: Transmit Threshold Interrupt Asserted
- Bit 0: Receive Threshold Interrupt Asserted

## `0x20`: Transceiver Period Register

- Bits 31 - 0: clock divider
  - This field is interpreted as a 32-bit unsigned integer N.
  - The transceiver will send the next available character in the
  transmit buffer every N+1 clock cycles, and will place a character
  into the receive buffer (if one is available) every N+1 clock cycles.
  - Writing any value to this register resets the current transceiver period.