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
* 'Forth wall' commands: `bpt`

See Machine Opcode for reference.

* Memory
* Interrupts
* Startup
* Configuration