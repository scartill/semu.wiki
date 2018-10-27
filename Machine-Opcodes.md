# Machine Code and Assembly Operation Codes

General-purpose registers (GPR) are **a** to **h**.

Most of the commands take GPRs as operands, few take constants or no arguments at all.

Mnemonics:
* Rx - GPR-type operand number 'x' (starting from 1)
* M[x] - memory at address 'x'
* Ux - unsigned constant number 'x'
* Sx - signed constant number 'x'
* L[n] - peripheral on line 'n'

Hidden registers:
* IP - instruction pointer register
* SP - stack pointer register
* II - interrupts inhibited

Hidden registers cannot be used directly.

Everything is 32-bit.

Syntax given below is translated by SASM assembler into loadable binary.

# Basic Commands

## hlt - Halt
**Syntax:** `hlt`

**Operation:** Stops Emulation

Opcode is 0x00, it makes it easier to detect bugs

## nop - No Operation
**Syntax:** `nop`

**Operation:** none

After execution, emulation thread sleeps for 0.1 seconds

## jmp - Unconditional Jump
**Syntax:** `jmp R1`

**Operation:** IP -> R1

## ldc - Load Constant
**Syntax:** `ldc U1 R2`

**Operation:** U1 -> R2

## mrm - Write Register to Memory
**Syntax:** `mrm R1 R2`

**Operation:** R1 -> M[R2]

## mmr - Read from memory to register
**Syntax:** `mmr R1 R2`

**Operation:** M[R1] -> R2

## out - Signal to Peripheral
**Syntax:** `out R1`

**Operation:** signal -> L[R1]

Sends signal to peripheral in given line

## jgt - Conditional Jump
**Syntax:** `jgt R1 R2`

**Operation:** if R1 .gt 0 jmp R2

## opn - Open Interrupts
**Syntax:** `opn`

**Operation:** 0 -> II

When interrupts are enabled, signal from a peripheral lead to call of corresponding interrupt handler.

## cls - Close Interrupts
**Syntax:** `cls`

**Operation:** 0 -> II

## ldr - Load Relative
**Syntax:** `ldr S1 R2`

**Operation:** IP + S1 -> R2

Reads from memory from address calculated from instruction pointer and given signed constant.

## lsp - Load Stack Pointer
**Syntax:** `lsp R1`

**Operation:** R1 -> SP

## psh - Push to Stack
**Syntax:** `push R1`

**Operation:** R1 -> [SP++]

Stack grows from lower address to higher.

## pop - Fetch from Stack
**Syntax:** `pop R1`

**Operation:** [SP--] -> R1

## int - Loopback Interrupt
**Syntax:** `int`

**Operation:** INT L[0]

Causes virtual loopback device (located on line 0) to trigger an interrupt signal.

## cll - Procedure Call
**Syntax:** `cll R1`

**Operation:** `push IP + 4; jmp R1`

Support functions and procedures: saves return address on stack and then jumps to given address.

## ret - Return from Procedure
**Syntax:** `ret`

**Operation:** JMP [SP--]

Fetch return address from the stack and jump there.

## irx - Interrupt Return
**Syntax:** `irx`

**Operation:** equivalent of `pop h-a; ret; opn`

Performs a procedure which is reverse of peripheral interrupt: restores all registers from the stack, returns the address fetches from the stack, re-enables interrupts.

When stack pointer is changed by the interrupt handler, this constitutes a context switch.

## ssp - Save Stack Pointer
**Syntax:** `ssp R1`

**Operation:** SP -> R1

## mrr - Move Register to Register
**Syntax:** `mrr R1 R2`

**Operation:** R1 -> R2

# Arithmetic

The set of arithmetic and bitwise operations performed on 32-bit words.

## inv - Inversion
**Syntax:** `inv R1 R2`

**Operation:** ~R1 -> R2

## add - Addition
**Syntax:** `add R1 R2 R3`

**Operation:** R1 +  R2 -> R3

## sub - Substraction
**Syntax:** `sub R1 R2 R3`

**Operation:** R1 -  R2 -> R3

## mul - Multiplications
**Syntax:** `mul R1 R2 R3`

**Operation:** R1 *  R2 -> R3

## div - Integer Division
**Syntax:** `div R1 R2 R3`

**Operation:** R1 // R2 -> R3

## mod - Modulo
**Syntax:** `mod R1 R2 R3`

**Operation:** R1 %  R2 -> R3

## rsh - Right Shift
**Syntax:** `rsh R1 R2 R3`

**Operation:** R1 >> R2 -> R3

## lsh - Left Shift
**Syntax:** `lsh R1 R2 R3`

**Operation:** R1 << R2 -> R3

## bor - Bitwise OR
**Syntax:** `bor R1 R2 R3`

**Operation:** R1 | R2 -> R3

## xor - Bitwise XOR
**Syntax:** `xor R1 R2 R3`

**Operation:** R1 ^ R2 -> R3

## band - Bitwise AND
**Syntax:** `band R1 R2 R3`

**Operation:** R1 & R2 -> R3

# Protected mode

## spm - Enable protected mode
**Syntax:** `spm R1 R2`

**Operation:** PM enabled; R1 -> MMU low address; R2 -> MMU high address

## lpm - Read protected mode status
**Syntax:** `lpm R1`

**Operation:** Violation status -> R1

# External debug commands
## cpt - Checkpoint
**Syntax:** `cpt U1`

**Operation:** none

Before execution, emulator prints out checkpoint number (U1) to stdout and registers contents to stderr.

## aeq - Assertion
**Syntax:** `aeq R1 C2`

** Operation:** none

Upon execution, emulator compares `R1` and `C2`. If not equal, emulation stops with non-null error code.