# Machine code and assembly operation codes

General-purpose registers (GPR) are **a** to **h**.

Most of the commands take GPRs as operands, few take constants or no arguments at all.

Mnemonics:
* Rx - GPR-type operand number 'x' (starting from 1)
* M[x] - memory at address 'x'
* Ux - unsigned constant number 'x'
* Sx - signed constant number 'x'

Everything is 32-bit.

Syntax given below is translated by SASM assembler into loadable binary.

# Basic

## hlt - Halt
Assembly syntax: `hlt`

Operation: Stops emulation

Comment: Opcode is 0x00, it makes it easier to detect bugs

## nop - No operation
Syntax: `nop`

Operation: Does nothing

Comment: After execution, emulation thread sleeps for 0.1 seconds

## jmp - Unconditional jump
Syntax: `jmp`

Operation: goto R1

## ldc - Load constant
Syntax: `ldc U1 R2`

Operation: U1 -> R2

## mrm - Move register to memory
Syntax: `mrm R1 R2`

Operation: R1 -> M[R2]

`mmr` M[R1] -> R2

`out` signal L[R1]

`jgt` if R1 .gt 0 jmp R2

`opn` open interrupts

`cls` close interrupts

`ldr` IP + S1 -> R2

`lsp` R1 -> SP

`psh` R1 -> [SP++]

`pop` [SP--] -> R1

`int` INT L[0]

`cll` PSH IP + 4; JMP R1

`ret` JMP [SP--]

`irx` POP h-a; ret; opn

`ssp` SP -> R1

`mrr` R1 -> R2

# Arithmetic
`inv` ~R1 -> R2

`add` R1 +  R2 -> R3

`sub` R1 -  R2 -> R3

`mul` R1 *  R2 -> R3

`div` R1 // R2 -> R3

`mod` R1 %  R2 -> R3

`rsh` R1 >> R2 -> R3

`lsh` R1 << R2 -> R3

`bor` R1 | R2 -> R3

`xor` R1 ^ R2 -> R3

`band` R1 & R2 -> R3

# Emulated
`bpt` U1 -> external breakpoint 
