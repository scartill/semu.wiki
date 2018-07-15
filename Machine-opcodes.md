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

## mmr
Syntax: `mmr`

Operation: M[R1] -> R2

## out
Syntax: `out`

Operation: signal L[R1]

## jgt
Syntax: `jgt`

Operation: if R1 .gt 0 jmp R2

## opn
Syntax: `opn`

Operation: open interrupts

## cls
Syntax: `cls`

Operation: close interrupts

## ldr
Syntax: `ldr`

Operation: IP + S1 -> R2

## lsp
Syntax: `lsp`

Operation: R1 -> SP

## psh
Syntax: `push`

Operation: R1 -> [SP++]

## pop
Syntax: `pop`

Operation: [SP--] -> R1

## int
Syntax: `int`

Operation: INT L[0]

## cll
Syntax: `cll`

Operation: PSH IP + 4; JMP R1

## ret
Syntax: `ret`

Operation: JMP [SP--]

## irx
Syntax: `irx`

Operation: POP h-a; ret; opn

## ssp
Syntax: `ssp`

Operation: SP -> R1

## mrr
Syntax: `mrr`

Operation: R1 -> R2

# Arithmetic
## inv
Syntax: `inv`

Operation: ~R1 -> R2

## add
Syntax: `add`

Operation: R1 +  R2 -> R3

## sub
Syntax: `sub`

Operation: R1 -  R2 -> R3

## mul
Syntax: `mul`

Operation: R1 *  R2 -> R3

## div
Syntax: `div`

Operation: R1 // R2 -> R3

## mod
Syntax: `mod`

Operation: R1 %  R2 -> R3

## rsh
Syntax: `rsh`

Operation: R1 >> R2 -> R3

## lsh
Syntax: `lsh`

Operation: R1 << R2 -> R3

## bor
Syntax: `bor`

Operation: R1 | R2 -> R3

## xor
Syntax: `xor`

Operation: R1 ^ R2 -> R3

## band
Syntax: `band`

Operation: R1 & R2 -> R3

# Emulated
## bpt
Syntax: `bpt`

Operation: U1 -> external breakpoint 
