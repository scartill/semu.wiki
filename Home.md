# SEMU - Slow Emulator

Toy 32-bit von Neumann machine emulator for experimental and educational uses

## Quick start

Python 3.x required on path.

Go to basic example

`cd examples/twothreads/`

Compile memory image from the assembly

`sh make.sh`

Back to root

`cd ../..`

Start emulation. This example start a micro-kernel and two user threads. One thread prints 'First' to serial peripheral device, another one prints 'Second'.

`python src/semu.py roms/twothreads.bin`

Start emulated serial device monitor in separate shell. NB: Device emulator sends data to the monitor using UDP.

`py src/semuser.py`

You should see 'First' and 'Second' string output in monitor shell. Also note 'T' symbols in main shell, which designates system timer ticks.