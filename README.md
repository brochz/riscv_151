# RISC-V CPU + CNN Accelerator SoC on FPGA

A **3-stage pipelined RV32I CPU** written in Verilog, integrated with a DMA engine and a CNN (LeNet) accelerator over **AXI**, and run on an **EGO1 board (Xilinx Artix-7)** with off-chip SRAM.

The project follows the [UC Berkeley EECS151/251A](https://inst.eecs.berkeley.edu/~eecs151/) FPGA project ([spec, Spring 2021](doc/%E8%AE%BE%E8%AE%A1%E8%A6%81%E6%B1%82.pdf)). The course targets a PYNQ-Z1 board with DDR. I ported the full system to the cheaper EGO1 board and replaced the DDR with the board's 512K × 16 asynchronous SRAM, which meant writing my own AXI-to-SRAM bridge.

## Highlights

- **RV32I CPU, 3-stage pipeline** (IF | EX | WB) with WB→EX forwarding and a 1-cycle taken-branch penalty. **CPI ≈ 1.18** on the matrix-multiply benchmark, timing closes at **~70 MHz**.
- **SoC integration:** CPU, DMA controller, conv3D accelerator and arbiter on a shared AXI bus, controlled through memory-mapped registers.
- **Custom AXI2SRAM bridge:** an AXI slave FSM that serves 32-bit INCR bursts by splitting each beat into two 16-bit accesses to the ISSI SRAM.
- **Runs LeNet end to end on the board.** Weights and images are loaded into SRAM over UART, the conv layers run on the accelerator, and the CPU runs the FC layer and prints predictions against ground truth plus the cycle count.
- **Bare-metal software stack:** BIOS / UART monitor, C runtime, linker scripts and test programs, built with the RISC-V GCC toolchain.
- **Verification:** iverilog testbenches for assembly, C, ISA (38 RV32I tests), UART echo, BIOS and accelerator.

## System overview

![System block diagram](doc/img/system.drawio.svg)

| Block | Source | Description |
|---|---|---|
| RV32I core + MMIO | **mine** | `hw/rtl/riscv_core/Riscv151.v`: pipeline, hazard logic, memory/IO decode, counters |
| AXI2SRAM + SRAM IF | **mine** | `hw/rtl/accelerator/axi2sram.v`, `hw/rtl/io_circuits/sram_issi_if.v` |
| Top-level integration | **mine** | `hw/rtl/top_axi.v`: CPU + DMA + xcel + arbiter + SRAM, MMCM clocking, EGO1 port |
| DMA, xcel, arbiter | course | `hw/rtl/accelerator/{dma_controller,xcel_naive*,arbiter}.v` |
| Memory primitives, UART | course / labs | `hw/rtl/EECS151.v`, `hw/rtl/io_circuits/` |

## CPU microarchitecture

![3-stage pipeline](doc/img/pipeline.drawio.svg)

- **IF:** the PC indexes the BIOS ROM and IMEM. Both are synchronous-read BRAMs, so their output register acts as the IF/EX pipeline register.
- **ID/EX/MEM:** decode, immediate generation, register-file read (async), ALU and branch compare, branch/jump target calculation, and the address and data for the store (DMEM write, sync).
- **WB:** load data comes out of the synchronous DMEM, MMIO or BIOS read, is aligned and sign-extended, and is written to the register file.
- **Data hazards:** the WB result is forwarded to both EX operands. Because a load's data is ready in WB, **load-use needs no stall**.
- **Control hazards:** branches and jumps resolve in EX. On a taken branch or jump, the PC is redirected and the one instruction already fetched is flushed (turned into a NOP).

### Memory map

| Address | Region | Notes |
|---|---|---|
| `0x1000_0000` / `0x3000_0000` | IMEM + DMEM, 16K × 32 each | Programs are loaded here (both aliases decode to the same memories). IMEM is writable only while running from the BIOS. |
| `0x4000_0000` | BIOS ROM, 4K × 32 | Reset PC on the board. UART monitor. |
| `0x8000_0000` | UART control / RX / TX (`+0x00/04/08`) | |
| `0x8000_0010` | Cycle / instruction counters (`+0x10/14`), reset (`+0x18`) | Used for CPI measurement |
| `0x8000_0030` | DMA start / status / dir / src / dst / len (`+0x30…0x44`) | |
| `0x8000_0050` | Accelerator start / status / IFM / WT / OFM addr / dims (`+0x50…0x70`) | |

More detail: **[doc/design.md](doc/design.md)**.

## Repository layout

```
hw/
  rtl/
    riscv_core/     Riscv151.v (CPU), alu.v, Opcode.vh, IOmap.vh
    accelerator/    axi2sram.v, dma_controller.v, xcel_naive*.v, arbiter.v
    io_circuits/    UART, SRAM interface, FIFO, debouncer, ...
    top_axi.v       SoC top level (EGO1)
    top_simple.v    CPU + UART only
    EECS151.v       memory primitives
  tb/               testbenches (assembly, c, isa, echo, bios, xcel, conv3D, ...)
  build/sim_rtl/    iverilog Makefile
sw/
  bios151v3/        BIOS / UART monitor (runs at 0x4000_0000)
  151_library/      UART, string and memory-map helpers
  assembly_tests/ c_test/ echo/ fib/ mmult/ strcmp/ print/   test programs
  axi_test/ sram_trans/      AXI / SRAM bring-up
  lenet/ lenet_weight/       LeNet inference + weight loader
  riscv-isa-tests/  ISA test environment
scripts/            hex_to_serial, sram_download (UART program/data loaders)
doc/                design notes, diagrams, course spec
```

## Getting started

### Tools
- [iverilog](https://github.com/steveicarus/iverilog) (+ gtkwave) for simulation
- RISC-V GCC (`riscv64-unknown-elf-gcc` or `riscv64-linux-gnu-gcc`) and `elf2hex`
- Vivado for synthesis and implementation (the Vivado project is built in GUI mode)
- Python 3 + `pyserial` for the UART loaders

### Simulate
```bash
cd hw/build/sim_rtl
make iverilog-sim tb=assembly_testbench    # also: c_testbench, echo_testbench, bios_testbench, xcel_testbench
make wave tb=assembly_testbench            # open the waveform in gtkwave
```
For the full ISA suite (`tb=isa_testbench`), first clone [riscv-tests](https://github.com/riscv-software-src/riscv-tests) into `sw/riscv-isa-tests/riscv-tests/`.

### Run on the board
1. Build the bitstream from `top_axi.v` in Vivado and program the EGO1.
2. Open a serial terminal at 115200 baud. The BIOS prints a `151>` prompt.
3. Build a program (`cd sw/mmult && make`) and send it with `scripts/hex_to_serial mmult.mif 10000000`.
4. Type `jal 10000000` in the terminal to run it. The benchmark prints its cycle and instruction counts.

For LeNet, load the weights and images into SRAM with `sw/lenet_weight/ser_to_sram.py` first. Then build and send `sw/lenet` with `make xcel=HW run` to use the accelerator (the default, `xcel=SW`, runs every layer on the CPU), and start it with `jal 30000000`.

## Acknowledgements

The project specification, the accelerator, DMA and arbiter RTL, the BIOS and the test infrastructure come from UC Berkeley EECS151/251A. The CPU, the AXI2SRAM bridge, the SRAM interface, the system integration and the EGO1 port are my own work.
