# Description

The Timer peripheral implements a synchronous up-counter that can automatically
reload a starting value upon overflow. 

The timer uses the same clock source as the CPU. In other words,
for each CPU clock cycle, the Timer is incremented by 1.
However, the input clock can optionally be divided by a prescaler
so that it increments every `2^n` ticks instead. 
The counter is 32 bits wide.

The timer is able to generate interrupts when the counter overflows,
as well as when the counter becomes equal to a given value. 

# Registers

Register addresses are given as offsets from the timer base address.

## `0x0`: Control Register (`TIMERn_CTRL`)

## `0x4`: Counter Register (`TIMERn_COUNT`)

## `0x8`: Reload Register (`TIMERn_RELOAD`)

## `0xC`: Match Register (`TIMERn_MATCH`)

## `0x10`: Interrupt Enable Register (`TIMERn_IE`)

## `0x14`: Interrupt Pending Register (`TIMERn_IP`)

