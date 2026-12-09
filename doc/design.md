# Design Notes: Riscv151 SoC on EGO1

This document explains the design decisions behind the CPU and the SoC. For a quick overview, see the [README](../README.md).

- [1. Goals and constraints](#1-goals-and-constraints)
- [2. CPU pipeline](#2-cpu-pipeline)
- [3. Memory system and MMIO](#3-memory-system-and-mmio)
- [4. AXI2SRAM bridge](#4-axi2sram-bridge)
- [5. DMA + accelerator flow (LeNet)](#5-dma--accelerator-flow-lenet)
- [6. Verification](#6-verification)
- [7. Software toolchain](#7-software-toolchain)
- [8. Development log](#8-development-log)
- [9. Known limitations and future work](#9-known-limitations-and-future-work)

## 1. Goals and constraints

The [EECS151 Spring 2021 project](%E8%AE%BE%E8%AE%A1%E8%A6%81%E6%B1%82.pdf) asks for a 3-stage pipelined RV32I CPU with UART I/O, later extended with a DMA engine and a conv3D accelerator that runs LeNet out of DDR on a PYNQ-Z1 (Zynq) board.

I didn't have a PYNQ board, so the design targets the **EGO1** (Xilinx Artix-7 XC7A35T). That changed two things:

| PYNQ-Z1 (course) | EGO1 (this project) |
|---|---|
| DDR3 behind the Zynq PS, reached over AXI HP ports | No PS. **512K × 16 ISSI asynchronous SRAM** on the board pins |
| 125 MHz board clock | 100 MHz board clock, divided to **50 MHz** by an MMCM |

The accelerator and DMA still speak AXI, so the main integration job was an **AXI slave that talks to a 16-bit async SRAM** (section 4), plus rewiring the top level (`hw/rtl/top_axi.v`).

## 2. CPU pipeline

![pipeline](img/pipeline.drawio.svg)

### Stage partitioning: IF | ID+EX+MEM | WB

All memories (BIOS ROM, IMEM, DMEM) are FPGA block RAMs with **synchronous read**: you present the address in cycle *n* and get the data in cycle *n+1*. Instead of fighting that, the pipeline uses the BRAM output register as a free pipeline register:

- **IF:** the PC drives the BIOS and IMEM read addresses. `PC_IF` holds the PC of the instruction that comes out of memory next cycle. `PC[30]` selects BIOS or IMEM (`instruction_IF = PC_IF[30] ? bios_douta : imem_douta`).
- **ID/EX/MEM:** this one stage does decode, immediate generation, register read (async LUTRAM, `ASYNC_RAM_1W2R`), ALU, branch compare, target calculation, and presents the store address, data and byte enables to DMEM. A store completes at the clock edge that ends this stage.
- **WB:** the DMEM/BIOS read data appears (sync read) and goes through load alignment and sign extension. A mux picks the load data or the ALU / PC+4 / immediate result, which is written to the register file.

The registers between EX and WB are `rdwen_WB`, `rd_src_WB`, `instruction_WB`, `alu_res_WB`, `rd_data_noload_WB`, and the memory select bits.

### Data hazards: one forwarding path, no stalls

The only in-flight result an EX instruction can depend on is the one in WB, so a single forwarding mux per operand is enough (bottom of `Riscv151.v`):

```verilog
rf_rd1_forward = rf_rd1;
if (rdwen_WB && rd_addr_WB != 0 && rd_addr_WB == rs1_addr)
  rf_rd1_forward = rf_wd;   // value being written back this cycle
```

Load data is available in WB, so **a load followed by a dependent instruction needs no stall**. A 5-stage pipeline would need a stall here. This is the main payoff of the 3-stage split.

### Control hazards: resolve in EX, flush one instruction

Branches are compared in the ALU (`alu_branch`). JAL and JALR are unconditional (`jmp`). Both are resolved in EX:

```verilog
PC      <= PC_src ? brach_addr : PC + 4;   // brach_addr = PC_IF + imm, or rs1 + imm for JALR
PC_src_d <= PC_src;                          // remember that we redirected
instruction_IF = ... & {32{~flush}};         // flush = PC_src_d: turn the wrong-path instruction into 0 (NOP)
```

The fetch is effectively predict-not-taken. A taken branch or jump costs **one bubble**, and the instruction counter skips flushed slots, so `cycle / instret` gives the true CPI.

### Loads and stores

- **Stores:** `wbe` is shifted by the low address bits (`sb`: `4'b0001 << addr[1:0]`, `sh`: `4'b0011 << 2*addr[1]`), and the store data is shifted to the matching byte lane.
- **Loads:** in WB, the 32-bit word is shifted right by the byte offset, then sign- or zero-extended for `lb/lh/lbu/lhu`.

### Measured performance

The `sw/mmult` benchmark reads the cycle and instruction counters through MMIO. Result: **CPI ≈ 1.18**. The only stall source in this pipeline is the 1-cycle taken-branch/jump penalty, so the 0.18 comes from loop branches and calls. Timing closes at about 70 MHz; the board build runs at 50 MHz to leave margin for the SRAM interface.

## 3. Memory system and MMIO

Address decoding is done on the ALU result in EX (`alu_res[31:28]`):

| `addr[31:28]` | Target | Read | Write |
|---|---|---|---|
| `0x1`, `0x3` | DMEM (16K × 32), and IMEM for writes | DMEM | DMEM, plus IMEM only if `PC_IF[30]` (running from the BIOS) |
| `0x4` | BIOS ROM (4K × 32) | yes (port B) | no |
| `0x8` | MMIO | yes | yes |

IMEM writes are allowed only while executing from the BIOS. That is how the BIOS loads a program (`file` command) and then jumps to it (`jal 10000000`).

**MMIO** (`hw/rtl/riscv_core/IOmap.vh`, C side in `sw/151_library/memory_map.h`):

| Address | R/W | Function |
|---|---|---|
| `0x8000_0000` | R | UART status: `{rx_valid, tx_ready}` |
| `0x8000_0004` | R | UART RX byte (reading it pops the byte) |
| `0x8000_0008` | W | UART TX byte |
| `0x8000_0010` | R | Cycle counter |
| `0x8000_0014` | R | Instruction counter (excludes flushed slots) |
| `0x8000_0018` | W | Reset both counters |
| `0x8000_0030` | W | DMA start |
| `0x8000_0034` | R | DMA status `{idle, done}` |
| `0x8000_0038` | W | DMA direction (0: SRAM→DMEM, 1: DMEM→SRAM) |
| `0x8000_003C` / `40` / `44` | W | DMA source address / destination address / length (in 32-bit words) |
| `0x8000_0050` | W | Accelerator start |
| `0x8000_0054` | R | Accelerator status `{idle, done}` |
| `0x8000_0058` / `5C` / `60` | W | IFM / weight / OFM base address in SRAM |
| `0x8000_0064` / `68` / `6C` / `70` | W | IFM dimension / IFM depth / OFM dimension / OFM depth |

DMEM is **dual-ported**. The CPU uses port A, and the DMA controller uses port B to move blocks between DMEM and SRAM without involving the CPU.

## 4. AXI2SRAM bridge

`hw/rtl/accelerator/axi2sram.v` is an AXI slave that sits behind the arbiter (DMA and accelerator are the two masters). `hw/rtl/io_circuits/sram_issi_if.v` drives the ISSI pins (`CE#`, `OE#`, `WE#`, `LB#`, `UB#`, 16-bit bidirectional data).

**Supported subset:** 32-bit beats (`size = 2`), `INCR` bursts, and one transaction at a time. Debug outputs flag `size_error`, `burst_error` and `conflict_error` (read and write requests in the same cycle).

**FSM:** `IDLE`, then `READ` or `WRITE`, then back to `IDLE` once all beats are done. The request handshake is accepted only in `IDLE`, and the address and length are latched at that point.

**Splitting 32 bits into 16 bits:** each AXI beat takes two SRAM cycles. A half-word counter `len_counter` advances the SRAM address (`{addr[31:2], 1'b0} + len_counter`):

- **Read:** on even counts, latch the low half-word. On odd counts, assert `rvalid` with `{sram_q, low_half}`.
- **Write:** on even counts, accept the AXI beat (`wready`), write the low half and latch the high half. On odd counts, write the high half.

Peak bandwidth is 4 B per 2 cycles at 50 MHz, so **100 MB/s**. The SRAM interface assumes a clock period of at least 20 ns to meet the ISSI async timing, which is one reason the system clock is 50 MHz.

## 5. DMA + accelerator flow (LeNet)

`sw/lenet/lenet.c` runs a quantized (int8) LeNet on test images:

1. **Load data:** `sw/lenet_weight/ser_to_sram.py` writes the weights and images into DMEM through BIOS `sw` commands over UART, then programs the DMA (through the same MMIO registers) to copy them into SRAM.
2. **Conv layers on the accelerator (`make xcel=HW`):** the CPU writes the IFM, weight and OFM addresses and dimensions to the XCEL registers, pulses `XCEL_START`, and polls `XCEL_DONE`. The accelerator reads and writes SRAM directly over AXI.
3. **Pooling / FC on the CPU:** results are copied back to DMEM with the DMA, and the CPU finishes the network and prints the prediction against ground truth plus the total cycle count.

With `xcel=SW`, the same program runs every layer on the CPU, which gives a direct software vs. accelerator comparison on the same hardware.

## 6. Verification

Testbenches live in `hw/tb/` and are run with iverilog via `hw/build/sim_rtl/Makefile` (`make iverilog-sim tb=<name>`):

| Testbench | What it checks |
|---|---|
| `assembly_testbench` | Hand-written assembly (`sw/assembly_tests`): hazards, branches, loads and stores. The testbench checks register-file values directly and prints PASS/FAIL for each test. |
| `isa_testbench` | The riscv-tests RV32I suite: 38 tests run back to back (`test=all`), with pass/fail reported through `csr`. |
| `c_testbench` | Compiled C program (`sw/c_test`) |
| `echo_testbench` | UART RX to TX loopback through software (`sw/echo`) |
| `bios_testbench` | BIOS boot and command parsing over a simulated UART |
| `software_testbench` | Generic program runner |
| `xcel_testbench`, `conv3D_testbench` | Accelerator against a software conv3D reference (`conv3D_sw.v`) |
| `Riscv151_testbench` | Directed tests that load one instruction at a time and check that the core decodes and executes it correctly |

`mem_model.v` models the AXI memory in simulation (`SIMULATION` define). On the board, that is replaced by AXI2SRAM and the real SRAM.

## 7. Software toolchain

All programs are bare-metal and built by `sw/Makefile.gcc.in`:

```
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32i -static -mcmodel=medany \
    -nostdlib -nostartfiles -T <prog>.ld -Wl,-Map=map_file.map ...
objdump -D -Mnumeric   -> .dump  (disassembly for debugging)
strip / objcopy -O binary -> .bin
bin2hex -w 32          -> .mif   (loaded by testbenches or sent over UART)
```

- `-march=rv32i -mabi=ilp32`: base integer ISA only (no M/F), with 32-bit `int`, `long` and pointers.
- `-nostdlib -nostartfiles`: there's no newlib or crt0. Each program has its own `start.s` (sets up `sp`, calls `main`) and linker script.
- **Linker scripts** place `.text` at the load address: `0x1000_0000` for programs and `0x4000_0000` for the BIOS. `*(.start)` goes first so the entry point is the first word.

## 8. Development log

1. **CPU:** built the 3-stage core and passed the assembly and ISA tests. The mmult benchmark measured CPI ≈ 1.18 at about 70 MHz.
2. **CPU ↔ system interface:** added DMEM port B for DMA, plus the DMA and accelerator control and status registers in MMIO.
3. **AXI2SRAM:** wrote the bridge and SRAM interface, and checked them with `sw/axi_test` (`axi_test.c`) and `sw/sram_trans`.
4. **LeNet in software:** ported the C model and ran it entirely on the CPU.
5. **LeNet on the accelerator:** the first runs gave wrong predictions. I suspected the new AXI2SRAM bridge, but the real cause was in software: **the buffer allocated for the conv1 output was too small**, so it overlapped the next region in SRAM. After resizing it, the accelerator results matched the software model.

## 9. Known limitations and future work

- **Branch penalty:** every taken branch or jump costs 1 cycle. A small BTB or static backward-taken prediction would bring CPI closer to 1.0.
- **No CSR or trap support** beyond the `csrw` used by the tests. There are no interrupts or exceptions.
- **The XCEL config registers decode on address only.** Their enables don't include `& store` (the DMA registers do), so a *load* from those addresses would also overwrite them. Software never does this, but it should be fixed.
- **AXI2SRAM** handles one transaction at a time, 32-bit `INCR` bursts only. Write wins if a read and a write arrive together.
- The **riscv-tests sources aren't vendored**. Clone them into `sw/riscv-isa-tests/riscv-tests/` to run `isa_testbench`.
- The **Vivado project isn't scripted**. The Makefile's Vivado targets expect tcl scripts from the course flow that aren't in this repo.
