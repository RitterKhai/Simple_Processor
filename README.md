# Simple Processor

An educational 9-bit, multicycle processor written in VHDL. A finite-state controller sequences instruction execution over a shared datapath. The board wrapper connects the processor to memory, LEDs, and seven-segment displays.

| File | Role |
| --- | --- |
| [Processor.vhdl](Processor.vhdl) | Processor datapath, register bank, and add/subtract logic |
| [FSM_controlunit.vhdl](FSM_controlunit.vhdl) | Instruction decoding and control sequencing for move, immediate move, add, subtract, load, store, and conditional move |
| [PC.vhdl](PC.vhdl) | Program counter |
| [wrapper.vhdl](wrapper.vhdl) | FPGA top level and memory and display connections |
| [memory.vhdl](memory.vhdl) | 128-word memory with 9-bit data |

## Quartus project

Open [wrapper.qpf](wrapper.qpf) in Intel Quartus Prime with Cyclone V device support. The checked-in [wrapper.qsf](wrapper.qsf) selects `wrapper` as the top-level entity and `5CGXFC7C7F23C8` as the device.

Provide a `ram_data.mif` file with 128 words of 9 bits for the program you want to run. The memory RTL references this file by name. The repository includes the source and project configuration. See the [project report](REPORT.pdf) for design details.
