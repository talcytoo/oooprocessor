# Out-of-Order RISC-V Processor Core

**UCLA Undergraduate Final Project — ECE 116C Honors (Fall 2025)**

A fully pipelined, out-of-order (OoO) RISC-V RV32I processor core implemented in SystemVerilog. Rather than executing instructions strictly in program order, the core dynamically schedules them: instructions whose operands are ready execute immediately while others wait, allowing independent instructions to overlap. It uses a Physical Register File (PRF) and Reorder Buffer (ROB) to track in-flight instructions and commit results in order, Reservation Stations (RS) to hold and issue instructions as their operands become available, speculative branch prediction via a Branch Target Buffer (BTB), and full misprediction recovery via checkpointing.

## Project Structure

```
├── src/                          # SystemVerilog source files
│   ├── core_top.sv               # Top-level integration (Phase 4)
│   ├── core_tb.sv                # Testbench (cycle dump + a0/a1 trace)
│   ├── fetch.sv                  # Fetch stage with BTB-based speculation
│   ├── decode.sv                 # Combinational decode (RV32I subset)
│   ├── rename.sv                 # Register rename (RAT + free list)
│   ├── dispatch.sv               # Dispatch to RS + ROB allocation
│   ├── dispatch_fifo.sv          # 1-entry skid FIFO for dispatch
│   ├── rob.sv                    # Reorder Buffer (16-entry)
│   ├── rob_tag_alloc.sv          # ROB tag allocator with checkpoint
│   ├── rs.sv                     # Reservation Station (generic, 3 instances)
│   ├── alu_fu.sv                 # ALU Functional Unit (1-cycle)
│   ├── branch_fu.sv              # Branch/Jump Functional Unit (1-cycle)
│   ├── lsu_fu.sv                 # Load/Store Functional Unit (2-cycle)
│   ├── prf.sv                    # Physical Register File (128 × 32-bit)
│   ├── map_table.sv              # Register Alias Table (RAT) with snapshots
│   ├── free_list_bitmap.sv       # Physical register free list (bitmap)
│   ├── btb.sv                    # Branch Target Buffer (8-entry, 2-bit BHT)
│   ├── icache.sv                 # Instruction cache (synchronous ROM)
│   ├── dmem_bram.sv              # Data memory BRAM (2-cycle latency)
│   ├── recovery_ctrl.sv          # Branch recovery controller
│   ├── skidbuffer.sv             # Parameterized skid buffer
│   ├── cdb_arb.sv                # Common Data Bus arbiter
│   ├── priority_encoder.sv       # Parameterized priority encoder
│   ├── ooop_defs.vh              # Global `define constants
│   ├── ooop_types.sv             # SystemVerilog package: all structs/enums
│   └── checkpoint_types.sv       # Checkpoint storage types (RAT/free-list/PRF)
├── newtrace/                     # Test programs (two formats each)
│   ├── 25test.txt                # Main test: loads/stores/branches/JALR
│   ├── 25jswr.txt                # Byte-copy loop with JALR function calls
│   ├── 25r.txt / 25swr.txt       # Additional test variants
│   ├── 25instMem-*.txt           # Raw byte format (one byte per line)
│   └── test_traces/              # Unit test programs
│       ├── test_simpleALU.txt
│       ├── test_branchloop.txt
│       ├── test_bytehalfword.txt
│       ├── test_jalr.txt
│       ├── test_loadstore.txt
│       ├── test_rawhazard.txt
│       └── ...
├── waveforms/                    # Annotated simulation waveform screenshots
└── 189 Phase 4 Report (shared).pdf
```

## Requirements

- SystemVerilog-compatible simulator (e.g., Questa/ModelSim, VCS, Verilator 5+)
- A RISC-V toolchain (optional, for generating new test traces)

## Getting Started

### Running Simulation

The testbench (`core_tb.sv`) controls which program is loaded via the `PROGRAM_TXT` parameter on `icache`. By default it loads `25test.txt` from the `newtrace/` directory.

### Switching Test Programs

Edit the `PROGRAM_TXT` parameter in `icache.sv` (or override at instantiation in `core_tb.sv`) to select a different trace:

| File | Description |
|------|-------------|
| `25test.txt` | Main test: LUI/ADDI setup, byte/half/word loads+stores, BNE loop, JALR calls |
| `25jswr.txt` | Byte-copy loop using LBU→SW, JALR function calls |
| `25r.txt` | General mixed instruction test |
| `25swr.txt` | Store/word variant |
| `25instMem-*.txt` | Same tests in raw byte-per-line format |
| `test_traces/test_simpleALU.txt` | ADDI, AND, SUB, SLTIU; checks a0/a1 |
| `test_traces/test_branchloop.txt` | Finite BNE loop; expects a0=4, a1=4 |
| `test_traces/test_bytehalfword.txt` | Byte and halfword load/store |
| `test_traces/test_jalr.txt` | JALR indirect jump |
| `test_traces/test_rawhazard.txt` | RAW hazard sequences |
| `test_traces/test_loadstore.txt` | Load/store hazard coverage |

### Testbench Output

The testbench produces two output files:

| File | Contents |
|------|----------|
| `core_cycle_dump.log` | Full per-cycle signal dump (every `PRINT_EVERY=25` cycles) |
| `a0a1_trace.csv` | Registers `a0`/`a1` (physical values via RAT+PRF) sampled every cycle |

Simulation terminates on the first of: max cycles (`MAX_CYCLES=10000`), stall timeout (`STALL_THRESHOLD=200` cycles without a commit), or program completion.

## Processor Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `XLEN` | 32 | Data word width |
| `N_ARCH_REGS` | 32 | Architectural registers |
| `N_PHYS_REGS` | 128 | Physical registers |
| `ROB_DEPTH` | 16 | Reorder buffer entries |
| `RS_DEPTH` | 8 | Reservation station entries (per FU) |

## Implementation Notes

### Fetch
- Sequential PC starting at `0x00000000`; issues one I-cache request per cycle
- **Speculative execution**: on a BTB hit predicting taken, PC is immediately redirected to the BTB target before decode
- On flush: PC redirected to `flush_pc_i`, in-flight request dropped

### Decode
- Fully combinational; supports LUI, JAL, JALR, OP-IMM (ADDI/ORI/ANDI/SLTIU/SRAI), OP (ADD/SUB/AND/SRA), LOAD (LW/LBU), STORE (SW/SH), and all six BRANCH opcodes
- Extracts I/S/B/U/J immediates; classifies into `FU_ALU`, `FU_BRU`, `FU_LSU`

### Rename
- Maintains a 32×7-bit Register Alias Table (RAT) mapping arch → physical registers
- Free list managed as a 128-bit bitmap; physical registers 0–31 are reserved
- Takes a checkpoint (RAT + free list + PRF valid bits + ROB pointers) on every branch/jump, indexed by ROB tag
- `ready_out` gated by both free register availability and ROB tag availability

### Dispatch
- Routes decoded/renamed packets to one of three typed Reservation Stations (ALU/BRU/LSU)
- Simultaneously allocates a ROB entry and RS slot in a single cycle (no two-phase handshake)

### Reservation Stations
- Three independent 8-entry RS instances (one per FU type)
- Wakeup from all three writeback buses simultaneously
- On enqueue, re-checks operand readiness against current PRF valid and in-flight WB (prevents missed-wakeup bug)
- On recovery: squashes only entries whose ROB tag is no longer live

### Branch / Recovery
- **BTB**: 8-entry fully associative with FIFO replacement and 2-bit saturating BHT per entry; predicts taken when BHT ≥ 2
- **`recovery_ctrl`**: rising-edge detector on mispredict generates a single-cycle flush + recover pulse
- Recovery restores the RAT, free list, PRF valid bits, and ROB pointers from the checkpoint taken at the mispredicted branch's ROB tag; squashes all younger instructions

### Memory
- **I-Cache**: 512-word synchronous ROM; supports both disassembly-format and raw byte-per-line trace files
- **D-Memory (BRAM)**: 1024-word array with 2-cycle read latency and byte-granularity write masking
- LSU blocks new issues for 2 cycles after a flush to drain stale memory responses

## References

- Patterson & Hennessy, *Computer Organization and Design RISC-V Edition*
- Tomasulo, R. M. (1967). "An Efficient Algorithm for Exploiting Multiple Arithmetic Units"
- RISC-V ISA Specification: https://riscv.org/technical/specifications/
- SystemVerilog IEEE Std 1800-2017

## Attribution

This repository contains my individual implementation of the processor core, developed as part of a collaborative course project. The original collaborative repository can be found at [github.com/melsayed52/verilog-cpu](https://github.com/melsayed52/verilog-cpu).
