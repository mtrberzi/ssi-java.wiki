# Description

The Interrupt Controller coalesces peripheral interrupts and presents
them to the processor as a single interrupt request signal.
It also presents registers that the processor can access to control
which interrupts are enabled, acknowledge interrupts, or change
interrupt priorities.

The Interrupt Controller is mapped into memory at addresses
`0xEA00 1000` through `0xEA00 1FFF`.

The Interrupt Controller supports up to 32 peripheral interrupts.
Each interrupt can be given a different, not necessarily unique, priority.
When multiple interrupts are pending, the interrupt with the smallest
priority is selected.
If two or more interrupts with the same priority are pending simultaneously,
the lowest numbered interrupt is selected.

# Registers

## `0xEA00 1000`: Master Interrupt Status (`PIC_MIS`)

Writes to this register control whether external interrupts are enabled.
For forward compatibility, 0s should be written to all reserved bits.

- Bit 31: Master Enable
  - 0 after reset.
  - Writing a 1 to this bit enables external interrupts.
  Peripherals that raise interrupt requests will cause the
  external interrupt line to be asserted, causing the processor to
  enter the trap handler (provided that the corresponding interrupts
  are enabled).
  - Writing a 0 to this bit disables external interrupts.
  The Interrupt Controller will not raise interrupt requests for any reason.
  Interrupts that were asserted when this bit is cleared
  remain asserted, and will result in an interrupt request when
  this bit is next set to 1.
- Bits 30 - 5: reserved
- Bits 4 - 0: current interrupt
  - This field is read-only.
  - The value in this field, interpreted as a five-bit unsigned integer,
  gives the number of the highest priority pending interrupt. If no 
  enabled interrupts are currently pending, this value is undefined.

## `0xEA00 1004`: Interrupt Enable Register (`PIC_IER`)

Writes to this register control which individual interrupts are enabled.
Each bit in this register corresponds to a hardware interrupt line.
All bits are 0 after reset.

Setting bit N to 1 in this register allows an asserted interrupt on line N
to cause an interrupt request to be made to the processor.
Setting bit N to 0 in this register prevents an asserted interrupt on line N
from causing the processor to be interrupted. Note that an asserted
but disabled interrupt will remain asserted, and will result in an interrupt request
to the processor if it becomes enabled again.

## `0xEA00 1008`: Interrupt Pending Register (`PIC_IPR`)

This register is read-only.
Each bit in this register corresponds to a hardware interrupt line.
If interrupt N is currently pending
(regardless of whether it is enabled), then bit N reads as 1; 
otherwise, bit N reads as 0.

## `0xEA00 100C`: Interrupt Acknowledge Register (`PIC_IAR`)

This register is write-only.
Each bit in this register corresponds to a hardware interrupt line.
Writing a 1 to bit N acknowledges interrupt N and clears its interrupt request.
Writing 0 has no effect, as does writing a 1 to a bit corresponding
to an interrupt that is not pending.

## `0xEA00 1010`: Interrupt 0 Priority Register (`PIC_I0R`)

Writes to this register control the priority of interrupts on line 0.

- Bits 31 - 5: reserved
- Bits 4 - 0: priority
  - The priority field is interpreted as a five-bit unsigned integer.

## `0xEA00 1014`: Interrupt 1 Priority Register (`PIC_I1R`)

There are 32 corresponding Interrupt Priority Registers.