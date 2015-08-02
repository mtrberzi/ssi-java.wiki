# Description

The motor controller allows servomotors attached to a robot to be controlled.
The power and direction of each motor can be commanded individually in real time.

# Registers

## `0x4A00 0000`: Platform Identification Register

This register is read-only.

- Bits 31 - 5: reserved
- Bits 4 - 0: Number of Motors
  - This field is interpreted as a 5-bit unsigned integer.
  - The value of this field indicates the number of motors connected to the controller.

## `0x4A00 0004`: Controller Status Register

This register is read-only.

## `0x4A00 0008`: Master Control Register

- Bit 31: Master Emergency Stop
  - This bit is 0 after reset.
  - Writing a 1 to this bit immediately sets the power level of all motors to zero.
  - Writing a 0 to this bit resumes normal operation.
- Bits 30 - 0: reserved

## `0x4A00 000C`: Master Throttle Register

- Bit 32 - 15: reserved
- Bits 14 - 0: Throttle Absolute Value
  - This field is interpreted as a 15-bit unsigned integer.
  - The value of this field is `0x7FFF` after reset.
  - The absolute power level of all motors will be limited to at most the value in this field
    (regardless of direction).

## `0x4A00 0010`: Motor 0 Identification Register

This register is read-only.

## `0x4A00 0014`: Motor 0 Status Register

This register is read-only.

## `0x4A00 0018`: Motor 0 Control Register

- Bits 31 - 16: reserved
- Bits 15 - 0: motor power level
  - This field is interpreted as a 16-bit signed (two's-complement) integer.
  - The value of this field is 0 after reset.
  - This field controls the power level and direction of motor 0.
  - Positive integers correspond to forward power.
  - Negative integers correspond to reverse power.
  - A value of 0 corresponds to zero power.

## `0x4A00 001C`: Motor 0 Throttle Register

- Bits 31 - 15: reserved
- Bits 14 - 0: Throttle Absolute Value
  - This field is interpreted as a 15-bit unsigned integer.
  - The value of this field is `0x7FFF` after reset.
  - The absolute power level of motor 0 will be limited to the smaller of the value in this field
    and the value in the Master Throttle Register
    (regardless of direction).

There are 32 sets of motor registers.
