# Processor

Processor executes commands read from memory based on IP register. Most computational commands read data from general-purpose registers (GPR) and write to other GPR, never overwriting a register unless explicitly specified. Service command
manipulate hidden registers. After execution of the command IP increments by 4 (32-bits). Between two command an interrupt can occur. In this case IP is set to interrupt handler address.

# Registers

The are 8 general purpose registers, each holding a 32-bit value. In assembly GPRs are designated as **a** to **h**.

Instruction Pointer (**IP**) in a 32-bit value holding an address of the next command to execute.

Stack Pointer (**SP**) is a 32-bit value holding as address of stack head for push/pop operations.

Interrupt Inhibit (**II**) is a flag set when interrupts should be disabled.

# Commands

Commands are encoded in memory with opcodes and operand descriptors, each of this values represented by 32-bit integer.

Command can be grouped into:
* Move commands: `ldc, mmr, mrm, mrr`
* Stack commands: `lsp, ssp, push, pop`
* Control flow commands: `jmp, jgt, cll, ret, hlt`
* Interrupt control commands: `out, irx, opn, cls`
* Arithmetic: `inv, add, sub, mul, div, mod, rsh, lsh, bor, xor, band`
* Special commands: `nop`
* External debug commands: `cpt, aeq`

See [[Machine-Opcodes]] for reference.

# Memory

Memory is represented as plain bytearray. An address in memory is in bytes, but any operation manipulates 32-bit (4 byte) values.

Memory layout is as following:
* Interrupt vector at address INT_VECT_BASE. Size as number of peripheral lines (default 16) multiplied by 4. Each 32-bit element of the vector holds an address of the handler.
* Protected mode configuration at PROTECTED_MODE_BASE, comprising:
** Violation status
** Low and high address of allowed region for MMU
** High address of allowed region for MMU
* Serial device 'mapped memory' for interaction with emulated serial device (one word at SERIAL_MM_BASE)
* Read-only-memory (ROM base address)

ROM is emulated by a binary file on host filesystem, which is passed to emulator as a parameter. Binary ROM is created by the assembler.

# Interrupts and peripherals

## Lines

A peripheral emulates input/output devices external to a processor.

A lines is a virtual connection point for a peripheral devices. It passed signals from processor to a device and from a device to a processor.

A signal from a device causes an interrupt procedure execution. If interrupts are disabled, a procedure is postponed and will happen as soon as interrupts are enabled again. A unique handler is associated with a line. Its address should be written by start-up code into the interrupt vector. Note that SEMU machine starts with interrupts disabled.

A signal to a device is handled differently, depending on a device. Use `out` command to issue a signal.

There are fixed number if peripheral/interrupt lines (16 by default).

## Interrupt

When a peripheral issues a signal and interrupts are enabled, the following procedure is performed by SEMU:
* Interrupts are disabled
* IP is pushed to the stack
* GPRs are pushed to the stack (**a**-**h**)
* Interrupt handler address is calculated based on interrupt vector base address and line number
* IP is set to that address, causing further execution of the handler

A proper handler would perform some quick operation and then return using `irx` command. Handler may also use `lsp` command to change the current stack. Most notable usage is context switching based on timer signal.

# Protected mode 

Protected mode engages two features:
* Protected commands are disabled
* MMU is activated

Protected mode is activated by `spm` command.

Protected commands include `out, opn, cls` and the `spm`command itself. Execution of protected command in protected mode initiates an interrupt on VIOLATION_LINE. Violation status is writted at corresponding memory address (ref. memory layout).

Protected mode disables by calling `int` command. A handler should be trusted (typically kernel service). Thus code in protected mode it not able to perform any input/output directly and can not hinder preemption.

## Memory management unit
Memory management unit is activated in protected mode. An attempt to access a memory address outside a protected region will initiate an interrupt on VIOLATION_LINE.

## Violations

* Bad operands violations
* Protected mode violations

## Loopback

An interrupt handler number 0 is assigned to 'loopback' devices. This device doesn't support `out` signals. A interrupt from this device can be triggered programmatically by `int` command.

More reading: [[Peripherals]]

# Start-up

Machine start-up procedure is as following:
* Each peripheral is started
* GPRs are initialized to 0x00
* IP is set to the ROM base address
* II is set to 'inhibit'
* SP is set to 0x00
* Memory is zeroed
* Protected mode is disabled
* ROM image is copied to memory starting from ROM base address

# Configuration

Memory size and layout may be configured via `hwconf.py` source file. See [[Emulator]]