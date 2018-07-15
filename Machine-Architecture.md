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
* 'Fourth wall' commands: `bpt`

See [[Machine-Opcodes]] for reference.

# Memory

Memory is represented as plain bytearray. An address in memory is in bytes, but any operation manipulates 32-bit (4 byte) values.

Memory layout is as following:
* Interrupt vector at address 0x00000000. Size as number of peripheral lines (default 16) multiplied by 4. Each 32-bit element of the vector holds an address of the handler.
* Serial device 'mapped memory' for interaction with emulated serial device (default 256 bytes)
* Read-only-memory (ROM base address)

ROM is emulated by a binary file on host filesystem, which is passed to emulator as a parameter. Binary ROM is created by the assembler.

# Interrupts and peripherals

## Lines
## Signals
## Interrupt
## Peripheral

# Start-up

Machine start-up procedure is as following:
* Each peripheral is started
* GPRs are initialized to 0x00
* IP is set to the ROM base address
* II is set to 'inhibit'
* SP is set to 0x00
* Memory is zeroed
* ROM image is copied to memory starting from ROM base address

# Configuration

Memory size and layout may be configured via `hwconf.py` source file. See [[Emulator]]