# Processor

Processor executes commands read from memory based on IP register. Most computational commands read data from general-purpose registers (GPR) and write to other GPR, never overwriting a register unless explicitly specified. Service command
manipulate hidden registers. After execution of the command IP increments by 4 (32-bits). Between two command an interrupt can occur. In this case IP is set to interrupt handler address.

* Registers
* Commands
* Memory
* Interrupts
* Startup
* Configuration