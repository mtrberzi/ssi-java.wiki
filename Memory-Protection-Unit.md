# Description

The Memory Protection Unit is a standard local system device that, when enabled, controls access to regions of memory
and raises an exception if an illegal access occurs.

The MPU is mapped into memory at addresses `0xEA00 0000` through `0xEA00 0FFF`.

The MPU supports up to 32 regions of memory, which can be overlapping.
Each region can have different read and write permissions, as well as instruction fetch permissions
(Execute Disable).
In the case where two regions of memory overlap, the permissions of the highest-numbered
memory region apply. Accesses to addresses that are not contained in any MPU region
always raise a trap.

# Registers

## `0xEA00 0000`: Control/Status Register (`MPU_CSR`)

Writes to this register control whether the MPU is enabled.
Reads from this register return the last value written.
For forward compatibility, 0s should be written to all reserved bits.

- Bits 31 - 1: reserved
- Bit 0: MPU enable
  - 0 after reset.
  - Writing a 1 to this bit enables the MPU. Note that if no MPU regions are enabled
  when the MPU is enabled, the CPU will not be able to execute any code or read from memory.
  A reset is needed to escape this state.
  - Writing a 0 to this bit disables the MPU.

## `0xEA00 0004`: Region 0 Base Address (`MPU_REGION0_BASE`)

This register holds the base address for MPU region 0.
If the size of this region is defined to be `2^n`, the lowest `n` bits of this register
are treated as 0 internally.

## `0xEA00 0008`: Region 0 Configuration (`MPU_REGION0_CONFIG`)

This register controls the size and permissions for MPU region 0.
For forward compatibility, 0s should be written to all reserved bits.

- Bit 8: Read Disable
  - 0 after reset
  - If this bit is 1, reads (but not instruction fetches) from the defined region
  will result in a trap with exception code 5 (load access fault).
- Bit 7: Write Disable
  - 0 after reset.
  - If this bit is 1, writes to the defined region will result in
  a trap with exception code 7 (store access fault).
- Bit 6: Execute Disable
  - 0 after reset.
  - If this bit is 1, instruction fetches (but not data reads) from the defined region will result in
  a trap with exception code 1 (instruction access fault).
- Bits 5 - 1: region size
  - `00000` after reset.
  - The value in these bits determines the size of this memory region.
  Writing the unsigned integer `n` to these bits defines the region size to be `2^(n+1)` bytes.
- Bit 0: region enable
  - 0 after reset.
  - Writing a 1 to this bit enables protection on this memory region.
  However, protection will not be applied unless the MPU is enabled
  (in register `MPU_CSR`).
  - Writing a 0 to this bit disables protection on this memory region.

## `0xEA00 000C`, `0xEA00 0010`: Region 1 Base Address and Region 1 Configuration

There are 32 corresponding pairs of Region Base Address and Region Configuration registers.