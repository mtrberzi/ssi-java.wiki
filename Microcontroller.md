# System Overview

# CPU

The CPU implements the RISC-V user-level instruction set as described in the RISC-V Instruction Set Manual Volume 1, version 2.0.
Additionally, a subset of the privileged architecture as described in the RISC-V Instruction Set Manual Volume 2, version 1.7
(draft at the time of this writing), is also implemented.

The CPU can execute any instruction from the RV32IMA sets (32-bit registers, integer math, integer multiplication, atomic operations).
Floating-point extensions (F, D) are not supported. Compressed instructions are not supported.

Only machine (M) mode is supported.

The CPU can access a 32-bit address space, including memory and device registers, over an external system bus.
Both instructions and data can be fetched over this bus, with the restriction that instruction fetches must only
be performed on addresses that are aligned to 4 bytes. Attempting to fetch an instruction from a misaligned
address will cause a trap with exception code 0 ("instruction address misaligned").

## Interrupt Extensions

Bit 9 of the Machine Interrupt-Pending (`mip`) register is the `IRQP` (external IRQ pending) bit.
It is 1 when the external interrupt controller has a pending interrupt request.

Similarly, bit 9 of the Machine Interrupt-Enable (`mie`) register is the `IRQE` (external IRQ enabled) bit.
Setting it to 0 prevents external IRQs from causing traps. 

IRQs are always checked after each instruction is retired. If an IRQ is handled, the Machine Exception
Program Counter (`mepc`) contains the address of the next instruction to be executed.
The `ERET` instruction can be executed from a trap handler to return control to this address.

The trap vector offset for external IRQs is `mtvec + 0x080`.
Although user-mode is not supported, it is recommended that the trap handler not
overlap with the trap vector designated for user-mode traps.

When an external IRQ is handled, the Machine Cause Register (`mcause`) will have bit 31 set, indicating an interrupt,
and the exception code (the lowest four bits of this register) will be 15 (`1111`). The source of the external interrupt
can be determined by interacting with the Interrupt Controller.

For more information on external interrupts, refer to the documentation on the Interrupt Controller.
