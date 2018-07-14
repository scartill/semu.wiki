# Machine code and assembly operation codes

# Basic
`hlt`  Stops emulation

`nop`

`jmp` goto R1

`ldc` U1 -> R2

`mrm` R1 -> M[R2]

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
